# Your Takalo Online · Du catalogue à la supervision

**Étude de cas · Administration Linux, déploiement et cybersécurité défensive**  
Laboratoire Linux Mint · Bilan du 16 décembre 2026

Your Takalo Online (YTO) est une plateforme de petites annonces et de troc à Madagascar. Pour une démonstration, un visiteur doit pouvoir consulter une annonce et ses photos depuis son téléphone. De mon côté, je veux suivre les accès au serveur et pouvoir rétablir la version précédente si une mise à jour échoue.

**Ma contribution** porte sur l’intégration et l’exploitation du projet développé en équipe. J’ai repris le catalogue existant, préparé la mise à jour automatique et séparé la consultation publique de la surveillance du serveur.

| 16 annonces | 140 contrôles | 5 minutes |
| --- | --- | --- |
| Photos et fiches vérifiées en HTTPS | Scénario de bout en bout réussi sur données fictives | Intervalle entre deux vérifications de GitHub |

## Deux parcours, deux niveaux d’accès

```mermaid
flowchart TB
    V[Visiteur] --> T1[Tunnel Cloudflare temporaire]
    T1 --> F[Filtre de consultation]
    P[Appareil autorisé] --> TS[Tailscale]
    TS --> C[Caddy et HTTPS]
    F --> C
    C --> W[Interface Next.js]
    C --> A[API Go]
    A --> D[(PostgreSQL)]
    A --> M[Meilisearch et Valkey]
    C --> I[Images signées et stockage S3]
    U[Administrateur mobile] --> T2[Tunnel distinct]
    T2 --> MFA[Mot de passe et code temporaire]
    MFA --> S[Tableau de surveillance]
    TS --> AUTH[Authentification privée]
    AUTH --> S
    C -.-> J[Journaux filtrés]
    F -.-> J
    SSH[Accès SSH] -.-> J
    J --> S
```

**Côté visiteur.** Le catalogue permet de rechercher une annonce, de consulter sa fiche et de voir ses photos. Le filtre public masque notamment les numéros de téléphone et les coordonnées géographiques précises. Les routes d’administration et les opérations d’écriture sont fermées. Les deux tunnels de démonstration sont temporaires.

**Côté administration.** Le tableau de bord propose une vue générale et une vue dédiée au trafic Cloudflare. L’accès distant depuis un téléphone utilise un portail distinct, avec mot de passe et code à usage unique généré par une application d’authentification. Le tableau de bord privé reste utilisable via Tailscale indépendamment du lien public.

## Comment une mise à jour arrive sur le serveur

1. **Détecter.** Une tâche cron vérifie la branche `implementation` toutes les cinq minutes avec une clé de déploiement en lecture seule. Si le commit est inchangé, le site continue de fonctionner sans redémarrage. Un verrou empêche deux déploiements simultanés.
2. **Construire et tester.** Le serveur prépare une copie isolée dans Docker, exécute les tests partagés et compile le site. Lorsque le code de l’API change, il contrôle et compile aussi le backend Go.
3. **Préserver les données.** Avant la bascule, le serveur sauvegarde PostgreSQL et conserve la version précédente. Une modification des migrations SQL suspend le déploiement pour examen.
4. **Basculer et vérifier.** Caddy dirige les requêtes vers la nouvelle interface. Les contrôles portent sur les ressources du site, les fiches, les images et le refus des opérations interdites. Si ces contrôles échouent, le script rétablit la version précédente.

La bascule et le retour arrière ont été testés avec deux copies du même commit. Les cinq minutes correspondent à la fréquence de détection. La durée de compilation s’y ajoute.

## Reprendre les données sans perdre leur historique

Le nouveau schéma utilisait un volume PostgreSQL distinct. Avant de remplacer l’ancienne interface, j’ai sauvegardé le code, la base et les images, puis restauré une copie dans un environnement isolé.

| Difficulté rencontrée | Décision et résultat |
| --- | --- |
| Des conversations dépendaient d’annonces absentes au moment de l’import | Importer d’abord les utilisateurs et les annonces, puis les conversations et les messages. |
| Un ancien avis ne possédait pas la transaction désormais requise | Conserver l’avis dans une archive séparée, sans inventer de transaction. |
| L’index de recherche était vide après la copie | Reconstruire l’index, puis vérifier les 16 fiches et leurs photos. |

La restauration de test a permis de retrouver 6 utilisateurs, 16 annonces, une conversation et un message. Seules les données nécessaires au catalogue ont été reprises pour la démonstration. Les anciennes conversations restent hors du parcours public.

## Ce que montre le tableau de bord

Le service Python collecte les événements du site privé, du filtre Cloudflare et de SSH. Il actualise l’affichage toutes les cinq secondes. La vue sur 24 heures est limitée à 50 000 événements, avec un journal consultable des 500 derniers résultats.

| Signal | Interprétation |
| --- | --- |
| Plusieurs refus depuis un même réseau | Examiner les chemins demandés et la fréquence des refus. Les adresses sont masquées et plusieurs utilisateurs peuvent partager un réseau. |
| Connexion SSH acceptée | Vérifier qu’elle correspond à une intervention attendue. |
| Erreurs serveur | Comparer leur apparition avec les déploiements et l’état de l’API. |

Les alertes aident à orienter l’analyse. Un refus isolé ne prouve pas une intrusion. La vue Cloudflare couvre les requêtes qui atteignent le filtre du serveur. Elle ne montre pas les requêtes arrêtées en amont. Le tableau de bord ne bloque pas automatiquement les visiteurs.

### Un incident résolu grâce à un test navigateur

La page de connexion mobile s’ouvrait, mais l’envoi du formulaire renvoyait une erreur HTTP 403. Un essai dans Chrome a montré que la politique de confidentialité supprimait l’origine attendue par le serveur. Après correction, le formulaire a transmis la bonne origine. Les identifiants invalides et les demandes provenant d’une autre origine sont restés refusés. Les tests locaux ont également vérifié le rejet d’un code déjà utilisé et la fermeture de session.

## Résultats et limites

| Vérification | Résultat observé dans le laboratoire |
| --- | --- |
| Bibliothèque partagée et passerelle SMS | 43 tests partagés et 8 tests SMS réussis |
| Web, administration et mobile | Compilations web et administration réussies, contrôles TypeScript passés |
| API et base | Tests Go et contrôle statique réussis, 13 migrations SQL appliquées sur une base neuve |
| Parcours métier | 140 contrôles de bout en bout sur données fictives, dont la négociation, les paiements simulés et les litiges |
| Exposition réseau | Arrêt des anciens conteneurs qui publiaient la base, la recherche et l’API sur toutes les interfaces |
| Séparation des accès | Catalogue accessible en lecture seule, données de surveillance refusées sans session valide |

**Prochaines étapes.** Valider le redémarrage complet du laboratoire, disposer d’un domaine et d’un tunnel permanents, puis qualifier les services SMS et de paiement avant toute ouverture aux transactions réelles. Le déploiement applicatif sur Oracle Cloud reste une étape distincte.

[Retour à la présentation du laboratoire](../README.md) · [Suivi du projet](../PROGRESS.md) · [Commandes de référence](../COMMANDS.md)
