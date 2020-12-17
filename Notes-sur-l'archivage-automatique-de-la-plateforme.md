# Notes sur l'archivage automatique de la plateforme

## Sommaire

 - [Connexion sécurisée SSH](#Connexion-sécurisée-SSH)
 - [FTP sur SSH](#FTP-sur-SSH)
 - [script PHP pour mysqldump - sauvegarde automatique de la base de données](#script-PHP-pour-mysqldump---sauvegarde-automatique-de-la-base-de-données)
 - [mise en place de la sauvegarde régulière CRON sur OVH](#mise-en-place-de-la-sauvegarde-régulière-CRON-sur-OVH)
 - [script pour automatiser la copie FTP sur SSH](#script-pour-automatiser-la-copie-FTP-sur-SSH)
 - [automatisation des sauvegardes en local - CRON](#automatisation-des-sauvegardes-en-local---CRON)

### Connexion sécurisée SSH

_L'accès au serveur OVH de façon sécurisée permet de réduire les risques de piratage mal-intentionné._

* _[Source possible](https://www.ovh.com/manager/web/#/configuration/hosting/lescheminsdelatransition.org?tab=FTP)_
* [Doc OVH](https://docs.ovh.com/fr/hosting/mutualise-le-ssh-sur-les-hebergements-mutualises/)

L'offre d’hébergement OVH des CdlT bénéficie-t-elle d’un accès SSH ?
* --> oui : où trouver les infos ?
* --> non : upgrader l'offre d'hébergement ?
(OVH veut peut-être proposer ce type de service en option : 
[Cloud archive](https://www.ovhcloud.com/fr/public-cloud/cloud-archive/) / [Lien tarifs](https://www.ovhcloud.com/fr/public-cloud/prices/#473)

Installation ssh côté serveur (généralités) et côté client, quelques tutos pouvant servir de base : 
* https://www.numelion.com/installer-et-configurer-un-serveur-ssh-avec-openssh.html (vidéo + texte)
* https://www.youtube.com/watch?v=eTADD4lrA5Q (vidéo)
* https://doc.ubuntu-fr.org/ssh (texte et code, assez synthétique)


### FTP sur SSH

### script PHP pour mysqldump - sauvegarde automatique de la base de données

* _[Source possible](https://forum.ovh.com/showthread.php/82587-Dump-SQL)_
* _[Source possible, mode tutoriel](http://www.responsive-mind.fr/script-sauvegarde-shell/)_

### mise en place de la sauvegarde régulière CRON sur OVH

_[Source possible](https://www.ovh.com/manager/web/#/configuration/hosting/lescheminsdelatransition.org?tab=CRON)_

### script pour automatiser la copie FTP sur SSH

### automatisation des sauvegardes en local - CRON

[Source OVH](https://docs.ovh.com/fr/hosting/mutualise-taches-automatisees-cron/)