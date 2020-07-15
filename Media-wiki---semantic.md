# Media wiki + semantic

## Contexte

La plate-forme V1 des chemins de la transition va être réalisée avec [Media Wiki] + [Semantic Media Wiki] pour être connectée à [GoGoCarto] (cf. [wiki de la plate_forme](https://github.com/chemins-de-la-transition/plateforme/wiki/Wiki-de-la-platefome-Chemins-de-la-Transition#option-techno)).

## Présentation

 - [Media Wiki] est l'une des technologies utilisées par [Wikipedia] est permet d'avoir un site facilement modifiable par l'utilisateur.
 - [Semantic Media Wiki] est une extension de [Media Wiki] qui permet de le rendre [sémantique].
 - le site du [Movilab] utilise entre utre ces deux technologies pour un rendu et une expérience d'utilisation qui se rapproche de ce qui est recherché (cartographie, expérience voyageur, etc) 

## Installation

### Media wiki

 - L'installation de [Media Wiki] est très bien expliquée ici : [Manual:Installation_guide](https://www.mediawiki.org/wiki/Special:MyLanguage/Manual:Installation_guide).
 - Bien penser à sauvegarder le fichier `LocalSettings.php` à la racine du site internet à la fin de l'installation.

### Semantic Media wiki

 - L'installation de l'extension [Semantic Media Wiki] est très bien expliquée ici : [Help:Installation](https://www.semantic-mediawiki.org/wiki/Help:Installation) et là : [Installation/Quick_guide](https://www.semantic-mediawiki.org/wiki/Help:Installation/Quick_guide).
 - *Remarque* : au moment d'exécuter la commande `composer update --no-dev`, si votre installation de composer est en local, préférez `php composer.phar update --no-dev`

### Skin chameleon

 - [Media Wiki] utilise le skin [Chameleon]. L'aide pour l'installation est disponible sur le [github dédié](https://github.com/ProfessionalWiki/chameleon/blob/master/docs/installation.md)

[Media Wiki]: https://www.mediawiki.org/wiki/MediaWiki
[Semantic Media Wiki]: https://www.semantic-mediawiki.org/wiki/Semantic_MediaWiki
[GoGoCarto]: https://gitlab.adullact.net/pixelhumain/GoGoCarto
[Wikipedia]: https://www.wikipedia.org/
[sémantique]: https://www.semantic-mediawiki.org/wiki/Semantic_Web
[Movilab]: https://movilab.org/wiki/Accueil
[Chameleon]: https://www.mediawiki.org/wiki/Skin:Chameleon
