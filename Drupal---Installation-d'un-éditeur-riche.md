* dans configuration des filtres, supprimer le "filtered HTML"
* installer le module wysiwig
* aller dans configuration/wysiwig
* télécharger ckeditor à l'adresse indiquée
* le placer dans le dossier sites/all/libraries (attention, pas librAIries)
* recharger la page de configuration
* affecter ckeditor aux filtres
* configurer le profil de l'éditeur en y ajoutant les boutons désirés

Il faut bien comprendre l'association entre

* le filtre, qui traite le contenu soumis par l'utilisateur ;
* l'éditeur associé.

En particulier, un filtre par défaut est associé à chaque type de contenu.




### Attention :
Les filtres de saisie sont configurables, en particulier ils permettent de convertir les sauts de ligne en HTML (Convert line breaks into HTML (i.e. <br> and <p>)). Il est fortement recommandé de désactiver cette option si on édite le contenu en mode HTML (bouton source de l'éditeur), sinon les sauts de ligne de formattage du texte sont convertis en HTML.

En cas de problème de concordance entre la saisie et l'affichage, il est prudent de contrôler dans la configuration de l'éditeur les options de nettoyage et de modification de la sortie (cleaning and output).