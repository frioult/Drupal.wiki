Le rédaction de contenu a besoin de fichiers divers, en premier lieu les images. Drupal doit donc permettre d'accéder à la gestion des fichiers du serveur, à moins de forcer les utilisateurs à utiliser un client FTP !

On utilise IMCE, dont le seul défaut est de ne pas permettre de créer des répertoires.

* installer le module imce. Cela rajoute un onglet _File Browser_ au profil de l'utilisateur, qui permet entre autres de déposer des fichiers dans le répertoire _sites/default/files_


* ajouter le module imce_wysiwyg qui fait la liaison avec l'éditeur
* dans les boutons du profil ckeditor, ajouter IMCE
* désormais, sélectionner l'outil image de l'éditeur riche permet de parcourir le serveur à l'aide d'IMCE, qui transmet en retour le choix à l'éditeur

Lorsque l'on édite un contenu, on insère un media puis IMCE permet d'explorer le serveur.


