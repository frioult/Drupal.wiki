* `admin_toolbar` : transforme la toolbar par défaut en un menu déroulant
* `devel` : obtenir des infos sur les structures de contenu, toolbar symfony avec le web profiler
* `module_filter` : offre une interface performante pour gérer les extensions
* `content_access` : ajoute une gestion des accès aux types de contenu, par type ou individuel. Bugué pour l'instant : n'affiche pas d'onglet dans la gestion du type, il faut remonter à la liste des types et choisir l'action `Access Control` 
* `backup_migrate` : permet d'effectuer des backups, entre autres de la base de données. Attention à bien vider les caches avant un back-up, dans mon cas le dump passe de 200 Mo à 12 !