# Labtest – Serveur Ubuntu, Oracle Cloud et Cloudflare

Documentation de mes travaux pratiques en administration système, réseaux et cybersécurité autour de la préparation d'une infrastructure pour **YTO (Your Takalo Online)**, un projet de marketplace destiné à Madagascar.

## Objectifs
- Administrer un serveur Ubuntu sur Oracle Cloud Infrastructure (OCI).
- Sécuriser l'accès distant et le système.
- Installer et exploiter Docker et Docker Compose.
- Préparer DNS, HTTPS et la publication future avec Cloudflare.
- Conserver les commandes, vérifications et procédures de dépannage.

## Environnement
- Oracle Cloud Infrastructure
- Ubuntu Server 22.04 LTS, x86_64
- SSH via Tailscale
- UFW, Fail2ban et mises à jour automatiques
- Docker et Docker Compose
- Laboratoire local Linux Mint avec BIND9 et Caddy

## Documentation
- `01-oracle-cloud/` – infrastructure OCI
- `02-ubuntu-server/` – administration Ubuntu
- `03-security/` – sécurisation
- `04-docker/` – conteneurs
- `05-dns-https/` – DNS, HTTPS et Cloudflare
- `06-troubleshooting/` – dépannage
- `COMMANDS.md` – référence des commandes
- `PROGRESS.md` – avancement

## À propos
Ce dépôt est un portfolio d'apprentissage et une documentation technique. Les informations sont reconstituées à partir des étapes et sorties conservées ; ce n'est pas un export exhaustif de l'historique du terminal. Les étapes à vérifier sont signalées comme telles.

Aucun mot de passe, jeton, clé privée ou autre secret ne doit être publié. Les adresses privées, identifiants et informations de compte sont volontairement omis.

## État
Le serveur Ubuntu OCI est installé et préparé pour l'administration distante. Docker et Docker Compose sont installés. Le domaine public et la configuration Cloudflare restent à finaliser.
