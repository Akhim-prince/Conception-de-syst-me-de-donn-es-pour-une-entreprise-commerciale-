
# Projet : Conception de système de données pour une entreprise commerciale 

### Objectif : 

Analyser les besoins d’une entreprise à partir des historique de transactions venant de 4 sources differentees (Gombe, Limete, Matete et Lemba) et proposer un architecture d’un système Data et IA avant son développement pour répondre aux besoins de la direction générale.

  Pour réaliser notre projet d'ingénierie de données (Data Enginnering), nous avons utilisé l'architecture Médaillon. il permet d'organiser les données en couches successives de qualité et de préparation 
  * La couche Bronze contient les données reçues depuis les sources, généralement avec un minimum de modifications.
  * La couche Silver contient des données nettoyées, validées et éventuellement enrichies. On ne doit pas supprimer automatiquement la          ligne 102 répétée sans vérifier si elle correspond réellement à un doublon.
  * La couche Gold est organisée en fonction des besoins métier.

l'idée est de créer un data Warehouse pour centraliser les données de l'entreprise venant des différents Magasins  et facilité une très bonne Analyse de données. 

* source de données: Importer les données venant de 4 magasins sous csv;
* Intégration : combiner les 4 sources en un seul Modèle de données unique et convivial, conçu pour des requêtes analytiques;
* qualité de données : Nettoyer et résoudre les problèmes de qualité des données avant l'analyse;
* Portée : se concentrer uniquement sur le dernier ensemble de données

### Environnements et Installation:

  * Python : langage de Programmation
  * Visual Studio Code : Editeur des codes
  * PostgreSQL : Système de Gestion de Base de Données
  * SQL : langage de Base de données
  * Packages principaux:
    * Jupyter        * Openpyxl
    * Pandas         * matplotlib
    
# 1. Création de la couche Bronze (Chargement des données)

### Données:

  * Source -> dataset << Historique_Gombe_12_Mois; Historique_Lemba_12_Mois; Historique_Matete_12_Mois; Historique_Limete_12_Mois >>

  * Fichier Brut -> lab_Data/smart_retail_congo/data/historiques/Historique_Gombe_12_Mois.CSV;
                                                                   Historique_Lemba_12_Mois.CSV;
                                                                   Historique_Matete_12_Mois.CSV;
                                                                   Historique_Limete_12_Mois.CSV;
### Pipeline du projet : 

  * tout le workflow est implémenté dans le notebook : 01_importation_data.ipynb; et le fichier CSV créé du Bronze après consolidation,  se trouver dans le dossier : Bronze/ ventes_bronze.csv

### l'objectif de ce couche est de :  

  * charger les données et lire les fichiers brut de 4 magasins;
  * Consolider les données de différents magains;
  * vérifier les données sans porté la modification
  * puis enregistrer

# 2. Création de la couche Silver ( Exploration et Néttoyage de données commercial)

### Objectif
Explorer, contrôler et nettoyer les données consolidées des quatre magasins : Gombe, Limete, Matete et Lemba.

### Nous allons :
1. Examiner la structure et les types de données.
2. Calculer les statistiques descriptives.
3. Détecter et traiter les doublons.
4. Identifier et traiter les valeurs manquantes.
5. Détecter et corriger les anomalies (quantités, prix, remises, dates).
6. Enregistrer les données préparées dans la couche Silver.

### N.B.: Avant de nettoyer ou supprimer les données d'une entreprise, faut bien le connaitre et étudier l'environnement.
