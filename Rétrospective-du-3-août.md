# Rétrospective sur les choix technologiques pour la plate-forme V1 des chemins de la transition. 

_Discussion entre Pierre et Jérémy, 3 août 2020_

 - Rappel : **WordPress + GoGoCarto** non retenu : Wordpress trouve peu d'énergie dans l'équipe et l'outil est davantage tourné vers la création de Blog (cf. [[Réunion-du-9-juillet]]).
 - Besoin d'un wiki : car nous devons permettre aux utilisateurs de créer des fiches pour documenter les formations, les lieux, etc
    - **GoGoCarto** n'étant pas un wiki, nous ne pouvons pas l'utiliser seul. (La carte https://presdecheznous.fr/ utilise GoGoCarto seul pour l'ensemble du site internet car les informations qui y sont stockées sont succinctes).
    - Proposition Semantic Media Wiki ou YesWiki
 - **[Semantic Media Wiki](Media-wiki---semantic)**
    - Fluide à utiliser (cf. https://movilab.org/wiki/) :+1: 
    - Wiki struturé permettant de définir des modèles :+1: 
    - Installation compliquée mais nous pouvons être accompagnés par un développeur de la communauté Semantic Media Wiki
   - Administration complexe (et dont les compétences ne sont pas encore dans l'équipe) :-1:
   - l'extension Semantic Media Wiki permet d'avancer dans le web semantic :+1:
   - Cartographie disponible sans nécessairement utiliser GoGoCarto :+1:
   - Permettrait de créer un lien avec la communauté Semantic Media Wiki :+1:
   - Outils très utilisé dans le monde entier et stable :+1:
 - **YesWiki**
    - Fluide à utiliser (si on prend soin de mettre peu d'information à chaque page) :+1:
    - Wiki moins structuré mais il possible de créer des formulaires servant de modèles
    - Installation simple (nous avons déjà YesWiki pour http://lescheminsdelatransition.org/garecentrale/?PlateForme) :+1:
    - Administration très simple (même pour les débutants), compétences et disponibilité de Jérémy :+1:
    - Cartographie disponible sans nécessairement utiliser GoGoCarto :+1:
    - La version Doryphore permet de rendre le contenu des formulaires web semantic :+1:
    - l'équipe de développement de YesWiki est plus petite que Semantic Media Wiki (moins stable) :-1:
	
Le calendrier visé (plateforme V1 début août) nous incite à mettre en place un outil avant d'avoir l'ontology et de compléter l’ontologie au fil de l'eau (_Discovery driven_). Si nous avions déjà l’ontologie, nous pourrions alors choisir l'outil qui lui est le plus adapté (_Ontology driven_). Et donc effectivement, Semantic Media Wiki ne serait peut-être pas le bon outil si nous faisions cette méthode.

**Proposition**

 - suite à cette rétrospective, nous proposons de basculer la plate-forme V1 sur YesWiki (version Doryphore), principalement en raison du calendrier et qu'il y aura une V2 sur SemApps fin 2020 qui sera l'outil définitif.