## Installation drush

Drush permet d'interagir en ligne de commande avec Drupal. Il suffit pour cela de se placer dans un sous-répertoire du site et de taper la commande, par exemple
    drush status

### Pour l'installation de `drush` :
Pour la version 8, `drush` est définitivement indispensable. Se reporter à la documentation pour l'installation.

Concrètement je n'ai pas pu l'installer en téléchargeant le `.phar`, j'ai dû passer par composer.
À l'exécution, je dois lancer `php /export/home/rioultf/.config/composer/vendor/bin/drush.php` plutôt que le binaire, qui fuche pour cause de droit d'exécution `pcntl_exec()`.


## Installation de Drupal

* télécharger le fichier d'installation, l'extraire et le rendre accessible 
* copier le fichier sites/default/default_settings.php dans sites/default/default_settings.php
* dans sites/default/, créer un dossier files et le rendre accessible au serveur
* dans le navigateur, se rendre sur le site et suivre les instructions
* 127.0.0.1 et pas localhost pour la bd
* définir le private:// dans le settings.php

## Différences par rapport à Drupal 7
* le php filter est maintenant un module
* certains modules ne peuvent être desactivés que par drush :

    drush pmu -y <module>

* la fonctionnalité de quickedit peut être très pénible :

    quickedit && drush pmu -y contextual
