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
9. Création d'une première version d'un shader cartoon
10. Support de tous les environnements webgl
11. Séparé le code `js` du fichier de scene `html`. Créé un fichier `atomicGL2App.js` qui contient les fonctions d'init du moteur et la draw loop. Créé un fichier `atomicGL2Controls.js` qui contient tout ce qui touche aux déplacements de la caméra et aux touches de menus.
12. Ajouté un tag `LIGHTS` dans le fichier `xml` de scène pour déclarer des lumières plutôt que de les avoir en dur dans la fonction d'init du moteur. Attention cependant, si vous déclarez plus d'une lumière dans la scène et que les shaders n'en utilisent qu'une, vous ne verrez pas la différence. Pour l'instant aucun shader n'utilise plus d'une lumière. On peut déclarer des pointLights ou la couleur de la lumière ambiante.
13. Convertisseur obj -> js (gère des meshs avec des triangles, ou des parallélépipèdes)
14. Simplifier la création de fichier examples (factoriser le code en ce qui commun à tous les exemples, et ce qui est propre à chaque example)
- [x] Implémenté un contrôle souris type FPS.
- [x] Capture de la souris dans le canvas.
- [x] Implémenté fullscreen.

***

## Sons et sons spatiaux
On utilise [Howler](https://github.com/goldfire/howler.js) pour le son et les sons spatiaux. Les fichiers sont dans le dossier `sounds/` au format `webm`. D'autres formats sont utilisables.
Pour moins d'emmerdes avec le web audio, les différents sons sont assemblés dans un seul et même fichier, avec [AudioSprite](https://www.nomisoft.co.uk/articles/audio-sprites-with-howler-js). Le fichier `json` résultant de la manip se place aussi dans le dossier `sounds/`.
Perso je fais un `json` + fichier `webm` pour les sfx et un pour les musiques d'ambiance.
On indique ensuite les sons à charger dans le xml entre les balises `<SOUNDS>`. Les sons seront chargés dans `atomicGL2xml.2.js`.

Exemple :

```XML
<SOUNDS ambiance="background-day.json" sfx="sfx-day.json">
    <SOUND type="ambiance" subtype="scenewide" sprite="harmonica" vol="0.15"></SOUND>
    <SOUND type="ambiance" subtype="positional" sprite="westworld-saloon" vol="0.6" pos="13.55674100489601,0.7,61.3142686342186">saloonambiance</SOUND>
    <SOUND type="sfx" subtype="random" sprite="coyote" vol="0.15" repeat="150000"></SOUND>
    <SOUND type="sfx" subtype="random" sprite="eagle" vol="0.15" repeat="10000"></SOUND>
</SOUNDS>
```
On indique d'abord dans la balise `<SOUNDS>` le nom des fichiers json pour les sfx et les musiques d'ambiance.
Ensuite on place autant de balise qu'on veut de sfx ou d'ambiances, avec leurs types associés.

Pour les ambiances, le `subtype` peut prendre `scenewide` qui indique que le son sera entendu partout dans la scène, comme une musique de fond, ou `positional` qui indique que le son sera entendu autour d'une position `x,y,z` à donner en paramètre `pos` dans ce cas.

On indique pour `sprite` le nom du sprite correspondant dans le `json`.

Pour les sfx, on a deux subtypes, `random` qui indique qu'un son sera joué de façon répétée mais irrégulièrement, avec un facteur de répétition `repeat` en ms. Un autre subtype possible, `positional` pour jouer le son autour d'un point de la scène.

Pour les sons positionnels, on peut régler les attributs du [panner](https://github.com/goldfire/howler.js#pannerattro-id) dans la classe `atomicGL2Sounds` directement. On pourrait les passer au XML mais ça ferait bcp de choses à coller dans le xml. On pourrait les coller dans le `json` cela dit. A voir.

***

## A faire

### Amélioration du code (général)
  1. Séparation définitive de la partie librairie des examples (éventuellement, création d'un code min.js pour charger toute la librairie d'un coup, éventuellement plusieurs version, atomicGL pure, atomicGL avec IHM intégré)
### Amélioration de l'IHM
  1. Gestion séparée des objets vis à vis des shaders ? Genre possibilité dans le xml de créer des groupes finit ?
### Gestion des collisions
  1. Mesh colliders pour les géoms. Possible dans Blender je pense ? Comment les gérer ensuite dans le moteur.
### Lumières
### Utilitaire d'import
  1. Revoir l'import des obj avec  [assimp2json](https://github.com/acgessler/assimp2json)
  2. Intégrer l'import de scène depuis blender
     Faut qu'on en discute avec le prof. Faut trouver le moyen d'avoir un export depuis Blender (ou autre) qui donne un fichier xml (parce qu'il y a déjà un loader d'xml dans le moteur) simple, aussi simple que celui du prof, avec ptet quelques catégories en plus. Comme ça on repart pas de zéro mais de la base qu'on a déjà, qui fonctionne bien, mais en ayant la possibilité d'ajouter des features.
### Animation
  1. À réfléchir. Les rotations, translations tout ça, on devrait pouvoir faire avec le code existant. Les squelettes et tout on peut oublier d'ici janvier je pense, trop compliqué de coder ça de zéro. Pour les animations de base, faut pouvoir indiquer quand commence une transform sur un objet, combien de temps elle dure, sa trajectoire etc.
### Scène
  #### Scène de test
    1. Trouver quelques modèles 3D
      - Cactus
      - Personnages
      - Un bâtiments
      - Quelques petits éléments
    2. Créer le xml associé à la scène
    3. Créer le fichier de test (html) associer à la scène
  #### Scène de présentation
    1. Faire un plan de définitions
