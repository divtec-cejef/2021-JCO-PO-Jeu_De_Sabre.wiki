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


# Implémentation des sabres sur Unity
Prendre les sabres SM_Wep_Odachi_01 de l'asset POLYGON Samurai

## Orientation
Leur appliquer les valeurs du gyroscope des sabres avec ce script :
![Code orientation des sabres](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Code%20orientation%20et%20rotation.jpg?token=AQXDTTRUH5QGGUJUQNBO5J3BMQ2S6)

## Position
Il faut également récupérer la position des boules lumineuses dans un json grace a ce script

# Liaison a la base de données
Récupérer dans la base de données le nom et la couleur du joueur a partir de l'ID. 
A la fin de la partie envoyer les résultats des joueur dans la base de données.

# Création de l'environnement 
Créer une map à partir des éléments de l'asset Polygon Samurai

Délimiter une zone de combat et empêcher les joueurs d'y sortir grâce à un script qui téléporte les joueurs au centre de l'arène lorsque l'un des deux sort de la zone.

# Collision

Appliquer des composant "collider" au sabres et aux personnages
Incrémenter les points lorsqu'un sabre rentre en collision avec son adversaire grâce à ce script : 

## Collision entre un sabre et un joueur
Quand un joueur entre en collision avec un sabre il va effectué un déplacement pour les deux joueurs selon  le sens du coup qu'il a été porter
_Exemple : coup reçu sur le flan gauche du joueur 2 déplacement des deux joueur à droite_
Pour faire ceci nous créons via le script `CollisionPlayer.cs` 2 hitbox par joueur,une sur chaque côté du joueur

![Visualisation des Hitbox créé par le script](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/TypeColision.jpg?token=AQXDUA2OKRYLH3WMOVICV4TBMRH6S)

Quand le sabre entre dans le collider du joueur, le scripts va vérifier si un des côté est touché déplacera les joueurs en fonction  du coup si aucun des deux côté n'a été touché alors le joueur touché reculera.

_les valeurs de déplacement sont aléatoire (l'angle de rotation, la vitesse de déplacement, etc...)_

## Collision Arène
Quand les joueurs se déplace dans le jeu, il est possible qu'il  arrive au bord de l'arène. Pour évité que les joueurs sorte de l'arène nous avons rajouté une box de collision qui vérifie si les joueurs sont toujours dans l'arène. Vous pouvez retrouvé ce code dans le script `CollisionArene.cs` 

# Animations des personnages
![](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Animator.png?token=AQXDUA2OWEKYZCSOQZ4XGIDBMRCF4)

* NormalWalk : déplacement avant
* MoveBack : déplacement arrière
* SlideWalkRight : déplacement latérale droit
* SlideWalkLeft : déplacement latérale gauche
* Death : animation de mort du joueur
* HeadHit : animation de douleur 
* Idle : animation de base du joueur quand rien ne se passe (légère respiration)

Chaque animation est déclenché via un booléen du meme nom que l'animation qu'il active avec "is" devant. 
Exemple : `isSlideWalkRight`.

## Déplacement
Durant une partie les joueurs ce déplace sur l'arène. Pour dynamiser le gameplay on a donc utilisé des animations de déplacements de [Mixamo](https://www.mixamo.com/). On utilise en tout quatre pour avant ,arrière,gauche et droite. Elles sont activé et désactivé par les booléens énoncé plutôt, via le script `AttackMouvement`. On y retrouve la fonction `DisableAnimation()` qui désactive toutes les animations de déplacements et `SetAnimation()` qui active l'animation des deux joueurs selon le type d'attaque en cours.

_lien du site Mixamo : https://www.mixamo.com/_

# Implémentation d'effet
Création d'un effet à partir de `ParticleSystem` 

# Effets sur les sabres

## Effet de Parade

L'effet s'applique, quand les joueurs sont en parade.
Il est composé des deux effets de l'Asset **PolygonParticleFX** soit `FX_GlowSpot_01` et `FX_Hexagon_01`.
Les effets sont créée et détruit par le script `Parade.cs` les effet sont bleu pour le joueur 1 et rouge pour le joueur 2.

## Effet de trainé
Les sabres ont chaque un effet de trainé quand ils se déplacent. une trainé de couleur bleu pour le joueur 1 et rouge pour le joueur 2. 

![Exemple de trainé de sabre](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/TraineDeSabre.jpg?token=AQXDUA4HV6HHU46IIU4CPL3BMQY4U)


# Effets sur les joueurs

## Effet de stun
L'effet de stun est un effet qui apparait quand un joueur est étourdit soit par une parade ou quand il perd le round.

la particule de l'effet est `etoile.png` les particules tourne au tour de la tête du joueurs

![Effet de stun](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Stun.jpg?token=AQXDUA7C6YMCTHRN2XGJTXLBMQ7DW)

## Effet de exhausted 

L'effet de exhausted apparait quand le joueur n'a plus d'énergie.
la particule de l'effet est `goute.png` les particules tombent devant le visage du joueurs

![Effet d'exhausted](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Exhausted.jpg?token=AQXDUA67N2OSUMMBAWT63ITBMQ7ZW)



