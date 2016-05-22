## Choix techniques :
Le choix du langage de programmation s'est rapidement dirigé vers Python, un langage facile d'utilisation et déjà abordé en classe d'ISN. D'autres choix étaient possibles, comme le C# ou java, mais Python permet de créer un programme fonctionnel plus rapidement et efficacement.

De plus, la communauté de ce langage étant extrêmement bien fournie, nous voulions avoir accès à la grande quantité de modules disponibles allant d'outils pour création d'interfaces graphiques à modules de récupération d'informations météorologiques ou d'actualités.
- Ce dernier point nous a cependant fait choisir la version 2.7 de Python, car la majeure partie de ces modules ne sont faits que pour cette version, dont certains que nous voulions utiliser.
			
Le choix de langage fait, nous devions ensuite nous organiser pour choisir les modules qui conviennent au projet. Le choix a été progressif, aboutissant aujourd'hui à la liste suivante :
- **Pygame**, module permettant de créer une fenêtre de résolution donnée, et afficher du texte et images aux positions souhaitées, en plus de recevoir des événements comme des clics de souris.
- **Pyowm**, module fait pour récupérer les prévisions météo sur le site www.openweathermap.com 
- **Feedparser**, module fait pour récupérer les actualités d'un site donné. Nous l'utilisons pour récupérer les actualités du site LeMonde.fr et les afficher dans l'application Actualités.
- **Pushbullet.py**, module Python officiel du service www.Pushbullet.com qui permet d'envoyer et recevoir des notifications entre plusieurs appareils liés à un même compte. Ici, cliquer sur le titre d'un article LeMonde enverra ce dernier sur notre smartphone pour ensuite lire l'intégralité de l'article.
- **Google Calendar API**, module officiel de Google Developers permettant de récupérer les événements d'un agenda Google quelconque. Nous l'avons lié au compte de Pierre, puisqu'il s'organise avec Google Agenda et y marque les devoirs scolaires, entre autres.
		
L'installation de tous ces éléments est nécessaire pour que le système puisse s'exécuter, et une connexion internet doit également être active pour que ces modules puissent fonctionner. Revenez sur la [page d'accueil](https://github.com/MadeInPierre/HomeCenter) du projet sur GitHub pour les instructions d'installation.

## Structure du système :
Le projet étant complexe, il fallait imaginer et préparer la structure générale du programme avant de se lancer dans le développement. Avant que la formation des groupes ne se fasse, Pierre avait déjà commencé à construire la plateforme générale du système (gérer les écrans, le tactile, les transitions et animations, l'activation des modules, chargement en mémoire des écrans utilisés et déchargement de ceux en fin d'exécution..), dont voici la structure :

- Le système entier est centré sur le fichier `MainSC.py`, qui est le point d'entrée et de sortie du système. Celui-ci initialise le module Pygame qui permet d'afficher une interface graphique, et contient une boucle `while` où chaque tour dans la boucle est une nouvelle image au niveau de l'affichage.
    - En plus de contenir le squelette de notre programme, c'est aussi la partie qui gère les transitions entre écrans et la distribution de messages (événements tactiles, clics, fin de vie d'un écran, demande d'animation d'un écran pour un autre..), en chargeant et déchargeant les éléments dont le système a besoin sur le moment.
    - Cette distribution est organisée : le `MainSC` récupère les événements envoyés par `InputManager` (voir ci-dessous) et les écrans actifs, et les redistribue à tous les autres écrans dans le cas où ceux-ci aient besoin de ces informations.

- Tous les autres éléments permettant le fonctionnement du système entier sont divisés par classes, et généralement également par fichiers (certains fichiers contiennent plusieurs classes, par simple souci de clarté). Chaque classe a un rôle spécifique dans le système, et est utilisée par `MainSC.py` au besoin. Voici la structure de ces classes, et leur rôle :
    - Certaines classes sont liées à la plateforme même, c'est-à-dire les éléments bas-niveau dans le système :
        - **ScreenRedirector**, classe qui donne quel écran doit apparaitre après lequel. Cette classe était au début du projet centrale, mais le système a depuis évolué et nous ne l'utilisons plus que pour le HomeScreen, car elle était censée préparer le fait que l'on puisse personnaliser la position des applis et enregistrer dans des fichiers .txt les destinations, ce que nous n'avons pas pu développer. 
        - **InputManager**, appelée à chaque tour dans la boucle, qui récupère tous les événements donnés par Pygame : touche de clavier appuyée ou relâchée, clic de souris, demande au système de fermer (cliquer sur la croix de la fenêtre sur Windows ne ferme pas l'application mais envoie simplement un événement : à nous de le gérer). Cette classe sélectionne et filtre ces données entrantes, et envoie au MainSC.py uniquement ce dont nous avons besoin.
        - **TouchManager**, qui est appelée dans InputManager à chaque boucle. Celle-ci est centrée sur le tactile : en effet, Pygame ne nous fournit que des clics/touchers et les coordonnées de la position de la souris ou du doigt, et donc rien d'avancé. Sachant que nous voulions faire une interface graphique intuitive, nous avions besoin de gestes tactiles, comme des swypes ou scrolls; et c'est TouchManager qui assure la reconnaissance de gestes et envoi au MainSC.py à chaque tour de boucle.
        - **Helpers** et **AnimationManager**, classes-outils faites par nous-même car très largement utilisées partout dans le système.
					
    - D'autres sont des parties plus concrètes : les applications en elles-mêmes, les récupérateurs de données qui les accompagnent, et les Widgets.
        - Les fichiers de la forme `xxxxScreen.py` sont les écrans ou applications (`HomeScreen` pour l'écran d'accueil, `WeatherScreen` pour l'application météo par exemple) : le travail de Julien est concentré sur `WeatherScreen` et `WeatherCollector`, et le travail de Priscille est sur `TimeScreen`.
        - Les fichiers `xxxxCollector.py` sont comme des assistants à l'application associée : le `CalendarCollector` est celui chargé de récupérer les événements depuis internet, par exemple.
        - `WidgetManage`r, classe qui gère l'affichage des éventuels Widgets présents sur l'écran d'accueil. Les fichiers `xxxxWidget.py` sont les Widgets en eux-mêmes. Nous n'avons pas pu en développer par manque de temps, mais la structure est prête pour un futur développement.

Voici un survol de la structure de notre programme, mais nous n'expliquerons pas la structure de manière plus précise (le rôle des fonctions principales du système dans les classes majeures, par exemple), car là n'est pas le but de cette rédaction.
		
## Structure des applications :
Nous voulons aussi expliquer comment est organisé le code dans le cas d'une seule application.

Une application est une classe, et celle-ci contient trois fonctions principales et indispensables :
- La fonction `__init__()`, appelée automatiquement par Python dès la création d'un objet de cette classe. C'est ici que nous initialisons tout : chargement des images, création des variables globales, définition d'états généraux de l'application… Considérons cette fonction comme le démarrage de l'application.
- La fonction `Update()`, qui est appelée par le `MainSC` à chaque tour de boucle quand l'application est active. C'est ici qu'on fait des calculs de position pour l'avancement des animations, qu'on gère l'arrivée d'événements envoyés par le `MainSC`, change les positions et états de variables… C'est la partie "intelligence" et "calculs" de l'application.
- La fonction `Draw()`, appelée juste après `Update()`, est la partie où l'on dessine tous les éléments à l'écran.
		
Cette division Update/Draw est volontaire : nous aurions pu tout mettre dans une seule fonction, mais avons choisi de diviser par souci de clarté et organisation.
		
