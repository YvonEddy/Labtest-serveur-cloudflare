# 05 – DNS, HTTPS et Cloudflare

## Deux environnements distincts
1. **Laboratoire Linux Mint :** DNS privé BIND9, Caddy avec autorité de certification locale, application web et services de test accessibles via Tailscale.
2. **Infrastructure publique OCI :** serveur Ubuntu destiné au futur déploiement public. Le domaine public et Cloudflare restent à configurer.

Les adresses et noms privés du laboratoire ne doivent pas être publiés dans le DNS public.

## BIND9 – laboratoire privé
Une zone DNS privée de test a été configurée pour résoudre les noms de services vers le laboratoire.

```bash
sudo named-checkconf
sudo named-checkzone ZONE_FQDN FICHIER_DE_ZONE
sudo systemctl status bind9
dig @SERVEUR_DNS NOM_DU_HOTE
```

## Caddy – HTTPS interne
Caddy a été configuré pour servir le site de test en HTTPS avec une autorité de certification locale.

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl status caddy
curl -I https://NOM_DE_DOMAINE
```

Le certificat racine public peut être installé sur les appareils de test. Ne jamais partager la clé privée de l'autorité de certification.

## Étapes Cloudflare prévues
1. Enregistrer un nom de domaine.
2. Ajouter le domaine dans Cloudflare.
3. Configurer chez le registraire les serveurs de noms attribués par Cloudflare.
4. Vérifier la délégation DNS.
5. Créer les enregistrements vers le serveur public.
6. Configurer SSL/TLS et tester HTTPS.

Cloudflare gère le DNS et les services associés ; il ne remplace pas l'enregistrement du domaine.

## État
Aucun domaine public n'est encore enregistré pour le projet. La configuration Cloudflare publique est en attente.
