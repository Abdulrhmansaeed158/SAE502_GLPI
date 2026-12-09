# SAE502_GLPI

Déploiement automatisé d'une plateforme de gestion d'incidents **GLPI** (en HTTPS) avec **Ansible** et **Docker**, avec sauvegarde chiffrée et restauration automatisée.
SAÉ 5.02 — BUT Réseaux & Télécommunications, 3e année, IUT de Roanne.

## Objectif

À partir d'une VM vierge, une seule commande principale (`site.yml`) déploie toute la plateforme : réseau Docker, conteneurs, base de données, GLPI installé en ligne de commande, HTTPS, sauvegardes planifiées. Une restauration complète est automatisée (`restore.yml`).

## Architecture

VM hôte : Ubuntu Server 24.04 LTS (VirtualBox), Docker 29.10.1, Compose v5.8.0.
Réseau Docker privé `infra_GLPI` : 192.168.70.0/24, passerelle 192.168.70.254. Images de base : Debian 12.

| Conteneur | IP | Rôle | Services |
|---|---|---|---|
| ct-manager | 192.168.70.1 | Nœud de contrôle | Ansible, client SSH, socket Docker monté |
| ct-web | 192.168.70.2 | Serveur GLPI | Nginx (HTTPS, reverse proxy) + Apache/PHP 8.2 (127.0.0.1:8080) + GLPI 10.0.10 |
| ct-db | 192.168.70.3 | Base de données | MariaDB 10.11 |
| ct-backup | 192.168.70.4 | Stockage des sauvegardes | rsync, GPG, cron |

Volumes Docker persistants : `glpi_db_data` (base), `glpi_files` (pièces jointes), `glpi_backups` (sauvegardes).
Ports publiés sur la VM : 80 (redirigé vers HTTPS) et 443.

Flux :
- Utilisateur → ct-web:443 (Nginx, certificat auto-signé) → Apache en local sur 8080
- ct-web → ct-db:3306 (réseau interne uniquement)
- ct-db et ct-web → ct-backup:22 (rsync sur SSH, clé dédiée)
- ct-manager → tous les conteneurs (SSH, clé déposée à la création)

## Prérequis

- VM Ubuntu Server 24.04 LTS, Docker avec le plugin Compose, Git, Python 3
- Redirections de ports VirtualBox (carte NAT) : 2222 → 22 (SSH) et 8443 → 443 (GLPI depuis Windows)

## Lancement

```bash
git clone https://github.com/Abdulrhmansaeed158/SAE502_GLPI.git
cd SAE502_GLPI
echo "mot-de-passe-du-vault" > .vault_pass && chmod 600 .vault_pass
./bootstrap.sh
docker exec -it ct-manager bash -c "cd /work && ansible-playbook site.yml"
```

Accès : https://127.0.0.1:8443 (compte par défaut `glpi` / `glpi`, à changer).

Le fichier chiffré `group_vars/all/vault.yml` contient `vault_db_password` et `vault_backup_passphrase`. Il se crée puis se chiffre ainsi :
```bash
printf 'vault_db_password: "..."\nvault_backup_passphrase: "..."\n' > group_vars/all/vault.yml
docker exec ct-manager bash -c "cd /work && ansible-vault encrypt group_vars/all/vault.yml"
```

## Playbooks

| Fichier | Rôle |
|---|---|
| `bootstrap.sh` | Amorçage : réseau Docker et conteneur CT-manager |
| `site.yml` | Déploiement complet : infra → base → web → sauvegardes |
| `backup.yml` | Sauvegarde immédiate (base + fichiers), chiffrement GPG |
| `restore.yml` | Restauration de la dernière sauvegarde, puis test HTTPS |
| `tests.yml` | Tests de disponibilité et de présence des sauvegardes |

## Rôles Ansible

