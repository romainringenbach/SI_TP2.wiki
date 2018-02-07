# Welcome to the SI_TP2 wiki!

## Chose faites pour l'instant
- [x] Ajouté un `eventListener(keyup)` uniquement pour les touches dédiées à tout ce qui n'est pas lié au mouvement de la caméra. (changement des shaders, toggle des menus, etc.)
- [x] Le `gl.canvas` se resize maintenant correctement en fonction de la taille réelle du canvas du client et non pas de la fenêtre.
- [x] Corrigé la perspective de la caméra. Elle s'adapte maintenant à la taille réelle du canvas.
- [x] Centré la caméra sur le centre du canvas et non de la fenêtre.
- [x] Centré le curseur de la souris au centre du canvas et non au centre de la fenêtre pour les mouvements de caméra.
- [x] Ajouté un style `css` pour le fichier `html` de la scène pour régler séparément le style des éléments, notamment taille du canvas, style des menus etc.
- [x] Ajouté support pour une modification temporelle dans les shaders (utile pour le noise par exemple, implémenté dans le shader oldMovie). Envoie les millisecondes de l'heure actuelle à une variable uTime dans le shader.
- [x] Création d'une première version d'un shader cartoon
- [x] Support de tous les environnements webgl
- [x] Séparé le code `js` du fichier de scene `html`. Créé un fichier `atomicGL2App.js` qui contient les fonctions d'init du moteur et la draw loop. Créé un fichier `atomicGL2Controls.js` qui contient tout ce qui touche aux déplacements de la caméra et aux touches de menus.
- [x] Ajouté un tag `LIGHTS` dans le fichier `xml` de scène pour déclarer des lumières plutôt que de les avoir en dur dans la fonction d'init du moteur. Attention cependant, si vous déclarez plus d'une lumière dans la scène et que les shaders n'en utilisent qu'une, vous ne verrez pas la différence. Pour l'instant aucun shader n'utilise plus d'une lumière. On peut déclarer des pointLights ou la couleur de la lumière ambiante.
- [x] Convertisseur obj -> js en Python (gère des meshs avec des triangles, ou des parallélépipèdes)
- [x] Parser FBX -> XML basique pour passer plus facilement d'un projet sous Maya vers le sceneGraph
- [x] Simplifier la création de fichier examples (factoriser le code en ce qui commun à tous les exemples, et ce qui est propre à chaque example)
- [x] Implémenté un contrôle souris type FPS.
- [x] Capture de la souris dans le canvas.
- [x] Implémenté fullscreen.
- [x] Animations : rotations, translations, scale, ça marche. Basée sur le temps de `atomicGL2Clock`. On indique les transformations à effectuer dans les balises `XML` `<TRANSFORM>` pour chaque objet ou groupe d'objets.
- [x] Implementation d'une meilleur gestion des lumières, ainsi que plus d'options sur celles-ci, ainsi qu'un nouveau type : lumière directionnelle. 
- [x] Animations des lumières sur le même principes

***

## Sons
- [x] Sons et sons spatiaux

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

## Les lumières

- [x] Ambiant lights, point lights, directional lights

Le moteur comprend actuellement trois types de lumières, une lumière ambiante, une lumière type point de lumière, et une lumière directionnelle :

```XML
<LIGHT id="moon" type="directional" direction="0.0,2,10" color="0.05,0.05,0.3">light1</LIGHT>
<LIGHT id="ambient_1" type="ambient" color="0.1,0.1,0.2">ambient1</LIGHT>
<LIGHT id="lamp_1" type="point" position="0.0,1.0,0.0" color="1.0,0.2,0.0" scope="2.0" absolutePos="1">lamp1</LIGHT>
```

Le scope correspond à la portée de la lumière et peut utilisé dans les shaders, et absolutePos définit si la lumière est fixe ou se déplace avec la caméra.

Le nombre de lumière supportée dépend toujours du nombre de lumières supportée dans les shaders. Néanmoins, il est possible d'implémenter des shaders pouvant itéré sur les lumières.

Par défaut, la lumière ambiante reste unique et déclarée comme une uniforme à part entière. Les autres sont déclarée en tableau dont les indices corresponde d'un tableau à l'autre:

```C
// ambient
uniform vec3 uAmbientColor;

uniform int uPointLightNumber;
uniform vec3 uPointLightPositions[100];
uniform vec3 uPointLightColors[100];
uniform float uPointLightScope[100]; //100
uniform float uPointLightAbsolutePosition[100];
uniform int uPointLightType[100];

uniform mat4 uVMatrix;
```

la matrice uVMatrix est une matrice de passage du monde à la camera.

Example pour le phong:

