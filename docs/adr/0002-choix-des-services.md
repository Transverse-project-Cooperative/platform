# ADR-0002 · Choix des services

- **Statut** : proposé
- **Date** : 2026-11-30
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
La stack Firebase est imposée (Functions Node/TS, Firestore, Auth, FCM, Hosting). Tout service en plus doit être justifié par un ADR. Il faut aussi une base analytique distincte (ADR-0007), l'envoi d'e-mails d'alerte et des tâches planifiées. Le simulateur de centrale, prévu au départ sur Cloud Run, est développé par l'équipe NoCode depuis l'arbitrage des encadrants du 09/12 (ADR-0011) : il ne fait plus partie de cette plateforme. La charge est faible (25 brasseries, ≈ 90 utilisateurs) et le budget repose sur les offres gratuites.

## Décision
Nous retenons l'**option A** : Firebase pour le cœur (Hosting, Auth, Firestore, Functions 2e génération, FCM), tous les traitements en Cloud Functions, et en plus :
- **Brevo** pour les e-mails (société française, données dans l'UE), appelé par notre plateforme, car le stock et les seuils sont chez nous ;
- **Cloud Scheduler** pour les tâches planifiées, **Secret Manager** pour les clés, **Cloud Logging + Crashlytics** pour la supervision ;
- la formule **Blaze**, obligatoire pour Functions et BigQuery, avec des alertes budgétaires à 1, 5 et 10 € et `maxInstances` plafonné.

## Options écartées
1. **Option B, Functions + Cloud Run pour le simulateur** : retenue jusqu'au 09/12, elle n'a plus d'objet depuis que le simulateur est développé par l'équipe NoCode.
2. **Option C, API sur Cloud Run** : un serveur Express à maintenir, sans gain à nos volumes ; Functions est imposé.
3. **SendGrid pour les e-mails, ou envoi par n8n côté NoCode** : SendGrid est hors UE ; n8n obligerait à pousser nos alertes à l'autre équipe.
4. **Rester en formule Spark** : impossible de déployer les Functions, donc ni API, ni déclencheurs, ni démo en ligne.

## Conséquences
- **Coût** : ≈ 1,25 $ par mois en mois normal, ≈ 1,74 $ au pic (chiffrage partie 2) ; seuls le stockage (Firestore, photos, sauvegardes), le planificateur et les lectures au pic dépassent les offres gratuites. Brevo gratuit jusqu'à 300 e-mails/jour.
- **Carbone** : tout est à la demande (mise à l'échelle à zéro), un e-mail par passage sous le seuil et non par mouvement.
- **Performance** : démarrages à froid possibles, à mesurer contre l'objectif < 2 s.
- **Risques** : carte bancaire liée au projet (les alertes ne coupent pas la facturation) ; idempotence des webhooks du simulateur ; délivrabilité des e-mails (adresses de test en démo).
