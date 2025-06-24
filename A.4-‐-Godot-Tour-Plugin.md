# Installing Godot Tour

Godot Tour is an add-on that allows us to create tutorials or guides on the Godot Editor. In this page, you will find clear instructions on its installation in your project.

## Retrieving the files

You can get the Godot Tour files from this GitHub project : [Godot Tours: 101 - The Godot Editor](https://github.com/gdquest-demos/godot-tours-101-the-godot-editor). It is a project by Nathan Lovato presenting the Godot Editor through a 2D game example.
After downloading the zip file, you can either import the project in Godot to see what the plugin can do, or unzip it to have direct access to the files you need.

## Transfering the files

Copy in your project the `addons`, `assets` and `tours` folders, as well as the _godot_tours.tres_ file. Then, go to Project -> Project settings -> Extensions to enable Godot Tour. Finally, reload the project to access the tour.

# Fitting Godot Tour to your project

If you have followed this page until now, you have imported the tour with its dependencies in your project. It is now up to you to edit some files to fit the tour to your needs. We will proceed step by step by identifying which files you will need to edit.

## Introduction window
![image](https://github.com/user-attachments/assets/dc9bd7b9-39dd-4513-b640-83687135f31b)

We will change the name of the tour. You can also disable it.
Open the _godot_tours.tres_ file using your preferred editor.

```[gd_resource type="Resource" load_steps=5 format=3 uid="uid://c2s3yi41l51dc"]

[ext_resource type="Script" uid="uid://cr8qgsi12eexm" path="res://addons/godot_tours/godot_tour_list.gd" id="1_jcgwy"]
[ext_resource type="Script" uid="uid://cu47whb40hxkc" path="res://addons/godot_tours/godot_tour_entry.gd" id="2_wh1da"]

[sub_resource type="Resource" id="Resource_vrl3d"]
script = ExtResource("2_wh1da")
title = "101: The Godot Editor"
is_free = true
is_locked = false
tour_path = "res://tours/godot-first-tour/godot_first_tour.gd"

[sub_resource type="Resource" id="Resource_7h6kp"]
script = ExtResource("2_wh1da")
title = "102: Assemble Your First Game"
is_free = false
is_locked = true
tour_path = "res://tours/learn-gamedev-from-zero/assemble_path_of_sorcerers.gd"

[resource]
script = ExtResource("1_jcgwy")
tours = [SubResource("Resource_vrl3d"), SubResource("Resource_7h6kp")]
```

Supprimer le deuxième bloc _sub\_ressource_ étant donné que nous faisons votre premier guide. Remplacez le _title_ par le nom que vous voulez donner à votre guide et voilà, la fenêtre contient uniquement votre guide.
Delete the second bloc _sub\_ressource_ , as we are making our first tour. Replace _title_ by the name of your tour, and voilà, the introduction window only contains your tour.

# Making a tour

The majority of the tour's code will be in the script at the path written in the tour_path variable you just defined in the previous step's resource. This script will need to inherit the base tour's script, defined in the addon ```extends "res://addons/godot_tours/tour.gd"```

## Making speech bubbles

### Preliminary configuration

You are free to change the resources and designs of the elements used to display speech bubbles, but in this guide we will keep the links to the resources provided by Godot Tour. As we will reuse them often, we advise you to store them in variables. Our script begins by referencing some useful variables and retrieving graphic elements we will need in the future : 
```
extends "res://addons/godot_tours/tour.gd"

const Gobot := preload("res://addons/godot_tours/bubble/gobot/gobot.gd")

const TEXTURE_BUBBLE_BACKGROUND := preload("res://assets/bubble-background.png")
const TEXTURE_GDQUEST_LOGO := preload("res://assets/gdquest-logo.svg")

const CREDITS_FOOTER_GDQUEST := "[center]Godot Interactive Tours · Made by [url=https://www.gdquest.com/][b]GDQuest[/b][/url] · [url=https://github.com/GDQuest][b]Github page[/b][/url][/center]"

const LEVEL_RECT := Rect2(Vector2.ZERO, Vector2(1920, 1080))
const LEVEL_CENTER_AT := Vector2(960, 540)

const POPUP_WINDOW_POSITION := Vector2i(150, 150)
# We limit the size of popup windows
const POPUP_WINDOW_MAX_SIZE := Vector2i(860, 720)

const ICONS_MAP = {
	node_position_unselected = "res://assets/icon_editor_position_unselected.svg",
	node_position_selected = "res://assets/icon_editor_position_selected.svg",
	script_signal_connected = "res://assets/icon_script_signal_connected.svg",
	script = "res://assets/icon_script.svg",
	script_indent = "res://assets/icon_script_indent.svg",
	zoom_in = "res://assets/icon_zoom_in.svg",
	zoom_out = "res://assets/icon_zoom_out.svg",
	open_in_editor = "res://assets/icon_open_in_editor.svg",
	node_signal_connected = "res://assets/icon_signal_scene_dock.svg",
}
var scene_main := "res://main.tscn"
```

### Creating a speech bubble 

#### The most basic bubble

The code to create a basic bubble is the following. It is located in a _build() function overriding the one defined in tour.gd. The bubbles' respective codes are following each other, separated by "complete_step()" functions : 

```
bubble_move_and_anchor(interface.canvas_item_editor, Bubble.At.CENTER) # Specifies the bubble's location in the editor
bubble_set_avatar_at(Bubble.AvatarAt.CENTER) # Specifies the avatar's location in the bubble
bubble_set_title("Let's add a marble") #Bubble's title
bubble_add_text(
	["We will now add a marble to the game.",]
)
complete_step() #Delete the bubble when the step is completed
```
To find other possible positions for the bubble, try to use Ctrl + Left Click to go through the source code, or let the editor's auto-completion offer the different values available.

##### Add a task in the checklist
To add a task to complete in order to advance in the tour, the easiest solution is to use on of the functions defined in tour.gd, using only a reference and a description. For instance : 
```
func bubble_add_task_press_button(button: Button, description := "") -> void:
func bubble_add_task_toggle_button(button: Button, is_toggled := true, description := "") -> void:
func bubble_add_task_select_nodes_by_path(node_paths: Array[String], description_override := "") -> void:

```
These functions are well-described and commented between lines 600 and 900 in tour.gd.

If you want to ask for a specific task, and no function mentioned above corresponds to your needs, you can simply use the `bubble_add_task` function.

This function, also defined in tour.gd, has 4 parameters, including an optional one : 
- a String for the task's name
- an integer for the progress value necessary to validate the task
- a Callable function returning a integer corresponding to the progress value
- (Optional) a Callable function called if an error is thrown during the task

Here is an example where we check that the CollisionShape3D node possesses the correct CollisionShape : 

```
bubble_add_task(
		("Add a SphereShape3D."),
		1,
		func task_open_start_scene(task: Task) -> int:
			var scene_root: Node = EditorInterface.get_edited_scene_root()
			var collisionShape : CollisionShape3D = scene_root.get_child(0)
			if collisionShape == null:
				return 0
			if (collisionShape.shape is SphereShape3D) : 
				return 1
			if (collisionShape.shape is CapsuleShape3D):
				return 1
			return 0 
	)
```

If you want to add multiple tasks to the same bubble, you simply need to call `bubble_add_task` multiple times.

### Getting a node's reference and preliminary information
An important fact to know in order to understand the functions used in the next parts is that the Godot Editor's interfaces are built as any other scene. Some nodes are instanciable GodotScript items like buttons, panels et containers. Other, though rare, are defined in C++ and thus cannot be instantiated the same way.
To access these nodes in the editor, we need to use the `interface` variable defined in tour.gd.
This variable is an EditorInterfaceAccess, defined in the `editor_interface_access.gd` script in the plugin's folder.
In this script, many variables containing references to the editor's nodes are defined. For instance, `spacial_editor` allows us to get the reference to the 3D scene viewer.

A lot of nodes are defined there, but not all. For example, to highlight the "Instantiate a child scene" button, we had to add it ourselves.

To add a variable containing a reference not defined in `editor_interface_access.gd`, we first need to declare it just like the others. To initialize it, we nee to get the reference from other nodes. We suggest using the Editor Tree plugin available in this project to see the editor's tree. Once we know the path of the element we want to retrieve, we can get its reference from more accessible nodes using `get_child(...)`calls.

To make things cleaner, we could add the button in the call to the `check_button_icons` function in `editor_interface_access.gd`, but it is not necessary. A notable fact : In order for the changes to be active (and the reference to be valid), we need to reload the project, either by using **Project -> Reload current project**, or by closing and reopening the editor.

### Highlighting elements
If you want to highlight elements within the editor, several functions are available and commented between the lines 1055 and 1228.
The ones we found most useful during the creation of this tour were : 
```
# Only the first parameter is necessary. The play_flash attribute can be interesting if we want to make the element blink, to make it even more visible
func highlight_controls(controls: Array[Control], play_flash := false) -> void #Takes a list of Control nodes in the editor.
func highlight_scene_nodes_by_name(names: Array[String], button_index := -1, do_center := true, play_flash := true) -> void #Takes a list of names of nodes in the editor. In case of duplicates, it is safer to use paths.
func highlight_scene_nodes_by_path(paths: Array[String], button_index := -1, do_center := true, play_flash := true) -> void #Takes a list of paths of nodes in the editor.

```

To highlight pieces of code, we can use the following function : 
```func highlight_code(start: int, end := 0, caret := 0, do_center := true, play_flash := false) -> void
```
It takes the starting and ending line (included).

NB : As for the tasks, if we want to highlight different parts of the code, we can call this function several times. However, if during the tour the user jumps lines, the wrong lines will be highlighted.

### Switching windows
Your tour might need to switch between code, 2D and 3D scenes. To change the editor's active window, simple functions are defined : 
```
func context_set_2d() -> void
func context_set_3d() ->void
func context_set_script() ->void
func context_set_game() ->void
```
### Adding mouse animations
We can alos add animations with a cursor to show where to click or how to move the mouse. Functions for animating the cursor are defined between the lines 1230 and 1360 in `tour.gd`.
We mostly used the following functions : 
```
func mouse_move_by_position(from: Vector2, to: Vector2) -> void #To move the cursor between two points. If we want to point an object, we can get its global_position attribute

func mouse_click(loops := 1) -> void #Animates a number of clicks equal to loops
```
We also needed to use the `mouse_move_by_callable` function, which allows us to move between positions calculated at runtime. For instance, to got from one node to another : 
```
mouse_move_by_callable(
	get_tree_item_center_by_path.bind(interface.scene_tree, ("Circuit")),
	get_tree_item_center_by_path.bind(interface.scene_tree, ("Circuit/Bille")),
)
```

# Translating your tour

Godot Tour supports multilingual translation by using the internationalisation system of Godot, based on gettext type files (.po, .mo). This section explains how to make your tour translatable, how to extract, translate and integrate strings of text into your project.

## Preparing the text to be translated

All the texts you want to translate must be wrapped in the `gtr()` function instead of being written plainly. This allows Godot to automatically detect them during the extraction.

```
bubble_add_text([gtr("We will now add a marble to the game.")])
bubble_set_title(gtr("Let's add a marble"))
```

If you forget to wrap a text in `gtr()`, it will not be included in the translation.

## Extracting translatable strings

* In the Godot Editor, go to Project -> Project settings -> Localisation -> POT generation (TAKE IT FROM HERE : NOT FINISHED)
* Dans l’éditeur Godot, ouvrez le menu Projet > Paramètres du projet > Localisation > Génération POT.

* Sélectionnez les fichiers à analyser (ceux de votre tutoriel notamment).

* Cliquez sur Générer POT : cela génère un fichier \".pot\", contenant toutes les chaînes passées dans gtr().

Ce fichier \".pot\" est un modèle de traduction. Il ne contient pas encore les traductions, mais liste tous les textes originaux à traduire.

## Créer et modifier un fichier \".po\"

Le fichier \".po\" est un fichier de traduction textuel basé sur le \".pot\". Il contient deux champs par chaîne :
```
msgid "Ajoutons une bille"
msgstr "Let's add a marble"
```
Vous pouvez créer ce fichier avec un éditeur spécialisé comme :

* Poedit (simple et visuel)

* n’importe quel éditeur de texte

Astuce : pour passer d’un .pot à un .po, vous pouvez simplement ouvrir le \".pot\" avec Poedit et sauvegarder une version \".po\".

## Qu’est-ce qu’un fichier \".mo\" ?

Le \".mo\" est la version compilée (binaire) d’un fichier \".po\", utilisée en exécution.

    .po : lisible par un humain

    .mo : rapide à charger par le moteur Godot

Pas besoin de le créer vous-même : lorsque vous ajoutez un fichier \".po\" dans Godot, il génère automatiquement un \".mo\" à l’intérieur du dossier.
Ajouter la traduction dans votre projet

* Placez votre fichier \".po\" dans le dossier locale/ à la racine de votre tour.

* Allez dans Projet > Paramètres du projet > Localisation > Traductions.

* Cliquez sur Ajouter... et sélectionnez votre fichier \".po\".

* Godot va automatiquement compiler un fichier \".mo\".

## Tester la traduction

Pour changer la langue utilisée dans le projet (utile pour les tests), utilisez le code suivant dans un script appelé au lancement du projet :

```
TranslationServer.set_locale("fr")
```
Évidemment changer la langue de l'éditeur marche aussi. Le tour sera dans la langue de l'éditeur en l'absence de commandes supplémentaires.