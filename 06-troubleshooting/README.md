# 06 – Dépannage

## Capacité OCI
Lors de la création initiale d'une instance ARM `VM.Standard.A1.Flex`, OCI a indiqué une indisponibilité de capacité dans le domaine sélectionné. Une instance Ubuntu x86_64 a ensuite été utilisée.

**À retenir :** « Out of capacity » indique une indisponibilité de capacité pour la forme et le domaine sélectionnés ; cela ne signifie pas nécessairement que le réseau est mal configuré.

## DNS du laboratoire
Si un nom privé ne se résout pas :
1. Vérifier que l'appareil est connecté à Tailscale.
2. Vérifier les paramètres DNS Tailscale côté client.
3. Vérifier que BIND9 est actif.
4. Vérifier la zone avec `named-checkzone`.
5. Tester avec `dig`.

## HTTPS interne
Un certificat émis par une autorité locale n'est pas automatiquement approuvé par tous les navigateurs et appareils. Installer le certificat racine public sur chaque appareil de test ; ne jamais copier la clé privée de l'autorité.

## Port 3000 déjà utilisé (EADDRINUSE)
Le frontend Next.js est lancé par le service systemd `yto-web`. Si un lancement manuel de `pnpm --filter @yto/web dev` renvoie `EADDRINUSE`, le port 3000 est déjà utilisé, généralement par le service existant.

Vérifier d'abord :
```bash
sudo systemctl status yto-web --no-pager
ss -ltnp | grep :3000
```
Si le service est actif et que le site répond, ne pas lancer une deuxième instance. Consulter les journaux avec :
```bash
sudo journalctl -u yto-web -n 100 --no-pager
```

## Site inaccessible
```bash
sudo systemctl status caddy
sudo systemctl status docker
docker ps
ss -tulpn
curl -I http://localhost
```

Vérifier aussi la résolution DNS et les règles du pare-feu. Pour un site public, contrôler les règles réseau OCI et les enregistrements DNS du domaine.

Les incidents sont résumés à partir des échanges de travail ; les détails non confirmés restent génériques.
