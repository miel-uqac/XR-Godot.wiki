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


# Experimental requirements
We want to be able to record users' actions in the Godot Editor during the experiment.
To do that, we need a tool to detect these actions, as well as their timestamp, then save them in a file. The easiest solution would be to have a plugin with which we can retrieve log files.

A few logger plugins already exists, but the only record inputs within a game or app made in Godot, not directly within the Godot Editor.
As such, we had to create our own plugin.

# Print user input

We want to intercept buttons being pressed in the editor, or pieces of code written by the user, but how ?
A quick search made us realize that the editor as a whole is stored as a tree, just like any Godot scene.

In our plugin's code, `get_tree().get_root()` allows us to retrieve the root of the editor's tree. From this root, we have access to all the nodes, buttons, and text areas in the editor.

Now, we just have to connect these nodes' signals to custom functions to display the corresponding user input.
For instance, we iterate over all the nodes and end up with a bit of code as this one : 

```
if node.is_class("BaseButton"):
node.pressed.connect(_on_base_button_pressed.bind(node))
```

With `_on_base_button_pressed` being our custom function called when a button is pressed.

```
func _on_base_button_pressed(node):
print("[BaseButton] pressed on %s" % node.name)
```

Now, when we press a button, this is displayed : 
`[BaseButton] pressed on @Button@7938`

However useful this might be, we still don't know what exact button has been pressed, which will be a problem when we try to analyse the logs.
In this example, this is the "Clean console" button. This button has no name nor text, only an icon. However, when we hover it, there is a text, but it not the `tooltip_text` either.
It is possible to recursively print all of this button's parents, but that won't be of any help either, and the global layout of the tree remains unclear. To solve this issue, we have created another plugin, described here : [Editor Tree Plugin](https://github.com/miel-uqac/XR-Godot/wiki/A.2-%E2%80%90-Editor-Tree-Plugin)

# Choosing actions to be displayed

Once we understood the editor's tree and how to display an action, all we had to do was choosing which actions to log. To help in this task, part of the plugin is there to simplify the choice of signals to display in the console and save in a log file.

## Signal selector

A tab has been added in the editor, giving access to a list of all classes present in the editor, as well as all signals relative to each class.
![image](https://github.com/user-attachments/assets/6349378c-cc7f-43bc-9782-219b60059137)

There isn't actually all the classes in the editor, but only those which inherit of `Control`, i.e. all visible classes. This choice was made to make the use of the plugin easier in our case, as the only signals to log are relative to UI items, and not some `Timer` or network packet reception signals for example.

Once the signals have been selected, we can choose whether to display these signals in the console or not, and we can finally begin the recording.
A log file is then created in the "log" folder of the plugin. The recording stops when the record button is disabled or when the Godot Editor is closed.

La sélection des signaux effectuée est aussi enregistrée dans un fichier `config.json` du plugin.
The choice of signals is also saved in a `config.json` file in the plugin.

## Recording automation

To make the experiment smoother for the subjects, some modifications have been made to the plugin in the main branch. The recording now starts  as soon as the user press the `Start Learning` button of Godot Tour.

# Formats used

For our log system, we need a format to display our data. We have listed below the formats used in this project, as well as other examples. 
It is worth mentioning that the formats we used are those we thought of first, but it is still interesting to see what other formats exist.

## No format / Humanly readable

There are no actual standard format for humanly readable messages. Unlike machines, we do not need a precise structure to understand data.
In the log plugin, a button allows to enable or not the display of the log in the console.

Here, we use the following format : 

```
print("[" + timestamp + "]" + "[" + _class_name + "] " + signal_name + " : " + node.name + " : " + get_node_name(node))
[00:01.87][BaseButton] pressed : @Button@7938 : Clear Output
```

## CSV
The current standard of CSV is defined in the [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180)

This code :
```
log_to_file(timestamp + ";" + _class_name + ";" + signal_name + ";" + node.name + ";" + get_node_name(node))
```
returns : 
```
00:02.19;BaseButton;pressed;@Button@7938;Clear Output
```
We then add in the first line of the CSV file : 
```
Timestamp;ClassName;Signal;NodeName;NodeTag
```

To easily study the logs using a software like Excel, we use the CSV format for the logs written in a file.

## JSON
The current standard of JSON is defined in the [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)

In the log plugin, we can choose which signals to display. Since the log panel is dynamically instantiated when Godot is launched, the list of signals we want to display will be reinitialized each time. To avoid having to enter the list again, it is stored in a `config.json` file. It is an easily readable format for Godot as functions already exists to retrieve its content.

# Other formats

### XML

XML (eXtensible Markup Language) is a hierarchical format often used to represented structured data. Since we want to study our logs using an Excel-like tool, this format is not adapted to our situation.

**Example :**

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

The syslog format is a standard used in Unix/Linux systems to send system log messages. It usually contains a priority, a timestamp, a program name, and the message.

**Example :**

```
<134>May 15 12:34:56 godot[1234]: [Button] pressed : Clear Output
```

This format is rarely used in a game or editor context, but can be useful for low-level or server integration tools.

---

### CLF (Common Log Format)

The Common Log Format is mainly used for web servers log files (like Apache or Nginx). It follows a strict structure adapted to automated analysis.

**Example :**

```
127.0.0.1 - - [15/May/2025:12:34:56 +0000] "SIGNAL Button pressed" 200 -
```

Ce format est très spécifique au domaine web, mais il montre comment certains environnements standardisent leurs logs.
This format is very web-specific, but it shows how certain environments standardize their logs.

