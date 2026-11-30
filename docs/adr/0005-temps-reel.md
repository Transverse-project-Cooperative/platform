# ADR-0005 · Mise à jour en temps réel

- **Statut** : proposé
- **Date** : 2026-11-30
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
Chaque mouvement doit apparaître sur toutes les interfaces ouvertes (web et mobile), en moins de 2 s. Le cours et le professeur de GreenOps demandent des choix de sobriété écrits sur le **nombre d'écoutes temps réel**. Chaque changement d'un document écouté coûte une lecture par écouteur.

## Décision
Nous utilisons les **listeners Firestore** (`onSnapshot`) uniquement sur les vues vivantes (stock de sa brasserie, commandes en cours, alertes ouvertes, agrégats réseau), et des lectures ponctuelles paginées pour l'historique et les rapports.

## Options écartées
1. **Polling de l'API REST** toutes les N secondes : latence moyenne de N/2, requêtes inutiles quand rien ne change, coût et empreinte plus élevés.
2. **Firebase Realtime Database** à côté de Firestore : une deuxième base à sécuriser et synchroniser, requêtes plus pauvres.
3. **WebSockets sur Cloud Run** : un serveur toujours allumé à maintenir et à payer, pour une charge très faible.

## Conséquences
- **Coût** : budget de listeners documenté (ex. au plus 3 par écran, aucun sur `movements` en entier) ; la vue réseau écoute `aggregates/network`, pas 25 × 60 articles.
- **Carbone** : listeners détachés quand l'écran n'est pas visible ; requêtes limitées (`limit`, champs utiles).
- **Performance** : objectif < 2 s mesuré par un test de performance (horodatage d'écriture vs réception sur un second client).
- **Risques** : dépendance au SDK Firestore côté client (accepté, il apporte aussi le hors-ligne).
