# 01 – Oracle Cloud Infrastructure

## Objectif
Préparer une machine virtuelle Ubuntu Server pour héberger à terme des services du projet YTO.

## Environnement
- Instance OCI sous Ubuntu Server 22.04 LTS, x86_64.
- Administration SSH via Tailscale.
- Répertoires préparés : `/opt/yto/app`, `/opt/yto/proxy`, `/opt/yto/backups`.

Les adresses IP et informations de compte ne sont pas publiées.

## Étapes générales
1. Créer l'instance dans le compartiment du projet.
2. Choisir une image Ubuntu adaptée à l'architecture.
3. Configurer le réseau et limiter les ports entrants.
4. Se connecter en SSH.
5. Mettre à jour le système.
6. Installer les outils d'administration.
7. Vérifier l'accès distant avant de poursuivre.

## Vérifications
```bash
hostnamectl
lsb_release -a
uname -m
free -h
df -h
ip -brief address
```

SSH a été limité à l'interface Tailscale avec UFW. Pour un futur site public, les ports HTTP/HTTPS devront être ouverts de façon contrôlée dans OCI et sur le serveur.

## État
Le serveur Ubuntu est opérationnel et préparé pour l'administration. Le déploiement public de l'application reste à réaliser.
