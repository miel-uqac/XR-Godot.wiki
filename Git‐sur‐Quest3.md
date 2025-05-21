# Résumé 
Nous pouvons souhaiter utiliser git sur un casque méta quest 3. Comme nous n'avons pas trouvé d'outil capable de le faire simplement sur le store de méta nous allons devoir suivre une démarche un peu plus tortueuse.
Dans un premier temps nous allons installer mobile VR station pour nous permettre d'installer des application android à l'aide de leurs APK
Cela nous permettra d'installer un terminal sur lequel lancer nos commandes et installer git.

Le but de cette démarche est d'être possible intégralement sur un méta quest sans nécessiter d'ordinateur.

#Installation et configuration de Mobile VR Station
Mobile VR Station est une application disponible sur le store méta, il suffit de la telecharger. (https://www.meta.com/fr-ca/experiences/mobile-vr-station/3887008398005125/)
Une fois l'application télécharger au lancement il faut donner les authorisations en écritures.
Une fois cela fait nous sommes dans l'application on peut voir une liste de fichiers (si les fichiers ne sont pas visible et qu'il y a seulement un badeau au sommet il faut sélectionner Content browser)
1. Il faut descendre jusqu'à celui indiqué "Configuration Wizard"
2. Selectioner "Show All Options" 
3. Dedans nous allons aller dans le ficheir "Configure Manage All Files" 
4. Executer "Enable Manage All Files"
Normalement un pop-up s'ouvre et permet de donner les authorisations.

#Installation de termux à l'aide de Mobile VR Station:
1. (Dans un browser sur le casque) Telecharger l'APK de termux (https://f-droid.org/fr/packages/com.termux/ ou https://play.google.com/store/apps/details?id=com.termux&hl=fr&pli=1 )
2. Ouvrir Mobile VR Station et suivre le chemin : Configuration Wizard > Show All Option > Configure scoped storage > Configure scoped storage  et executer Step 1 Request access
3. Normalement une pop-up devrais être ouverte et contenir un explorateur de fichier, Aller dans downloads
4. Normalement l'apk que nous avons téléchargée devrait être visible, si ce n'est pas le cas aller voir la section Troubleshooting plus bas.
5. Normalement à droite du nom de fichier devrait se trouver une icone avec quatre flèche aux coins. Il faut cliquer dessus et l'installation devrait se faire. (cliquer sur le nom du fichier n'a aucun effet)

TroubleShooting : Si l'apk n'est pas visible dans le dossier download, dans un premier temps on peut vérifier que l'apk est bel est bien dans le fichier download grace à l'explorateur de fichier du casque.

Si l'apk est bien dans le fichier c'est probablement que Mobile VR Station le cache par défaut. Pour le rendre visible :
1. Lancer Mobile VR Station
2. Si l'application s'ouver avec le Content Browser le fermer en cliquat sur la croix rouge
3. Dans le bandeau choisir User Profile (l'icon avec les deux silouhettes relières par une flêche)
4. Suivre le chemin Default(edit the active profile) > Advanced (Edit this profile's option) > File Access
5. Vérifier que Show unknown File est activé
6. Avant de quitter ne pas oublier de sauvegarder dans le fichier Profile.

Pour voir un exemple d'installation d'apk par le créateur de Mobile VR Station: https://www.youtube.com/watch?v=c5Hym9vAJ6M 

#Installation de Git sur termux :
Une fois termux installé le reste se fait plus simplement.
Pour lancer termux aller dans library et termux devrais apparaitre dans la catégorie unkown source


J'ai suivi ce tutoriel : https://www.geeksforgeeks.org/how-to-install-git-on-termux/ mais en résumé :

1. Mettre à jour termux 
apt update && apt upgrade
2. Installer git et ssh 
apt install git openssh

#Se connecter à GitHub :
Maintenant on a l'équivalent d'un terminal plus standard, github devrait pouvoir être utilisé. Si on veut utiliser ssh on peut générer une clef ssh avec :
ssh-keygen -t rsa -C "YOUR_EMAIL_ADDRESS"
Et l'inscrire à notre compte Github


#Accéder au projet sur godot. La manière la plus simple que j'ai trouvé pour rendre un projet cloné accessible par godot est de cloner le projet dans le dossier document 
(pour y accéder sur termux on peut faire "cd ../home/storage/document)