```C
if(uPointLightNumber >0){
  for(int i = 0; i != 100 ; i++){
    if(i == uPointLightNumber){ // Évite d'itéré sur 100 lumière quand seule deux sont déclarées
      break;
    }
    vec3 lightColor = uPointLightColors[i];
    vec3 lightPosition = uPointLightPositions[i];

    if(uPointLightType[i] == 1){ // Si point light et si position absolue :
      if(uPointLightAbsolutePosition[i] != 0.0){

        lightPosition =  vec4(uVMatrix * vec4(lightPosition,1.0)).xyz;

      }
      lightDirection = lightPosition - vPosition.xyz;
    } else if (uPointLightType[i] == 2){
      lightDirection = vec4(uVMatrix * vec4(lightPosition,1.0)).xyz;
    }

    // Calcul de phongI selon formule du Phong

    if(uPointLightType[i] == 1){ // Point light
      if(uPointLightScope[i] == -1.0){ // Non utilisation du scope
        phongFinal = phongFinal + phongI/length(lightDirection); // Version classique
      } else { // Utilisation du scope
        if(uPointLightScope[i] > length(lightDirection)){
          phongFinal = phongFinal + phongI*(uPointLightScope[i]-length(lightDirection))/uPointLightScope[i]; // Permet d'obtenir un lissage de l'intensité de la lumière selon la portée de celle-ci
        }
      }
    } else if(uPointLightType[i] == 2){ // Lumière directionnelle
      phongFinal = phongFinal + phongI; // Ne prend pas en compte une distance. Il est conseillé dans les déclarations de lumières et baisser l'intensité de ces dernières
    }
  }
}
```

***

## Animations

- [x] Rotations, Scale, Translations basées sur le temps

Les animations sont disponible, dans le cas des transformations, pour la position, la rotation et la mise à l'échelle. Exemple de déclaration :

```XML
<TRANSFORM id="transform_donjon1" translate="-10.0,0.05+0.01*t,-40.0" rotaxis="0.0,1.0,0.0" angle="90.0+t" scale="1.0,1.0,1.0">
    <OBJECT3D id="obj_donjon1Base" shader="texDiffNormalMapProg">donjon1Base</OBJECT3D>
    <OBJECT3D id="donjon1Bois" shader="texDiffNormalMapProg">donjon1Bois</OBJECT3D>
    <OBJECT3D id="obj_donjon1Fenetre" shader="texDiffProg">donjon1Fenetre</OBJECT3D>
    <OBJECT3D id="obj_donjon1Mur" shader="texDiffNormalMapProg">donjon1Mur</OBJECT3D>
    <OBJECT3D id="obj_donjon1Sol" shader="texDiffProg">donjon1Sol</OBJECT3D>
    <OBJECT3D id="donjon1Toiture" shader="texDiffNormalMapProg">donjon1Toiture</OBJECT3D>
</TRANSFORM>
```

Le système d'animation reconnait la variable t, qui est le temps écoulée depuis le début du lancement de la scène, mais aussi les fonctions de la bibliothèque Math.

Pour les lumières, la position (ou la direction, selon si c'est une lumière directionnelle), la couleur, et la portée peuvent être animées :

```XML
<LIGHT id="sun" type="directional" direction="0.0,Math.sin(t/20000)*100,Math.cos(t/20000)*-100" color="0.8*Math.ceil(Math.sin(t/20000))/100.0,(0.5*Math.sin(t/20000))*Math.ceil(Math.sin(t/20000))/100.0,(0.5*Math.sin(t/20000))*Math.ceil(Math.sin(t/20000))/100.0">light1</LIGHT>
```

Ici c'est un exemple d'animation une lumière directionnelle représentant le soleil. En utilisant les fonctions sinus sur l'axe y et cosinus sur l'axe z avec pour variable le temps, nous pouvons recréer la direction pris par les rayons du soleil en fonction du temps écoulé.

En utilisant la fonction sinus avec le même paramètre sur le bleu et le vert, on peut faire varier ses derniers en fonction de l'angle de la direction des rayons du soleil, donc en fonction de la hauteur de celui ci, de sorte à se que le soleil rase la scène (en se levant et en se couchant) avec une lumière rouge, qui tendra vers le jaune quand il sera à son maximum.

_*Math.ceil(Math.sin(t/20000)) permet de mettre la couleur à 0 lors que la direction du soleil fait qui est en dessous de la scène, et à un lorsque celui ci éclaire la scène, cela à été fait pour palier au manque de gestion de l'ombre sur le moteur_


***

## A faire

### Amélioration du code (général)
- [ ] Eventuellement, création d'un code min.js pour charger toute la librairie d'un coup, éventuellement plusieurs version, atomicGL pure, atomicGL avec IHM intégré)
### Amélioration de l'IHM
- [ ] Gestion séparée des objets vis à vis des shaders ? Genre possibilité dans le xml de créer des groupes finit ?
- [ ] Meilleure interface web pour la scène. Intégration de menus/sliders/boutons pour modifier des variables (vitesse caméra, variables des shaders, sons...)
### Gestion des collisions
- [ ] Mesh colliders pour les géoms. Possible dans Blender je pense ? Comment les gérer ensuite dans le moteur.
### Utilitaire d'import
- [ ] Intégrer l'import de scène depuis blender/Maya/etc. Développer un loader de scène, comme ceux qu'on peut trouver dans Three, Babylon, etc.
### Sons
- [ ] Meilleure intrégration de Howler, notamment mise à jour de la rotation du listener, via Howler.rotation(). Meilleure gestion des sons spatialisés, déclenchement uniquement quand le listener s'approche de la source. Gestion des fadein fadeout quand une source spatialisée se lance les ambiances doivent fadeout, puis fadein quand on s'éloigne de la source spatialisée.
