# Animations des personnages

## Déplacement
Durant une partie les joueurs ce déplace sur l'arène. Pour dynamiser le gameplay on a donc utiliser des animations de déplacements de Mixamo. On utilise en tout quatre pour avant ,arrière,gauche et droite. Elles sont activé et désactivé via des booléens par le script `AttackMouvement`. On y retrouve la fonction `DisableAnimation()` qui désactive toutes les animations de déplacements et `SetAnimation()` qui active l'animation des deux joueurs selon le type d'attaque en cours.


# Effet sur les objets


## effets sur les sabres

### Effet de trainé
Les sabres ont chaque un effet de trainé quand ils se déplace. une trainé de couleur bleu pour le joueur 1 et rouge pour le joueur 2. 

![Exemple de trainé de sabre](https://raw.githubusercontent.com/divtec-cejef/2021-JCO-PO-Jeu_De_Sabre/Image/TraineDeSabre.jpg?token=AQXDUA4HV6HHU46IIU4CPL3BMQY4U)
## 