# ADR-0006 · Stratégie hors-ligne des apps mobiles

- **Statut** : proposé (fonctionnalité supplémentaire, à confirmer)
- **Date** : 2026-11-30
- **Décideurs** : équipe Tech Lead (Simon, Allan)

## Contexte
Les inventaires, réceptions et sorties se font en cave, en chambre froide ou au dépôt réfrigéré de la coopérative, souvent sans réseau. Le mode hors-ligne avec synchronisation et résolution des conflits est une fonctionnalité supplémentaire proposée par le sujet. Le scan des QR codes (ML Kit / VisionKit) fonctionne déjà sans réseau.

## Décision
Nous activons la **persistance locale du SDK Firestore** sur Android et iOS, les apps ne font hors-ligne que des **créations de mouvements et d'inventaires** avec un identifiant généré sur l'appareil (idempotent), et le serveur applique les mouvements dans l'ordre de `occurredAt`.

## Options écartées
1. **Base locale maison (Room / Core Data) + synchronisation via l'API** : beaucoup de code en double sur deux plateformes, résolution de conflits à écrire nous-mêmes.
2. **Pas de hors-ligne, message d'erreur sans réseau** : perte de saisies en cave, besoin réel non couvert.
3. **Modification hors-ligne du stock lui-même** : conflits insolubles entre deux appareils (« dernier qui écrit gagne » faux sur un compteur).

## Conséquences
- **Coût** : aucun service en plus.
- **Carbone** : les écritures sont regroupées à la reconnexion.
- **Performance** : lecture du cache immédiate ; le stock affiché hors-ligne est marqué « non synchronisé ».
- **Risques** : un inventaire compté hors-ligne pendant qu'une réception est enregistrée ailleurs. Règle : l'ajustement est calculé contre le stock théorique **à l'heure du comptage** (`countedAt`), les mouvements postérieurs restent appliqués. Les commandes à réceptionner doivent être chargées avant de descendre en cave.
