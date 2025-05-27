# Résumé 
Nous pouvons souhaiter utiliser git sur un casque méta quest 3. Comme nous n'avons pas trouvé d'outil capable de le faire simplement sur le store de méta nous allons devoir suivre une démarche un peu plus tortueuse.
Nous allons installer un terminal à l'aide de son apk sur lequel lancer nos commandes et installer git.

Le but de cette démarche est d'être possible intégralement sur un méta quest sans nécessiter d'ordinateur.

#Installation de termux à l'aide de son apk:
1. (Dans un browser sur le casque) Telecharger l'APK de termux (https://f-droid.org/fr/packages/com.termux/ ou https://play.google.com/store/apps/details?id=com.termux&hl=fr&pli=1 )
2. 

TroubleShooting : Si l'apk ne réagit pas dans le dossier download, 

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