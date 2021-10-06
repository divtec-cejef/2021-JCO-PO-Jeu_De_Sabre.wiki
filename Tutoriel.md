# 1. Matériel/Logiciel nécessaire 
* Une manette PSMove
* Une caméra
* Une chargeur PSMove
* Un câble Mini-USB
* Un ordinateur 
  * avec les permissions administrateurs
  * avec bluetooth (utiliser une clé blutooth dans le cas contraire)
* Un écran
* Un clavier
* Une souris
* Une connexion à Internet grâce à une passerelle et non sur le réseau de l'école

***

# 2. Installation logiciels
## 2.1 Unity
Suivi le tuto ci-joint :

- Installer **UnityHub** a partir du [site web d'Unity](https://unity3d.com/fr/get-unity/download)*

- Activer la licence

- Installer l'editeur Unity 

     Depuis l'onglet **Installs**, cliquer sur **ADD** et installer la version _Unity 2020.3.7f1 (LTS)_

### 2.2 Rider
Sur Unity, nous avons utilisé l’IDE Rider à la place de Visual Studio.
Pour utiliser Rider, commencez par le télécharger sur la page web suivante : [https://www.jetbrains.com/rider/download/#section=windows](https://www.jetbrains.com/rider/download/#section=windows)

Téléchargez-le en **.exe** et enregistrez le dans _**Téléchargements**_.

Ensuite, rendez-vous sur Unity.
Dans l’entête de l’application, allez sur le menu contextuel **Edit**. Vers le fond du menu, allez dans **Preferences**. Un menu va s’ouvrir. Dans ce menu, allez dans **External Tools**. Dans cette section vous trouverez **External Script Editor**. Initialement, Visual Studio devrait être sélectionné. En ayant téléchargé Rider, si vous déroulez la liste, il apparaîtra et vous pourrez le sélectionner afin de développer en C# avec Rider.

*https://unity3d.com/fr/get-unity/download

***

### 1.3.2 Rider
Sur Unity, nous avons utilisé l’IDE Rider à la place de Visual Studio.
Pour utiliser Rider, commencez par le télécharger sur la page web suivante : [https://www.jetbrains.com/rider/download/#section=windows](https://www.jetbrains.com/rider/download/#section=windows)

Téléchargez-le en **.exe** et enregistrez le dans _**Téléchargements**_.

Ensuite, rendez-vous sur Unity.
Dans l’entête de l’application, allez sur le menu contextuel **Edit**. Vers le fond du menu, allez dans **Preferences**. Un menu va s’ouvrir. Dans ce menu, allez dans **External Tools**. Dans cette section vous trouverez **External Script Editor**. Initialement, Visual Studio devrait être sélectionné. En ayant téléchargé Rider, si vous déroulez la liste, il apparaîtra et vous pourrez le sélectionner afin de développer en C# avec Rider.

# 3. Connecter le PSMove

Télécharger le fichier [PSMove API](https://github.com/thp/psmoveapi/releases/download/4.0.8/psmoveapi-4.0.8-windows-msvc2017-x64.zip)*

Télécharger le fichier [PSMove Service](https://github.com/psmoveservice/PSMoveService/releases/download/v0.9-alpha9.0.1/PSMoveService_0.9_alpha9.0.1.zip)**

***

## 3.1 Appairer les manettes : 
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

## 3.2 Tester les manettes 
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

# 4. Orientation du sabre sur Unity

Après avoir connecté la manette et vérifié que tout fonctionne correctement, la partie sur le déplacement du sabre peut commencer

## 4.1 Création du projet

1. Lancer Unity Hub
2. Créer un nouveau projet 3D en utilisant la version d'Unity précédemment installé

## 4.2 Informations de bases

Une fois dans l'éditeur **Unity**, on y trouve beaucoup d'onglet et de fenêtre permettant d'agir sur le _jeu_. Dans ce tutoriel, nous n'allons pas en utiliser beaucoup mais retenez l'emplacement et l'utilité des onglets suivant : 

![Unity Menu](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/UnityBasicMenu.png?token=AQXDT5AF6I5T6HY7V3LTZVDBMUVZ2)

* _Scene_ : Sûrement le premier onglet que vous avez remarqué, il se trouve au **centre** de l'éditeur, ce dernier permet d'agir en 3D sur tout les objets contenu dans le jeu.
* _Hierarchy_ : Il se trouve sur la **gauche** de l'éditeur, il permet notamment de gérer tout ce qui se trouve dans la Scene
* _Inspector_ : Il se trouve sur la **droite** de l'éditeur. Par défaut il est vide, mais dès lors qu'un objet est sélectionné, il affiche tout un tas d'information le concernant.
* _Project_ : Il se trouve en **bas** de l'éditeur. Il est utilisé pour gérer les fichiers liés au projet et son arborescence

## 4.3 Orientation d'un objet

1. Dans Hierarchy, sélectionez Main Camera, et dans l'inspecteur, modifier sa position et sa rotation à 0.
2. De nouveau dans la Hierarchy , appuyez sur clique droit  puis nouveau 3D Object et sélectionnez le cube.
4. Retournez dans la Hierarchy et sélectionnez le cube, modifier sa position à 0, 0, 5 et sa rotation à 0.

![Transform](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/Transform.png?token=AQXDT5B2GPXTG7QGCK4GHNLBMUV6K)

5. Dans l'onglet Inspector, cocher "IsTrigger" dans le composant "Box Collider"

![Box Collider](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/Box%20Collider.png?token=AQXDT5DXCW4YNCPTWZTJMCLBMUV72)

6. Dans l'onglet Game, vous devriez obtenir quelque chose comme ca :

![camera vision](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/camera.png?token=AQXDT5EUJVPDO6DVZND2RSLBMUWA2)

6. Dans l'onglet Inspector Appuyer sur **Add Component**.
7. Sélectionner ensuite le Component **New Script**.
8. Nommez le "PSMove".
9. Dans Project, créer un dossier "Plugin".
10. Téléchargez ensuite le fichier c# suivant : [PSMoveAPI](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveAPI.zip)*
11. Décompresser le fichier
12. Dans le dossier "Plugin", placer les deux fichier DLL téléchargé plus tôt
13. Dans Assets, placer le fichier "PSMoveAPI.cs"
14. Ouvrir le fichier "PSMove" créé plus tôt et supprimer les deux fonctions de base
15. Copier le code contenu dans 
15. Copier le code à [cette adresse](https://pastebin.com/EGMt6hGW)** à l'intérieur de la classe

![Awake Function](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Awake.png?token=AQXDT5EJWSIS5G2XK3UIAJDBMRIMQ)

![Update Function](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Update.png?token=AQXDT5CMC3MZMRTK6MCKPTLBMRIMI)


Vous pouvez dors et déjà retourner dans l'éditeur et lancer le jeu

Si tout c'est bien passé, en tournant la manette le cube va suivre son mouvement et vous pouvez le réinitialiser en appuyant sur la touche R

*https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Image/PSMoveAPI.zip
**https://pastebin.com/EGMt6hGW

# 5. Détection d'une collision

Maintenant que notre cube tourne comme on le souhaite, vous pouvez le sélectionner et modifier ces proportions comme suit : 

![Nouvelle proportion](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/TransformSabre.png?token=AQXDT5EM7TGZ3FHCXXRSVU3BMRJMQ)

On peut aussi lui ajouter un component Rigidbody et désactiver la case "Use Gravity", après ça l'Inspector de notre cube devrait ressembler à ça : 

![Inspector Cube](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/InspectorCube.png?token=AQXDT5HQ4O7IBHCDYOR4XATBMRKE2)

Une fois que tout est bon, on peut ajouter un nouveau cube à notre scène

1. Ajouter un script à cet objet comme fait précédemment avec le premier cube et nommez le "Collision"

2. Ajoutez les différents Component à ce cube et modifiez sa position afin que son Inspector ressemble à ça

![Collision Cube Inspector](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/CubeCollisionInspector.png)

Dans l'onglet Game, votre scène devrait ressembler à ça : 

![Nouvelle Scene](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/NouvelleScene.png)

Si vous lancez le jeu, le rectangle suivra toujours l'orientation de votre manette et passera à travers le nouveau cube.

## 5.1 Changement de couleur de l'objet

Maintenant que nos deux objets on la possibilité de se toucher, il est possible de modifier simplement la couleur de l'objet lorsqu'Unity détecte une collision :

1. Ouvrir le script Collision créé plus tôt et copiez-y [ce code](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/Collision.cs)

Si vous retournez sur Unity, lorsque les deux objets vont entrer en collision, le cube devrait changer de couleur et revenir à la normal lors de la sortie

![Changement de couleur](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/SceneChangementCollision.png?token=AQXDT5DMEWP7U7LHD5VVYS3BMUXQG)







