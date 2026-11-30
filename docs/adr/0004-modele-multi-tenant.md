# ADR-0004 · Modèle de données multi-tenant

- **Statut** : proposé
- **Date** : 2026-11-30
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
La plateforme sert 25 brasseries et la coopérative, qui a son propre stock (achat-revente) et stocke aussi des marchandises pour des brasseries. Le sujet exige une **isolation stricte** entre brasseries, **vérifiée par des tests automatisés**, au moins 3 rôles dans les règles et une consolidation des besoins à l'échelle du réseau.

## Décision
Nous rangeons les données de chaque organisation sous `tenants/{tenantId}/…` (la coopérative est un tenant `type: cooperative`), nous portons `tenantId` et `role` (brasserie, coopérative, admin) dans les **custom claims** Firebase Auth, et le stock reste dans le tenant de son **propriétaire** avec un champ `lieu` (`ON_SITE` ou `AT_COOP`).

## Options écartées
1. **Collections à plat avec un champ `tenantId`** : une erreur de filtre expose tout le réseau, règles plus dures à tester.
2. **Une base ou un projet par brasserie** : 26 bases à déployer et migrer, consolidation réseau très coûteuse.
3. **Rôles lus dans un document par les règles** : un `get()` facturé à chaque lecture, alors que les claims sont dans le jeton.

## Conséquences
- **Coût** : une seule base `(default)`, dans l'offre gratuite.
- **Carbone** : pas de duplication des données.
- **Performance** : règles simples (`request.auth.token.tenantId == tenantId`), sans lecture en plus.
- **Risques** : un changement de rôle ne prend effet qu'au rafraîchissement du jeton. Tests de règles pour chaque couple (tenant, rôle) × collection, lancés en CI sur l'émulateur.
