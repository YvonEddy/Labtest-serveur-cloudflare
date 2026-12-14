# 02 – Administration Ubuntu Server

## Mise à jour
```bash
sudo apt update
sudo apt upgrade -y
```

## Informations système
```bash
hostnamectl
lsb_release -a
uname -a
free -h
df -h
```

## Swap
Un fichier swap de 2 Go a été configuré pour apporter une marge mémoire au serveur à ressources limitées.

```bash
swapon --show
free -h
```

## Mises à jour automatiques
Le paquet `unattended-upgrades` a été installé et son service contrôlé.

```bash
sudo apt install -y unattended-upgrades
sudo systemctl status unattended-upgrades
```

## Répertoires applicatifs
- `/opt/yto/app`
- `/opt/yto/proxy`
- `/opt/yto/backups`

Ils séparent l'application, la configuration du proxy et les sauvegardes.
