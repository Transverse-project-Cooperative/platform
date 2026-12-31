# ADR-0009 · Transmission des commandes par la plateforme NoCode

- **Statut** : accepté, confirmation écrite des encadrants demandée
- **Date** : 2026-12-09
- **Décideurs** : équipe Tech Lead (Simon, Allan) et équipe NoCode, après l'arbitrage des encadrants du 08/12

## Contexte
La note de cadrage range les commandes aux centrales d'achat, simulateur compris, dans le périmètre Tech Lead. Au point du 08/12, les encadrants ont précisé la répartition : la plateforme Tech Lead prépare les commandes et choisit la centrale, la plateforme NoCode les transmet aux centrales, puis la plateforme Tech Lead suit la livraison jusqu'à la réception en brasserie. Le 09/12, ils ont aussi confirmé que le simulateur de centrale est développé par l'équipe NoCode (ADR-0011). L'arbitrage s'écarte donc de la note de cadrage sur deux points : l'envoi de la commande et le simulateur.

## Décision
Chaque commande validée par la coopérative est envoyée à l'API NoCode (`POST /orders`), une commande par centrale. L'identifiant de la commande sert de clé d'idempotence : un renvoi après une coupure ne crée pas de doublon. La plateforme NoCode transmet ensuite la commande à la centrale par un workflow n8n ; son état de transmission se lit avec `GET /orders/{orderId}` (reçue, envoyée à la centrale, en échec).

Le suivi de la livraison reste côté Tech Lead : événements de la centrale, réception scannée en brasserie, puis retour vers la plateforme NoCode par le webhook `deliveryUpdated`. Le changement est décrit dans la DC-0003 du contrat d'API (version 0.5.0).

## Options écartées
1. **Envoi direct au simulateur par la plateforme Tech Lead** : conforme à la note de cadrage, mais contraire à l'arbitrage des encadrants, et le simulateur n'est plus côté Tech Lead.
2. **Envoi direct au simulateur avec une copie à la plateforme NoCode** : deux canaux pour une même commande, donc deux états à garder cohérents.

## Conséquences
- **Coût** : environ 30 appels par mois, rien de plus à payer.
- **Carbone** : un seul envoi par commande, sans copie en double.
- **Performance** : le passage par n8n ajoute quelques secondes, sans effet sur des besoins qui se comptent en jours.
- **Risques** : la démo J4 dépend du workflow n8n ; le mock de `POST /orders` permet d'avancer sans l'attendre. Une transmission en échec (`failed`) déclenche une alerte à la coopérative. L'écart avec la note de cadrage est documenté ici, en attendant la confirmation écrite des encadrants.
