
# Projet : Conception de système de données pour une entreprise commerciale 

Objectif : * Analyser les besoins d’une entreprise à partir des historique de transactions venant de 4 sources differentees (Gombe, Limete,               Matete et Lemba) et proposer un architecture d’un système Data et IA avant son développement 

  l'idée est de créer un data Warehouse pour centraliser les données de l'entreprise venant des différentes boutiques  et facilité une très bonne Analyse de données. 

  Pour réaliser notre projet d'ingénierie de données (Data Enginnering), nous avons utilisé l'architecture Médaillon. il permet d'organiser les données en couches successives de qualité et de préparation 
  * La couche Bronze contient les données reçues depuis les sources, généralement avec un minimum de modifications.
  * La couche Silver contient des données nettoyées, validées et éventuellement enrichies. On ne doit pas supprimer automatiquement la ligne 102 répétée sans vérifier si elle correspond réellement à un doublon.
  * La couche Gold est organisée en fonction des besoins métier.
