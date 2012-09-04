## Pros/Cons
### Avantages

* installation simple rudimentaire
* code très léger, efficace, quasiment pas de cache à gérer
* interface très complète pour gérer une composition sous forme de blocs, qui contiennent du code statique ou dynamique
* grande simplicité de conception de contenu personnalisé
* système de vues : ce sont des requêtes sur le contenu, avec interface graphique pour leur conception. Ces vues peuvent constituer des pages complètes, ou de simples blocs.
* beaucoup de ressources disponibles sur le site : modules (comportements supplémentaires), thèmes
    
Drupal est un produit déjà ancien qui continue son développement. Sa communauté est très importante, anglophone, structurée et réactive. Il tend de plus en plus vers un environnement (framework) applicatif : en plus des nombreuses fonctionnalités de base prévues pour faire du web, il intègre facilement le code de la partie métier, entre autres avec l'intégration de PHPunit.

### Inconvénients

* système de template un peu touffu : il faut éditer des fichiers PHP au nom du contenu ou champ à modifier
* difficulté pour appliquer différents thèmes à différentes parties de l'arborescence
* philosophie parfois déroutante : le contenu n'est pas a priori stocké dans une arborescence
* peu de ressources en Français
* il tend de plus en plus vers un environnement applicatif : sa gestion réclame rigueur et précision

### Vocabulaire

1. contenu : c'est la base de Drupal, il affiche des contenus. Un contenu est naturellement un article (titre, chapeau, contenu, auteur, date) mais peut être tout élément d'un système d'information. Par exemple, pour un club de handball, on aura des joueurs, des dirigeants, des équipes, des matchs, des résultats, etc.
2. livre : un livre rassemble des contenus (éventuellement de différents types) selon un point de vue hiérachique. La présentation se fait en affichant un contenu, puis en dessous la liste de ses pages enfant, enfin une navigation pour passer d'une page à sa suivante. Les livres structurent des contenus selon leur thématique.
3. menu : un menu est une liste hiérarchique de lien vers des contenus. C'est une structuration manuelle des contenus.
4. bloc : ils constituent les éléments positionnés par le navigateur, typiquement le header, les trois colonnes, le footer. Un bloc spécifique (par exemple la colonne centrale), affiche le contenu. Les autres blocs peuvent contenir un menu, une liste, un calendrier, un comportement fourni par un module, etc.
5. thème : c'est un fichier HTML, contenant des échapements PHP pour gérer les éléments dynamiques, par exemple l'affichage d'un menu, la barre de recherche ou les blocs. Certains éléments sont inscrits en dur dans le thème, sinon la configuration essentielle du rendu passe par l'utilisation des blocs.
6. modules : ils ajoutent des comportements au site, selon le principe de l'hameçonnage (hook). Le moteur de Drupal est conçu par être réactif à des fonctions fournies par le module. La plupart du temps, le module est peu visible mais ajoute quelques fonctionnalités subtiles, comme un item dans le menu de configuration, un élément dans un formulaire, un nouveau bloc disponible.
7. vocabulaire : cet aspect fonde la spécificité de Drupal, qui implémente nativement la possibilité de définir des vocabulaires et d'étiqueter (tagger) les contenus. Cette philosophie de taxonomie est très proche des ontologies du web sémantique (un web de classes, d'instances et de relations plutôt que d'URL).

## Légende
![copie d'écran d'un site Drupal](https://rioultf.users.greyc.fr/drupal/sites/default/files/github/vocabulaire.png)

1. contenu
2. bloc de navigation dans le livre
3. navigation de page
4. menu principal (liens primaires, en dur dans le thème)
5. menu personnalisé intégré dans un bloc
6. sponsors dans un bloc

## Philisophie
Drupal organise les contenus comme un blog et les liste sur la page d'accueil. Mais il permet de multiplier les modes d'accès à l'information, en proposant des structures hiérarchiques thématiques (libres), personnalisées (menus), ou par vocabulaire (taxonomie, tags) dont l'organisation est très proche des ontologies et du web sémantique.

Il est donc illusoire de concevoir un site Drupal sans préalablement maîtriser l'organisation du système d'information : qui sont les utilisateurs, leurs rôles, leurs groupes, les types de contenu, l'accès à l'information.
