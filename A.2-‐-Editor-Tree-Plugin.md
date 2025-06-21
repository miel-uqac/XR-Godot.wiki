Durant la création d'un logger pour enregistrer les actions utilisateurs durant une expérimentation de l'éditeur Godot nous avons été confronter à un problème. En effet, quand on récupère un signal d'appui sur un bouton par exemple et que nous voulons afficher quel bouton a été cliqué, si le bouton n'a pas de nom qui lui a été assigné, on se retrouve avec son identifiant. On aimerait pouvoir savoir à quel bouton correspond cet identifiant en plus de comprendre un peu mieux comment s'organise l'éditeur Godot.

# Visualiser l'arborescence de l'éditeur

L'éditeur Godot est lui-même construit en utilisant le moteur Godot, il se décompose alors en nœuds organisés sous la forme d'un arbre.

Cela pourrait être bien de pouvoir visualiser cette arborescence comme celle des scènes, c'est donc ce qui a été fait.
On crée alors une première partie du plugin grâce à laquelle nous avons un onglet en bas permettant d'avoir l'arborescence de l'éditeur.

![image](https://github.com/user-attachments/assets/dc5b3e3b-2161-4710-a21c-95f3a4e6d180)

## Visibilité des éléments sélectionnés
Pour jouer un peu avec cette arborescence, trois fonctionnalités ont été ajoutées. 
Les _yeux_, comme pour l'arborescence de la scène, ont été ajoutés, ils permettent d'afficher ou de cacher chaque élément de l'éditeur.
Comme il a pu arriver trop souvent par inadvertance à cacher un nœud bas dans l'arbre, ce qui cache tous les éléments de l'éditeur le rendant inutilisable, un rectangle rose transparent sur la zone couverte par le nœud sur lequel la souris est, a été ajouté. Cela s'inspire de l'inspecteur de page web dans le navigateur qui a une fonctionnalité similaire.

![image](https://github.com/user-attachments/assets/fb2cc4b5-9248-4413-ab18-84f1694b1b2d)

Ci-dessus, l'élément sélectionné est indiqué en rose. Il s'agit donc d'un conteneur d'onglet, et il contient le système de fichier.

## Inspecteur

Un des éléments pratiques dans l'éditeur de scène est que quand on clique sur un des nœuds, on obtient les informations de ce nœud dans l'inspecteur situé à droite. Cela a aussi été ajouté à notre plugin.

![image](https://github.com/user-attachments/assets/c0ab760e-a226-40fb-af8a-7e37337b316a)

Ainsi, nous avons toutes les informations concernant notre bouton initial. On trouve ainsi que le texte affiché lorsqu'on a notre souris sur le bouton correspond au nom de la ressource du raccourci clavier lié au bouton. On peut alors désormais afficher un nom plus précis pour distinguer notre bouton dans les logs.

## Recherche de nœud 

Pour simplifier la recherche d'un nœud dans l'éditeur nous avons ajouté une barre de recherche.
Ainsi, si on affiche le nom d'un nœud et que l'on se retrouve avec son identifiant, par exemple : `@Button@7938`
Il est alors possible de rechercher ce nœud dans l'arborescence de l'éditeur.

![image](https://github.com/user-attachments/assets/d1358c0b-0096-4007-81fe-42b54d9b809e)
