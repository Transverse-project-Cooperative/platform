# ADR-0012 · Sécurité et fiabilité des échanges avec la plateforme NoCode

- **Statut** : accepté
- **Date** : 2026-12-09
- **Décideurs** : équipe Tech Lead (Simon, Allan) et équipe NoCode (contrat 0.4.0 à 0.6.0)

## Contexte
Les deux plateformes échangent par internet dans les deux sens : lecture du référentiel, envoi des commandes, lecture des stocks et des prévisions, webhooks `newTariff`, `deliveryUpdated` et `transportEvent`. La note de cadrage demande une clé d'API ou un jeton par équipe, avec les secrets hors du code. Le sujet demande la gestion des erreurs et des reprises, l'idempotence et la journalisation des échanges. Les Edge Functions Supabase vérifient par défaut un jeton Supabase, ce qui bloque un appel authentifié par une simple clé.

## Décision
- **Appels d'API** : une clé `X-API-Key` par sens d'appel et par environnement. Côté Supabase, la vérification du jeton est désactivée sur les fonctions exposées, et la clé est contrôlée dans le code de la fonction.
- **Webhooks** : signature HMAC-SHA256 du message « horodatage.corps », envoyée dans `X-Signature` et `X-Timestamp`. Un webhook de plus de 5 minutes est refusé. Chaque webhook a son propre secret.
- **Fiabilité** : idempotence sur les identifiants (commande, événement), 3 relances espacées (1, 5 et 30 minutes), relecture de nuit avec `updatedSince` pour rattraper un webhook perdu, et une trace de chaque échange dans les journaux.
- **Secrets** : Secret Manager côté Tech Lead, secrets Supabase et n8n côté NoCode. Les valeurs s'échangent par un lien qui s'efface après lecture, jamais dans un dépôt ni dans une messagerie.

## Options écartées
1. **Jeton Supabase pour les appels de la plateforme Tech Lead** : lié au système de connexion de Supabase et à renouveler régulièrement, alors que le contrat prévoit une clé.
2. **OAuth 2 entre les deux plateformes** : trop lourd pour deux équipes sur un semestre, sans gain réel à ce volume.
3. **Webhooks protégés par une adresse secrète, sans signature** : une adresse finit tôt ou tard dans des journaux, et rien ne prouve alors l'origine du message.

## Conséquences
- **Coût** : 6 secrets côté Tech Lead (deux clés d'API, trois secrets de webhook, la clé Brevo), dans l'offre gratuite de Secret Manager. La clé qui permet à n8n d'appeler le simulateur reste côté NoCode.
- **Carbone** : relances limitées à 3 et relecture incrémentale, pas de rechargement complet.
- **Performance** : la vérification d'une signature prend moins d'une milliseconde.
- **Risques** : une clé exposée est remplacée tout de suite. La fenêtre de 5 minutes suppose des serveurs à l'heure, ce qui est le cas sur Google Cloud et Supabase. Une signature fausse, un horodatage trop ancien ou une clé absente doivent répondre 401, et ces cas sont testés en CI.
