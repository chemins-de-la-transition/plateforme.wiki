# YesWiki

## Contexte

La plate-forme V1 des chemins de la transition va finalement être réalisée avec [YesWiki] (cf. [wiki de la plate_forme](https://github.com/chemins-de-la-transition/plateforme/wiki/Wiki-de-la-platefome-Chemins-de-la-Transition#option-techno)).
Ce choix a surtout été fait suite à la [[Rétrospective du 3 août]].

## Présentation

[YesWiki] est l'une des technologies de Wiki qui permet d'avoir un site facilement modifiable par l'utilisateur.
Parmi la communauté des utilisateurs, nous avons la [ferme à wikis](https://colibris-wiki.org/) des Colibris.
Cette technologie peut-être [sémantique] grâce à l'utilisation de la version bêta [Doryphore].
La version actuelle stable est [Cercopithèque].
Nous utilisons d'ailleurs la version [Cercopithèque] pour notre [gare centrale](http://lescheminsdelatransition.org/garecentrale).

## Installation

### [YesWiki] [Cercopithèque]

L'installation de [YesWiki] est bien documenté sur la page suivante : https://yeswiki.net/?DocumentationInstallation.

### [YesWiki] [Doryphore]

La version [YesWiki] [Doryphore] étant encore en statut bêta, elle n'est pas accessible directement depuis la page de téléchargement habituelle.
Comme énoncé sur la page [Doryphore], vous devez vous rendre sur la page suivante pour trouver la dernière version [Doryphore] : https://yeswiki.net/?PageCreer.

### Astuces de paramétrage pour les deux versions

La documentation de [YesWiki] est plutôt fourni.
Toutefois, si le serveur hébergeant le [YesWiki] n'est pas doté d'un [serveur smtp][smtp], n'oubliez pas d'ajouter les lignes suivantes dans le fichier `wakka.config.php` pour profiter des fonctionnalités pour envoyer des e-mails.

```
'contact_mail_func' => 'smtp',
'contact_smtp_host' => 'ssl://smtp.example.org:465',
'contact_smtp_user' => 'login@example.org' ,
'contact_smtp_pass' => 'MOT_DE_PASSE_EN_CLAIR' ,
```

[YesWiki]: https://yeswiki.net/
[GoGoCarto]: https://gitlab.adullact.net/pixelhumain/GoGoCarto
[sémantique]: https://www.semantic-mediawiki.org/wiki/Semantic_Web
[Cercopithèque]: https://yeswiki.net/?CercopithequE
[Doryphore]: https://yeswiki.net/?Doryphore
[smtp]: https://fr.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol