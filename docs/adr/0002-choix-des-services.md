# ADR-0002 · Choix des services

- **Statut** : proposé
- **Date** : 2026-11-30
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
La stack Firebase est imposée (Functions Node/TS, Firestore, Auth, FCM, Hosting). Tout service en plus doit être justifié par un ADR. Il faut aussi une base analytique distincte (ADR-0007), un simulateur de centrale en **service distinct**, l'envoi d'e-mails d'alerte et des tâches planifiées. La charge est faible (25 brasseries, ≈ 90 utilisateurs) et le budget repose sur les offres gratuites.

## Décision
Nous retenons l'**option B** : Firebase pour le cœur (Hosting, Auth, Firestore, Functions 2e génération, FCM), et en plus :
- **Cloud Run** pour le simulateur : service séparé avec son propre compte de service, sans accès à notre Firestore, qui renvoie des webhooks signés HMAC et génère les QR codes des colis ;
- **Brevo** pour les e-mails (société française, données dans l'UE), appelé par notre plateforme, car le stock et les seuils sont chez nous ;
- **Cloud Scheduler** pour les tâches planifiées, **Secret Manager** pour les clés, **Cloud Logging + Crashlytics** pour la supervision ;
- la formule **Blaze**, obligatoire pour Functions et BigQuery, avec des alertes budgétaires à 1, 5 et 10 € et `maxInstances` plafonné.

## Options écartées
1. **Option A, tout en Cloud Functions** (simulateur compris) : la frontière « service distinct » du simulateur est moins nette.
2. **Option C, API sur Cloud Run** : un serveur Express à maintenir, sans gain à nos volumes ; Functions est imposé.
3. **SendGrid pour les e-mails, ou envoi par n8n côté NoCode** : SendGrid est hors UE ; n8n obligerait à pousser nos alertes à l'autre équipe.
4. **Rester en formule Spark** : impossible de déployer les Functions, donc ni API, ni déclencheurs, ni démo en ligne.

## Conséquences
- **Coût** : ≈ 0,31 $ par mois en mois normal, ≈ 0,80 $ au pic (chiffrage partie 2) ; seuls les sauvegardes et le planificateur dépassent les offres gratuites. Brevo gratuit jusqu'à 300 e-mails/jour.
- **Carbone** : tout est à la demande (mise à l'échelle à zéro), un e-mail par passage sous le seuil et non par mouvement.
- **Performance** : démarrages à froid possibles, à mesurer contre l'objectif < 2 s.
- **Risques** : carte bancaire liée au projet (les alertes ne coupent pas la facturation) ; idempotence des webhooks du simulateur ; délivrabilité des e-mails (adresses de test en démo).
