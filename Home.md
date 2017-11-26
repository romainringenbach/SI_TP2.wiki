# Welcome to the SI_TP2 wiki!

## Chose faites pour l'instant
1. Ajouté un `eventListener(keyup)` uniquement pour les touches dédiées à tout ce qui n'est pas lié au mouvement de la caméra. (changement des shaders, toggle des menus, etc.)
2. Le `gl.canvas` se resize maintenant correctement en fonction de la taille réelle du canvas du client et non pas de la fenêtre.
3. Corrigé la perspective de la caméra. Elle s'adapte maintenant à la taille réelle du canvas.
4. Centré la caméra sur le centre du canvas et non de la fenêtre.
5. Centré le curseur de la souris au centre du canvas et non au centre de la fenêtre pour les mouvements de caméra.
6. Ajouté un style `css` pour le fichier `html` de la scène pour régler séparément le style des éléments, notamment taille du canvas, style des menus etc.
7. Ajouté le support jQuery dans la scène exemple. (Peut être utile pour plein de trucs, notamment manipulation du DOM et création d'une UI pour les controls)
8. Ajouté support pour une modification temporelle dans les shaders (utile pour le noise par exemple, implémenté dans le shader oldMovie). Envoie les millisecondes de l'heure actuelle à une variable uTime dans le shader. 

***

## En cours
1. Menu pour les shaders
2. Meilleur contrôle de la caméra à la souris

***

## A faire
1. Mesh colliders pour les géoms. Possible dans Blender je pense ? Comment les gérer ensuite dans le moteur.