On utilise l'extension `superfish` :

* télécharger la librairies https://github.com/mehrpadin/Superfish-for-Drupal/archive/2.x.zip dans le dossier `sites/all/libraries` :

>  
    cd ~/web/www-prod/blog/sites
    mkdir -p all/libraries
    cd all/libraries 
    wget https://github.com/mehrpadin/Superfish-for-Drupal/archive/2.x.zip
    unzip 2.x.zip
    rm -f 2.x.zip
    mv Superfish-for-Drupal-2.x/ superfish

* installer et activer le module [`superfish`](https://www.drupal.org/project/superfish) :

>    
    drush dl superfish
    drush en superfish

* dans la région de votre choix, positionnez le bloc "Main navigation" de catégorie Superfish
* configurez le bloc en choisissant un style, par exemple **"Par défaut"** et vérifiez que le menu fonctionne. La documentation complète des options est à https://www.drupal.org/node/1125896
* pour modifier les couleurs du menu, éditer par exemple les lignes 39 à 46 de la feuille de style `all/libraries/superfish/style/default/default.css`


    