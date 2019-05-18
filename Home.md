# Wiki test-tensorflow !

Le projet utilise du JS pur et ne demande aucune installation particulière pour fonctionner, à part un navigateur internet. Il est recommandé d'avoir "Chrome" et "Firefox" d’installés. Certaines fonctionnalités peuvent ne marcher qu'avec Chrome (comme par exemple la manipulation des fichiers json).

Les librairies JS utilisé sont :
* [TensorFlow Version 0.11.1](https://js.tensorflow.org/api/0.11.1/)
* [TensorFlow Vis](https://js.tensorflow.org/api_vis/latest/)
* [P5](https://p5js.org/reference/#/p5/)
* [Material Design](https://getmdl.io/components/index.html#layout-section)

Voir code :
```html
<!-- TensorFlow et  TensorFlow-Vis -->
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@0.11.1"></script>
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs-vis"></script>

<!-- P5 -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.6.0/p5.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.6.0/addons/p5.dom.js"></script>

<!-- Material Design -->
<link rel="stylesheet" href="https://code.getmdl.io/1.3.0/material.green-amber.min.css">
<script defer src="https://code.getmdl.io/1.3.0/material.min.js"></script>
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
```
<br>

Des tutos de tensorFlow et des exemples peuvent être trouvé ici :
* [Vidéo Youtube sur le tensorFlow](https://www.youtube.com/watch?v=dLp10CFIvxI)
* [Code correspondant à la vidéo](https://github.com/CodingTrain/website/tree/master/CodingChallenges/CC_104_tf_linear_regression)


<br><br>

Le fichier index.html utilise 5 fichier JS qui permette de créer son propre réseau neuronal et de lui faire apprendre des positions de rectangle.

La documentation des 5 fichier JS peut être trouvé ici :
* [Sketch.js](https://github.com/Arnaud58/test-tensorflow/wiki/sketch) Implémente la fonction Setup de p5 qui ai lancé au chargement de la page. Ce fichier gère l'initialisation de la page et l'affichage des résultat sur le canvas.
* [Params.js](https://github.com/Arnaud58/test-tensorflow/wiki/params) Gère les paramètre rentré dans l'onglet "Param" de la page. Les paramètres permette de géré ce que l'on prend en compte pour apprentissage : la taille, les liens, la couleur du rectangle ou une combinaison linéaire des 3.
* [Neural.js](https://github.com/Arnaud58/test-tensorflow/wiki/neural) qui permet de géré la création d'un réseau de neurone. La création se fait en fonction des paramètre mis dans l'onglet "Neural". On peut réglé le nombre de couche, le nombre de neurone par couche et la fonction d'activation dans chaque couche.
* [Training.js](https://github.com/Arnaud58/test-tensorflow/wiki/training) Gère l’entraînement du réseau en lui donnant des exemples de rectangle et leur placement. On peut lui en donner un particulier en lui précisant sa taille, sa couleur et son nombre de lien ou en géré automatiquement en continue.
* [Predict.js](https://github.com/Arnaud58/test-tensorflow/wiki/predict) Gère la prédiction via le modèle de certain rectangle. On peut donné un rectangle particulier en lui précisant sa taille, sa couleur et son nombre de lien et le modèle tente de prédire sa place sur le canvas. On peut aussi prédire tous les rectangles d’entraînement. Donne alors un % de réussite.  