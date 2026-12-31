# ADR-0013 · Vue.js pour le back-office web

- **Statut** : proposé
- **Date** : 2026-12-09
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
Le sujet recommande React pour le front-end web et accepte Vue.js ou Angular s'ils sont justifiés par un ADR. Le back-office sert à la coopérative et à l'admin : stocks du réseau, validation des bons de commande, indicateurs, utilisateurs et paramètres. Il doit respecter le RGAA niveau A, se charger en moins de 2,5 s (exigence P9) et lire Firestore en temps réel. L'équipe compte deux personnes, qui développent aussi les deux apps mobiles natives.

## Décision
Le back-office est développé en **Vue.js 3** (Composition API, TypeScript), construit avec Vite et hébergé sur Firebase Hosting. L'accès aux données passe par le SDK Firebase JavaScript, comme il l'aurait fait avec React, et par l'API de la plateforme pour les actions métier.

## Options écartées
1. **React** (recommandé par le sujet) : l'équipe est plus à l'aise avec Vue.js, et le temps de prise en main pèserait sur un planning déjà serré (chiffrage partie 1).
2. **Angular** : plus lourd à mettre en place pour un back-office de quelques écrans, et inconnu de l'équipe.

## Conséquences
- **Coût** : aucun, Vue.js est libre et le reste de la stack ne change pas.
- **Carbone** : un bundle léger, chargé une fois puis mis en cache par le CDN de Hosting.
- **Performance** : objectif P9 (< 2,5 s) mesuré avec Lighthouse, comme prévu.
- **Risques** : écart avec la recommandation du sujet, justifié par cet ADR. Les composants accessibles devront être choisis ou écrits avec soin (RGAA niveau A), l'écosystème étant moins fourni qu'avec React.
