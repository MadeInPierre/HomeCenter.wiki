## Compatibilité :
Le système d'exploitation tourne sur la plateforme Raspberry Pi fonctionnant sous linux Debian, connecté à un écran tactile. Notre interface sera développée avec Python 2.7. Il peut aussi fonctionner sur ordinateur ayant python 2.7 sans l'utilisation du tactile (mais avec la souris).

## Contexte :
Nous avons conçu ce projet dans le cadre de l'enseignement de spécialité d'Informatique et Science du Numérique durant l'année 2015-2016 en tant que projet final pour le baccalauréat.

## Contraintes :
Notre principale contrainte est le temps : c'est pour cela que nous avons dû définir des priorités dans nos objectifs, et développer suivant ces priorités afin d'avoir un système le plus complet possible même sans avoir tout développé. Les parties non réalisées seront vues ainsi comme un approfondissement possible de notre projet.

Il faut faire tester le système par des personnes qui ne connaissent pas le projet, et adapter l'application si elle n'est pas intuitive pour que le résultat se rapproche le plus possible d'un réel produit typiquement commercialisable.

Notre projet étant une plateforme il était indispensable de trouver un moyen de transfert des fichiers/dossiers entre les camarades du groupe. Ainsi lorsque l'un de nous développe depuis son ordinateur le programme est modifié automatiquement sur ceux des autres membres du groupe. Nous avons choisi d'utiliser pour cela Google Drive qui est simple d'installation, gratuit et plutôt efficace.

Et tant donné que notre projet est un projet de groupe, il est important d'avoir une bonne cohésion afin d'avancer dans notre projet.

Notre projet consiste à donner un accès rapide aux applications réellement utiles à l'utilisateur, nous devions donc nous concentrer uniquement sur celles-ci en priorité.

## Le programme doit pouvoir :
* Gérer les transitions d'écrans, l'affichage, la gestion des ressources, le traitement des entrées tactiles (reconnaissance de gestes) et distributions de ces entrées vers les applications actives. Cette partie a majoritairement déjà été développée par Pierre en début d'année, ce qui nous permet de nous concentrer sur la partie concrète de l'interface, soit les points suivants.   
    * Comporter plusieurs applications graphiques et tactiles, dont :
    * La météo c'est à dire l'affichage des prévisions météorologiques sur les 7 prochains jours, prises d'internet.
    * Les news (Le monde, figaro, le point) c'est à dire l'affichage des grands titres de l'actualité avec un design épuré.
    *  Une application regroupant Horloges Mondiales/Chronomètre/Minuteur soit les fonctions indispensables liées au temps.
    * Un calendrier avec notifications et consultation de l'agenda personnel (sur Google Calendar) de l'utilisateur, avec vue mensuelle et journalière.
    * Un code au déverrouillage afin que l'interface, soit plus ergonomique et complète.

* Certaines de ces applications vont utiliser des modules existants faits par les entreprises responsables du service que nous allons utiliser, comme la récupération de notifications Facebook, météo, calendrier…     

## Exemple d'utilisation :

Prenons par exemple un étudiant, il peut; consulter ses devoirs et planifier ses journées avec l'application calendrier, se chronométrer, s'organiser en fonction de la météo et consulter l'actualité au réveil. Le projet est donc dans ce cas-là une assistance qui va lui permettre d'optimiser son temps.
