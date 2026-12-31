# ADR-0011 · Simulateur de centrale développé par l'équipe NoCode

- **Statut** : accepté côté Tech Lead, contrat à valider avec l'équipe NoCode (DC-0005)
- **Date** : 2026-12-09
- **Décideurs** : équipe Tech Lead (Simon, Allan), après l'arbitrage des encadrants du 09/12

## Contexte
La note de cadrage et le sujet Tech Lead (partie B3) plaçaient le simulateur de centrale d'achat chez l'équipe Tech Lead, sur Cloud Run (ADR-0002). Le 09/12, les encadrants ont confirmé qu'il est développé par l'équipe NoCode : son workflow n8n lui transmet déjà les commandes (ADR-0009). La plateforme Tech Lead garde le suivi des livraisons, qui dépend des événements de transport envoyés par le simulateur, et la réception en brasserie, qui passe par le scan des QR codes des colis.

## Décision
Le simulateur devient un système externe pour la plateforme Tech Lead. Le contrat commun, dans le dépôt `api-contract`, ne décrit plus que ce dont les deux équipes ont besoin ensemble :
- le webhook `transportEvent`, envoyé par le simulateur à l'API de la plateforme : confirmée, rupture, expédiée, retard, annulée. Il est signé HMAC et idempotent sur `eventId` (ADR-0012) ;
- le format du QR code de chaque colis : article, conditionnement, quantité, lot et identifiant de commande.

Le reste de l'API du simulateur (réception de la commande, catalogue, état chez la centrale) relève de l'équipe NoCode. Le fichier `simulateur.yaml` lui est transmis par une demande de changement (DC-0005).

## Options écartées
1. **Garder le simulateur côté Tech Lead** : contraire à l'arbitrage des encadrants du 09/12.
2. **Suivre les livraisons en relisant l'API NoCode à intervalles réguliers** : plus d'appels, des retards de détection, et le webhook existe déjà dans le contrat.
3. **Se mettre d'accord sans contrat écrit** : pas de mock, pas de tests automatiques, et un format de QR code qui peut changer sans prévenir.

## Conséquences
- **Coût** : plus de service Cloud Run à payer ni à surveiller ; une clé de moins côté Tech Lead.
- **Carbone** : un webhook par événement, environ 150 par mois.
- **Performance** : un événement est traité en moins de 5 s, sans doublon (exigence P6).
- **Risques** : la démo J4 dépend du simulateur de l'équipe NoCode ; un mock du webhook permet d'avancer sans lui. Le format du QR code doit être fixé avant le sprint 2, sinon le scan de réception ne peut pas être testé. Le dossier `purchasing-simulator` du dépôt `platform` n'a plus de raison d'être.
