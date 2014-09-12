* par


    mkdir -p ~/.composer/vendor/bin
    cd .composer/vendor/bin

`curl -sS https://getcomposer.org/installer | php`
`mv composer.phar composer`
`sed -i '1i export PATH="$HOME/.composer/vendor/bin:$PATH"' $HOME/.bashrc`
`source $HOME/.bashrc`




## Pré-requis 

Le serveur doit être équipé de PHP et mySQL, et disposer d'un accès en FTP.
Sur Linux, on installera simplement les packages phpmyadmin et mysqlserver, qui installeront et paramètreront tous les composants du système LAMP, WAMP ou MAMP, Apache (serveur : répond aux requêtes HTTP), mySQL (gestionnaire de bases de données), PHP (langage de programmation).

## Installation en local sous Linux

* se rendre à l'adresse http://127.0.0.1/ et vérifier que le serveur Apache répond bien : **It works!**
* se rendre à http://127.0.0.1/phpmyadmin et se connecter à _phpmyadmin_ à l'aide du login _root_ et du mot de passe choisi pendant la configuration de _mysqlserver_.
* dans l'onglet Privileges, ajouter un nouvel utilisateur. Le mot de passe ne doit pas être sensible :  il sera stocké en clair dans un fichier de configuration. Il doit impérativement être différent de votre mot de passe de connection au réseau ; sa découverte ne doit pas donner d'information sur vos autres mots de passe). On peut éventuellement générer un mot de passe aléatoire.
* le répertoire /var/www/ correspond à l'adresse http://127.0.0.1/. Y créer un répertoire à votre nom.


## Génération de Drupal
Drupal peut se télécharger directement sur le site http://drupal.org. Cependant, c'est un peu comme télécharger un noyau linux, sans les programmes de base pour interagir dignement avec le système.

On peut installer Drupal à la main, module par module, mais c'est très fastidieux. On préfère générer un fichier contenant la liste des modules à télécharger. Le programme _Drush_ se chargera de télécharger la dernière version de Drupal et tous les modules, thèmes et librairies annexes.

### installer _Drush_ http://drupal.org/project/drush. 
_Drush_ est l'acronyme de _Drupal shell_, c'est un utilitaire écrit en PHP qui permet de gérer un site Drupal en ligne de commande, mais également d'installer un Drupal à partir d'un fichier de configuration, contenant la liste des modules, thèmes et librairies à télécharger. 

* installer Composer (gestionnaire de paquets PHP) en local dans le répertoire ~/.composer/vendor/bin et l'ajouter au PATH :

    mkdir -p ~/.composer/vendor/bin
    cd .composer/vendor/bin

`curl -sS https://getcomposer.org/installer | php`
`mv composer.phar composer`
`sed -i '1i export PATH="$HOME/.composer/vendor/bin:$PATH"' $HOME/.bashrc`
`source $HOME/.bashrc`

* 


L'exécutable drush doit être dans le PATH : au besoin, éditer le fichier .bashrc et ajouter la ligne `export PATH=$PATH:<le chemin d'accès au fichier drush>`. Drush a aussi besoin de connaître le nom de l'interpréteur PHP en ligne de commande (PHP Command Line Interpreter, CLI) : `export DRUSH_PHP=/usr/bin/php`. Activer la modification du _.bashrc_ avec la commande `source ~/.bashrc`
* sur le site http://drushmake.me, choisir les modules de Drupal suivants
 * admin
 * administration menu
 * cck
 * choas tool
 * calendar
 * date
 * devel
 * tous les items de field
 * IMCE
 * internationalization
 * automatic nodetitles
 * backup and migrate
 * Content Construction Kit
 * computed field
 * field group
 * poormanscron
 * token
 * zen
 * taxonomy manager
 * taxonomy menu
 * CKeditor
 * IMCE Wysiwyg bridge
 * jQuery plugins
 * jQuery update
 * Wysiwig
 * views
 * views slideshow
* ajouter le theme responsive
* ajoute les librairies jQuery
* cliquer sur le bouton Generate Makefile et enregistrer le contenu dans un fichier au nom de votre site avec l'extension .build
* ce fichier devra si possible être régulièrement mis à jour quand on ajoute des modules
* on peut également conserver et partager un lien vers l'installation, ex. http://drushmake.me/file.php?token=1c26a7e5e486

* dans un terminal, exécuter la commande `drush make --translations=fr <site>.build <site>`. Le coeur de Drupal et les modules, thèmes et librairies sont téléchargés
* dans le dossier sites/default
 * créer un répertoire files, destiné à recevoir les fichiers déposés par les utilisateurs
 * copier le fichier default.settings.php en un fichier settings.php

* à l'aide du navigateur, se rendre à l'adresse du site et déclencher l'installation, qui consiste à formater la base de données

* ajouter :
 * masquerade
 * references (fournit user/node reference)
 * pathauto





