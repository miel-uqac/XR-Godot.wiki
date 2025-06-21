Pour notre système de log nous avons besoin d'un certain format afin d'afficher nos données.
On retrouve ci-dessous les formats qu'on utilise dans ce projet en plus d'autre exemples de formats.
Finalement les formats qu'on utilisera sont ceux auxquels nous avions pensé en premier, mais cela reste intéressant de voir ce qui peut exister. 

# Formats utilisé

## Sans format / Humainement lisible

Il n'y a pas réellement de format standard pour des messages lisible par des humains. 
Contrairement aux machines nous n'avons pas besoin d'une structure précise pour comprendre les informations.
Dans le plugin de log, un bouton est présent permettant d'activer ou non l'affichage de log dans la console.

Ici le format qu'on utilise est le suivant : 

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
Timestamp,ClassName,Signal,NodeName,NodeTag
```


Pour pouvoir étudier simplement les logs à l'aide d'Excel par exemple, on utilisare le format CSV pour les logs que nous écrivons dans un fichier.

## JSON

Le standard actuel du format JSON est défini dans la [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)

Dans le plugin de log nous pouvons choisir quels signaux afficher ou non. Comme le panneaux de log est créé dynamiquement lors du lancement de Godot, la liste des signaux que nous choisissions d'afficher est réinitialisée à chaque fois. Pour éviter d'avoir à re-rentrer la liste, elle est stockées dans un fichier `config.json`. C'est un format facilement lisible en Godot car des fonctions sont déjà présente pour récupérer son contenu.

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




