Les vues constituent un élément central de la présentation dynamique de contenu dans Drupal. Elles permettent d'aller très loin en terme de paramétrage et de mode de présentation.

## Valoriser les vues system
Le système fournit déjà quelques vues, comme celle associée à un terme de taxonomie, qui utilise un filtre contextuel. Il peut être judicieux d'aller regarder comment elles sont construites.

## Vues paramétrées
Il est possible d'appeler les vues avec des paramètres dans l'URL, par exemple `node/%/feed`. Cela ouvre la voie à des champs qui sont des vues paramétrées par le contenu.

Supposons par exemple qu'on dispose de films impliquant des personnes grâce champ `acteurs`, référence multiple à des contenus qui vont bien. Lors de la saisie du film, on indique les acteurs et le rendu du film affiche la liste de ses acteurs.

On souhaite maintenant déterminer dans quels films est impliqué un acteur. On réalise donc une vue de films avec un filtre contextuel du nom du champ visé, ici :

 	Acteurs (field_acteurs) 	Content 	Apparaît dans : film.

## Jointures

Les vues permettent de réaliser des jointures, mais il faut pour cela utiliser des relations.
