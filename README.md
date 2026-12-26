# SimKoi

Un petit jeu d'aménagement de jardin japonais en 3D, à jouer dans le navigateur. Tracez des cours d'eau, et les koi viendront y nager.

**[▶ Jouer en ligne](https://starappsbe.github.io/simkoi/)**

SimKoi est dérivé de [Mini SimCity 3D](https://github.com/starappsbe/simcity) : les routes sont devenues des cours d'eau, et les voitures des koi.

## Comment jouer

Vous commencez avec 5 000 ¥ et un petit jardin, sur une grille de 16 × 16 cases. Le jeu s'ouvre en mode lecture : vous observez le jardin et identifiez les koi, sans risque de le modifier. Appuyez sur **✏️ Modifier** pour passer en mode édition, choisissez un outil en bas de l'écran, puis cliquez sur une case. **✅ Terminer** revient au mode lecture.

| Outil | Coût | Effet |
| --- | --- | --- |
| 🌊 Cours d'eau | 50 ¥ | Accueille des koi, et des promeneurs sur ses rives |
| 🌉 Pont | 150 ¥ | Se pose sur un cours d'eau, entre deux rives face à face |
| 🌸 Cerisiers | 100 ¥ | Décor : augmente les offrandes |
| 🎋 Bambous | 80 ¥ | Décor : augmente les offrandes |
| 🪨 Jardin zen | 120 ¥ | Décor : augmente les offrandes |
| ⛩️ Torii | 150 ¥ | Décor : augmente les offrandes |
| 🍵 Maison de thé | 200 ¥ | +10 visiteurs |
| 🏯 Pagode | 500 ¥ | +50 visiteurs |
| 🪴 Bonzaï | 90 ¥ | Décor : augmente les offrandes (pin, ou parfois érable rouge) |
| 🧹 Effacer | 20 ¥ | Libère la case, sans remboursement (effacer un pont laisse le cours d'eau) |

- Des cases d'eau côte à côte forment un étang.
- Des jardins zen côte à côte se rejoignent en un seul grand jardin.
- Il y a environ un koi pour deux cases d'eau, jusqu'à 32.
- Cliquez sur un koi, ou touchez-le, pour connaître sa variété : kohaku, sanke, showa, yamabuki ogon, benigoi, tancho ou asagi. En mode édition, l'outil sélectionné passe d'abord : Effacer agit toujours, et Pont là où un pont est possible.
- **🎏 Variétés** ouvre la collection : toutes les variétés, avec le nombre de koi de chacune dans le jardin. Celles que vous n'avez jamais obtenues sont grisées.
- Plus il y a de visiteurs, plus il y a de promeneurs. Ils ne traversent l'eau que par les ponts.
- Toutes les 5 secondes, les visiteurs laissent 0,50 ¥ chacun en offrande.
- Chaque sorte de décor différente à deux cases ou moins d'une maison de thé ou d'une pagode augmente ses offrandes de 20 %. Avec les cinq sortes, elles doublent ; répéter le même décor n'ajoute rien.

### Croisement des koi

Quand deux koi adultes se croisent dans un étang (au moins 2 × 2 cases d'eau), ils ont parfois un petit, qui devient adulte en une minute et demie. Si le jardin est complet, il prend la place d'un koi de la variété la plus nombreuse, jamais d'un de ses parents.

Vous pouvez aussi choisir les parents, dans un étang ou non : touchez un koi adulte, puis **💞 Croiser**, puis un second adulte, et confirmez (300 ¥). C'est possible en mode lecture comme en mode édition.

Le petit hérite de la variété d'un de ses parents. Certains couples donnent aussi un hybride, qui ne s'obtient que de cette façon : une fois sur quatre pour une naissance spontanée, une fois sur deux si vous avez choisi les parents.

| Parents | Hybride |
| --- | --- |
| Kohaku × Asagi | Goshiki |
| Kohaku × Yamabuki ogon | Hariwake |
| Showa × Yamabuki ogon | Kin showa |
| Tancho × Showa | Tancho showa |
| Sanke × Benigoi | Aka sanke |
| Showa × Benigoi | Hi utsuri |
| Tancho × Sanke | Tancho sanke |

Ces variétés existent réellement, mais leurs parentés sont simplifiées pour le jeu.

Il n'y a pas de naissance dans un jardin partagé.

### Contrôles

- **Clic gauche** : aménager ou effacer (mode édition)
- **Clic gauche + glisser** : tracer un cours d'eau (mode édition)
- **Clic sur un koi** : l'identifier
- **Clic droit + glisser** : tourner la caméra
- **Molette** : zoomer ou dézoomer

Sur écran tactile :

- **Toucher** : aménager ou effacer (mode édition)
- **Glisser un doigt** : tourner la caméra, ou tracer un cours d'eau en mode édition
- **Toucher un koi** : l'identifier
- **Glisser deux doigts** : tourner la caméra
- **Pincer** : zoomer ou dézoomer

### Sauvegarde

Le jardin est sauvegardé automatiquement dans votre navigateur, avec les variétés de ses koi et votre collection. Il n'est pas partagé entre navigateurs ou appareils, et disparaît si vous effacez les données du site. Le bouton **🔄 Nouveau jardin**, en mode édition, permet de recommencer.

Pour conserver une copie ou reprendre la partie sur un autre appareil, passez en mode édition :

- **💾 Exporter** télécharge la sauvegarde complète (budget, cases, variétés des koi et collection) dans un fichier `simkoi-AAAA-MM-JJ.json`.
- **📂 Importer** remplace le jardin actuel par celui d'un fichier exporté, après confirmation.

### Partage

Le bouton **🔗 Partager** copie un lien vers votre jardin tel qu'il est à cet instant. Ceux qui l'ouvrent peuvent le regarder, mais pas le modifier, et leur propre jardin est conservé. Le jardin est contenu dans le lien lui-même : si vous le changez ensuite, partagez un nouveau lien.

## Lancer le jeu en local

Téléchargez le dépôt et ouvrez `index.html` dans un navigateur récent. Il n'y a rien à installer, mais une connexion Internet est nécessaire pour charger Three.js.

## Technique

Tout le jeu (HTML, CSS et JavaScript) tient dans `index.html`. L'affichage 3D utilise [Three.js](https://threejs.org/) r128 et son module OrbitControls, chargés depuis jsDelivr.

## Licence

Ce projet est distribué sous [licence MIT](LICENSE).
