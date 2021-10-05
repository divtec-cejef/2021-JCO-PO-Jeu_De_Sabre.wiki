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

Afin de tester si la caméra à été correctement installé, il est nécessaire d'utiliser un logiciel nommé "PSMoveService". Le tutoriel d'installation de se logiciel est disponible au début de cette page, dans la section "Connecter le PSMove", télécharger le fichier PSMove Service puis suivez les étapes  de "Tester les manettes" jusqu'à 5: 




*https://github.com/pbatard/libwdi/releases/download/b755/zadig-2.6.exe