# Référence des commandes

Commandes utilisées ou utiles pour contrôler l'environnement. Les commandes de contrôle ne signifient pas qu'elles ont toutes été exécutées à chaque session. Ne jamais publier de mot de passe, clé privée, jeton ou configuration contenant des secrets.

## Système
```bash
hostnamectl
lsb_release -a
uname -a
ip -brief address
free -h
df -h
```

## Connexion SSH
```bash
ssh ubuntu@ADRESSE_DU_SERVEUR
sudo sshd -t
sudo systemctl status ssh
sudo systemctl reload ssh
```
Remplacer l'adresse par celle de l'environnement. L'accès d'administration doit rester limité au réseau privé Tailscale.

## Mises à jour
```bash
sudo apt update
sudo apt upgrade -y
sudo systemctl status unattended-upgrades
```

## Pare-feu et protection
```bash
sudo ufw status verbose
sudo ufw status numbered
sudo systemctl status fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

## Swap
```bash
swapon --show
free -h
```
Le serveur a été configuré avec un fichier swap de 2 Go. Vérifier son état avant toute modification.

## Docker
```bash
docker --version
docker compose version
sudo systemctl status docker
sudo systemctl is-enabled docker
docker ps
docker ps -a
docker compose ps
docker compose logs --tail=100
```

## Réseau et HTTP
```bash
ss -tulpn
curl -I http://localhost
curl -I https://NOM_DE_DOMAINE
```

## DNS BIND9 (laboratoire local)
```bash
sudo named-checkconf
sudo named-checkzone ZONE_FQDN FICHIER_DE_ZONE
sudo systemctl status bind9
dig @SERVEUR_DNS NOM_DU_HOTE
```

## Caddy (laboratoire local)
```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl status caddy
sudo systemctl reload caddy
```

## Journaux
```bash
journalctl -u ssh --since today
journalctl -u docker --since today
journalctl -u caddy --since today
```
