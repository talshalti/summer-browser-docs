# Summer Browser 1.15.1

Publié le 20 juillet 2026

Summer Browser 1.15.1 enrichit les applications Summer avec des réglages et des widgets et ajoute un système complet « Lecture en cours ». Le navigateur prend en charge le remplissage automatique des paiements et des profils multilingues. Summer est préparé pour une distribution sur le Mac App Store.

## Nouveautés principales

- Ajout du widget « Lecture en cours », qui suit les contenus audio et vidéo actifs entre les onglets, affiche une illustration ou un aperçu vidéo en direct et fournit des commandes de lecture, de position, de volume, de changement de source et de focus.
- Ajout de widgets fournis par les applications avec exécution isolée, actions gérées par l’hôte, tailles prédéfinies adaptatives, déplacement, affichage flottant, ancrage, détachement, conservation de l’état et gestion automatique de la visibilité.
- Ajout de paramètres déclaratifs pour les applications Summer, avec sections, champs conditionnels, validation, valeurs secrètes, commandes de réinitialisation et configuration intégrée dans la fiche d’application.
- Ajout du remplissage automatique des cartes de paiement enregistrées, avec stockage local sécurisé, gestion des cartes, détection des champs et interface de paramètres.
- Ajout de la mise en paquet pour le Mac App Store, des droits de l’application, d’un environnement d’exécution adapté à l’isolation et d’outils de publication automatisés.

## Applications Summer et widgets

- Une application peut désormais inclure un ou plusieurs widgets et les proposer dans la section « Applications et widgets » des paramètres.
- Ajout d’un SDK de widgets réutilisable pour le contexte de l’application, les actions de l’hôte, le déplacement, l’apparence au repos et le flux d’images du canevas.
- Ajout de limites d’autorisation des widgets et de la validation du HTML, des scripts, des styles, des ressources et des commandes de l’hôte fournis par les applications.
- Ajout de documentation dédiée aux widgets, de vérifications du schéma, d’exemples et de tests automatiques du cycle de vie, de l’ancrage, de l’isolation et des médias.
- Ajout de paramètres modifiables pour CaptainWord et migration de ses options vers le contrat de paramètres des applications Summer.
- Ajout de l’onglet « Paramètres » dans la fiche d’application. Les descriptions, métadonnées, badges d’état, actions, aperçus d’images et paramètres intégrés sont lisibles en mode clair.

## Remplissage automatique et importation depuis un navigateur

- Ajout de profils de carte de paiement, de l’affichage de la marque de la carte, de la modification, de la suppression et du remplissage automatique des formulaires de carte de crédit.
- Amélioration de la détection des champs de nom, d’adresse, de contact et de paiement dans davantage de formulaires courants.
- Amélioration du remplissage automatique des formulaires en anglais, en hébreu et en arabe, y compris les libellés traduits, l’ordre des éléments de l’adresse et l’affichage des profils.
- Simplification de la gestion des profils enregistrés, avec des avatars et résumés plus clairs, des vues sans données et des dispositions adaptatives.
- Ajout de l’importation de données de navigateur au premier démarrage et affichage des actions d’importation quand le navigateur ne contient aucun favori.

## macOS et Mac App Store

- Ajout des cibles de compilation pour le Mac App Store, de la prise en charge des profils de provisionnement et des droits, du paquet universel, de la validation et de la documentation de publication.
- Ajout de téléchargements, de sessions et d’accès aux fichiers adaptés à l’environnement isolé, ainsi que de la gestion des signets à portée de sécurité limitée.
- Amélioration de la migration des favoris de Safari et des diagnostics de migration.
- Ajout de l’intégration avec le réglage de navigateur par défaut sur macOS et d’une identité de navigateur complète compatible avec Chromium.
- Renforcement de la recherche dans la page, de la restauration des onglets, du comportement des widgets et de la couverture du premier démarrage pour les paquets macOS.

## Améliorations du navigateur et des médias

- Ajout de la page intégrée `summer://error` en cas d’échec de navigation.
- Amélioration du suivi des sessions multimédias et de leurs commandes à l’activation d’onglets et lors des changements de navigation.
- Les raccourcis de bureau créés par la boutique sont conservés après les mises à jour. Le lancement via ces raccourcis est plus fiable.
- Ajout d’une section « Applications et widgets » dédiée aux applications installées et widgets actifs.

## Correctifs

- Correction de la détection qui pouvait annoncer une mise à jour pour la version déjà installée.
- Correction du contraste de l’icône de remplissage automatique des mots de passe enregistrés.
- Correction du contraste en thème clair des informations des applications Summer. La couleur de premier plan des actions principales mises en valeur s’adapte au thème.
- Correction de l’ordre et de l’affichage des profils de remplissage automatique pour les langues de gauche à droite et de droite à gauche.
- Correction des raccourcis de bureau pour que les installations gérées par la boutique continuent d’ouvrir la bonne cible après mise à jour.

## Développement et publication

- Les contrats de paramètres et de widgets des applications Summer sont documentés, et le schéma du manifeste est étendu.
- Ajout de tests ciblés pour les cartes, les profils de remplissage automatique, les widgets, les paramètres d’applications, CaptainWord, les commandes multimédias, l’intégration macOS, la migration de Safari, les règles de mise à jour et les procédures de publication.
- Correction de la configuration de la vérification des types de l’interface de publication pour permettre les contrôles qualité complets depuis une copie de travail propre.
