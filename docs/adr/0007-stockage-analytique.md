# ADR-0007 · Stockage analytique

- **Statut** : proposé
- **Date** : 2026-11-30, complété le 2026-12-09 (durée de conservation)
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
Le sujet impose un stockage analytique **distinct** de Firestore, des traitements en **NodeJS**, un jeu généré d'au moins 12 mois et 1 000 000 d'événements, une analyse descriptive (consommation, pertes, fiabilité des fournisseurs) et un modèle prédictif comparé à une méthode naïve. Tout service hors Firebase doit être justifié par un ADR.

## Décision
Nous utilisons **BigQuery** (dataset dans la région de l'ADR-0003) alimenté par une **Function planifiée NodeJS chaque nuit** qui charge les mouvements, commandes et livraisons du jour (load job), et le générateur de données écrit environ 1,45 M d'événements (12 mois au volume réel estimé, le sujet en demande au moins 1 M) **directement dans BigQuery**.

Les tables sont partitionnées par jour, avec une **expiration des partitions à 24 mois** (TTL) : BigQuery supprime seul les données plus anciennes. Aucune donnée personnelle n'est chargée : l'auteur d'un mouvement n'est pas copié, seule la brasserie (`tenantId`) l'est.

## Options écartées
1. **Extension « Stream Firestore to BigQuery »** : temps réel inutile pour des analyses quotidiennes, une fonction déclenchée par écriture, table de journal à remettre en forme ; gardée en repli si le lot pose problème.
2. **Agrégats dans Firestore uniquement** : pas une base analytique séparée, requêtes analytiques coûteuses en lectures, non conforme au sujet.
3. **PostgreSQL (Cloud SQL ou Supabase)** : une instance allumée 24 h/24 facturée, et Supabase est la base des NoCode (on n'y écrit pas).

## Conséquences
- **Coût** : chargements par lot gratuits, 10 Go de stockage et 1 To de requêtes gratuits par mois ; environ 1,45 M d'événements par an ≈ 0,45 Go, plafonné vers 0,9 Go grâce à l'expiration à 24 mois. Facturation activée obligatoire (le bac à sable fait expirer les tables à 60 jours) avec alerte budgétaire.
- **Carbone** : un lot par nuit, planifiable à une heure bas carbone ; tables partitionnées par date pour ne scanner que l'utile ; rétention de 24 mois.
- **Performance** : données analytiques à J-1, suffisant pour les prévisions ; les indicateurs du dashboard en direct restent calculés dans Firestore.
- **RGPD** : sans auteur ni nom d'utilisateur, les événements ne contiennent pas de donnée personnelle directe ; l'expiration à 24 mois limite de toute façon la durée de conservation, comme le demande le principe de limitation (article 5 du RGPD).
- **Risques** : 24 mois d'historique suffisent pour un modèle saisonnier, mais une analyse plus longue serait impossible. Schéma d'événements à figer tôt (il est partagé par le générateur et le lot). Le résultat du modèle (seuils recalculés) est réécrit dans Firestore par une Function.
