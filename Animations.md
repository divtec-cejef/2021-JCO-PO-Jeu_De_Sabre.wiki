# Animations des personnages
![](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Animator.png?token=AQXDUA2OWEKYZCSOQZ4XGIDBMRCF4)

* NormalWalk : déplacement avant
* MoveBack : déplacement arrière
* SlideWalkRight : déplacement latérale droit
* SlideWalkLeft : déplacement latérale gauche
* Death : animation de mort du joueur
* HeadHit : animation de douleur 
* Idle : animation de base du joueur quand rien ne se passe (légère respiration)

Chaque animation est déclenché via un booléen du meme nom que l'animation qu'il active avec "is" devant exemple : `isSlideWalkRight`.

## Déplacement
Durant une partie les joueurs ce déplace sur l'arène. Pour dynamiser le gameplay on a donc utiliser des animations de déplacements de [Mixamo](https://www.mixamo.com/). On utilise en tout quatre pour avant ,arrière,gauche et droite. Elles sont activé et désactivé via des booléens par le script `AttackMouvement`. On y retrouve la fonction `DisableAnimation()` qui désactive toutes les animations de déplacements et `SetAnimation()` qui active l'animation des deux joueurs selon le type d'attaque en cours.

_lien du site Mixamo : https://www.mixamo.com/_

# Implémentation d'effets
Création d'un effet à partir de `ParticleSystem` 

# effets sur les sabres

## Effet de Parade

L'effet s'applique, quand les joueurs sont en parade.
Il est composé des deux effets de l'Asset **PolygonParticleFX** soit `FX_GlowSpot_01` et `FX_Hexagon_01`.
Les effets sont créée et détruit par le script `Parade.cs`.

### FX_Hexagon_01
![image de l'effet FX_Hexagon_01](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/FX_Hexagon_01.jpg?token=AQXDUAYAAWN7BH4FOTI2GITBMRBJC)

### FX_GlowSpot_01
![image de l'effet FX_GlowSpot_01](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/FX_GlowSpot_01.jpg?token=AQXDUA2W4Z22EMTQHMMJDR3BMRBL4)

## Effet de trainé
Les sabres ont chaque un effet de trainé quand ils se déplacent. une trainé de couleur bleu pour le joueur 1 et rouge pour le joueur 2. 

![Exemple de trainé de sabre](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/TraineDeSabre.jpg?token=AQXDUA4HV6HHU46IIU4CPL3BMQY4U)


# Effets sur les joueurs

## Effet de Stun 
L'effet de stun est un effet qui apparait quand un joueur est étourdit soit par une parade ou quand il perd le round.

la particule de l'effet est `etoile.png` les particules tourne au tour de la tête du joueurs

![Effet de stun](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Stun.jpg?token=AQXDUA7C6YMCTHRN2XGJTXLBMQ7DW)

## Effet de Exhausted

L'effet de stun apparait quand le joueur n'a plus d'énergie.
la particule de l'effet est `goutte.png` les particules tombent devant le visage du joueurs

![Effet d'exhausted](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/Exhausted.jpg?token=AQXDUA67N2OSUMMBAWT63ITBMQ7ZW)