| Rôle | Fonction |
|---|---|
| `infra` | Réseau Docker, image des nœuds (Debian 12 + SSH + Python), 3 conteneurs avec volumes persistants, clé SSH de CT-manager transmise par la variable `SSH_PUBKEY` |
| `db` | MariaDB, écoute sur le réseau interne, base `glpi`, utilisateur `glpi_user` (mot de passe issu du Vault) |
| `glpi` | Apache + PHP 8.2 (local, port 8080), Nginx en HTTPS avec certificat auto-signé, téléchargement et installation automatique de GLPI en ligne de commande |
| `backup` | Clés SSH dédiées, scripts de sauvegarde, crons (02:00 base, 02:05 fichiers, 02:15 chiffrement), chiffrement GPG AES256, purge à 7 jours |

Tags disponibles : `apache`, `nginx`, `glpi`, `backup`.

## Variables principales (`group_vars/all/main.yml`)

| Variable | Rôle |
|---|---|
| `docker_network_name`, `docker_network_subnet`, `docker_network_gateway` | Réseau Docker |
| `php_version`, `mariadb_version`, `glpi_version` | Versions des composants |
| `glpi_db_name`, `glpi_db_user` | Base de données GLPI |
| `published_http_port`, `published_https_port` | Ports publiés sur la VM |
| `backup_retention_days`, `backup_dir` | Rétention et dossier des sauvegardes |
| `glpi_web_root` | Dossier d'installation de GLPI |

Secrets (dans le Vault) : `vault_db_password`, `vault_backup_passphrase`.

## Sauvegarde et restauration

Sauvegarde (cron ou `backup.yml`) :
1. CT-db : dump SQL (`mysqldump`) compressé
2. CT-web : archive des dossiers `files` (pièces jointes) et `config`
3. Envoi vers CT-backup par `rsync` sur SSH (clé dédiée)
4. CT-backup : chiffrement GPG (AES256) puis purge des archives de plus de 7 jours

Restauration (`restore.yml`) : déchiffrement de la dernière archive de chaque type, réinjection du dump dans MariaDB, restauration de `files` et `config`, puis test HTTPS.

## Idempotence

Relancer `site.yml` ne modifie rien si tout est déjà en place (`changed=0`). Les tâches utilisent des modules idempotents ou des gardes (`creates:`) : image Docker, conteneurs, paquets, configurations, installation de GLPI.

## Scénario de démonstration

1. `site.yml` : déploiement complet
2. Connexion à GLPI, création d'un ticket avec pièce jointe
3. `backup.yml` : sauvegarde chiffrée
4. Suppression définitive du ticket et du document dans GLPI
5. `restore.yml` : restauration automatisée
6. Vérification : le ticket et sa pièce jointe sont revenus
7. `tests.yml` : tests de disponibilité
8. Seconde exécution de `site.yml` : `changed=0`

## Dépannage

| Problème | Action |
|---|---|
| CT-manager arrêté | `docker start ct-manager` |
| Après un redémarrage de la VM | Relancer `site.yml` (remet `cron` et les clés de sauvegarde) |
| Erreur de déchiffrement du Vault | Vérifier le fichier `.vault_pass` |
| GLPI inaccessible | `docker ps`, puis `ansible-playbook tests.yml` |
| Vérifier les sauvegardes | `docker exec ct-backup ls -lh /backups/archive` |
| Journal des sauvegardes | `/var/log/glpi-backup.log` dans les conteneurs |

## Choix techniques

- **Debian 12 dans les conteneurs** : fournit nativement PHP 8.2 et MariaDB 10.11, les versions visées.
- **Apache en local + Nginx devant** : Nginx gère HTTPS et le reverse proxy, Apache n'est pas exposé.
- **Un rôle par fonction** : infra, base, web, sauvegarde se déploient et se testent séparément.
- **Ansible Vault** : aucun secret en clair dans Git (`.vault_pass` est ignoré).
- **rsync sur SSH + GPG** : transfert protégé, archives stockées chiffrées.

## Limites connues

- Les sauvegardes restent sur la même VM : stockage séparé, mais pas une sauvegarde hors hôte.
- Certificat HTTPS auto-signé.
- Le socket Docker est monté dans CT-manager (privilèges élevés).
- Comptes GLPI par défaut et dossier `install/` à traiter après installation.
- Après un redémarrage de la VM, `site.yml` doit être relancé pour remettre `cron` et les clés de sauvegarde.
- La restauration utilise toujours la sauvegarde la plus récente.
