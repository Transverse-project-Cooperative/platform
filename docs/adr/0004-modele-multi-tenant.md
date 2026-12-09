# ADR-0004 · Modèle de données multi-tenant

- **Statut** : proposé
- **Date** : 2026-11-30, révisé le 2026-12-09 après la revue des encadrants
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
La plateforme sert 25 brasseries et la coopérative, qui a son propre stock (achat-revente) et stocke aussi des marchandises pour des brasseries. Le sujet exige une **isolation stricte** entre brasseries, **vérifiée par des tests automatisés**, au moins 3 rôles dans les règles et une consolidation des besoins à l'échelle du réseau.

La première version de cet ADR résumait l'isolation par une seule règle, `request.auth.token.tenantId == tenantId`. Cette règle contredit les autres besoins : la coopérative doit voir les stocks de tout le réseau, l'admin n'a pas de tenant, et la coopérative réceptionne au dépôt du stock qui appartient à une brasserie. Il faut donc des règles par rôle, et justifier chaque endroit où une donnée d'une brasserie peut atteindre quelqu'un d'autre.

## Décision
Nous rangeons les données de chaque organisation sous `tenants/{tenantId}/…` (la coopérative est un tenant `type: cooperative`), nous portons `tenantId` et `role` (`brewery`, `cooperative`, `admin`) dans les **custom claims** Firebase Auth, et le stock reste dans le tenant de son **propriétaire** avec un champ `lieu` (`ON_SITE` ou `AT_COOP`).

Les règles dépendent du rôle, pas d'une égalité unique :

| Données | Brasserie | Coopérative | Admin |
|---|---|---|---|
| Son tenant : `items`, `movements`, `inventories`, `requests`, `alerts` | Lecture ; création des mouvements, inventaires et demandes, modification de ses seuils (ADR-0014) | Mêmes droits sur son propre tenant (stock de la coopérative) | — (pas de tenant) |
| Son tenant : `recipes` | Lecture et écriture | Aucun accès | Aucun accès |
| Tenants des autres brasseries : `items`, `alerts`, `requests` | Aucun accès | Lecture (vue réseau) | Lecture |
| Tenants des autres brasseries : `movements`, `inventories` | Aucun accès | Aucun accès (seulement des agrégats) | Lecture |
| `groupOrders`, `transfers` | Aucun accès direct (voir projection ci-dessous) | Lecture | Lecture |
| `tenants/{tenantId}/incomingDeliveries` : ses lignes de commande et de transfert | Lecture | Lecture | Lecture |
| `networkStats` : agrégats du réseau | Aucun accès | Lecture | Lecture |
| Référentiel (`suppliers`, `articles`, `tariffs`) | Lecture | Lecture | Lecture |

Toutes les écritures dérivées (stock, alertes, commandes, transferts, agrégats) sont faites par les Cloud Functions (ADR-0014). Quand la coopérative réceptionne au dépôt du stock qui appartient à une brasserie (`AT_COOP`), elle passe par une Function qui vérifie son rôle et écrit le mouvement dans le tenant de la brasserie : la coopérative n'a aucun droit d'écriture direct chez une brasserie. Chaque document porte aussi un champ `tenantId`, égal au chemin, pour que les requêtes sur un groupe de collections (vue réseau de la coopérative) soient contrôlables par les règles.

## Fuites possibles entre tenants, et leur parade

| Où une donnée pourrait fuir | Pourquoi ce n'est pas évident | Parade |
|---|---|---|
| Commande groupée lue par une brasserie | Une commande groupée contient la répartition de toutes les brasseries. Les règles Firestore autorisent ou refusent un document entier, elles ne masquent pas un champ | Les brasseries ne lisent jamais `groupOrders`. Une Function recopie dans `tenants/{id}/incomingDeliveries` seulement les lignes de la brasserie |
| Requête sur un groupe de collections (`items` de tout le réseau) | Le chemin d'un groupe de collections ne donne pas le tenant dans les règles | Champ `tenantId` dans chaque document, vérifié à la création ; requête de groupe réservée à la coopérative et à l'admin |
| Agrégats du réseau | Un agrégat calculé sur une ou deux brasseries révèle leur consommation | Les agrégats ne sont lus que par la coopérative et l'admin. Ceux exposés aux NoCode sont imposés par la note de cadrage, sans donnée personnelle ni recette |
| Functions et API NoCode | Le SDK Admin ignore les règles Firestore | Chaque Function vérifie elle-même le rôle et le tenant du jeton ; l'API NoCode est en lecture seule, avec sa clé (ADR-0012) |
| Notifications push | Un abonnement à un sujet FCM (« topic ») est possible pour quiconque connaît son nom | Envoi sur les jetons des appareils de la brasserie, pas sur des sujets |
| Photos et documents (Cloud Storage) | Les règles Storage sont séparées des règles Firestore | Fichiers rangés sous `tenants/{tenantId}/`, mêmes règles par rôle |
| Liste des tenants | Lire `tenants` donne le nom et la taille de chaque brasserie | Une brasserie ne lit que son propre document `tenants/{id}` |
| Changement de rôle ou départ d'un utilisateur | Les claims restent dans le jeton jusqu'à son rafraîchissement (1 h au plus) | Révocation des jetons par une Function à chaque changement de rôle ou désactivation |
| Base analytique | BigQuery n'a pas de règles par tenant | Accès réservé aux Functions ; le tableau de bord passe par une Function qui filtre par tenant ; pas de donnée personnelle chargée (ADR-0007) |
| Recettes | Elles révèlent le savoir-faire d'une brasserie | Lisibles par leur seule brasserie, pas même par l'admin (matrice RGPD) |

## Options écartées
1. **Collections à plat avec un champ `tenantId`** : une erreur de filtre expose tout le réseau, règles plus dures à tester.
2. **Une base ou un projet par brasserie** : 26 bases à déployer et migrer, consolidation réseau très coûteuse.
3. **Rôles lus dans un document par les règles** : un `get()` facturé à chaque lecture, alors que les claims sont dans le jeton.
4. **Règle unique `token.tenantId == tenantId`** : bloque la vue réseau de la coopérative et l'admin, et pousse à des exceptions au cas par cas.

## Conséquences
- **Coût** : une seule base `(default)`, dans l'offre gratuite. La projection `incomingDeliveries` ajoute quelques écritures par commande (environ 30 commandes par mois).
- **Carbone** : pas de duplication des données, sauf la petite projection des lignes de commande.
- **Performance** : les règles lisent le rôle et le tenant dans le jeton, sans lecture en plus.
- **Risques** : une règle oubliée ouvre une fuite. Parade : tests de règles dans l'émulateur, lancés en CI, pour chaque couple (rôle, tenant) × collection, avec des cas négatifs (brasserie A qui lit la brasserie B, requête de groupe par une brasserie, lecture d'une commande groupée, fichier Storage d'un autre tenant).
