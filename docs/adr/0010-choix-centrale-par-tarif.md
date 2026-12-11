# ADR-0010 · Choix de la centrale par comparaison des tarifs

- **Statut** : accepté
- **Date** : 2026-12-09, révisé le même jour après la revue des encadrants
- **Décideurs** : équipe Tech Lead (Simon, Allan), après l'arbitrage des encadrants du 08/12

## Contexte
Depuis la DC-0003, un article n'est plus rattaché à un seul fournisseur : plusieurs centrales peuvent le vendre, chacune avec son tarif par conditionnement, ses paliers, son minimum de commande et son franco de port. Le sujet attend des commandes groupées qui atteignent les minimums et les meilleurs paliers. Les encadrants ont confirmé le 08/12 que la plateforme Tech Lead choisit la centrale à partir du référentiel négocié par la plateforme NoCode, sans faire elle-même l'envoi (ADR-0009).

## Décision
Les paliers de prix dépendent de l'article ; le **minimum de commande** et les **frais de port** dépendent de la **commande** passée à une centrale, c'est-à-dire de la somme de ses lignes. Le calcul se fait donc en deux niveaux.

1. **Par article** : chaque nuit, une fonction planifiée regroupe les besoins des brasseries par article et les convertit en conditionnements entiers. Pour chaque centrale qui vend l'article, elle retient le prix du palier atteint par cette quantité.
2. **Par commande** : elle répartit les articles entre les centrales et, pour chaque centrale, additionne les lignes. Une commande sous le minimum de la centrale n'est pas proposée : ses lignes passent à la centrale suivante, ou sont complétées si le stock réseau en a l'usage. Des frais de port s'ajoutent à toute commande sous le franco. La répartition retenue est celle dont le **coût total** (lignes + frais de port de chaque commande) est le plus bas.
3. Le résultat est un bon de commande par centrale, que la coopérative valide ou ajuste.

**Contrôle côté serveur** : l'app de la coopérative n'envoie que des articles et des quantités. À la validation, une Function (ADR-0014) recalcule les prix, les paliers, le minimum et les frais de port à partir de la copie du référentiel (ADR-0008), et refuse une commande sous le minimum de sa centrale. Un calcul par ligne, ou fait dans l'app, laisserait passer une commande découpée sous le minimum, ou un prix et des frais de port modifiés avant l'envoi.

**Contrat d'API** : depuis la version 0.8.0 (DC-0006, fusionnée le 10/12), le fournisseur porte son minimum de commande (`minimumOrderExclTax`) et ses frais de port (`shippingFeeExclTax`), à côté du franco (`freeShippingThresholdExclTax`). Le minimum par tarif (`Tariff.minimumOrder`) a été retiré. Chaque commande envoyée porte ses frais de port, et NoCode refuse une commande sous le minimum (`ORDER_BELOW_MINIMUM`) ; la plateforme fait le même contrôle avant l'envoi.

## Options écartées
1. **Minimum et franco appliqués à chaque article** (première version de cet ADR) : les centrales les appliquent à la commande entière. Un calcul par article compte les frais de port plusieurs fois et laisse passer une commande sous le minimum.
2. **Un fournisseur unique par article** (contrat 0.4.0) : aucune comparaison possible, donc aucun gain sur les achats.
3. **Choix manuel par la coopérative** : trop long sur plusieurs centaines d'articles. L'ajustement à la main reste possible au moment de la validation.
4. **Choix par la plateforme NoCode** : la plateforme NoCode négocie les tarifs mais ne calcule pas les besoins, qui dépendent des stocks.

## Conséquences
- **Coût** : un calcul par nuit de quelques secondes, dans l'offre gratuite de Functions. Peu de centrales par article (quatre ou cinq au plus), donc peu de répartitions à comparer.
- **Carbone** : le calcul se fait sur la copie locale des tarifs (ADR-0008), sans appel à l'API NoCode.
- **Performance** : aucun effet sur les écrans, le calcul tourne la nuit.
- **Risques** : un tarif peut changer entre le calcul et la validation, il est donc revérifié à la validation. Plus de centrales veut dire plus de livraisons ; le minimum et les frais de port comptés par commande évitent les petites commandes coûteuses. Le minimum et les frais de port viennent du référentiel NoCode : une valeur mal saisie fausse le choix de la centrale, d'où le contrôle des deux côtés. En v1, seul le coût compte ; le délai et la fiabilité de la centrale sont affichés et pourront peser plus tard.
