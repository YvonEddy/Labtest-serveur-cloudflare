# État d'avancement

Dernière mise à jour documentaire : 15 décembre 2026.

## Serveur Oracle Cloud
- [x] Instance Ubuntu Server opérationnelle.
- [x] Accès SSH administrateur via Tailscale.
- [x] UFW configuré pour limiter SSH au réseau privé d'administration.
- [x] Authentification SSH par mot de passe désactivée et connexion root désactivée.
- [x] Fail2ban actif.
- [x] Mises à jour automatiques configurées.
- [x] Swap de 2 Go configuré.
- [x] Rotation des journaux Docker configurée.
- [x] Répertoires de travail et de sauvegarde créés sous `/opt/yto/`.

## Docker
- [x] Docker et Docker Compose installés.
- [x] Test de fonctionnement Docker effectué.

## Laboratoire local Linux Mint
- [x] Zone DNS privée BIND9 configurée.
- [x] Résolution du nom de test confirmée depuis un autre appareil Tailscale.
- [x] Caddy configuré en HTTPS interne.
- [x] Certificat racine local ajouté au magasin de confiance système Linux Mint.
- [x] Application web Next.js lancée via systemd (`yto-web`).
- [x] API Go contrôlée avec une réponse de santé positive.
- [x] Synchronisation du dépôt applicatif avec `git pull origin main` après sauvegarde temporaire des fichiers locaux avec Git stash.
- [x] Service web vérifié actif après la mise à jour du dépôt.
- [x] Réponse HTTPS du site de test vérifiée : `HTTP/2 200`.
- [ ] Vérifier la confiance du certificat dans les navigateurs et sur les autres appareils.
- [ ] Effectuer un redémarrage contrôlé et vérifier le démarrage automatique des services.

### Détails de la synchronisation du code
Le dépôt applicatif distinct est `nyharena25/Your-Takalo-Online`. La mise à jour locale a été récupérée depuis la branche `main`. Le commit observé pendant cette opération était `fdc7c0d` (guidelines du projet). Les modifications locales restaurées après le pull comprenaient `apps/web/next-env.d.ts` et le fichier non suivi `apps/web/AGENTS.md` ; ces fichiers n'ont pas été ajoutés à ce dépôt de documentation.

Le frontend Next.js est géré par systemd et utilise le port 3000. Une tentative de lancement manuel a renvoyé `EADDRINUSE`, car le port était déjà occupé par le service actif. Le test `curl -I https://www.yto.mg` a renvoyé `HTTP/2 200` depuis le laboratoire local.

## Domaine public et Cloudflare
- [ ] Enregistrer un nom de domaine public.
- [ ] Confirmer l'activation et la délégation du domaine.
- [ ] Configurer les serveurs DNS autoritaires.
- [ ] Ajouter le domaine à Cloudflare et vérifier la délégation.
- [ ] Créer les enregistrements DNS publics vers le serveur public.
- [ ] Configurer HTTPS public et vérifier SSL/TLS.
- [ ] Tester l'accès public et les règles de sécurité.

## Déploiement YTO sur OCI
- [ ] Déployer l'application sur le serveur OCI.
- [ ] Configurer le reverse proxy de production.
- [ ] Gérer les variables d'environnement hors du dépôt.
- [ ] Tester les sauvegardes et la restauration.
- [ ] Effectuer les tests de disponibilité et de sécurité.

Les étapes cochées sont celles confirmées dans les échanges de travail. Le laboratoire Linux Mint est distinct du serveur OCI. Le test HTTPS local ne signifie pas que le site est publié sur Internet. Les éléments non cochés restent à réaliser ou à revérifier.
