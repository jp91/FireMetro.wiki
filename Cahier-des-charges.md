# **Cahier des charges**

## Contexte

L'université d'Evry propose à ses étudiants de développer des applications libres pour le système d'exploitation FireFox OS. Un projet de développement d'une application métro existait déjà mais cette dernière a été abandonnée car non fonctionnelle et obsolète.
C'est pourquoi, il a été demandé à deux étudiants de développer une nouvelle application qu'on nommera FireMetro.

## Besoins

Les utilisateurs de FireFox OS ont exprimés leurs besoin d'avoir une application permettant d'obtenir des informations sur les métros dans un premier temps partout en France puis dans une second temps partout à l'étranger.

Il doit être possible de visualiser le plan, les horaires, les itinéraires et la gare la plus proche.

Les données de transport doivent être à jour à chaque visite de l'utilisateur sur l'application.

## Contraintes

Les contraintes sont les suivantes:

Les cartes utilisées sont celles d'Open Street Map
Ces cartes doivent pouvoir être utilisées en ligne ou hors ligne Si le smartphone est connecté à un réseau, on ira chercher les cartes sur Internet Si le smartphone n'est pas connecté à un réseau, on ira chercher les cartes sur la carte SD du téléphone
Bien sur l'application doit être responsive puisquelle doit s'afficher sur smartphone
Du fait des contraintes technologiques imposées par Firefox OS ( Javascript est le seul langage de programmation possible ), il faut trouver les librairies Javascript permettant l'affichage des cartes, le calcul de l'itinéraire, le géocodage et la récupération du signal GPS.

## Environnements

Le choix s'est porté sur l'environnement Leaflet qui fournit ces quatre fonctionnalités:

Affichage des cartes Open Streetmap : Leaflet
Calcul des itinéraires : Leaflet Routing Machine
Géocodage : Leaflet Control Geocoder
Récupération du signal GPS : Leaflet GPS