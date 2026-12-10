# ✈️ FLIGHT INTELLIGENCE

### Analyse Big Data et Machine Learning des retards aériens

## 1. Présentation du projet

**Flight Intelligence** est un projet de Data Analytics et Big Data consacré à l'analyse des retards du transport aérien aux États-Unis.

L'objectif est d'exploiter les données de plus de 2,2 millions de vols afin d'identifier les tendances, comparer les compagnies et les aéroports, analyser les principales causes de retard et expérimenter différentes approches de Machine Learning.

Le projet couvre plusieurs étapes du cycle de vie de la donnée : collecte, préparation, transformation, stockage, analyse, visualisation et modélisation.

## 2. Périmètre et données

- **Période étudiée :** janvier à avril 2026.
- **Volume principal :** 2 269 061 vols.
- **Structure :** 66 colonnes.

**Sources de données :**

- **BTS (Bureau of Transportation Statistics)** : données des vols et des retards.
- **OurAirports** : référentiel des aéroports et coordonnées géographiques.
- **NOAA** : observations météorologiques.
- **Calendrier des jours fériés** : référentiel complémentaire construit dans le notebook.

## 3. Architecture technique

| Domaine | Technologies |
|---|---|
| Collecte et préparation | Python, Pandas, Polars |
| Stockage analytique | Parquet, ZSTD |
| Traitement des données | PyArrow, Apache Spark, PySpark |
| Base de données documentaire | MongoDB Atlas |
| Base de données graphe | Neo4j, Cypher |
| Analyse et visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Environnement de travail | Google Colab |

## 4. Organisation du projet

Le projet est organisé en quatre notebooks complémentaires, retraçant les différentes étapes du pipeline de données.

### Notebook 01 — Collecte et préparation

[`01_COLLECTE_PREPARATION.ipynb`](notebooks/01_COLLECTE_PREPARATION.ipynb)

- Collecte et organisation des données BTS.
- Identification des sources complémentaires.
- Premiers contrôles et préparation des fichiers.

### Notebook 02 — Stockage et traitement Big Data

[`02_MONGODB_POLARS_PYARROW_SPARK.ipynb`](notebooks/02_MONGODB_POLARS_PYARROW_SPARK.ipynb)

- Consolidation des quatre fichiers mensuels.
- Manipulation des données avec Polars.
- Conversion et stockage au format Parquet avec compression ZSTD.
- Chargement d'un échantillon de vols dans MongoDB Atlas.
- Enrichissements géographiques et météorologiques.
- Comparaison de PyArrow, Polars et Spark sur une même agrégation.

### Notebook 03 — Data Visualization

[`03_DATA_VISUALIZATION.ipynb`](notebooks/03_DATA_VISUALIZATION.ipynb)

- Analyse des retards au départ et à l'arrivée.
- Comparaison des compagnies aériennes.
- Analyse des aéroports.
- Étude des variations temporelles.
- Analyse des différentes catégories de causes de retard.
- Création de visualisations pour faciliter l'interprétation des résultats.

### Notebook 04 — Machine Learning

[`04_MACHINE_LEARNING.ipynb`](notebooks/04_MACHINE_LEARNING.ipynb)

Deux approches complémentaires ont été expérimentées.

**Apprentissage supervisé — Régression logistique**

- Classification des vols selon la présence ou non d'un retard à l'arrivée d'au moins 15 minutes.
- Préparation des variables avec encodage et standardisation.
- Évaluation des résultats à l'aide d'une matrice de confusion.

**Apprentissage non supervisé — K-means**

- Segmentation des vols en trois groupes.
- Utilisation de cinq variables : mois, jour de la semaine, heure de départ prévue, distance et durée prévue.
- Analyse des profils obtenus et comparaison de leurs taux de retard.

## 5. Exploration des bases de données

Le projet intègre deux expérimentations autour des technologies NoSQL : une base documentaire avec MongoDB Atlas et une base orientée graphe avec Neo4j.

### MongoDB Atlas — Stockage documentaire

MongoDB Atlas a été utilisé pour explorer un échantillon de 1 000 vols issus du jeu de données principal.

Cette expérimentation a permis de manipuler des documents, explorer une collection et découvrir les possibilités d'une base de données documentaire NoSQL.

![Exploration des documents de vols dans MongoDB Atlas](images/mongodb-atlas.webp)

### Neo4j — Modélisation en graphe

Neo4j a été utilisé pour représenter les relations entre les vols, les compagnies aériennes et les aéroports.

Le modèle expérimental comprend :

- 5 028 nœuds.
- 15 000 relations.
- Des entités de type Flight, Airline et Airport.
- Des relations ARRIVES_AT, DEPARTS_FROM et OPERATED_BY.

Le langage Cypher a permis d'interroger et d'explorer les connexions entre les différentes entités.

![Visualisation du graphe Flight Intelligence dans Neo4j](images/neo4j.webp)

## 6. Principaux résultats

### Préparation et optimisation

- 2 269 061 vols consolidés.
- 66 colonnes conservées.
- Fichier Parquet compressé avec ZSTD : environ 93,3 Mo, contre environ 740 Mo pour les fichiers CSV bruts.

Cette conversion a permis de réduire significativement le volume de stockage des données.

### Comparaison des technologies

Temps mesurés dans Google Colab pour une même agrégation par compagnie :

| Technologie | Temps mesuré |
|---|---:|
| PyArrow | 0,69 s |
| Polars | 2,90 s |
| Spark | 8,27 s |

Ces mesures correspondent à un test ponctuel dans un environnement donné et ne constituent pas un classement universel des technologies.

### Machine Learning

**Régression logistique :**

- Exactitude : 60,3 %.
- Précision : 28,9 %.
- Rappel : 59,8 %.
- Score F1 : 39 %.

Le modèle détecte une partie des retards, mais génère encore de nombreuses fausses alertes.

**K-means :**

- Trois groupes identifiés.
- Le groupe 1 rassemble principalement les vols les plus longs.
- Les taux de retard des trois groupes restent relativement proches : de 20,19 % à 22,17 %.

## 7. Limites et perspectives

Le projet constitue une expérimentation technique et analytique. Certaines étapes reposent sur des échantillons et ne représentent donc pas une exploitation exhaustive de l'ensemble des vols.

Les principales pistes d'amélioration sont :

- Étendre l'exploitation des données météorologiques à l'ensemble du périmètre étudié.
- Intégrer les données météo au modèle prédictif et mesurer leur apport.
- Améliorer les performances du modèle de classification.
- Approfondir l'analyse des relations entre les retards, les compagnies et les aéroports.
- Développer davantage les traitements distribués sur des volumes plus importants.

## 8. Compétences développées

- Préparation et transformation de données.
- Manipulation de grands volumes de données.
- Stockage et optimisation des formats analytiques.
- Bases de données NoSQL et graphes.
- Analyse exploratoire et visualisation.
- Machine Learning supervisé et non supervisé.
- Interprétation des résultats et identification des limites d'un modèle.

## 9. Sources des données

- BTS : [https://www.transtats.bts.gov/](https://www.transtats.bts.gov/)
- OurAirports : [https://ourairports.com/data/](https://ourairports.com/data/)
- NOAA : [https://www.ncei.noaa.gov/](https://www.ncei.noaa.gov/)

## 10. Auteur et contexte

**Flight Intelligence** — Projet pédagogique réalisé dans le cadre d'une formation Data Analytics et Big Data, en décembre 2026.

Projet personnel de mise en pratique des technologies de traitement, d'analyse et de valorisation des données.
