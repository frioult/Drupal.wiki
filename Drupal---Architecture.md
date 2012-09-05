Drupal a besoin de deux composants principaux :

1. le coeur (_core_), composé essentiellement de scripts PHP, qui assurent l'intelligence du système ;
2. la base de données, qui constitue la mémoire permanente de Drupal.

## Le coeur de Drupal

Drupal fonctionne grossièrement de la façon suivante :
* suivant les droits de l'utilisateur
* il vérifie que l'utilisateur a le droit d'accéder à l'adresse demandée
* il exécute les modules complémentaires, selon les droits
* il construit la structure de la page et du contenu à afficher
* les contenu est rendu grâce aux fonctionnalités du thème (_template_)

## Structure des fichiers

L'archive de Drupal contient quelques fichiers et répertoires, en particulier :
* le fichier _index.php_, qui traite la requête
* le dossier _modules_, qui constitue le coeur
* les thèmes de base : _bartik_ pour le site, _seven_ pour l'administration

Il y a également un dossier **sites**, qui contient tous les fichiers locaux :
* caractéristiques de l'installation : essentiellement les coordonnées de connexion au gestionnaire de bases de données
* les modules et thèmes spécifiques au site
* les fichiers déposés par les utilisateurs (photos, documents attachés, etc.)
