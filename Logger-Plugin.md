# Besoins de l'expérience
On aimerait pouvoir enregistrer les actions utilisateurs dans l'éditeur Godot pendant l'expérience.
Pour cela, il nous faudrait quelque chose qui permette de détecter ces actions, ainsi que le moment où ces actions ont lieux, puis les écrire dans un fichier. Le plus simple serait d'avoir directement un plugin qui permette de récupérer un tel fichier de log.

En parcourant les plugins existant, il y en a quelques-uns qui permettent d'effectuer des logs. Néanmoins, il ne permettent que des logs d'actions à l'intérieur d'un jeu ou d'une application faite sous Godot. Ces plugins ne permettent pas d'enregistrer les actions réalisées directement dans l'éditeur Godot.

On se retrouve à créer notre propre plugin pour cela.

# Afficher une action utilisateur
On aimerait pouvoir intercepter les clics sur les boutons de l'éditeur ou encore le code que l'utilisateur peut taper, mais comment peut-on faire cela ?
Avec quelques recherches, on se rend compte qu'en réalité l’entièreté de l'éditeur est sous la forme d'une arborescence, tout comme les scènes Godot.

Dans le code de notre plugin `get_tree().get_root()` permet de récupérer la racine de l'arborescence de l'éditeur. À partir de cette racine on a accès à tous les nœuds, tous les boutons, toutes les zones de textes de l'éditeur.

Il ne reste plus qu'à connecter les signaux de ces nœuds à des méthodes qui permettent d'afficher l'action de l'utilisateur.
Par exemple on itère sur tous les nœuds et on se retrouve avec un bout de code comme celui-ci :

```
if node.is_class("BaseButton"):
	node.pressed.connect(_on_base_button_pressed.bind(node))
```

Avec `_on_base_button_pressed` qui est notre propre méthode appelée quand le bouton est pressé.

```
func _on_base_button_pressed(node):
	print("[BaseButton] pressed on %s" % node.name)
```


Maintenant quand on clique sur un bouton on se retrouve avec : 
`[BaseButton] pressed on @Button@7938`

Cela est pratique dans une certaine mesure car lorsque nous devrons analyser ces logs nous n'avons aucune réelle idée du bouton qui a été pressé.
Ici il s'agit du bouton permettant de nettoyer la console. Ce bouton n'as pas de nom ni de texte, seulement une icône. Pourtant si on passe notre souris dessus il y a bien un texte mais il ne s'agit pas du `tooltip_text` non plus.
Il est possible d'afficher récursivement tous les parents de ce bouton, mais cela ne nous aide pas plus, et l'organisation globale de cette arborescence reste floue.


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







