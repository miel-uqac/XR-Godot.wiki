# Visualiser l'arborescence
Cela pourrait être bien de pouvoir visualiser cette arborescence comme celle des scènes, c'est donc ce qui a été fait.
On crée alors une première partie du plugin grâce à laquelle nous avons un onglet en bas permettant d'avoir l'arborescence de l'éditeur.

![image](https://github.com/user-attachments/assets/dc5b3e3b-2161-4710-a21c-95f3a4e6d180)

Pour jouer un peu avec cette arborescence, trois fonctionnalités ont été ajoutées. 
Les _yeux_, comme pour l'arborescence de la scène, ont été ajoutés, il permettent d'afficher ou de cacher chaque élément de l'éditeur.
Mais comme je me suis retrouvé trop souvent par inadvertance à cacher un nœud bas dans l'arbre, ce qui cache tous les éléments de l'éditeur le rendant inutilisable, un rectangle rose transparent sur la zone couverte par le nœud sur lequel la souris est, a été ajouté. Cela s'inspire de l'inspecteur de page web dans le navigateur qui a une fonctionnalité similaire.

![image](https://github.com/user-attachments/assets/fb2cc4b5-9248-4413-ab18-84f1694b1b2d)

Ci-dessus, l'élément sélectionné est indiqué en rose. Il s'agit donc d'un conteneur d'onglet, et il contient le système de fichier.

Enfin, une chose pratique dans l'éditeur de scène est que quand on clique sur un des nœuds on obtient les informations de ce nœud dans l'inspecteur situé à droite. Cela a aussi été ajouté de manière étonnamment simple.

![image](https://github.com/user-attachments/assets/c0ab760e-a226-40fb-af8a-7e37337b316a)

Ainsi, nous avons toutes les informations concernant notre bouton initial. On trouve ainsi que le texte affiché lorsqu'on a notre souris sur le bouton correspond au nom de la ressource du raccourci clavier lié au bouton. On peut alors désormais afficher un nom plus précis pour distinguer notre bouton dans les logs.


# Choix des actions à enregistrer

Pour être sûr de quelles opérations utilisateur on peut enregistrer, on peut lister tous les types de nœuds présents dans l'éditeur ainsi que tous les signaux qui y sont liés.







