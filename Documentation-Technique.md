# Matériel/Logiciel nécessaire 
* Une manette PSMove
* Une chargeur PSMove
* Un câble Mini-USB
* Un ordinateur avec les permissions administrateurs
* Un écran
* Un clavier
* Une souris
* Une connexion à Internet
* Un ordinateur avec bluetooth (utiliser une clé blutooth dans le cas contraire)

***

# Installer Unity
Suivi le tuto ci-joint :

- Installer **UnityHub** a partir du [site web d'Unity](https://unity3d.com/fr/get-unity/download)*

- Activer la licence

- Installer l'editeur Unity 

     Depuis l'onglet **Installs**, cliquer sur **ADD** et installer la version _Unity 2020.3.7f1 (LTS)_


*https://unity3d.com/fr/get-unity/download

***

# Connecter le PSMove

Télécharger le fichier [PSMove API](https://github.com/thp/psmoveapi/releases/download/4.0.8/psmoveapi-4.0.8-windows-msvc2017-x64.zip)*

Télécharger le fichier [PSMove Service](https://github.com/psmoveservice/PSMoveService/releases/download/v0.9-alpha9.0.1/PSMoveService_0.9_alpha9.0.1.zip)**

***

## Appairer les manettes : 
1. Décompresser le fichier _psmoveapi-4.0.8-windows-msvc2017-x64.zip_
2. Se rendre dans le répertoire **lib** de _psmoveapi-4.0.8-windows-msvc2017-x64.zip_ et copier tout son contenu
3. Coller tout les fichiers dans le répertoire **bin** de _psmoveapi-4.0.8-windows-msvc2017-x64.zip_
4. Ouvrir l'invité de commande en _Administrateur_
5. Dans l'invité de commande, se déplacer jusque dans le répertoire **bin** de _psmoveapi-4.0.8-windows-msvc2017-x64_ (cd psmoveapi-4.0.8-windows-msvc2017-x64/bin)
6. Brancher le PSMove à l'ordinateur à l'aide d'un câble Mini-USB
7. Dans l'invité de commande, taper psmove.exe
8. Toujours dans l'invité de commande, taper psmove.exe pair
9. Après quelques secondes, débrancher le psmove 
10. Appuyer sur le bouton PlayStation de la manette afin de faire clignoter la LED rouge du PSMove
11. Dès que la LED s'éteint, cliquer à nouveau sur le bouton PlayStation
12. Après un certain temps, la LED va rester active, cela signifie que la manette est bien appairée à l'ordinateur
13. L'invité de commande et le câble ne sont plus d'aucune utilité

***

## Tester les manettes 
1. Décompresser le fichier _PSMoveService_0.9_alpha9.0.1.zip_
2. Se rendre dans le répertoire bin de _PSMoveService_0.9_alpha9.0.1_
3. Executer **PSMoveServiceAdmin.exe**
4. Executer **PSMoveConfigTool**
5. Dans la fenêtre qui vient d'apparaitre, cliquer sur Connect
6. Pour tester le fonctionnement de la manette, cliquer sur Controller Settings. Si la manette n'apparait pas, redémarrer l'ordinateur et réessayer. Si elle n'apparait toujours pas, rendez-vous dans les paramètres bluetooth, supprimez le périphérique _Motion Controller_ puis recommencer l'étape d'appairage des manettes.
7. Cliquer sur Controller Tests
8. Vous pourrez ensuite tester les différents capteurs de la manette

Si tout fonctionne bien, la partie suivante peut commencer

*https://github.com/thp/psmoveapi/releases/download/4.0.8/psmoveapi-4.0.8-windows-msvc2017-x64.zip

**https://github.com/psmoveservice/PSMoveService/releases/download/v0.9-alpha9.0.1/PSMoveService_0.9_alpha9.0.1.zip

***

# Orientation du sabre sur Unity

Après avoir connecté la manette et vérifié que tout fonctionne correctement, la partie sur le déplacement du sabre peut commencer

## Création du projet

1. Lancer Unity Hub
2. Créer un nouveau projet 3D en utilisant la version d'Unity précédemment installé

## Création de la scene 

Une fois dans l'éditeur **Unity**, on y trouve beaucoup d'onglet et de fenêtre permettant d'agir sur le _jeu_. Dans ce tutoriel, nous n'allons pas en utiliser beaucoup mais retenez l'emplacement et l'utilité des onglets suivant : 
* _Scene_ : Sûrement le premier onglet que vous avez remarqué, il se trouve au **centre** de l'éditeur, ce dernier permet d'agir en 3D sur tout les objets contenu dans le jeu.
* _Hierarchy_ : Il se trouve sur la **gauche** de l'éditeur, il permet notamment de gérer tout ce qui se trouve dans la Scene
* _Inspector_ : Il se trouve sur la **droite** de l'éditeur. Par défaut il est vide, mais dès lors qu'un objet est sélectionné, il affiche tout un tas d'information le concernant.
* _Project_ : Il se trouve en **bas** de l'éditeur. Il est utilisé pour gérer les fichiers liés au projet et son arborescence

Maintenant que tout est clair, les élements de la scene qu'on va utiliser peuvent être posés.

1. Dans Hierarchy, sélectionez Main Camera, et dans l'inspecteur, modifier sa position et sa rotation à 0.
2. De nouveau dans la Hierarchy , appuyez sur clique droit  puis nouveau 3D Object et sélectionnez le cube.
3. Placé le devant la camera de manière à qu'il soit pleinement visible par celle-ci.
4. Retournez dans la Hierarchy et sélectionnez le cube.
5. Un onglet Inspector. Appuyez sur **Add Component**.
6. Sélectionnez ensuite le Component **New Script**.
7. Nommez le PSMove.
8. Copiez ensuite le code du fichier suivant : 

9. 

# Implémentation des sabres du sabre sur Unity

prendre les sabres dans l'asset, remplacer les anciens "sabre"

# Implémentation des joueur

prndre le personnage depuis lasset, mettre les deux personnage face a facem, mettre leur "main" sur le sabre

# Passer la camera en 3eme personne

faire un personnage transparent, définir ce que doit voir la camera

# Utiliser le jeu sur deux fenêtres distincte 

spliter les camera, creer les deux fenetres

# Implémentation des collisions

mettre une hitbox autour des sabres et des joueur

# Implémentation de l'hud

creer un hud dynamique contenant energie, temps , point

# Implémentation du système de point

incrementation des points lorsque le sabre traverse un joueur

# Implémentation de l'Energie

enrgie baisse lors de lattaque, augmente passivement

# Implémentation du timer

affiche le temps restant de la partie

# Implémentation de la parade

rendre le sabre fixe, lors de la collision avec un autre sabre lautre jouer perd toutes son enrgie

# Afficher des FX

mettre des fx sur le sabre pendant la parade, une trainée sur les mouvements, 

# Utiliser les cameras

recuperer les  valeurs de la camera, les implementer sur unity, reduire les actions

# Déplacer les joueur lors de l'attaque

faire que les deux joueur reste a la meme distance toutes en les faisant se tourner autour d'un axe définit par l'angle du coup

# Création de la Map

implemnter une one de combat ainsi qu'un decor externe

# Création du menu

creer un menu qui apparit lorsque quon execute le jeu, continet bouton jouer, quitter, parametres(son)

# Implémenter expression facial

creer differente expression facial et  les appliquer au joueur, les rndre dynamique ssuivant la situation





