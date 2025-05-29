Pour notre système de log nous avons besoin d'un certain format afin d'afficher nos données.
On retrouve ci-dessous les formats qu'on utilise dans ce projet en plus d'autre exemples de formats.
Finalement les formats qu'on utilisera sont ceux auxquels nous avions pensé en premier, mais cela reste intéressant de voir ce qui peut exister. 

# Formats utilisé

## Sans format / Humainement lisible

Il n'y a pas réellement de format standard pour des messages lisible par des humains. 
Contrairement aux machines nous n'avons pas besoin d'une structure précise pour comprendre les informations.
Dans le plugin de log, un bouton est présent permettant d'activer ou non l'affichage de log dans la console.

Ici le format qu'on utilise est le suivant : 



## CSV

Le standard actuel du format CSV est défini dans la [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180)



## JSON

Le standard actuel du format JSON est défini dans la [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)

Dans le plugin de log nous pouvons choisir quels signaux afficher ou non. Comme le panneaux de log est créé dynamiquement lors du lancement de Godot, la liste des signaux que nous choisissions d'afficher est réinitialisée à chaque fois. Pour éviter d'avoir à re-rentrer la liste, elle est stockées dans un fichier `config.json`. C'est un format facilement lisible en Godot car des fonctions sont déjà présente pour récupérer son contenu.


# Autres formats







