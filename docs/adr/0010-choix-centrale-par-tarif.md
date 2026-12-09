# ADR-0010 · Choix de la centrale par comparaison des tarifs

- **Statut** : accepté
- **Date** : 2026-12-09
- **Décideurs** : équipe Tech Lead (Simon, Allan), après l'arbitrage des encadrants du 08/12

## Contexte
Depuis la DC-0003, un article n'est plus rattaché à un seul fournisseur : plusieurs centrales peuvent le vendre, chacune avec son tarif par conditionnement, ses paliers, son minimum de commande et son franco de port. Le sujet attend des commandes groupées qui atteignent les minimums et les meilleurs paliers. Les encadrants ont confirmé le 08/12 que la plateforme Tech Lead choisit la centrale à partir du référentiel négocié par la plateforme NoCode, sans faire elle-même l'envoi (ADR-0009).

## Décision
Chaque nuit, une fonction planifiée regroupe les besoins des brasseries par article et les convertit en conditionnements entiers. Pour chaque tarif en vigueur, elle calcule le coût réel de la quantité voulue : palier atteint, minimum de commande, frais de port si le franco n'est pas atteint. Le tarif le moins cher l'emporte. Les lignes sont ensuite regroupées par centrale, ce qui donne un bon de commande par centrale, que la coopérative valide ou ajuste.

## Options écartées
1. **Un fournisseur unique par article** (contrat 0.4.0) : aucune comparaison possible, donc aucun gain sur les achats.
2. **Choix manuel par la coopérative** : trop long sur plusieurs centaines d'articles. L'ajustement à la main reste possible au moment de la validation.
3. **Choix par la plateforme NoCode** : la plateforme NoCode négocie les tarifs mais ne calcule pas les besoins, qui dépendent des stocks.

## Conséquences
- **Coût** : un calcul par nuit de quelques secondes, dans l'offre gratuite de Functions.
- **Carbone** : le calcul se fait sur la copie locale des tarifs (ADR-0008), sans appel à l'API NoCode.
- **Performance** : aucun effet sur les écrans, le calcul tourne la nuit.
- **Risques** : un tarif peut changer entre le calcul et la validation, il est donc revérifié à la validation. Plus de centrales veut dire plus de livraisons ; le franco de port entre dans le calcul pour éviter les petites commandes coûteuses. En v1, seul le coût compte ; le délai et la fiabilité de la centrale sont affichés et pourront peser plus tard.
