While creating our logger to register users' actions, we were face with an issue : whenever we retrieved a "button pressed" signal and tried to display which button has been pressed, if the button has no assigned name, we only get its identifier. We would like to know to which button it corresponds, and better understand the Godot Editor structure in the process.

# Visualise the Editor's tree

As the Godot Editor is itself built using the Godot Engine, it is organized as a tree composed of nodes.
We want to see this tree, just like any other scene. We then created the first part of our plugin, which gives us a tab at the bottom of the editor, allowing us to see the editor's tree.

![image](https://github.com/user-attachments/assets/dc5b3e3b-2161-4710-a21c-95f3a4e6d180)

## Visibility of selected elements
Two functionalities have been added.
First, the _eyes_. They allow us to show or hide each element in the tree.
To avoid any risks to hide part of or all the editor by hiding the wrong element in the tree, a highlight feature has been added. It is inspired by the web inspector in a browser.

![image](https://github.com/user-attachments/assets/fb2cc4b5-9248-4413-ab18-84f1694b1b2d)

The selected element is highlighted in pink. It is a tab container, containing the file system.

## Inspector

We also added a useful functionality that was already available in the scene editor : when choosing a node in the scene, the inspector open on the right, giving us all the information on this node. We thought it would be useful to have the inspector for the editor's nodes as well.

![image](https://github.com/user-attachments/assets/c0ab760e-a226-40fb-af8a-7e37337b316a)

With that, we have all the data regarding our first button. We then find that the displayed text when hovered corresponds to the name of the keyboard shortcut resource bound to the button. We can now display a more precise name for this button in the logs.

## Node search

To make the search of a specific node in the editor easier, we added a search bar. Now if we try to display the name of node and only get its ID, for instance `@Button@7938`, we can search this node in the editor's tree by entering this ID in the search bar.

![image](https://github.com/user-attachments/assets/d1358c0b-0096-4007-81fe-42b54d9b809e)
