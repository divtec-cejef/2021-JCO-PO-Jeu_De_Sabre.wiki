# Matériel/Logiciel nécessaire 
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

# Installation de l'environnement 
## Installation d'Unity

Installation d'UnityHub à partir du [site web d'Unity](https://unity3d.com/fr/get-unity/download)*

Une fois UnityHub installé, se rendre dans _Installs_ puis installer la version _Unity 2020.3.7f1 (LTS)_

Si la version d'apparaît pas, il est possible de la télécharger depuis les [archives d'Unity](https://unity3d.com/get-unity/download/archive)** puis de l'ajouter manuellement


*https://unity3d.com/fr/get-unity/download

**https://unity3d.com/get-unity/download/archive

## Récupération du projet

Afin de récupérer le projet depuis GitHub, il suffit d'installer GitHub Desktop à [cette adresse](https://desktop.github.com/)**

Ensuite il suffit de cloner le Repository sur l'ordinateur, par défaut, le projet va apparaitre dans _C:\Users\Document\GitHub_

## Lancement du projet

Dans UnityHub, se rendre dans _Project_ puis cliquer sur Add

Importer le projet Unity récupérer plus tôt sur GitHub


*https://desktop.github.com/


# Implémentation de la PS Eye
Installer les drivers de la caméra
Récupérer les valeurs de position des boules lumineuses grace à ce script
Transférer ces valeurs vers Unity grâce a ce script en python 

# Implémentation des PS Move
Pour connecter les manettes à votre poste, suivez la procédure du chapitre [Connecter le PS Move](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel#connecter-le-psmove)* dans le **Tutoriel**.

*https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel#connecter-le-psmove

## Orientation d'un PS Move dans Unity
Pour pouvoir utiliser les valeurs renvoyées par le gyroscope du PSMove sur Unity vous devez utiliser le code du script [PSMove.cs](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/PSMove.cs)* Celui-ci récupère les valeurs du PS Move via des fonctions de l'API [PSMoveAPI](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveAPI.zip)**.

_Vous retrouverez plus d'information dans le **Tutoriel** au chapitre [Orientation d'un objet](https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel#orientation-dun-objet)_***.

*https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/blob/Tutoriel/PSMove.cs

**https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/raw/Tutoriel/PSMoveAPI.zip

***https://github.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/wiki/Tutoriel#orientation-dun-objet

### Implémentation des sabres sur Unity
Prendre les sabres SM_Wep_Odachi_01 de l'asset POLYGON Samurai.

## Orientation
Leur appliquer les valeurs du gyroscope des sabres avec ce script :
![Code orientation des sabres](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/Code%20orientation%20et%20rotation.jpg?token=AQXDTTRUH5QGGUJUQNBO5J3BMQ2S6)

## Position
Il faut également récupérer la position des boules lumineuses dans un json grâce a ce script

# Liaison a la base de données
Récupérer dans la base de données le nom et la couleur du joueur a partir de l'ID. 
A la fin de la partie envoyer les résultats des joueur dans la base de données.

# Création de l'environnement 
Créer une map à partir des éléments de l'asset Polygon Samurai

Délimiter une zone de combat et empêcher les joueurs d'y sortir grâce à un script qui téléporte les joueurs au centre de l'arène lorsque l'un des deux sort de la zone.

# Collision

Appliquer des composants "capsule collider" aux sabres et aux personnages.

## Collision entre un sabre et un joueur

Incrémenter les points lorsqu'un sabre rentre en collision avec son adversaire grâce à ce script : 

Lorsqu'un sabre entre en collision avec son adversaire, il va lancer un script qui, suivant la direction du coup, va faire déplacer les deux joueurs.

_Exemple : Si il opère une attaque par le flanc droit, les deux joueurs se déplaceront sur leur droite._

Pour faire ceci nous créons via le script `CollisionPlayer.cs` deux hitbox sur les côtés des joueurs.

![Visualisation des Hitbox créées par le script](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/TypeColision.jpg?token=AQXDUA2OKRYLH3WMOVICV4TBMRH6S)

Lorsque le sabre entre dans le collider du joueur, le script va vérifier si l'un des côtés est touchés, il déplacera les joueurs en fonction du coup. Si aucun des deux côtés n'a été touché alors l'adversaire reculera et nous avancerons.

_les valeurs de déplacement sont aléatoires (l'angle de rotation, la vitesse de déplacement, etc...)_

## Collision Arène

Lorsqu'un joueur sort de l'arène de combat, il rentre en contact avec un 'trigger' entourant la zone. Alors, le script `CollisionArene.cs` permettant de les téléporter au centre est exécuté.

# Animations des personnages
![](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/Animator.png?token=AQXDUA2OWEKYZCSOQZ4XGIDBMRCF4)

* NormalWalk : déplacement avant
* MoveBack : déplacement arrière
* SlideWalkRight : déplacement latérale droit
* SlideWalkLeft : déplacement latérale gauche
* Death : animation de mort du joueur
* HeadHit : animation de douleur.
* Idle : animation de base du joueur quand rien ne se passe (légère respiration)

Chaque animation est déclenché via un booléen.
Exemple : `isSlideWalkRight`.

## Déplacement
Durant une partie, les joueurs se déplace sur l'arène. Pour dynamiser le gameplay nous avons utilisé des animations de déplacements de [Mixamo](https://www.mixamo.com/). Nous utilisons quatre animations pour les déplacements :  avant, arrière, gauche et droite. Elles sont activés et désactivés par les booléens énoncés plutôt, via le script `AttackMouvement`. On y retrouve la fonction `DisableAnimation()` qui désactive toutes les animations de déplacements et `SetAnimation()` qui active les animations des deux joueurs selon le type d'attaque en cours.

_lien du site Mixamo : https://www.mixamo.com/_

# Implémentation d'effet
Création d'un effet à partir de `ParticleSystem` 

# Effets sur les sabres

## Effet de Parade

L'effet s'applique quand les joueurs sont en parade.
Il est composé de `FX_GlowSpot_01` et `FX_Hexagon_01` de l'Asset **PolygonParticleFX** `.
Les effets sont créées et détruit par le script `Parade.cs`. Pour le joueur 1, ils s'afficheront en bleu, et

## Effet de trainé
Les sabres ont chacun un effet de trainé quand ils se déplacent. une trainé de couleur bleu pour le joueur 1 et une rouge pour le joueur 2. 

![Exemple de trainé de sabre](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/TraineDeSabre.jpg?token=AQXDUA4HV6HHU46IIU4CPL3BMQY4U)


# Effets sur les joueurs

## Effet d'étourdissement 
L'effet d'étourdissement est un effet qui apparait quand un joueur est étourdit par la collision de son sabre à une parade. Il apparait également sur le joueur défait a la fin des rounds.
la particule de l'effet est `etoile.png`. les particules tournent au tour de la tête du joueur.

![Effet de stun](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/Stun.jpg?token=AQXDUA7C6YMCTHRN2XGJTXLBMQ7DW)

## Effet de fatigue

L'effet de fatigue apparait quand le joueur n'a plus d'énergie.
la particule de l'effet est `goute.png`. Les particules tombent devant le visage du joueur

![Effet d'exhausted](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Tutoriel/Exhausted.jpg?token=AQXDUA67N2OSUMMBAWT63ITBMQ7ZW)



