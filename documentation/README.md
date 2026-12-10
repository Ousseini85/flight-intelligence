# Documentation technique – Flight Intelligence

## 1. Présentation du projet

Flight Intelligence est un projet Big Data et Data Analytics consacré à l'analyse des retards des vols commerciaux aux États-Unis.

L'objectif est de mettre en place une chaîne de traitement de données permettant de collecter, préparer, stocker, analyser et exploiter un volume important de données aériennes.

Le projet porte sur les données de janvier à avril 2026 et s'appuie sur environ 2,27 millions de vols répartis sur 66 colonnes.

## 2. Sources de données

Les données principales proviennent du Bureau of Transportation Statistics (BTS), qui met à disposition des données détaillées sur les vols commerciaux américains.

Des sources complémentaires ont également été utilisées :

- **OurAirports** : informations relatives aux aéroports.
- **NOAA** : données et informations météorologiques.

Les données BTS sont réparties dans quatre fichiers mensuels correspondant à la période étudiée.

## 3. Architecture technique

Le projet mobilise plusieurs technologies complémentaires :

| Domaine | Technologies |
|---|---|
| Collecte et préparation | Python, Pandas, Polars |
| Stockage et formats | Parquet, PyArrow |
| Traitement distribué | Apache Spark, PySpark |
| Base de données documentaire | MongoDB Atlas |
| Base de données orientée graphe | Neo4j, Cypher |
| Analyse et visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Environnement de travail | Google Colab |

## 4. Organisation des notebooks

Le projet est organisé en quatre notebooks, correspondant aux principales étapes du pipeline.

### Notebook 01 – Collecte et préparation des données

`01_COLLECTE_PREPARATION`

- Importation des fichiers mensuels BTS.
- Exploration des données.
- Vérification de la structure et de la qualité des données.
- Préparation du jeu de données pour les traitements suivants.

### Notebook 02 – MongoDB, Polars, PyArrow et Spark

`02_MONGODB_POLARS_PYARROW_SPARK`

- Consolidation des quatre fichiers mensuels.
- Transformation et export au format Parquet avec compression ZSTD.
- Exploration d'un échantillon de données dans MongoDB Atlas.
- Enrichissement avec des données complémentaires.
- Comparaison des performances de traitement entre Polars, PyArrow et Spark.

### Notebook 03 – Data Visualization

`03_DATA_VISUALIZATION`

- Analyse exploratoire des retards.
- Étude des retards par compagnie aérienne.
- Analyse par aéroport et par itinéraire.
- Analyse temporelle des retards.
- Exploration des causes de retard déclarées.

### Notebook 04 – Machine Learning

`04_MACHINE_LEARNING`

Deux approches de Machine Learning ont été explorées :

**Apprentissage supervisé : régression logistique**
- Préparation des variables explicatives.
- Encodage des variables catégorielles.
- Standardisation des variables numériques.
- Entraînement et évaluation du modèle.
- Analyse des résultats à l'aide de la matrice de confusion et des métriques de classification.

**Apprentissage non supervisé : K-means**
- Standardisation des variables sélectionnées.
- Identification de trois groupes de vols.
- Analyse des caractéristiques des clusters.
- Comparaison des taux de retard entre les groupes.

## 5. Modélisation des données avec Neo4j

Une représentation en graphe a été construite avec Neo4j afin d'explorer les relations entre les vols, les compagnies aériennes et les aéroports.

Le modèle comprend notamment :
- 5 000 vols ;
- 13 compagnies aériennes ;
- 15 aéroports ;
- 15 000 relations.

Le langage Cypher a été utilisé pour interroger et explorer le réseau.

## 6. Résultats techniques

La consolidation des quatre fichiers mensuels représente environ 2,27 millions de vols.

Le stockage au format Parquet avec compression ZSTD a permis de réduire le volume des données d'environ 740 Mo au format CSV à environ 93,3 Mo.

Un test comparatif de traitement a également été réalisé dans Google Colab sur une même opération d'agrégation :

- PyArrow : 0,69 seconde ;
- Polars : 2,90 secondes ;
- Spark : 8,27 secondes.

Ces mesures correspondent à un test réalisé dans un environnement donné et ne constituent pas un classement universel des technologies.

## 7. Limites et perspectives

Le projet présente plusieurs pistes d'amélioration :

- Intégrer davantage de données météorologiques dans les analyses.
- Enrichir les variables explicatives du modèle de prédiction.
- Améliorer les performances du modèle de classification.
- Étendre la période d'étude à plusieurs années.
- Mettre en place une automatisation du pipeline de traitement.
- Explorer des architectures de traitement distribuées sur des volumes plus importants.

## 8. Conclusion

Ce projet a permis de mettre en pratique différentes compétences liées au Big Data, à la Data Analytics et au Machine Learning : préparation de données volumineuses, stockage optimisé, traitement avec plusieurs moteurs, bases de données NoSQL, modélisation en graphe, visualisation et apprentissage automatique.

Il constitue une mise en situation concrète des différentes étapes d'un pipeline de données.
