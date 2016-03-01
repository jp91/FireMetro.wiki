# **Cahier des charges**

## Contexte

L'université d'Evry propose à ses étudiants de développer des applications libres pour le système d'exploitation FireFox OS. Un projet de développement d'une application métro existait déjà mais cette dernière a été abandonnée car non fonctionnelle et obsolète.
C'est pourquoi, il a été demandé à deux étudiants de développer une nouvelle application qu'on nommera FireMetro.

## Besoins

Les utilisateurs de FireFox OS ont exprimés leurs besoin d'avoir une application permettant d'obtenir des informations sur les métros dans un premier temps partout en France puis dans une second temps partout à l'étranger.

Il doit être possible de visualiser le plan, les horaires, les itinéraires et la gare la plus proche.

Les données de transport doivent être à jour à chaque visite de l'utilisateur sur l'application.

## Contraintes

Couvrir le réseau de l'île de France.
Avoir des données en temps réelles.


## Difficulté rencontrés

Prise en main du SDK de FireFox OS.
Prise en main des API.
Récupérer les Open Datas de transports publiques à travers la France puis le monde entier.

## Environnements

Le choix s'est porté sur l'environnement Leaflet qui fournit ces quatre fonctionnalités:

Affichage des cartes Open Streetmap : Leaflet
Calcul des itinéraires : Leaflet Routing Machine
Géocodage : Leaflet Control Geocoder
Récupération du signal GPS : Leaflet GPS