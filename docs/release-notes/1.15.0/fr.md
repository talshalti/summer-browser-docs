# Summer Browser 1.15.0

Publié le 15 juillet 2026

Summer Browser 1.15.0 introduit un thème clair complet, une gestion plus rapide des favoris, des fiches d’applications plus détaillées, une prise en charge du PDF et des autorisations de sites plus sûres.

## Nouveautés principales

- Choisissez un thème sombre, clair ou adapté au système dans le navigateur, la page d’accueil, les paramètres, la barre de titre native et la couche de navigation translucide.
- Examinez les dossiers de favoris de Chrome ou Safari avant l’importation. Parcourez ensuite de grandes collections avec une pagination plus rapide et des images chargées à la demande.
- Ouvrez les liens PDF directement dans Summer et profitez d’aperçus d’onglets plus rapides et fiables.
- Consultez des fiches d’applications Summer plus détaillées avec descriptions, autorisations, liens, images et actions disponibles.
- Gérez les demandes WebAuthn avant l’ouverture de Sécurité Windows. Vos choix d’autorisation sont mémorisés pour chaque site.

## Autres améliorations

- Ajout d’un indicateur de chargement des onglets et d’animations de cartes et de navigation plus fluides.
- Ajout de la recherche de favoris et amélioration de la modification des grandes collections.
- Ajout de `window.summi`, une API de site web qui respecte les autorisations pour les services entre onglets et l’acheminement des e-mails.
- Amélioration des traductions en hébreu et de la prise en main, des fiches d’applications, des icônes et des raccourcis sur le bureau.
- Extension de la validation automatique des versions avec ESLint, des vérifications de base du navigateur, des tests de mise à niveau des profils et des tests unitaires ciblés.

## Correctifs

- La page de bienvenue intégrée se charge à nouveau de façon fiable et présente un meilleur contraste en thème clair.
- Correction des favoris importés dont les URL étaient dépourvues de schéma explicite.
- Les icônes de site de YouTube sont conservées lors des rechargements et des échecs de navigation.
- La saisie reste fluide au survol des suggestions de navigation. Les anciennes requêtes sont effacées lorsque l’onglet survolé est fermé.
- Les identifiants enregistrés ne sont plus supprimés en raison de la seule présence de doublons.
- Correction d’un séparateur qui pouvait disparaître dans les paramètres et amélioration de la taille des notifications.
- Les commandes natives de la fenêtre et leur zone de sécurité sont inversées dans les interfaces en hébreu et en arabe.
- Correction de la numérotation des mises à jour Windows pour les versions ultérieures à 1.14.0.
