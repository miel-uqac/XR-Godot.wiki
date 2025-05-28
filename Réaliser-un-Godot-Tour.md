# Installer Godot Tour

Godot Tour est un add-on qui permet de créer des tutoriels ou guides sur l'éditeur Godot. Cette page a pour but de vous donner des indications claires sur son installation sur votre projet.

## Récupérer les fichiers

Vous pouvez récupérer les fichiers à partir du projet GitHub suivant : [Godot Tours: 101 - The Godot Editor](https://github.com/gdquest-demos/godot-tours-101-the-godot-editor). Il s'agit d'un projet réalisé par Nathan Lovato pour présenter l'éditeur Godot à travers un exemple de jeu 2D.
Après avoir téléchargé le zip, vous pouvez soit importer le projet dans Godot ce que je conseille pour voir de quoi le plugin est capable, soit décompresser le zip afin d'avoir un accès direct aux fichiers qui nous intéressent.

## Transférer les fichiers

Copier-coller dans votre projet les dossiers addons, assets et tours, et le fichier _godot_tours.tres_. Aller ensuite dans Projet>Paramètres du projet...>Extensions pour activer Godot Tour. Pour finir, rechargez le projet afin d'avoir accès au tour.

# Adapter à votre projet

Comme vous avez pu le remarquer, vous avez ramené le guide avec ses dépendances et donc c'est à vous d'adapter certains fichiers pour que ce guide devienne le vôtre. Nous allons procéder par étape en identifiant quels sont les fichiers à modifier afin d'arriver à notre fin.

## La fenêtre d'intro
![image](https://github.com/user-attachments/assets/dc9bd7b9-39dd-4513-b640-83687135f31b)

Nous allons modifier le nom du guide que vous voulez créer. Vous pouvez aussi le rendre inaccessible.
Ouvrez le fichier _godot_tours.tres_ avec l'éditeur de votre choix.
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