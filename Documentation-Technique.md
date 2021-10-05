# 1. Matériel/Logiciel nécessaire 
* Une camera PS Eye
* Une manette PSMove
* Une chargeur PSMove
* Un câble Mini-USB
* Un ordinateur 
  * avec les permissions administrateurs
  * avec bluetooth (utiliser une clé blutooth dans le cas contraire)
* Un écran
* Un clavier
* Une souris
* Une connexion à Internet
* Asset
  * POLYGON Samurai
  * Stickman Customisation
  * Particle FX

***

# 2. Installation de l'environnement 
## 2.1 Installation d'Unity

Installation d'UnityHub à partir du [site web d'Unity](https://unity3d.com/fr/get-unity/download)*

Une fois UnityHub installé, se rendre dans _Installs_ puis installer la version _Unity 2020.3.7f1 (LTS)_

Si la version d'apparaît pas, il est possible de la télécharger depuis les [archives d'Unity](https://unity3d.com/get-unity/download/archive)** puis de l'ajouter manuellement


*https://unity3d.com/fr/get-unity/download

**https://unity3d.com/get-unity/download/archive

## 2.2 Récupération du projet

Afin de récupérer le projet depuis GitHub, il suffit d'installer GitHub Desktop à [cette adresse](https://desktop.github.com/)**

Ensuite il suffit de cloner le Repository sur l'ordinateur, par défaut, le projet va apparaitre dans _C:\Users\Document\GitHub_

## 2.3 Lancement du projet

Dans UnityHub, se rendre dans _Project_ puis cliquer sur Add

Importer le projet Unity récupérer plus tôt sur GitHub


*https://desktop.github.com/


# 3. Implémentation des PS Move
Pour connecter les manettes à votre poste, suivez la procédure du chapitre [Connecter le PS Move](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel#connecter-le-psmove)* dans le **Tutoriel**.

## 3.1 Orientation d'un PS Move dans Unity
Pour pouvoir utiliser les valeurs renvoyé par le gyroscope du ps move sur Unity vous devez utiliser le code du script [PSMove.cs](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/PSMove.cs)* Celui-ci récupère les valeurs du PS Move via des fonctions de l'API [PSMoveAPI](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveAPI.zip)**.

_Vous retrouverez plus d'information dans le **Tutoriel** au chapitre [Orientation d'un objet](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel#orientation-dun-objet)_***.

*https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/PSMove.cs

**https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveAPI.zip

***https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel#orientation-dun-objet

### 3.1.1 Implémentation des sabres sur Unity
Vous pouvez retrouver le sabres (SM_Wep_Odachi_01) utilisé dans le jeu dans l'asset **POLYGON Samurai**.

*https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel#connecter-le-psmove
# 4. Implémentation de la PS Eye
Afin de tracker la position du PSMove dans l'espace, il est nécessaire d'utiliser une caméra permettant de suivre la boule lumineuse de la manette

Pour permettre à un simple cube sur Unity de suivre le déplacement physique de la manette, il va falloir installer et configurer tout un tas de petit logiciel permettant d'y arriver

## 4.1 Installation des drivers et test de fonctionnement

Avant toute chose, il va falloir installer les drivers permettant à Windows de reconnaitre la caméra comme un périphérique utilisable, pour cela, il vous faudra installer le logiciel Zadig disponible [ici](https://github.com/pbatard/libwdi/releases/download/b755/zadig-2.6.exe)*

Une fois le logiciel télécharger vous pouvez l'exécuter et tomberez sur une fenêtre semblable à celle-ci 

![ZadigBasic](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/Zadig1.png?token=AQXDT5GA3TQ2OWJVC322CLDBMUZE6)

Si comme moi rien ne s'affiche dans la liste déroulante, ouvrez l'onglet Options et cliquez sur List All Devices : 

![All Devices Menu](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/ZadigAllDevice.png?token=AQXDT5CPHNXP43O6VIXRIOTBMUZGM)

Si votre caméra est branchée, vous devriez voire apparaître deux lignes ressemblant à ca : 

![Interface 0](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/ZadigCameraList.png?token=AQXDT5HUR3LZO4VOBD2JXFTBMUZHW)
![Interface 1](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/ZadigCameraList2.png?token=AQXDT5FSAKJEYICP7GNPQGLBMUZJI)

Cliquer sur une des deux puis remplacez son driver actuel par "libusb-win32", si le driver n'apparait pas, essayez de redémarrer l'ordinateur et de rebrancher la caméra

![Replace Drivers](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/ZadigReplace.png?token=AQXDT5DNNFWYKCN2WT3ZQGLBMUZ2M)

Une fois cela fait, effectuer la même manipulation avec le deuxième périphérique

### 4.1.1 Test de fonctionnement

Afin de tester si la caméra à été correctement installé, il est nécessaire d'utiliser un logiciel nommé "PSMoveService". Le tutoriel d'installation de se logiciel est disponible au début de [cette page](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel), dans la section "Connecter le PSMove", télécharger le fichier PSMove Service puis suivez le chapitre de "Tester les manettes" jusqu'à l'étape 5: 

Une fois sur une fenêtre semblable à ceci, cliquer sur "Tracker Settings"

![ConfigToolMenu](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/PSMoveMenu.png?token=AQXDT5HSPFVJMNMU73KM6RTBMU3EK)

Puis sur "Test Video Feed"

![TrackerSettings](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/PSMoveTrackerMenu.png?token=AQXDT5HX3N4OWNP2RSCVTQDBMU3GI)

Si tout c'est bien passé, vous devriez voir la vision de la caméra en temps réel

## 4.2 Récupération de la position de la manette

Maintenant que la caméra est correctement configuré, nous pouvons commencer le tracking des manettes

Avant toute choses, il vous faudra télécharger les fichiers suivants : 

[FreePIE](https://freepie.software.informer.com/download/?caef5f3)**

[PSMoveFreepieBridge](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveFreepieBridge.zip)***

1. Exécuter freepie.1.8.659.0.msi
2. Une fois FreePie installé laissez l'éditeur vide en arrière plan
3. Décompressez "PSMoveFreepieBridge.zip"
4. Exécutez PSMoveFreepieBridge.exe
5. Répondez au question dans l'ordre suivant

- 2 	(Which device type do you want to track)
	
- 1 	(How many controllers do you want to track (1-4)? Note that more than 1 disables raw sensor data access and 4 disables button access)
	
- 0 	(Enter the ID of the device you wish to use)
	
- n 	(Do you want to use a custom bulb color for this controller (y/n))
	
- -1 	(For virtual controllers, which axis corresponds to the trigger (-1 for default))

Après ça si tout c'est bien passé, la manette c'est allumé 

Pour vérifier que la manette est trackée, retourner dans "Test Video Feed" comme fait précédemment

Un passant la manette devant la caméra, un rond rouge et un carré blanc devrait apparaitre sur la boule colorée indiquant que la caméra est en train de tracker la position de la manette

Avant la suite, vérifier que dans le répertoire Document se trouve un fichier "sample.json" et "data.json"

Maintenant que la manette est trackée, vous pouvez retourner sur l'éditeur FreePIE

Dans le fichier précédemment décompressé se trouve un script python, vous pouvez l'ouvrir dans FreePIE l'exécuter

### 4.2.1 Déplacement d'un objet sur Unity

Placer un objet dans votre scène Unity puis appliquez-y le script [suivant](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/Tracker_1.cs)****

Les valeurs/variables peuvent être modifié pour correspondre au besoin du jeu, ici, pour une distance d'environ 3m50 avec la manette et un décalage d'1 mètre environ (certaine valeur doivent être modifier dans l'éditeur directement et non dans le script)

Si tout est bon, au lancement du jeu, l'objet devrait récupérer la position de la manette dans l'espace, à noter que la position de l'objet, de la camera en jeu où des valeurs devront être modifiés pour correspondre correctement à ce qu'on souhaite.

*https://github.com/pbatard/libwdi/releases/download/b755/zadig-2.6.exe

**https://freepie.software.informer.com/download/?caef5f3

***https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveFreepieBridge.zip

****https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/Tracker_1.cs

# 5. Liaison a la base de données
Le code de ce fichier permet de récupérer dans la base de données le nom et la couleur du joueur à partir de l'ID. 

A la fin de la partie, les résultats sont envoyés dans la base de donnés grâce a ce script : 

# 6. Collision

Appliquer des composants "capsule collider" aux sabres et aux personnages.

## 6.1 Collision entre un sabre et un joueur

Incrémenter les points lorsqu'un sabre rentre en collision avec son adversaire grâce à ce script : 

Lorsqu'un sabre entre en collision avec son adversaire, il va lancer un script qui, suivant la direction du coup, va faire déplacer les deux joueurs.

_Exemple : Si il opère une attaque par le flanc droit, les deux joueurs se déplaceront sur leur droite._

Pour faire ceci nous créons via le script `CollisionPlayer.cs` deux hitbox sur les côtés des joueurs.

![Visualisation des Hitbox créées par le script](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/TypeColision.jpg)

Lorsque le sabre entre dans le collider du joueur, le script va vérifier si l'un des côtés est touchés, il déplacera les joueurs en fonction du coup. Si aucun des deux côtés n'a été touché alors l'adversaire reculera et nous avancerons.

_les valeurs de déplacement sont aléatoires (l'angle de rotation, la vitesse de déplacement, etc...)_

## 6.2 Collision Arène

Lorsqu'un joueur sort de l'arène de combat, il rentre en contact avec un 'trigger' entourant la zone. Alors, le script `CollisionArene.cs` permettant de les téléporter au centre est exécuté.

# 7. Animations des personnages
![](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/Animator.png)

* NormalWalk : déplacement avant
* MoveBack : déplacement arrière
* SlideWalkRight : déplacement latérale droit
* SlideWalkLeft : déplacement latérale gauche
* Death : animation de mort du joueur
* HeadHit : animation de douleur.
* Idle : animation de base du joueur quand rien ne se passe (légère respiration)

Chaque animation est déclenché via un booléen.
Exemple : `isSlideWalkRight`.

## 7.1 Déplacement
Durant une partie, les joueurs se déplace sur l'arène. Pour dynamiser le gameplay nous avons utilisé des animations de déplacements de [Mixamo](https://www.mixamo.com/). Nous utilisons quatre animations pour les déplacements :  avant, arrière, gauche et droite. Elles sont activés et désactivés par les booléens énoncés plutôt, via le script `AttackMouvement`. On y retrouve la fonction `DisableAnimation()` qui désactive toutes les animations de déplacements et `SetAnimation()` qui active les animations des deux joueurs selon le type d'attaque en cours.

_lien du site Mixamo : https://www.mixamo.com/_

# 8. Implémentation d'effet
Création d'un effet à partir de `ParticleSystem` 

## 8.1 Effets sur les sabres

### 8.1.1 Effet de Parade

L'effet s'applique quand les joueurs sont en parade.
Il est composé de `FX_GlowSpot_01` et `FX_Hexagon_01` de l'Asset **PolygonParticleFX**.
Les effets sont créées et détruit par le script `Parade.cs`. Pour le joueur 1, ils sont en bleu, et en rouge pour le joueur 2.

### 8.1.2 Effet de trainé
Les sabres ont chacun un effet de trainé quand ils se déplacent. une trainé de couleur bleu pour le joueur 1 et une rouge pour le joueur 2. 

![Exemple de trainé de sabre](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/TraineDeSabre.jpg)


## 8.2. Effets sur les joueurs

### 8.2.1 Effet d'étourdissement 
L'effet d'étourdissement est un effet qui apparait quand un joueur est étourdit par la collision de son sabre à une parade. Il apparait également sur le joueur défait a la fin des rounds.
la particule de l'effet est `etoile.png`. les particules tournent au tour de la tête du joueur.

![Effet de stun](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/Stun.jpg)

### 8.2.2 Effet de fatigue

L'effet de fatigue apparait quand le joueur n'a plus d'énergie.
la particule de l'effet est `goute.png`. Les particules tombent devant le visage du joueur

![Effet d'exhausted](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/Exhausted.jpg)



