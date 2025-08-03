# Summary
It can be useful to be able to use git in a Meta Quest 3 headset. As there does not seem to be any tool available on the meta store to do so, we must follow a rather complex process.
We will install a terminal using an apk, from which we will be able to install git.

The goal of this process is to be doable in the Meta Quest headset without using a computer.

# Installing termux using an apk
Download the termux apk (https://f-droid.org/fr/packages/com.termux/ ou https://play.google.com/store/apps/details?id=com.termux&hl=fr&pli=1 )

# Installing git using termux
Once termux has been installed, go to the `library`. Termux should appear in the `unknown source` category. You can open it from there.


We then followed this guide : https://www.geeksforgeeks.org/how-to-install-git-on-termux/ . To put it shortly :

1. Update termux : 
```  
apt update && apt upgrade
```
2. Install git and ssh : 
```
apt install git openssh
```

# Sign in to github

Now that we have a more traditional terminal, github can be used. We can generate an ssh key : 
```
ssh-keygen -t rsa -C "YOUR_EMAIL_ADDRESS"
```
And adding it to our github account.


# Accessing the project in Godot
The easiest way to make a cloned project accessible in Godot is to clone it in the `document` folder (in termux do ```cd ../home/storage/document```)