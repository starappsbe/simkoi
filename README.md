# SimKoi

Un petit jeu d'aménagement de jardin japonais en 3D, à jouer dans le navigateur. Tracez des cours d'eau, et les koi viendront y nager.

SimKoi est dérivé de [Mini SimCity 3D](https://github.com/starappsbe/simcity) : les routes sont devenues des cours d'eau, et les voitures des koi.

## Comment jouer

Vous commencez avec 5 000 ¥ et un petit jardin, sur une grille de 16 × 16 cases. Choisissez un outil en bas de l'écran, puis cliquez sur une case.

| Outil | Coût | Effet |
| --- | --- | --- |
| 🌊 Cours d'eau | 50 ¥ | Accueille des koi, et des promeneurs sur ses rives |
| 🌉 Pont | 150 ¥ | Se pose sur un cours d'eau, entre deux rives face à face |
| 🌸 Cerisiers | 100 ¥ | Décoratif |
| 🎋 Bambous | 80 ¥ | Décoratif |
| 🪨 Jardin zen | 120 ¥ | Décoratif |
| ⛩️ Torii | 150 ¥ | Décoratif |
| 🍵 Maison de thé | 200 ¥ | +10 visiteurs |
| 🏯 Pagode | 500 ¥ | +50 visiteurs |
| 🪴 Bonzaï | 90 ¥ | Décoratif : pin, ou parfois érable rouge |
| 🧹 Effacer | 20 ¥ | Libère la case, sans remboursement (effacer un pont laisse le cours d'eau) |

- Des cases d'eau côte à côte forment un étang.
- Des jardins zen côte à côte se rejoignent en un seul grand jardin.
- Il y a environ un koi pour deux cases d'eau, jusqu'à 32.
- Plus il y a de visiteurs, plus il y a de promeneurs. Ils ne traversent l'eau que par les ponts.
- Toutes les 5 secondes, les visiteurs laissent 0,50 ¥ chacun en offrande.

### Contrôles

- **Clic gauche** : aménager ou effacer
- **Clic gauche + glisser** : tracer un cours d'eau
- **Clic droit + glisser** : tourner la caméra
- **Molette** : zoomer ou dézoomer

Sur écran tactile :

- **Toucher** : aménager ou effacer
- **Glisser un doigt** : tracer un cours d'eau
- **Glisser deux doigts** : tourner la caméra
- **Pincer** : zoomer ou dézoomer

### Sauvegarde

Le jardin est sauvegardé automatiquement dans votre navigateur. Il n'est pas partagé entre navigateurs ou appareils, et disparaît si vous effacez les données du site. Le bouton **🔄 Nouveau jardin** permet de recommencer.

### Partage

Le bouton **🔗 Partager** copie un lien vers votre jardin tel qu'il est à cet instant. Ceux qui l'ouvrent peuvent le regarder, mais pas le modifier, et leur propre jardin est conservé. Le jardin est contenu dans le lien lui-même : si vous le changez ensuite, partagez un nouveau lien.

## Lancer le jeu en local

Téléchargez le dépôt et ouvrez `index.html` dans un navigateur récent. Il n'y a rien à installer, mais une connexion Internet est nécessaire pour charger Three.js.

## Technique

Tout le jeu (HTML, CSS et JavaScript) tient dans `index.html`. L'affichage 3D utilise [Three.js](https://threejs.org/) r128 et son module OrbitControls, chargés depuis jsDelivr.

## Licence

Ce projet est distribué sous [licence MIT](LICENSE).
