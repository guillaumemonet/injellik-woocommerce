# Changelog

## [1.2.0] - 2026-12-13

Demande l'API Injellik du 13 décembre 2026 (route `/api/recommendations/recent`, paramètre `user_uuid`, route `/api/stats/attribution`). Avec une API plus ancienne, le bloc « Vus récemment » reste vide et la carte des ventes n'est pas affichée ; le reste fonctionne.

### Ajouté
- **Vus récemment** : nouvelle stratégie et nouvel emplacement, en bas de la fiche produit (désactivé par défaut). Les produits consultés par le visiteur, du plus récent au plus ancien, sans le produit de la page ni ceux qu'il a achetés. Aussi disponible pour le bloc, le code court et la fonction PHP (`strategy="recently_viewed"`).
- **Pas de recommandation de produits déjà achetés** (option « Ne pas recommander à un client les produits qu'il a déjà achetés », activée par défaut). Elle concerne les clients qui ont déjà commandé : client connecté avec au moins une commande, ou navigateur passé par le paiement (cookie `injellik_buyer`). Pour eux, l'appel à l'API exclut leurs achats et la réponse est mise en cache 60 secondes pour eux seuls ; les autres visiteurs partagent toujours le cache commun.
- **Ventes issues des recommandations** dans le tableau de bord, sur 30 jours : chiffre d'affaires, part des ventes suivies, commandes et produits vendus. Une vente est issue des recommandations quand le client avait cliqué le produit dans un bloc Injellik dans les 7 jours précédant la commande (chiffre d'affaires au prix catalogue). Mis en cache 10 minutes.

## [1.1.0] - 2026-12-13

Report des correctifs des versions 2.1.1 et 2.1.2 du [module PrestaShop](https://github.com/guillaumemonet/injellik-prestashop).

### Corrigé
- **Une API injoignable pouvait ralentir toute la boutique.** Chaque bloc attendait le délai de connexion deux fois (stratégie principale, puis stratégie de repli) et l'échec n'était pas mémorisé : chaque visiteur attendait de nouveau en occupant un processus PHP. Désormais, après une erreur réseau, un délai dépassé ou une API surchargée (HTTP 429, 502, 503, 504), la boutique n'appelle plus l'API pendant 60 secondes :
  - les pages ne contiennent plus d'emplacement de bloc, donc aucune requête n'est lancée ;
  - les événements restent en file, sans perdre de tentative, et partent au retour de l'API ;
  - à la fin de la pause, une seule requête réessaie, pendant que les autres continuent à ne pas attendre.
- L'administration et WP-CLI appellent toujours l'API, pour afficher l'erreur réelle ; un appel réussi lève la pause aussitôt.
- **Sans PHP-FPM ni LiteSpeed** (Apache mod_php…), les événements étaient envoyés pendant la requête du visiteur, qui attendait l'API. Ils partent maintenant juste après, par une requête du navigateur que personne n'attend (`sendBeacon`).
- Avec PHP-FPM, la réponse n'est libérée qu'après le travail de fin de requête de WordPress, de WooCommerce et des autres extensions, et après l'écriture de la session PHP.

### Ajouté
- Les événements restés en attente (API injoignable un moment, serveur sans PHP-FPM) repartent d'eux-mêmes, même sans tâche cron : après un envoi réussi, l'extension en envoie jusqu'à 20 de plus d'une minute, une seule requête à la fois (verrou MySQL non bloquant), sans doublon ni attente pour le visiteur.
- Filtre `injellik_product_visible` : ne pas recommander un produit au visiteur courant (produits réservés à certains clients, B2B, ventes privées).

### Modifié
- Tous les crochets sont protégés : une erreur de l'extension est consignée dans les journaux WooCommerce (source `injellik`) et n'interrompt jamais la page, le panier ou la commande.

### Sécurité
- Clics : une requête sans cookie de visite (script) n'enregistre plus de clic. Seuls les produits publiés, sans mot de passe et visibles dans le catalogue sont acceptés.
- Blocs : le rendu n'accepte que des requêtes POST. Les stratégies personnalisées et le comptage des affichages sont réservés aux visiteurs connus, ce qui empêche de multiplier les appels à l'API et les entrées de cache en rejouant un bloc.
- Administration :
  - l'URL de l'API doit être en `https://` (`http://` reste accepté avec `WP_DEBUG` ou un environnement `local` / `development`) ;
  - la clé de licence et le mot de passe enregistrés ne sont plus jamais envoyés à une autre URL que la leur, et changer l'URL efface ces secrets.
- Cron : le jeton peut être passé dans l'en-tête `X-Injellik-Token`, pour ne pas apparaître dans les journaux d'accès. Les commandes proposées dans les réglages l'utilisent.

### Non repris de PrestaShop
- Le correctif du cookie PrestaShop écrit après `fastcgi_finish_request()` : WordPress et WooCommerce envoient leurs cookies pendant la requête.
- Les groupes de clients de PrestaShop : WooCommerce n'en a pas, le filtre `injellik_product_visible` permet aux extensions qui en ajoutent de s'y brancher.
- Le jeton de formulaire sur les clics : les pages doivent rester cachables, un jeton par visiteur l'empêcherait.

## [1.0.0] - 2026-11-06

Version initiale, portée du [module PrestaShop](https://github.com/guillaumemonet/injellik-prestashop) 2.1.0.

### Ajouté
- Connexion par clé de licence (`ijk_lic_…`, en-tête `X-Api-Key`), ou par identifiant et mot de passe pour les comptes créés avant les abonnements (JWT en cache).
- Assistant d'installation : connexion, catalogue, historique de commandes, blocs.
- Page de suivi : état de l'API, activité sur 30 jours, affichages, clics et taux de clic par bloc, file d'événements, classements, derniers événements.
- Page de réglages : connexion, blocs, données, intégration, réglages avancés.
- Emplacements : fiche produit, panier (classique et bloc Panier), page de remerciement, boutique et catégories, page d'accueil ; sept stratégies avec stratégie de repli.
- Bloc de l'éditeur « Recommandations Injellik », shortcode `[injellik_recommendations]`, fonction `injellik_recommendations()` et action `injellik_recommendations`.
- Chargement asynchrone des blocs, compatible avec les caches de page, et événements JS `injellik:loaded` / `injellik_loaded`.
- Suivi `VIEW` et `CLICK` par le navigateur : les pages restent sans cookie, donc cachables.
- Suivi `ADDCART`, `BUY` (une fois par commande, rattaché à la visite du paiement même après une notification de paiement) et `RATED` (avis produit avec note).
- File d'événements locale, envoi après la réponse par lots (`POST /api/actions/batch`, repli sur l'envoi unitaire), réessais.
- Abonnement suspendu ou clé invalide : blocs masqués, événements conservés sans consommer leurs essais, nouvel essai toutes les 15 minutes ; alerte sur les pages de l'extension et rappel sur les autres pages de l'administration.
- Synchronisation automatique des produits (profil : catégories, étiquettes, marque, prix) et synchronisation complète chaque nuit.
- Import de l'historique des commandes payées avec leur date réelle (`occurred_at`) et `source: import`, non facturé ; les commandes déjà suivies en direct ne sont pas renvoyées.
- WP-Cron (envoi toutes les 10 minutes, catalogue chaque nuit) et URL de cron REST à jeton.
- Commandes WP-CLI : `status`, `flush`, `sync-catalog`, `import-orders`.
- Compatibilité HPOS, blocs Panier / Commande, thèmes blocs, multisite.
- Texte pour la politique de confidentialité et effacement des données personnelles (`DELETE /api/users/{uuid}`).
- Traduction française.
