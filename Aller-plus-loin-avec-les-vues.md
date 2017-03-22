Les vues constituent un élément central de la présentation dynamique de contenu dans Drupal. Elles permettent d'aller très loin en terme de paramétrage et de mode de présentation.

## Valoriser les vues system
Le système fournit déjà quelques vues, comme celle associée à un terme de taxonomie, qui utilise un filtre contextuel. Il peut être judicieux d'aller regarder comment elles sont construites.

## Vues paramétrées
Il est possible d'appeler les vues avec des paramètres dans l'URL, par exemple `node/%/feed`. Cela ouvre la voie à des champs qui sont des vues paramétrées par le contenu.

Supposons par exemple qu'on dispose de films impliquant des personnes grâce champ `acteurs`, référence multiple à des contenus qui vont bien. Lors de la saisie du film, on indique les acteurs et le rendu du film affiche la liste de ses acteurs.

On souhaite maintenant déterminer dans quels films est impliqué un acteur. On réalise donc une vue de films avec un filtre contextuel du nom du champ visé, ici :

 	Acteurs (field_acteurs) 	Content 	Apparaît dans : film.

Cette vue est peu exploitable en l'état, à moins d'arriver à lui générer un titre correct. Cependant, on peut la transformer en champ, à l'aide du module `viewfield`. Lors du paramétrage de ce champ, on choisit de fixer la vue utilisée et le token qui la paramètre.

De plus, à la différence des code fields, il n'est pas nécessaire d'éditer le contenu pour mettre à jour le champ.

## Jointures

Les vues permettent de réaliser des jointures, mais il faut pour cela utiliser des relations. En effet, chaque champ est stocké dans sa propre table, selon un modèle en étoile autour du contenu. Pour obtenir des jointures, il faut axer sa vue sur le type d'entité qui est au centre la vue et requérir des relations pour les autres champs.
