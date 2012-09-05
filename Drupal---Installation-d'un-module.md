Il existe de nombreux modules pour Drupal, selon les versions. Il y a plusieurs modes de recherche possible :
* accéder directement à l'URL http://drupal.org/project/<nom du module>
* saisir une question dans la page de recherche des modules de la version 7 : http://drupal.org/project/modules en précisant la version (Filter by compatibility) et en choisissant l'ordre de présentation
* parcourir la liste exhaustive des modules et utiliser la fonction de recherche du navigateur

Pour une version de Drupal, il peut exister plusieurs versions du module. Si on rencontre des difficultés avec la version recommandée, on pourra choisir la version de développement. On se référera aux dates de publication pour estimer la différence entre les versions.

![Versions d'un module](https://rioultf.users.greyc.fr/drupal/sites/default/files/github/module.png)
(https://rioultf.users.greyc.fr/drupal/sites/default/files/github/module.png)

## Versions d'un module

Pour installer, il y a également plusieurs façons de faire :

* sur la page du module, on télécharge (ou wget) le fichier que l'on extrait dans le dossier sites/all/modules
* dans un des répertoires du site, utiliser les commandes `drush dl <module>` pour télécharger le module, `drush en <module>` pour l'installer 
* installer les modules _Bad judgement_ (qui permet de prendre conscience que ce qu'on fait est dangeureux) puis _Module Roulette_, qui permet d'installer modules et thèmes en indiquant l'URL de l'archive du module 
Quelque soit la méthode, il faudra ensuite activer le(s) module(s) rendus disponibles dans l'interface d'administration.