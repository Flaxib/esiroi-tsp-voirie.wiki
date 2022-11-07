# Round 3 (rendu attendu au 18/11)

Compte rendu : *Lien du fichier sur google drive*

- Faire un tableau comparatif (pour/contre) pour évaluer IGN API et PGRouting
- Créer le [[product backlog](https://www.unow.fr/blog/le-coin-des-experts/product-backlog-projet-scrum/)](https://www.unow.fr/blog/le-coin-des-experts/product-backlog-projet-scrum/) listant les [[User Story](https://www.atlassian.com/fr/agile/project-management/user-stories)](https://www.atlassian.com/fr/agile/project-management/user-stories) envisagé à l’heure actuelle. (vos pouvez créer sur [[Trello](https://trello.com/)](https://trello.com/) on ne le fera sous notion on est limité en terme de block)
- Première étape de code, “Afficher la voirie sur une carte” : 
- BDD : PostgreSQL + utiliser PGRouting pour peupler la BDD avec un BD TOPO
- Serveur : Python + Django (Serveur d’API)
- Client : Leaflet + Vuejs

# Semaine 2

Compte rendu : *Lien du fichier sur google drive*

- Compléter le schéma initié lors de la réunion : Avoir une vision d’ensemble de l’application, identifier les problématique liées aux données, vous pouvez aussi faire un zoom sur votre partie d’intervention. Exporter les schéma en .excalidraw et JPG)
- Faire un exemple avec 4 stations et 1 établissement  (sans coder)
- Faire une première évaluation (pours et contres) de la création du graphe (station/établissement) entre :
- PGRouting avec un traitement préalable sur les poids 
- Utilisation de IGN API

# Semaine 1

Compte rendu : *[[Lien du fichier sur google drive](https://drive.google.com/file/d/1_kDY_Iud2vC3CoBgkZrtvGnk0uNiwGIK/view?usp=share_link)](https://drive.google.com/file/d/1_kDY_Iud2vC3CoBgkZrtvGnk0uNiwGIK/view?usp=share_link)*

- Création du document “Objectif du projet” → *[[lien vers le document](https://docs.google.com/document/d/17F4Ehb43lLo27gZf3HtqPsgQoJgi-hxYKBNGhSx9vyk/edit?usp=sharing)](https://docs.google.com/document/d/17F4Ehb43lLo27gZf3HtqPsgQoJgi-hxYKBNGhSx9vyk/edit?usp=sharing)*
~~~~   → Sujet Global (Graphicage Scolaire)
   → Objectif particulier (utiliser des temps de parcours (au plus proche de la réalité terrain) comme poids des graphes)
- Prendre en main le logiciel QGis ([lien du site](https://www.qgis.org/fr/site/)) qui vous permettra d’exploration de données cartographique à moindre coût.
- Explorer les données les données de voirie provenant du [GéoServices de l’IGN](https://geoservices.ign.fr/) relative à Saint Denis. ([ici les données pour La Réunion](https://geoservices.ign.fr/ressource/182364))
*Pour ces sujets nous utilisons les données de type “BD TOPO” je vous invite à faire un point sur les différents types de données. (de manière succincte)*
- Avoir une première compréhension de PGRouting ([https://workshop.pgrouting.org/2.7/en/index.html](https://workshop.pgrouting.org/2.7/en/index.html)). Le “document” est bien fait avec des exemples et résultats, il y a aussi de la ressource sur Youtube au sujet de PGRouting