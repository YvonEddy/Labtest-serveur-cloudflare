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
Le serveur OCI a été configuré avec un fichier swap de 2 Go. Vérifier son état avant toute modification.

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
curl -I https://www.yto.mg
```
Le code HTTP `200` confirme que le serveur HTTP répond à la requête ; dans le laboratoire, cela ne prouve pas l'accessibilité depuis Internet.

## Application web Next.js (laboratoire Linux Mint)
Le frontend est lancé par le service systemd `yto-web`, dans le package pnpm `@yto/web`, sur le port 3000.

```bash
sudo systemctl status yto-web --no-pager
sudo systemctl restart yto-web
sudo journalctl -u yto-web -n 100 --no-pager
ss -ltnp | grep :3000
```

Pour un lancement manuel de développement (uniquement si le service systemd est arrêté) :
```bash
cd ~/Projects/Your-Takalo-Online
pnpm --filter @yto/web dev
```
Ne pas lancer une deuxième instance si le service utilise déjà le port 3000. L'erreur `EADDRINUSE` signifie que le port est déjà occupé.

## Synchronisation du dépôt de l'application
Exemple de procédure prudente lorsque des fichiers locaux doivent être conservés avant un pull :
```bash
git status
git stash push -u -m "Sauvegarde avant mise a jour GitHub"
git pull origin main
git stash list
git stash pop
git status
```
Après restauration, examiner les fichiers modifiés et non suivis. Ne pas committer automatiquement les fichiers générés par les outils de développement.

## Journaux
```bash
journalctl -u ssh --since today
journalctl -u docker --since today
journalctl -u caddy --since today
```
