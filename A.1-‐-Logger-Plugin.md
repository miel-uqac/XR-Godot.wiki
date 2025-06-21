# Besoins de l'expérience
On aimerait pouvoir enregistrer les actions utilisateurs dans l'éditeur Godot pendant l'expérience.
Pour cela, il nous faudrait quelque chose qui permette de détecter ces actions, ainsi que le moment où ces actions ont lieux, puis les écrire dans un fichier. Le plus simple serait d'avoir directement un plugin qui permette de récupérer un tel fichier de log.

En parcourant les plugins existant, il y en a quelques-uns qui permettent d'effectuer des logs. Néanmoins, il ne permettent que des logs d'actions à l'intérieur d'un jeu ou d'une application faite sous Godot. Ces plugins ne permettent pas d'enregistrer les actions réalisées directement dans l'éditeur Godot.

On se retrouve à créer notre propre plugin pour cela.

# Afficher une action utilisateur
On aimerait pouvoir intercepter les clics sur les boutons de l'éditeur ou encore le code que l'utilisateur peut taper, mais comment peut-on faire cela ?
Avec quelques recherches, on se rend compte qu'en réalité, l’entièreté de l'éditeur est sous la forme d'une arborescence, tout comme les scènes Godot.

Dans le code de notre plugin `get_tree().get_root()` permet de récupérer la racine de l'arborescence de l'éditeur. À partir de cette racine, on a accès à tous les nœuds, tous les boutons, toutes les zones de textes de l'éditeur.

Il ne reste plus qu'à connecter les signaux de ces nœuds à des méthodes qui permettent d'afficher l'action de l'utilisateur.
Par exemple, on itère sur tous les nœuds et on se retrouve avec un bout de code comme celui-ci :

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

