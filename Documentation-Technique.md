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




