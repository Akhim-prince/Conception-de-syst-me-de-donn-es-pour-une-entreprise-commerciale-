
# Projet : Conception de système de données pour une entreprise commerciale 

Objectif : * Analyser les besoins d’une entreprise à partir des historique de transactions venant de 4 sources differentees (Gombe, Limete,               Matete et Lemba) et proposer un architecture d’un système Data et IA avant son développement 

  Pour réaliser notre projet d'ingénierie de données (Data Enginnering), nous avons utilisé l'architecture Médaillon. il permet d'organiser les données en couches successives de qualité et de préparation 
  * La couche Bronze contient les données reçues depuis les sources, généralement avec un minimum de modifications.
  * La couche Silver contient des données nettoyées, validées et éventuellement enrichies. On ne doit pas supprimer automatiquement la          ligne 102 répétée sans vérifier si elle correspond réellement à un doublon.
  * La couche Gold est organisée en fonction des besoins métier.

l'idée est de créer un data Warehouse pour centraliser les données de l'entreprise venant des différents Magasins  et facilité une très bonne Analyse de données. 

* source de données: Importer les données venant de 4 magasins sous csv;
* Intégration : combiner les 4 sources en un seul Modèle de données unique et convivial, conçu pour des requêtes analytiques;
* qualité de données : Nettoyer et résoudre les problèmes de qualité des données avant l'analyse;
* Portée : se concentrer uniquement sur le dernier ensemble de données

Environnements et Installation:
    * Python : langage de Programmation
    * Visual Studio Code : Editeur des codes
    * PostgreSQL : Système de Gestion de Base de Données
    * SQL : langage de Base de données
    * Packages principaux:
        * Jupyter        * Openpyxl
        * Pandas 
        * matplotlib
    

    
