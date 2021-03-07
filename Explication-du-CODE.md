# [jw-in-1.bat](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1.bat)

ce fichier est le boot du programme et va effectuer plusieurs choses: 
1. il teste si une connexion internet est disponible, sinon il va lancer la lecture des vidéos du répertoire C:\jw-in-1-DOWNLOAD variable de [jw-in-1-tv.txt](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-tv.txt)  _set LocalFolder ..\jw-in-1-DOWNLOAD_ *sinon....*
2. il va mettre à jour les 2 fichiers des variables jw-in-1.txt et jw-in-1-tv.txt depuis Google Drive
3. il va mettre à jour tous les fichiers bat, cmd et python si une version existe plus récente.
4. il va montrer un menu généré par [jw-in-1-menu.cmd](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-menu.cmd)
5. ensuite, il va lancer ZOOM, VLC [jw-in-1-tv.cmd](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-tv.cmd), EDGE [jw-in-1-msedge.cmd](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-msedge.cmd) suivant les calculs ou le choix de la personne. 

# [jw-in-1-calcul.cmd](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-calcul.cmd)
Ce fichier est le cœur du programme, il va calculer en fonction de la date, jour de la semaine, heure s'il y a un ZOOM Meeting, un programme du disque dur, ou quel streaming vidéo de jw.org à montrer

# [jw-in-1-variable.cmd](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-variable.cmd)
Ce fichier lit les 2 fichiers variable jw-in-1.txt et jw-in-1-tv.txt et initialise les variables qui seront utilisés par jw-in-1-calcul.cmd

# [jw-in-1-tv.cmd](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-tv.cmd)
Ce fichier va lancer le programme [jwb-index](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-scripts-master/jwb-index) qui va créer la liste des videos du site JW qui pourra être lu par VLC. Ce fichier python jwb-index vient d'un autre developpeur [allejok96](https://github.com/allejok96/jw-scripts) qui nous a soutenu. merci encore

