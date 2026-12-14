# 04 – Docker et Docker Compose

Docker et Docker Compose ont été installés sur le serveur Ubuntu. Un test de fonctionnement Docker a été effectué avec l'image officielle de démonstration.

## Vérification
```bash
docker --version
docker compose version
sudo systemctl status docker
sudo systemctl is-enabled docker
```

## Commandes d'administration
```bash
docker ps
docker ps -a
docker images
docker compose ps
docker compose logs --tail=100
```

## Bonnes pratiques
- Utiliser des images officielles ou de sources fiables.
- Épingler les versions pour des déploiements reproductibles.
- Définir des politiques de redémarrage adaptées.
- Limiter la taille des journaux.
- Ne pas exposer les bases de données directement sur Internet.
- Stocker les secrets hors du dépôt Git.

Les services PostgreSQL, Meilisearch et API Go ont également été testés dans le laboratoire local, distinct de l'instance OCI.
