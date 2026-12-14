# 03 – Sécurisation du serveur

## Mesures configurées
- SSH réservé à l'administration via Tailscale.
- Authentification SSH par mot de passe désactivée.
- Connexion directe de root désactivée.
- UFW actif avec SSH limité à l'interface Tailscale.
- Fail2ban actif.
- Mises à jour automatiques activées.

## Vérifications
```bash
sudo ufw status verbose
sudo sshd -t
sudo systemctl status ssh
sudo systemctl status fail2ban
sudo fail2ban-client status
```

## Bonnes pratiques
- Ne jamais publier une clé privée SSH.
- Ne jamais placer de jeton ou mot de passe dans Git.
- Ne pas ouvrir SSH à toutes les adresses IP si un VPN privé suffit.
- Vérifier la configuration SSH avant de la recharger.
- Garder une session d'administration active lors des changements SSH ou réseau.
- Appliquer régulièrement les mises à jour de sécurité.

Les règles UFW et OCI doivent être cohérentes : le pare-feu du serveur ne remplace pas les règles réseau OCI, et inversement.
