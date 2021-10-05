Afin de tracker la position du PSMove dans l'espace, il est nécessaire d'utiliser une caméra permettant de suivre la boule lumineuse de la manette

Pour permettre à un simple cube sur Unity de suivre le déplacement physique de la manette, il va falloir installer et configurer tout un tas de petit logiciel permettant d'y arriver

# Installation des drivers et test de fonctionnement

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

## Test de fonctionnement

Afin de tester si la caméra à été correctement installé, il est nécessaire d'utiliser un logiciel nommé "PSMoveService". Le tutoriel d'installation de se logiciel est disponible au début de [cette page](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel), dans la section "Connecter le PSMove", télécharger le fichier PSMove Service puis suivez le chapitre de "Tester les manettes" jusqu'à l'étape 5: 

Une fois sur une fenêtre semblable à ceci, cliquer sur "Tracker Settings"

![ConfigToolMenu](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/PSMoveMenu.png?token=AQXDT5HSPFVJMNMU73KM6RTBMU3EK)

Puis sur "Test Video Feed"

![TrackerSettings](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/PSMoveTrackerMenu.png?token=AQXDT5HX3N4OWNP2RSCVTQDBMU3GI)

Si tout c'est bien passé, vous devriez voir la vision de la caméra en temps réel

# Récupération de la position de la manette

Maintenant que la caméra est correctement configuré, nous pouvons commencer le tracking des manettes

Avant toute choses, il vous faudra télécharger les fichiers suivants : 

[FreePIE](https://freepie.software.informer.com/download/?caef5f3)**

[PSMoveFreepieBridge](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveFreepieBridge.zip)***

1. Exécuter freepie.1.8.659.0.msi
2. Une fois FreePie installé laissez l'éditeur vide en arrière plan
3. Décompressez "PSMoveFreepieBridge.zip"
4. Exécutez PSMoveFreepieBridge.exe
5. Répondez au question dans 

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

## Déplacement d'un objet sur Unity

Placer un objet dans votre scène Unity puis appliquez-y le script [suivant](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/Tracker_1.cs)****

Les valeurs/variables peuvent être modifié pour correspondre au besoin du jeu, ici, pour une distance d'environ 3m50 avec la manette et un décalage d'1 mètre environ (certaine valeur doivent être modifier dans l'éditeur directement et non dans le script)

Si tout est bon, au lancement du jeu, l'objet devrait récupérer la position de la manette dans l'espace, à noter que la position de l'objet, de la camera en jeu où des valeurs devront être modifiés pour correspondre correctement à ce qu'on souhaite.

*https://github.com/pbatard/libwdi/releases/download/b755/zadig-2.6.exe

**https://freepie.software.informer.com/download/?caef5f3

***https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveFreepieBridge.zip

****https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/Tracker_1.cs