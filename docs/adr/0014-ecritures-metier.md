# ADR-0014 · Écritures métier : ce que les apps écrivent, ce que les Functions écrivent

- **Statut** : proposé
- **Date** : 2026-12-09
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
Les apps et le back-office peuvent écrire directement dans Firestore grâce au SDK, sous le contrôle des règles de sécurité. Mais certaines données ne doivent jamais venir d'un client : le stock calculé, les alertes, les prix, le statut d'une commande (les 8 statuts doivent s'enchaîner dans l'ordre), le minimum de commande et les frais de port (ADR-0010). Les règles Firestore savent vérifier un document, pas faire un calcul sur plusieurs documents ni appeler l'API NoCode. Il faut aussi garder le hors-ligne des apps (ADR-0006), qui ne marche qu'avec des écritures directes dans Firestore.

## Décision
Nous séparons les écritures en deux familles.

**Les apps écrivent seulement des déclarations**, directement dans Firestore, dans leur tenant, contrôlées par les règles (rôle, tenant, champs autorisés, types, signe de la quantité selon le type, auteur égal à l'utilisateur connecté, `tenantId` égal au chemin, date du serveur) :
- création d'un mouvement (brassage, perte, sortie manuelle), d'un inventaire, d'une demande de réappro ;
- modification des seuils et du point de commande de ses articles, et rien d'autre sur ces documents.

Un mouvement ne se modifie ni ne se supprime : une erreur se corrige par un mouvement inverse. L'identifiant du mouvement est généré sur l'appareil et sert de clé d'idempotence.

**Les Cloud Functions écrivent tout le reste**, avec le SDK Admin :
- stock calculé et statut de chaque article, dans une transaction, à chaque nouveau mouvement (fonction déclenchée) ;
- alertes de seuil et notifications ;
- proposition de commande groupée, validation, statuts, prix, totaux, minimum et frais de port ;
- réception d'une livraison : la Function vérifie chaque QR code scanné contre les lignes expédiées, crée les mouvements de réception et fait avancer la commande ;
- transferts de la coopérative vers les brasseries, avec leur prix de cession ;
- copie du référentiel NoCode, résultats des webhooks (`newTariff`, `transportEvent`), envoi des commandes et de `deliveryUpdated` ;
- utilisateurs, rôles et custom claims.

Les actions lancées depuis une app (valider une commande, réceptionner, créer un transfert) passent par des **fonctions appelables** : elles vérifient le rôle et le tenant du jeton, puis les règles métier, avant d'écrire. Les règles Firestore refusent toute écriture d'un client sur ces données.

## Options écartées
1. **Tout écrire par les Functions** (aucune écriture directe) : plus de hors-ligne, un démarrage à froid possible à chaque scan ou saisie, plus d'appels facturés.
2. **Tout écrire directement depuis les apps** : les règles ne savent pas recalculer un stock ni enchaîner des statuts, et un client modifié pourrait écrire un prix, un stock ou un statut faux.
3. **Stock calculé sur l'appareil puis écrit par l'app** : deux appareils hors-ligne se marchent dessus (« le dernier qui écrit gagne » est faux sur un compteur), et rien n'empêche un stock falsifié.

## Conséquences
- **Coût** : une exécution de fonction par mouvement, environ 2 200 par jour et 6 600 au pic, dans l'offre gratuite de Functions (2 millions d'appels par mois).
- **Carbone** : un seul calcul par mouvement, pas de recalcul complet du stock.
- **Performance** : le stock est mis à jour par la fonction déclenchée ; l'objectif de moins de 2 s dépend du démarrage à froid (risque R5, mesuré dès le sprint 1).
- **Risques** : une fonction déclenchée peut être rejouée par Google ; l'identifiant du mouvement et une transaction évitent de compter deux fois. Les règles d'écriture sont testées dans l'émulateur avec des cas refusés (champ interdit, autre tenant, modification d'un mouvement, écriture d'un statut ou d'un prix).