Cela est pratique, mais dans une certaine mesure seulement. En effet, lorsque nous devrons analyser ces logs, nous n'avons aucune réelle idée du bouton qui a été pressé.
Ici, il s'agit du bouton permettant de nettoyer la console. Ce bouton n'a pas de nom ni de texte, seulement une icône. Pourtant, si on passe notre souris dessus il y a bien un texte, mais il ne s'agit pas du `tooltip_text` non plus.
Il est possible d'afficher récursivement tous les parents de ce bouton, mais cela ne nous aide pas plus, et l'organisation globale de cette arborescence reste floue. Pour résoudre ce problème un autre plugin a été créé et est décrit dans : [Editor Tree Plugin](https://github.com/miel-uqac/XR-Godot/wiki/A.2-%E2%80%90-Editor-Tree-Plugin)

# Choix des actions à afficher

Une fois que l'arborescence de l'éditeur a été comprise et que nous savions comment afficher une action utilisateur, il nous reste à choisir quelles actions enregistrer. Pour cela une partie du plugin est destinée à simplifier le choix des signaux à afficher ou non dans la console et à enregistrer dans un fichier de log.

## Sélecteur de signaux

Un onglet a été ajouté dans l'éditeur, il donne accès à la liste des classes présentes dans l'éditeur en plus des signaux propres à chaque classe. 
![image](https://github.com/user-attachments/assets/6349378c-cc7f-43bc-9782-219b60059137)

En réalité, il n'y a pas toutes les classes de l'éditeur, mais uniquement les classes qui héritent de `Control`, donc les classes qui sont visibles par l'utilisateur. Ce choix a été fait pour simplifier l'usage du plugin dans notre cas précis car les seuls signaux à enregistrer sont liés à des éléments d'interface et non à des signaux de `Timer` ou des signaux de réception de paquet réseaux par exemple.

Une fois les signaux sélectionnés, on peut choisir ou non d'afficher les signaux dans la console et on peut enfin démarrer l'enregistrement.
Un fichier de log est alors créé dans le dossier "log" du plugin. L'enregistrement s'arrête quand le bouton d’enregistrement est désactivé ou que l'application Godot est fermée.

La sélection des signaux effectuée est aussi enregistrée dans un fichier `config.json` du plugin.

## Automatisation de l'enregistrement 

Pour simplifier les procédures pendant l'expérimentation des modifications ont été effectuées dans le plugin de la branche principale. Ainsi, l'enregistrement s'effectue dès que l'utilisateur appuie sur le bouton `Start Learning` du Godot Tour.

# Formats utilisé

Pour notre système de log, nous avons besoin d'un certain format afin d'afficher nos données.
On retrouve ci-dessous les formats qu'on utilise dans ce projet en plus d'autres exemples de formats.
Finalement, les formats qu'on utilisera sont ceux auxquels nous avions pensé en premier, mais cela reste intéressant de voir ce qui peut exister. 

## Sans format / Humainement lisible

Il n'y a pas réellement de format standard pour des messages lisible par des humains. 
Contrairement aux machines, nous n'avons pas besoin d'une structure précise pour comprendre les informations.
Dans le plugin de log, un bouton est présent permettant d'activer ou non l'affichage de log dans la console.

Ici, le format qu'on utilise est le suivant : 

```
print("[" + timestamp + "]" + "[" + _class_name + "] " + signal_name + " : " + node.name + " : " + get_node_name(node))
[00:01.87][BaseButton] pressed : @Button@7938 : Clear Output
```

## CSV

Le standard actuel du format CSV est défini dans la [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180)

Le code :
```
log_to_file(timestamp + ";" + _class_name + ";" + signal_name + ";" + node.name + ";" + get_node_name(node))
```
permet d'obtenir en sortie :
```
00:02.19;BaseButton;pressed;@Button@7938;Clear Output
```

On ajoute alors en première ligne du CSV : 
```
Timestamp;ClassName;Signal;NodeName;NodeTag
```


Pour pouvoir étudier simplement les logs à l'aide d'Excel par exemple, on utilisera le format CSV pour les logs que nous écrivons dans un fichier.

## JSON

Le standard actuel du format JSON est défini dans la [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)

Dans le plugin de log nous pouvons choisir quels signaux afficher ou non. Comme le panneau de log est créé dynamiquement lors du lancement de Godot, la liste des signaux que nous choisissions d'afficher est réinitialisée à chaque fois. Pour éviter d'avoir à entrer la liste de nouveau, elle est stockée dans un fichier `config.json`. C'est un format facilement lisible en Godot car des fonctions sont déjà présentes pour récupérer son contenu.

# Autres formats

### XML

Le XML (eXtensible Markup Language) est un format hiérarchique souvent utilisé pour représenter des données structurées.
Ici on veut pouvoir étudier nos logs avec Excel par exemple donc ce format n'est pas vraiment adapté à notre situation.

**Exemple :**

```xml
<log>
  <entry>
    <timestamp>00:01.42</timestamp>
    <class>Button</class>
    <signal>pressed</signal>
    <node>PlayButton</node>
  </entry>
</log>
```
---

### Syslog

Le format syslog est un standard utilisé dans les systèmes Unix/Linux pour l'envoi de messages de log système.  
Le format typique contient une priorité, un timestamp, un nom de programme et le message.

**Exemple :**

```
<134>May 15 12:34:56 godot[1234]: [Button] pressed : Clear Output
```

Ce format est rarement utilisé dans un contexte de jeu ou d'éditeur, mais peut être utile pour des outils de bas niveau ou d'intégration serveur.

---

### CLF (Common Log Format)

Le Common Log Format est un format utilisé principalement pour les fichiers de log des serveurs web (comme Apache ou Nginx).  
Il suit une structure rigide adaptée à l’analyse automatique.

**Exemple :**

```
127.0.0.1 - - [15/May/2025:12:34:56 +0000] "SIGNAL Button pressed" 200 -
```

Ce format est très spécifique au domaine web, mais il montre comment certains environnements standardisent leurs logs.




