# ADR-0011 · Contrat d'API du simulateur de centrale

- **Statut** : proposé (DC-0004, à valider par l'équipe NoCode)
- **Date** : 2026-12-09
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
Le simulateur de centrale d'achat est développé et hébergé par l'équipe Tech Lead, sur Cloud Run (note de cadrage, sujet partie B3, ADR-0002). Depuis l'ADR-0009, c'est le workflow n8n de la plateforme NoCode qui l'appelle pour transmettre les commandes. Le simulateur n'avait pas de contrat publié, alors que tous les autres échanges entre les deux équipes passent par le dépôt `api-contract`. Au point du 09/12, il a aussi été demandé de représenter les centrales comme un système externe dans le schéma C4.

## Décision
L'API du simulateur est décrite dans un fichier à part, `simulateur.yaml`, dans le dépôt `api-contract`, avec le même numéro de version que `openapi.yaml` :
- `POST /suppliers/{supplierId}/orders` reçoit la commande avec le même corps que `POST /orders`, sans transformation. L'appel est idempotent, répond par un accusé de réception (202) et peut renvoyer 503 avec `Retry-After` pour simuler une indisponibilité ;
- `GET /suppliers/{supplierId}/orders/{orderId}` donne l'état de la commande chez la centrale ;
- `GET /suppliers/{supplierId}/catalog` donne le catalogue de la centrale ;
- le webhook `transportEvent` renvoie les événements (confirmée, rupture, expédiée, retard, annulée) vers l'API de la plateforme.

Dans le C4, le simulateur apparaît parmi les systèmes externes, sous le nom « Centrales d'achat (simulées) ».

## Options écartées
1. **Une simple documentation dans un README** : pas de mock, pas de validation automatique.
2. **Ajouter ces chemins dans `openapi.yaml`** : conflit avec `POST /orders`, et deux serveurs différents dans un même fichier.
3. **Transmission par e-mail aux centrales** : pas de suivi automatique ni d'événements de transport.

## Conséquences
- **Coût** : un service Cloud Run qui tombe à zéro instance au repos, dans l'offre gratuite.
- **Carbone** : aucune machine allumée hors des appels.
- **Performance** : l'accusé de réception est immédiat ; la suite (confirmation, expédition) est simulée en différé.
- **Risques** : deux fichiers à faire évoluer ensemble, par la même procédure de demande de changement. Une clé d'API de plus, réservée à n8n. Le simulateur n'a toujours aucun accès à Firestore. Un second mock Prism (port 4011) permet à l'équipe NoCode de tester son workflow sans le vrai simulateur.
