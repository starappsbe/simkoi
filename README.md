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
- **🎏 Variétés** ouvre la liste de toutes les variétés, avec le nombre de koi de chacune dans le jardin. Les variétés absentes y figurent avec 0.
- Pour croiser deux koi, touchez le premier, puis **💞 Croiser**, puis le second, et confirmez (300 ¥). Voir [Croisements](#croisements).
- Plus il y a de visiteurs, plus il y a de promeneurs. Ils ne traversent l'eau que par les ponts.
- Toutes les 5 secondes, les visiteurs laissent 0,50 ¥ chacun en offrande.
- Chaque sorte de décor différente à deux cases ou moins d'une maison de thé ou d'une pagode augmente ses offrandes de 20 %. Avec les cinq sortes, elles doublent ; répéter le même décor n'ajoute rien.

### Croisements

Six variétés ne naissent que d'un croisement. Une paire compatible donne la nouvelle variété une fois sur deux ; sinon, et pour toutes les autres paires, le petit a la variété d'un de ses parents. Les variétés existent réellement, mais leurs parentés sont simplifiées pour le jeu.

<details>
<summary>Voir les paires compatibles</summary>

| Parents | Nouvelle variété |
| --- | --- |
| Asagi × Sanke | Goshiki |
| Yamabuki ogon × Kohaku | Hariwake |
| Yamabuki ogon × Showa | Ki utsuri |
| Benigoi × Showa | Hi utsuri |
| Tancho × Sanke | Tancho sanke |
| Tancho × Showa | Tancho showa |

</details>

- Le croisement est possible en mode lecture comme en mode édition, mais pas dans un jardin partagé.
- Quand le jardin est plein, un koi de la variété la plus nombreuse laisse sa place au petit. Ce n'est jamais un de ses parents.
- Une variété découverte le reste, même si ses koi disparaissent. **🔄 Nouveau jardin** efface aussi les découvertes.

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

Le jardin est sauvegardé automatiquement dans votre navigateur, avec les variétés de ses koi et vos découvertes. Il n'est pas partagé entre navigateurs ou appareils, et disparaît si vous effacez les données du site. Le bouton **🔄 Nouveau jardin**, en mode édition, permet de recommencer.

### Partage

Le bouton **🔗 Partager** copie un lien vers votre jardin tel qu'il est à cet instant. Ceux qui l'ouvrent peuvent le regarder, mais pas le modifier, et leur propre jardin est conservé. Les variétés de koi ne sont pas dans le lien : vos créations n'y apparaissent pas. Le jardin est contenu dans le lien lui-même : si vous le changez ensuite, partagez un nouveau lien.

## Lancer le jeu en local

Téléchargez le dépôt et ouvrez `index.html` dans un navigateur récent. Il n'y a rien à installer, mais une connexion Internet est nécessaire pour charger Three.js.

## Technique

Tout le jeu (HTML, CSS et JavaScript) tient dans `index.html`. L'affichage 3D utilise [Three.js](https://threejs.org/) r128 et son module OrbitControls, chargés depuis jsDelivr.

## Licence

Ce projet est distribué sous [licence MIT](LICENSE).
