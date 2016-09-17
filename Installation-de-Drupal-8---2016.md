## Installation drush

Drush permet d'interagir en ligne de commande avec Drupal. Il suffit pour cela de se placer dans un sous-répertoire du site et de taper la commande, par exemple
    drush status

### pour l'installation de drush :
    php -r "readfile('http://files.drush.org/drush.phar');" > drush
    chmod +x drush
    dans .bashrc, ajouter alias drush='~/software/drush'

    # préconisé dans la doc pour tester
    drush core-status
    PHP Warning:  pcntl_exec(): Error has occurred: (errno 13) Permission denied in phar:///home/rioultf/software/drush/includes/startup.inc on line 359
    Error has occurred executing the Drush script found at /home/rioultf/software/drush
    (errno 13) Permission denied

    # suggéré dans la doc pour ajouter de la complétion bash mais interminable
    drush init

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
* le quick edit
