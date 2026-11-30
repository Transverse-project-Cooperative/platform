# ADR-0008 · Synchronisation avec la plateforme NoCode

- **Statut** : proposé
- **Date** : 2026-11-30
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
La liste des brasseries adhérentes et le référentiel (fournisseurs, articles, prix, paliers, minimums en quantité, franco de port, délais) vivent dans Supabase côté NoCode et ne sont accessibles que par leur API. Le webhook « nouveau tarif » est fourni par n8n. Le tableau de bord achats des NoCode a besoin de nos stocks, consommations et prix des commandes. Nous n'écrivons **jamais** dans leur base.

## Décision
Nous gardons une **copie en lecture seule** dans `suppliers/`, `articles/` et `tenants/`, mise à jour par une **relecture planifiée chaque nuit** et par le **webhook signé « nouveau tarif »**, et nous exposons nos **agrégats en lecture** via notre API (clé API) pour leur tableau de bord.

## Options écartées
1. **Appel à l'API NoCode à chaque besoin** : notre disponibilité dépendrait de la leur.
2. **Lecture directe de la base Supabase** : interdit (pas d'accès direct à la base de l'autre équipe).
3. **Webhook seul** : un événement perdu laisserait un tarif faux sans qu'on le sache.

## Conséquences
- **Coût** : un appel par nuit + quelques webhooks, négligeable.
- **Carbone** : relecture incrémentale (`updatedSince`) si le contrat le permet.
- **Performance** : tarifs disponibles localement, au pire avec une nuit de retard (webhook pour l'immédiat).
- **Risques** : tarif périmé dans une proposition ; on affiche la date de synchronisation et on revérifie le tarif à la validation. Contrat d'API versionné dans le dépôt `api-contract`.
