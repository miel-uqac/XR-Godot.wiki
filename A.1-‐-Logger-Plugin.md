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

