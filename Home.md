# JW-IN-1 INSTALLATION

Pour comprendre le projet, visiter le site web [jw-in-1.com](https://jw-in-1.com)

Welcome to the jw-in-1-src wiki! - ENGLISH Click [here](English).  

## voici la procedure d'installation francaise: 

### Machine neuve ou ancienne : demarrage sans mot de passe

* la machine se connectera toutes seule sans mot de passe,  il est donc important de prevoir de nettoyer un ancien pc de tout contenu et logiciel sensible et sur un nouveau pc de dedier ce pc a une utilisation de visualisation et consultation simple. 

Voici l'aide pour permettre que la machine demarre toute seule et se ferme toute seule juste en appuyant sur le bouton marche.

1. desintallation maximale de tout logiciel non necessaire ( ex:LENOVO 2020 : desinstallation MCAFEE / INTEL GRAPHIC/ SPOTIFY / SKYPE / WEBADVISER BY MACAFEE )
2.Aller>Panneau de contrôle (vue par (catégorie)) ou tapez '**netplwiz**' dans la recherche du menu windows.
3.Comptes d'utilisateur->Ajouter ou supprimer des comptes d'utilisateur
4.Ajouter un nouvel utilisateur local dans les paramètres du PC->ajouter quelqu'un d'autre à ce PC  
![](https://www.jw-in-1.com/images/github/github1.png)
5.Tapez le "Nom d'utilisateur"->laissez le champ du mot de passe vide ->Cliquez sur Suivant.
6.Compte local créé avec succès sans mot de passe.
7.Décochez l’option "**Users must enter a user name and password to use the computer**"  
![](https://www.jw-in-1.com/images/github/github2.png)
8.Déconnectez-vous de l'ordinateur et connectez-vous au nouveau compte local.

verifier que l'ordinateur demarre maintenant sans mot de passe. 

Il faut que a l'appui du bouton de marche ON/OFF et la fermeture du capot il s'eteigne : 

1. Aller dans Parametres>Systeme>Alimentation et mise en veille > Parametres d'alimentation supplementaires
2. Choisir le menu "l'action des boutons d'alimentation"
3. changer pour "Arreter"  Lorsque j'appuie sur le bouton de mise en veille MArche/arret" et "lorsque je referme le capot"  
![](https://www.jw-in-1.com/images/github/github3.jpeg)
4. Choisir le menu "Modifier les conditions de mise en veille de l'ordinateur"  
5. mettre les mises en veille sur jamais  
![](https://www.jw-in-1.com/images/github/github4.jpeg)
6. revenir dans "Panneau de configuration", Rechercher "Clavier", mettre les touches en "long"  
![](https://www.jw-in-1.com/images/github/github5.jpeg)

### Installation de jw-in-1

il suffit de telecharger le projet [jw-in-1](https://github.com/jw-in-1-Team/jw-in-1-src/archive/main.zip) et le dezipper par exemple sous C:\ 

il faudra rajouter le lancement de JW-IN-1 dans le startup de windows:
1.appuyez sur la **touche de logo Windows logo + R**, tapez **shell:startup**, puis sélectionnez OK. Cela ouvre le dossier de démarrage..
2. Copiez et collez le raccourci vers le nouveau fichier jw-in-1.bat (qui se trouve dans le nouveau dossier C:\jw-in-1-src)


### Pre-requis: installation des logiciels nécessaires
1. Vous pouvez installer le logo JW-IN-1 dans le compte local windows
2. Install [Python](https://www.python.org/downloads/windows/) avec l'option ”**ADD PATH / AJOUTER LE CHEMIN**” - pour windows 7 version 3.5 maximun 
3. Installer [VLC](https://www.videolan.org/vlc/download-windows.html) 
4. Installer Team-viewer ou une autre solution (si vous souhaitez controller ulterieurement ce ordinateur)
5. Verifier que le Microsoft [Edge](https://www.microsoft.com/fr-fr/edge) derniere version est installé.
6. INstaller [ZOOM](https://zoom.us/support/download)
7. creer un compte zoom et lancer une premiere connexion ZOOM avec ce compte pour initier le nom de connexion les activations cameras et micro par defaut et le zoom Personnel.
8. aller dans parametres de zoom et choisir les options suivantes: 
>* Mettre ne plein ecran
>* Video « retoucher mon apparence »
>* Ajuster pour des conditions de faible luminosite
>* RACCOURCI> naviguer choisir F11, puis _**deactiver**_.
>* RACCOURCI> passer a affichage hautparleur f9 ou "F", puis activer 
>* RACCOURCI> passera galerie F8 ou autres ou "G", puis activer
>* RACCOURCI>démarrer la video F1 ou "V", puis activer
>* RACCOURCI> Éteindre le son >F4 ou "M", puis activer
>* RACCOURCI>Lever / baisser la main >F6 ou "L", puis activer
>* RACCOURCI >FINIR LA REUNION >F12 ou "Q", puis activer
>* Puis TESTER 
9. revenir dans VLC et aller dans OUTILS>PREFERENCES>RACCOURCI >QUITTER> F12 ou "Q" mettre le meme raccourci que ZOOM pour quitter

### Votre Paramétrage

il y a deux fichiers : predefini qui peuvent doivent être parametrer: 

**[jw-in-1.txt](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1.txt) **qui paramétre la connexion ZOOM. Il faut donc:
1. Renseigner le login et mot de passe pour les differents zoom ( 0 Zoom personnel, 1 Zoom reunion, 2 Zoom predication .... )
2. Si vous mettez ce fichier sur google, renseigner le ID google 33 caracteres _"set FILEID --PUT-YOUR-OUWN-ID-GOOGLE"_, et le fichier google drive sera telechargé avant chaque lancement du calcul et donc la mise à jour se fait sans intervention sur l'ordinateur. 

**[jw-in-1-tv.txt](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-tv.txt) **qui paramétre le streaming JW.
1. Par defaut un planning est defini et vous pouvez le laisser comme cela, mais tous les horaires sont paramétrables.
2. Si vous mettez ce fichier sur google,renseigner le ID google 33 caracteres _"set FILEID --PUT-YOUR-OUWN-ID-GOOGLE"_, et le fichier google drive sera telechargé avant chaque lancement du calcul et donc la mise à jour se fait sans intervention sur l'ordinateur. 




## [[English Installation Process|English]]: 
For understand more the project, please visit the web site [jw-in-1.com](https://jw-in-1.com)