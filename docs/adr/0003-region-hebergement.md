# ADR-0003 · Région d'hébergement

- **Statut** : accepté
- **Date** : 2026-11-30
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
La coopérative Bières des régions Auvergne-Rhône-Alpes et ses 25 brasseries adhérentes sont en France. Les données (stocks, commandes, nom et e-mail professionnels) doivent rester dans l'UE. La région de Firestore **ne peut plus être changée** après création, et les déclencheurs tournent dans la même région que la base. La charge est faible (≈ 2 200 mouvements/jour, ×3 au pic). Le module vise −30 % de coût et de carbone entre la v1 et la v2.

Electricity Maps, moyenne 2025 (cycle de vie) : Paris = 32 g/kWh, Stockholm (SE3) = 20 g/kWh, Finlande = 71, Belgique = 172, Pays-Bas = 256.

## Décision
Nous hébergeons la plateforme **dès la v1 à Stockholm (`europe-north2`)** : Firestore, Functions, Cloud Run, BigQuery, Storage et Secret Manager. **Cloud Scheduler**, absent à Stockholm, tourne à **Paris (`europe-west9`)** et déclenche les tâches à Stockholm. Hosting, Auth et FCM sont globaux.

## Options écartées
1. **Paris (`europe-west9`)** : la plus proche des utilisateurs et tous les services sont disponibles, mais 32 g/kWh contre 20, soit environ 60 % de carbone en plus pour un coût identique.
2. **`eur3` (multi-région Belgique + Pays-Bas, celle de l'exemple)** : disponibilité dont nous n'avons pas besoin, plus cher, réseaux les plus carbonés (172 et 256 g/kWh).
3. **`europe-north1` (Finlande)** : plus carboné que Paris (71 g/kWh).

## Conséquences
- **Coût** : identique à Paris à nos volumes (offres gratuites, Tier 1 pour Cloud Run), à recouper dans la calculatrice.
- **Carbone** : la région la plus bas carbone disponible (≈ −38 % par rapport à Paris). Le levier région est pris dès la v1 : la v2 devra jouer sur d'autres leviers (requêtes, écoutes temps réel, exports), et nous dirons honnêtement si le −30 % n'est pas atteint.
- **Performance** : quelques dizaines de ms de plus depuis Lyon, sans effet sur l'objectif < 2 s.
- **Risques** : le planificateur dépend de Paris (quelques déclenchements par jour, impact négligeable). Une panne de région arrête le service (accepté, export quotidien).
