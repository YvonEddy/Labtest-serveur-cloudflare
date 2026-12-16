# Labtest – Serveur Ubuntu, Oracle Cloud et Cloudflare

Documentation de mes travaux pratiques en administration système, réseaux et cybersécurité autour de la préparation d'une infrastructure pour **YTO (Your Takalo Online)**, un projet de marketplace destiné à Madagascar.

## Projet à découvrir · Your Takalo Online

**[Voir la présentation de YTO et le schéma d’architecture →](07-yto/README.md)**

Comment partager un catalogue de petites annonces depuis un serveur Linux tout en gardant son administration privée ? J’ai travaillé sur la reprise des données, le déploiement automatique et la surveillance des accès web et SSH.

| Catalogue | Tests d’intégration | Suivi du code |
| --- | --- | --- |
| 16 annonces et leurs photos vérifiées | 140 contrôles sur données fictives | Vérification de GitHub toutes les 5 minutes |

La démonstration permet de parcourir les annonces en lecture seule. Un tableau de bord séparé permet de suivre les accès refusés, les connexions SSH et les erreurs du serveur.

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
- [07-yto/](07-yto/README.md) – présentation du projet, architecture et bilan des essais
- `COMMANDS.md` – référence des commandes
- `PROGRESS.md` – avancement

## À propos
Ce dépôt est un portfolio d'apprentissage et une documentation technique. Les informations sont reconstituées à partir des étapes et sorties conservées ; ce n'est pas un export exhaustif de l'historique du terminal. Les étapes à vérifier sont signalées comme telles.

Aucun mot de passe, jeton, clé privée ou autre secret ne doit être publié. Les adresses privées, identifiants et informations de compte sont volontairement omis.

## État

- **Linux Mint** — catalogue déployé en HTTPS privé, supervision et essais de partage temporaire via Cloudflare.
- **Oracle Cloud** — serveur Ubuntu préparé pour l’administration distante, Docker et Docker Compose installés. Le déploiement de YTO et le raccordement d’un domaine public restent à finaliser.

[Consulter l’avancement détaillé](PROGRESS.md)
