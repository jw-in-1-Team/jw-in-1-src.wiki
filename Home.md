# JW-IN-1 INSTALLATION

Pour comprendre le projet, visiter le site web [jw-in-1.com](https://jw-in-1.com)

Welcome to the jw-in-1-src wiki! - ENGLISH Click [here](https://github.com/jw-in-1-Team/jw-in-1-src/wiki/JW-IN-1-INSTALLATION).  

## voici la procédure d'installation en français : 

### Sur une machine neuve ou ancienne : démarrage sans mot de passe

* lla machine se connectera toute seule sans mot de passe. Il est donc important de prévoir de nettoyer votre ancien pc de tout contenu et logiciel sensible ou sur votre nouveau pc, de dédier celui-ci a une utilisation de visualisation et consultation simple pour JW, sans données sensibles.  

Voici l'aide pour permettre que la machine démarre toute seule et se ferme toute seule juste en appuyant sur le bouton marche.

1. Désinstallation maximale de tout logiciel non nécessaire (ex:LENOVO 2020 : désinstallation MCAFEE / INTEL GRAPHIC/ SPOTIFY / SKYPE / WEBADVISER BY MACAFEE)

2. Allez dans >Panneau de contrôle (vue par « catégorie ») ou tapez '**netplwiz**' dans la recherche du menu Windows.

3. Dans le Compte d'utilisateur, ajoutez ou supprimez les comptes d'utilisateur

4. Ajoutez un nouvel utilisateur local dans les paramètres du PC-> ajouter quelqu'un d'autre à ce PC  
  
![](https://www.jw-in-1.com/images/github/github1.png)

5. Tapez le "Nom d'utilisateur" -> laissez le champ du mot de passe vide -> Cliquez sur Suivant.

6. Compte local créé avec succès sans mot de passe.

7. Décochez l’option "**Users must enter a user name and password to use the computer**"   

![](https://www.jw-in-1.com/images/github/github2.png)

8. Déconnectez-vous de l'ordinateur et connectez-vous au nouveau compte local et vérifiez que l'ordinateur démarre maintenant sans mot de passe. 

Pour que l’ordinateur s’éteigne juste en appuyant sur le bouton de marche ON/OFF ou que l'ordinateur portable s'éteigne à la fermeture du capot vous devez paramétrer Windows comme ci-dessous : 

1. Allez dans Paramètres>Système>Alimentation et mise en veille > Paramétrés d'alimentation supplémentaires

2. Choisir le menu "l'action des boutons d'alimentation"

3. Changez pour "Arrêter" lorsque j'appuie sur le bouton de mise en veille "Marche/Arrêt" et "lorsque je referme le capot"
  
![](https://www.jw-in-1.com/images/github/github3.jpeg)

4. Choisir le menu "Modifier les conditions de mise en veille de l'ordinateur"  

5. Mettre les mises en veille sur jamais  

![](https://www.jw-in-1.com/images/github/github4.jpeg)

6. Revenir dans "Panneau de configuration", eecherchez "Clavier", mettre les touches en "long" (Nos compagnons âgés ont l'habitude d'appuyer longuement sur les touches ce qui peut provoquer des problèmes lors de l'utilisation du clavier.)    

![](https://www.jw-in-1.com/images/github/github5.jpeg)

### Installation de JW-IN-1 

Il suffit de télécharger le projet [jw-in-1](https://github.com/jw-in-1-Team/jw-in-1-src/archive/main.zip) et le dézipper par exemple sous C:\ 

Pour lancer JW-IN-1 au démarrage, il faut rajouter le lancement de JW-IN-1 dans le dossier de démarrage de Windows:

1. Appuyez sur la **touche de logo Windows logo + R**, tapez **shell:startup**, puis sélectionnez OK. Cela ouvre le dossier de démarrage.

2. Copiez et collez le raccourci du fichier jw-in-1.bat (qui se trouve dans le nouveau dossier C:\jw-in-1-src), dans les proprietes activez le démarrage plein ecran et une police de 28 à 36 suivant la taille de votre ordinateur pour avoir un menu de grande taille. 


### Prérequis : installation des logiciels nécessaires

1. Si vous souhaitez, vous pouvez installer le logo JW-IN-1 dans le compte local Windows

2. Installez [Python](https://www.python.org/downloads/windows/) avec l'option ”**ADD PATH / AJOUTER LE CHEMIN**” - pour windows 7 version 3.5 maximun 

3. Installez [VLC](https://www.videolan.org/vlc/download-windows.html) 

4. Installez [AnyDesk](https://anydesk.com) ( P.S: nous avons eu des problémes de limitations avec TEAMVIEWER, nous ne le recommandons pas)  ou une autre solution (si vous souhaitez contrôler ultérieurement cet ordinateur)

5. Vérifiez que Microsoft [Edge](https://www.microsoft.com/fr-fr/edge) est la dernière version installé.

6. Installez [ZOOM](https://zoom.us/support/download)

7. Créez un compte ZOOM et lancez une première connexion ZOOM avec ce compte pour initialiser le nom de connexion, l'activation caméra et micro par défaut et le ZOOM Personnel. 

8. Allez dans les paramètres de ZOOM et choisir les options suivantes :
 
>* Mettre ne plein écran
>* Vidéo « retoucher mon apparence »
>* Ajuster pour des conditions de faible luminosité
>* RACCOURCI> naviguer choisir F11, puis _**désactiver**_.
>* RACCOURCI> passer à affichage hautparleur f9 ou "F", puis activer 
>* RACCOURCI> passer à galerie F8 ou autres ou "G", puis activer
>* RACCOURCI> démarrer la vidéo F1 ou "V", puis activer
>* RACCOURCI> Éteindre le son >F4 ou "M", puis activer
>* RACCOURCI> Lever / baisser la main >F6 ou "L", puis activer
>* RACCOURCI> FINIR LA RÉUNION >F12 ou "Q", puis activer
>* Puis TESTER 

9. Revenir dans VLC et allez dans OUTILS>PREFERENCES>RACCOURCI >QUITTER> F12 ou "Q" mettre le même raccourci que ZOOM pour quitter

### Votre Paramétrage

il y a deux fichiers : prédéfini qui doivent être paramétrer: 

**[jw-in-1.txt](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1.txt) ** qui paramètre la connexion ZOOM. Il faut donc:

1. Renseignez le login et mot de passe pour les différents zoom ( 0 Zoom personnel, 1 Zoom réunion, 2 Zoom prédication .... )

2. Si vous mettez ce fichier sur Google Drive, renseignez le ID google 33 caractères _"set FILEID --PUT-YOUR-OUWN-ID-GOOGLE"_, et le fichier Google Drive sera téléchargé avant chaque lancement du calcul et donc la mise à jour se fait sans intervention sur l'ordinateur. 

**[jw-in-1-tv.txt](https://github.com/jw-in-1-Team/jw-in-1-src/blob/main/jw-in-1-tv.txt) ** qui paramètre le streaming JW.

1. Par défaut un planning est défini et vous pouvez le laisser comme cela, mais tous les horaires sont paramétrables.

2. Si vous mettez ce fichier sur Google Drive, renseigner le ID google 33 caracteres _"set FILEID --PUT-YOUR-OUWN-ID-GOOGLE"_, et le fichier Google Drive sera téléchargé avant chaque lancement du calcul et donc la mise à jour se fait sans intervention sur l'ordinateur. 

## VIDEO d'AIDE

* [voir la video pour le parametrage en détail](https://youtu.be/edWRcQ2AB7c)
* [video pour le parametrage d'une assemblée JW STUDIO STREAM](https://youtu.be/V_gXDwUMX4A)

For understand more the project, please visit the web site [jw-in-1.com](https://jw-in-1.com)