
# Ajout du clic-droit en VR dans Godot

L’usage du clic-droit est très pratique sous Godot, notamment pour :

- Copier/coller du texte
- Supprimer des nœuds
- Accéder aux menus contextuels
- Sauvegarder rapidement des fichiers

Or, après avoir testé l’ensemble des contrôles en VR, **aucun ne correspond à un clic-droit**, ce qui est bien dommage.


## Liste des contrôles détectés en VR

On peut voir comment Godot interprète les contrôles VR de deux manières :


### 1. Édition de contrôles

Dans `Projet → Paramètres du projet → Contrôles`, on peut créer des événements personnalisés.

Grâce à l’option **“Détecter l’input”**, on peut tester ce que Godot capte depuis les manettes VR.

![image](https://github.com/user-attachments/assets/26e95353-5fd4-4fcf-b50f-cc62221354ad)

**Résultats des tests :**

- Joysticks Gauche/Droite/Haut/Bas → Bind sur Molette Gauche/Droite/Haut/Bas
- Boutons A / X / Gâchettes hautes / Pincement de doigts → Bind sur Bouton souris gauche 
- Boutons B / Y → Bind sur `KEY_BACK` *(non localisable facilement au clavier)*
- Gâchettes basses → **Aucune détection**

### 2. Utilisation de `print(event)`

Créer un plugin avec une fonction `_input()` permet de voir les événements entrants :

```gdscript
func _input(event):
    print(event)
```

Cependant, en VR, déplacer les mains déclenche en permanence des `InputEventMouseMotion`, ce qui **sature la console**.

Pour filtrer cela :

```gdscript
func _input(event):
    if not event is InputEventMouseMotion:
        print(event)
```

![image](https://github.com/user-attachments/assets/3ecd49a8-1008-4c73-aa56-106f15a87158)


On remarque que :

- Un simple "clic" déclenche :
  - `InputEventMouseButton`
  - `InputEventScreenTouch`
  - Puis un `InputEventScreenDrag`
- Le **double clic fonctionne**
- Il est difficile de faire un clic long sans bouger


## Rebind de la touche `KEY_BACK` en clic-droit

Comme la touche **Back** (B/Y) n’a pas d’usage spécifique dans l’éditeur, on peut s’en servir pour simuler un clic-droit.

Voici un exemple de plugin :

```gdscript
@tool
extends EditorPlugin

func _input(event):
    if event is InputEventKey and event.keycode == KEY_BACK:
        var mouse_pos = get_viewport().get_mouse_position()

        var right_click_event := InputEventMouseButton.new()
        right_click_event.position = mouse_pos
        right_click_event.global_position = mouse_pos
        right_click_event.button_index = MOUSE_BUTTON_RIGHT
        right_click_event.pressed = event.pressed
        right_click_event.double_click = false
        right_click_event.button_mask = MOUSE_BUTTON_MASK_RIGHT

        get_viewport().push_input(right_click_event)
```

### Résultat

Le clic-droit est maintenant disponible en VR via les boutons B/Y :

![image](https://github.com/user-attachments/assets/cc3dc483-3690-4eb9-81a8-064f76230cff)
