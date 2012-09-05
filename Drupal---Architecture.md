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

## Structure du répertoire Drupal

L'archive de Drupal contient quelques fichiers et répertoires, en particulier :
* le fichier _index.php_, qui traite la requête
* le dossier _modules_, qui constitue le coeur
* les thèmes de base : _bartik_ pour le site, _seven_ pour l'administration

Il y a également un dossier **sites**, qui contient tous les fichiers locaux :
* caractéristiques de l'installation : essentiellement les coordonnées de connexion au gestionnaire de bases de données
* les modules et thèmes spécifiques au site
* les fichiers déposés par les utilisateurs (photos, documents attachés, etc.)

Ce répertoire contient autant de dossiers que de sites différents gérés par Drupal. Le moteur de rendu est toujours le même, mais les fichiers locaux sont accédés dans le répertoire correspondant dans le dossier sites. Le moteur sait pour quel site il fonctionne en analysant l'URL requise.

Lors de l'installation initiale de Drupal, il y a deux répertoires dans le dossier sites
1. default : contient la configuration (essentiellement l'accès à la base de données) du site racine
2. all : les modules et thèmes partagés par tous les sites

Les nouveaux modules et thèmes doivent donc impérativement être installés dans les répertoires sites/all/modules (resp. sites/all/themes), surtout pas dans les répertoires modules et themes à la racine du Drupal.

Créer ces répertoires s'ils n'existent pas. 
