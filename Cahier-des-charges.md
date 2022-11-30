# CAHIER DES CHARGES


## Contexte

Flaxib est une jeune startup réunionnaise qui a pour vocation d’accroître l’utilisation des transports en commun en milieu urbain et plus généralement de diminuer la part de l’utilisation de la voiture individuelle au quotidien.

L’équipe de Flaxib, dans le cadre d’un partenariat avec la CINOR (Communauté d’Intercommunalité du Nord de La Réunion), s’intéresse particulièrement à l’automatisation du graphicage des circuits de transport scolaire réunionnais.

Le graphicage est une technique utilisée dans le domaine du transport de voyageurs pour organiser et prévoir rationnellement les trajets des véhicules.
Le but du Graphicage Scolaire est de pouvoir générer les trajets des véhicules de ramassage en fonction des domiciles (D) et des écoles (E) de chaque élèves. La plus-value réside dans la capacité à minimiser la quantité de véhicules utilisés et à minimiser le temps du ramassage scolaire.

Dans le contexte de La Réunion, la topologie de l’île joue un rôle sur les temps de trajet des transports scolaires. L’altitude, les routes de montagne ou encore la largeur de certains axes routiers sont des exemples de facteurs extérieurs à prendre en compte dans le calcul des trajets. Dans notre cas, on ne cherche donc pas à trouver le chemin le plus rapide qui s’appuie sur la distance pour ses calculs. La recherche du chemin le plus court est donc plus intéressante à prendre en compte au vu de la cartographie, pour l’optimisation de la logistique scolaire.

## Objectifs du projet 

 Notre implication sur le projet se résume à définir l’impact de la cartographie réunionnaise sur les temps de trajet des transports scolaire

Grâce aux informations obtenues avec la BDTOPO d’IGN, nous pouvons générer des cartes permettant d’établir une cartographie de l’île grâce au logiciel QGIS (système d'information géographique).

Afficher la voirie va nous permettre de faire le tri sur les données à prendre en compte, avec la possibilité d’en rajouter. Les tronçons de routes (arêtes) affichés seront séparés les uns des autres par des nœuds. Un nœud représente donc une intersection entre 2 arêtes.

Pour estimer le temps de trajet le plus court entre les stations et les établissements, nous allons nous focaliser sur le temps de trajet entre deux nœuds en prenant en compte les nombreux facteurs externes vu précédemment. 

Pour se faire nous allons utiliser le logiciel PGRouting, un extension pour les calculs d’itinéraires sur PostgreSQL. On pourra retrouver des libraires contenant l’algorithme de DIJKSTRA ou encore l’algorithme A* dans notre cas. Nous allons proposer un comparatif des algorithmes de résolution du problème de prédictibilité des temps de trajet. Pour l’instant nous avons fait le choix d’utiliser l’algorithme de DIJKSTRA.

 Grâce à la base de données fournie on pourra trouver les temps de trajet des arêtes à l’aide de requêtes Python. 

Nos résultats seront visualisés côté client grâce aux outils Leaflet et VueJS.

 Les valeurs que nous allons trouver seront mises en parallèle avec les données fournies par IGN, ou avec des expériences en temps réel.

Les attendus finaux sont : 
- Un livrable présenté sous forme de code donnant le calcul du plus court trajet.
- Un rapport reprenant les étapes du projet et nos différentes étapes de résolution.
- Si le temps est suffisant, une application permettant l’affichage de nos résultats grâce à une cartographie montrant le trajet.



## Périmètre

Les limites du projet seront en grande partie le temps. La difficulté du projet a été simplifié pour s’accorder à nos niveaux de compétences et ne se concentrera que sur les arêtes, pour ces prochains mois. La prédiction du trajet le plus court entre stations et établissements ne sera pas prise en compte. Le projet ne sera effectué que sur l’île de la Réunion



## Fonctionnalités

La finalité du projet est d’afficher à l’aide d’une application le temps parcouru par un transport scolaire sur une arête choisie par l’utilisateur. 

## Ressources

Durant ce projet aucune ressource matérielle ne sera utilisée, la grande partie se faisant sur l’utilisation de base de données.

Compétences et contraintes 

Les compétences dans ce projet seront : 

- La manipulation d’une base de données ainsi que la bonne compréhension du CRUD. La difficulté réside dans le contexte de son utilisation. Nous devrons faire face à certains problèmes que nous n’avons pas rencontrés ou étudiés dans un cadre universitaire. 
- L’utilisation de langages de programmation comme Python et JavaScript. Des bases sont déjà acquises de la part des 2 étudiants.
- L’utilisation de Django et VueJS. Une phase d’apprentissage devra se dérouler pour maîtriser pleinement ces outils.
- L’utilisation de Logiciel pour le calcul du plus court trajet. Une prise en main est nécessaire afin de comprendre le principe de chacun en profondeur. Première utilisation pour les 2 étudiants.


## Délais
Plusieurs soutenances sont déjà prévues pour l’organisation du projet, dont les dates sont affichées ci-dessous.
- Soutenance de mi-parcours (15 minutes) : 16 décembre 2022
- Soutenance du 3 avril 2023 (12 minutes) : seulement pour les 4ème année. Le jour de leur départ du projet.
- Soutenance de fin de projet : date à confirmer.
