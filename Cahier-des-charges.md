#**CAHIER DES CHARGES** 

## **1 - Contexte**
Flaxib est une jeune startup réunionnaise qui a pour vocation d’accroître l’utilisation des transports en commun en milieu urbain et plus généralement de diminuer la part de l’utilisation de la voiture individuelle au quotidien.
L’équipe de Flaxib, dans le cadre d’un partenariat avec la CINOR (Communauté d’Intercommunalité du Nord de La Réunion), s’intéresse particulièrement à l’automatisation du graphicage des circuits de transport scolaire réunionnais.
Le graphicage est une technique utilisée dans le domaine du transport de voyageurs pour organiser et prévoir rationnellement les trajets des véhicules.
Le but du Graphicage Scolaire est de pouvoir générer les trajets des véhicules de ramassage en fonction des domiciles (D) et des écoles (E) de chaque élèves. La plus-value réside dans la capacité à minimiser la quantité de véhicules utilisés et à minimiser le temps du ramassage scolaire.




## **2 - Problèmes**
Notre objectif principal est de trouver le chemin le plus court (et non le plus rapide) pour l’optimisation de la logistique scolaire. Nous devrons prendre en compte la topologie de l’île de la Réunion tel que l’altitude, les virages ou encore la largeur de certains axes.

Le projet consiste à définir l’impact de la cartographie réunionnaise sur les temps de trajet des transports scolaire.
Soit le calcul du temps de passage d'un bus sur une arête (entre 2 nœuds) d'une carte.




## **3 - Objectifs du projet **
 Notre implication sur le projet :
Grâce aux informations obtenues avec la BDTOPO d’IGN, nous avons générer des cartes permettant d’établir une cartographie de l’île grâce à QGIS. Pour estimer le temps de trajet le plus court entre les stations et les établissements, nous allons prendre en compte les différentes arêtes entre les nœuds pour estimer une durée. Les valeurs que nous allons trouver pourront être mises en parallèle avec les données fournis par IGN, ou par des expériences faites en temps réelles.
Afficher la voirie va nous permettre de faire le tri sur les données à prendre en compte. De nombreux facteurs externes peuvent influencer sur le temps de trajet entre 2 nœuds.
        	Nous allons proposer un comparatif des algorithmes de résolution du problème de prédictibilité des temps de trajet. Pour l’instant nous avons fait le choix d’utiliser l’algorithme de DIJKSTRA. 
        	On utilisera les bibliothèques que fournit PGRouting pour utiliser l’algorithme de DIJKSTRA dans le calcul du plus court trajet. 



## **4 - Attendus finaux**

Les attendus finaux sont un livrable présenté sous forme de code donnant le calcul du plus court trajet.
Un rapport reprenant les étapes du projet et nos différentes étapes de résolution.
Si le temps est suffisant, une page web permettant l’affichage de nos résultats grâce à une cartographie qui montre le trajet calculé.




## **5 - Dates importantes **

Soutenance de mi-parcours (15 minutes) : 16 décembre 2022
Soutenance 3 avril (12 minutes) : uniquement pour les 4eme année et leur départ
Soutenance de fin de projet : pas de date précise pour le moment 
