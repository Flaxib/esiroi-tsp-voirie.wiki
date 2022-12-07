# CAHIER DES CHARGES


## Contexte
Flaxib est une jeune startup réunionnaise qui a pour vocation d’accroître l’utilisation des transports en commun en milieu urbain et plus généralement de diminuer la part de l’utilisation de la voiture individuelle au quotidien.

L’équipe de Flaxib, dans le cadre d’un partenariat avec la CINOR (Communauté d’Intercommunalité du Nord de La Réunion), s’intéresse particulièrement à l’automatisation du [graphicage](https://fr.wikipedia.org/wiki/Graphicage_(transport)) des circuits de transport scolaire réunionnais.

Le graphicage est une technique utilisée dans le domaine du transport de voyageurs pour organiser et prévoir rationnellement les trajets des véhicules.
Le but du Graphicage Scolaire est de pouvoir générer les trajets des véhicules de ramassage en fonction des domiciles (D) et des écoles (E) de chaque élèves. La plus-value réside dans la capacité à minimiser la quantité de véhicules utilisés et à minimiser le temps du ramassage scolaire.

Dans le contexte de l’île de la Réunion, la cartographie de montagne qui est présente influe sur le temps de trajet des transports scolaires. L’altitude, la [tortuosité](http://www.formules-physique.com/categorie/1454) de certaines routes ou encore la largeur de certains axes routiers, sont des exemples de paramètres qui peuvent affecter le trajet d’un bus de transport scolaire, en plus de son gabarit. La distance ne peut donc pas être utilisée pour le calcul des trajets car elle est influencée par la topologie. C’est pourquoi, il est plus intéressant de prendre en compte le temps de parcours. Il faut donc trouver le moyen d’optimiser le temps de trajet en trouvant le chemin le plus court, en s’appuyant sur le poids des arêtes. Une arête représente une portion de route qui se situe entre deux nœuds (une intersection). Ainsi en utilisant un SIG (Système d’Information Géographique) tel que QGIS, il est possible de représenter sur une carte les informations que l’on chargera depuis une base de données.

Grâce aux données fournies par l’Institut national de l’information géographique et forestière (IGN), nous avons accès à une base de données ([BD TOPO](https://geoservices.ign.fr/bdtopo)) regroupant toutes les informations géographiques de l’île de la Réunion, dont les tronçons de route. Elle concentre plusieurs informations comme la largeur de routes, le sens des voies, … Cette base de données ne prend pas en compte le temps de parcours sur les tronçons, car la cartographie n’est pas précisée. A l’aide des informations données,  il est toutefois possible de connaître une estimation de ce temps. PGRouting est une librairie Open Source qui peut être étendue, qui fournit une grande variété d'outils pour la recherche de plus courts chemins.  Il sera donc utilisé dans l’estimation du plus court chemin. Grâce aux algorithmes fournis par PGRouting, il est possible de calculer les trajets les plus courts entre les stations et les établissements.

	Ainsi la cartographie de l’île est l’élément majeur à prendre en compte lors des trajets les plus courts des transports scolaires. Ce [schéma](https://excalidraw.com/#json=FwHhJoRLmld5QEPfkGOKs,d6TMX4aDUXk7D6JV0vFzCA) permet de récapituler ce qui a été dit.


## Objectifs du projet 

 Notre implication sur le projet se résume seulement aux calculs du temps de parcours d’un bus sur un tronçon de route, en prenant en compte les poids en termes de temps sur la topologie donnée. Les calculs algorithmiques pour les estimations de trajets entre les stations et les établissements ne seront pas traités dans ce trajet.

Grâce aux informations obtenues avec la BDTOPO d’IGN, nous pouvons générer des cartes permettant d’établir une cartographie de l’île grâce au logiciel QGIS (système d'information géographique).

Pour estimer le temps de trajet le plus court sur une arête, nous allons nous focaliser sur le temps de trajet entre deux nœuds en prenant en compte les nombreuses contraintes externes liées à la cartographie de l’île. On aura entre autres, la largeur des voies, le gabarit du bus, la tortuosité des routes pour savoir si ce sont des routes de montagne, la congestion du trafic routier, les feux rouges, les sens interdits, la limitation de vitesse, l’angle des virages,... Pour se faire nous allons utiliser le logiciel PGRouting, un extension pour les calculs d’itinéraires sur PostgreSQL. On pourra retrouver des libraires contenant l’algorithme de DIJKSTRA ou encore l’algorithme A*. Un comparatif des algorithmes de résolution du problème de prédictibilité des temps de trajet sera envisageable en temps que travail secondaire, suivant l’avancé du projet. 

	Un benchmark entre l’utilisation de l’IGN API et PGRouting pour le calcul de temps de trajet le plus court sera effectué préalablement.
 Grâce à la base de données fournie, on pourra trouver le temps de trajet d’un bus sur une arête à l’aide de requêtes Python, et Django. 
Nos résultats seront visualisés côté client grâce aux outils Leaflet et VueJS. Le but est d’afficher le temps nécessaire pour parcourir un tronçon de route via une application web.

 Les valeurs que nous allons trouver seront mises en parallèle avec les données fournies par IGN, ou avec des expériences en temps réel.

Les attendus finaux sont : 

* Un livrable présenté sous forme de code donnant le calcul du trajet sur un tronçon de route.
* Un rapport reprenant les étapes du projet et nos différentes étapes de résolution.
* Une webApp interactive montrant le temps de parcours.

La réalisation de ce projet se fera avec l’utilisation de la méthode SCRUM, avec des périodes de sprint de 20 points. La période des sprints est de 2 semaines.


## Périmètre

Notre zone d’action dans ce projet se situe dans le calcul du temps sur un axe donné, et l’affichage de ce résultat à l’aide d'une application web interactive pour l’utilisateur. La BD TOPO fournit les informations nécessaires à la bonne réalisation du projet. Le calcul des temps de trajet entre stations et établissements sort de notre jeu d’action, par manque de temps donné pour le projet. 



## Fonctionnalités

La finalité du projet est d’obtenir une webApp interactive qui prend la BDTOPO comme base de données. Les calculs des temps sur la voirie en fonction du gabarit du véhicule, seront affichés grâce à Leaflet.


## Ressources

Durant ce projet aucune ressource matérielle ne sera utilisée, la grande partie se faisant sur l’utilisation de la base de données IGN.


Compétences

Les compétences dans ce projet seront : 

* La manipulation d’une base de données ainsi que la bonne compréhension des requêtes. L’utilisation dans un contexte réel sera l’occasion de mettre à profit ce qui a été vu lors des cours universitaires. 

* L’utilisation de langages de programmation comme Python et JavaScript, et l’utilisation de Django et VueJS. 

* L’utilisation de Logiciel pour le calcul du plus court trajet. PGRouting, PostgreSQL. 

* Des compétences dans l’utilisation des SIG (Système d’Information Géographique).
  On aura principalement Leaflet et QGIS.
  Les SIG sont des logiciels permettant de représenter et de travailler avec des données liées à des coordonnées géographiques. On peut les voir comme 
  l’hybridation entre des logiciels de gestion de base de données, de dessin vectoriel et de traitement de l’image. Ils réunissent en une même interface 
  les fonctionnalités de ces trois types d’application et y ajoutent nombre d’opérations rendues possibles par leur combinaison.



## Délais
Plusieurs soutenances sont déjà prévues pour l’organisation du projet, dont les dates sont affichées ci-dessous.
Soutenance de mi-parcours (15 minutes) : 16 décembre 2022
Soutenance du 3 avril 2023 (12 minutes) : seulement pour les 4ème année. Le jour de leur départ du projet.
Soutenance de fin de projet : date à confirmer.