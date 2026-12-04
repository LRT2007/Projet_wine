# 🍷 Projet Data Mining – Classification des vins

## 1. Présentation du projet

Ce projet universitaire a pour objectif d'appliquer les techniques de Data Mining et de Machine Learning sur le dataset **Wine**, provenant du dépôt UCI Machine Learning Repository.

Le travail consiste à analyser des données chimiques relatives à différents vins, à préparer ces données, puis à développer et comparer plusieurs modèles de classification.

L'objectif principal est de prédire la **classe d'un vin (1, 2 ou 3)** à partir de ses caractéristiques chimiques.

**Important :** ce projet vise à identifier la classe du vin et non à prédire sa qualité gustative.

## 2. Dataset utilisé

Le dataset utilisé est le **Wine Dataset** disponible sur UCI Machine Learning Repository.

- **Nom :** Wine Dataset
- **Source :** UCI Machine Learning Repository
- **Identifiant UCI :** 109
- **Nombre d'observations :** 178
- **Nombre de variables explicatives :** 13
- **Variable cible :** `class`
- **Nombre de classes :** 3

### Les 13 caractéristiques chimiques

Le dataset contient les variables suivantes :

| Variable | Description |
|---|---|
| Alcohol | Taux d'alcool |
| Malicacid | Acide malique |
| Ash | Cendres |
| Alcalinity_of_ash | Alcalinité des cendres |
| Magnesium | Magnésium |
| Total_phenols | Phénols totaux |
| Flavanoids | Flavonoïdes |
| Nonflavanoid_phenols | Phénols non flavonoïdes |
| Proanthocyanins | Proanthocyanidines |
| Color_intensity | Intensité de la couleur |
| Hue | Teinte |
| 0D280_0D315_of_diluted_wines | Absorbance des vins dilués |
| Proline | Proline |

La variable `class` représente la catégorie du vin et prend trois valeurs : 1, 2 et 3.

### Répartition des classes

- Classe 1 : 59 observations.
- Classe 2 : 71 observations.
- Classe 3 : 48 observations.

Lien vers le dataset :  
https://archive.ics.uci.edu/dataset/109/wine

## 3. Technologies et bibliothèques utilisées

Le projet est réalisé en Python avec les outils suivants :

- **Python** : langage de programmation.
- **Jupyter Notebook / VS Code** : environnement de développement.
- **Pandas** : manipulation et analyse des données.
- **NumPy** : calcul numérique.
- **Matplotlib** : visualisation graphique.
- **Scikit-learn** : préparation, modélisation et évaluation des modèles.
- **ucimlrepo** : récupération du dataset depuis UCI.

## 4. Méthodologie CRISP-DM

Le projet suit les principales étapes de la méthodologie CRISP-DM.

### Étape 1 – Compréhension du problème (Business Understanding)

L'objectif est de développer un système capable de déterminer la classe d'un vin à partir de ses caractéristiques chimiques.

Il s'agit d'un problème de classification supervisée à trois classes.

### Étape 2 – Compréhension des données (Data Understanding)

Cette étape consiste à :
- Charger le dataset Wine depuis UCI.
- Examiner les premières observations.
- Identifier les dimensions du dataset.
- Étudier les types de variables.
- Calculer les statistiques descriptives.
- Vérifier la répartition des trois classes.
- Analyser les valeurs manquantes.

### Étape 3 – Préparation des données (Data Preparation)

Les opérations réalisées comprennent :
- Vérification des valeurs manquantes.
- Remplacement éventuel des valeurs manquantes numériques par la médiane.
- Identification et encodage éventuel des variables catégorielles.
- Vérification des colonnes et des dimensions finales.
- Séparation des variables explicatives `X` et de la variable cible `y`.

L'analyse a montré que le dataset ne contient aucune valeur manquante ni colonne textuelle à encoder.

### Séparation des données

Les 178 observations sont réparties en deux ensembles :

| Ensemble | Nombre de vins | Proportion |
|---|---:|---:|
| Entraînement (Train) | 124 | 69,66 % |
| Test (Test) | 54 | 30,34 % |
| Total | 178 | 100 % |

La séparation est effectuée avec `train_test_split`, en utilisant :
- `test_size=0.30`
- `random_state=42`
- `stratify=y`

Cette méthode permet de conserver une répartition représentative des trois classes dans les deux ensembles.

### Étape 4 – Modélisation (Modeling)

Trois algorithmes de classification sont utilisés et comparés.

**1. Régression logistique (Logistic Regression)**

Un modèle de classification qui estime les probabilités d'appartenance aux différentes classes.

Une standardisation des caractéristiques est effectuée avec `StandardScaler` avant l'apprentissage.

**2. K plus proches voisins (KNN)**

Le modèle KNN classe un vin en fonction des cinq observations les plus proches dans l'espace des caractéristiques chimiques.

La standardisation est utilisée car cet algorithme repose sur le calcul des distances.

Paramètre utilisé : `n_neighbors=5`.

**3. Forêt aléatoire (Random Forest)**

Ce modèle repose sur un ensemble de 100 arbres de décision qui combinent leurs prédictions pour déterminer la classe finale.

Paramètres utilisés :
- `n_estimators=100`
- `random_state=42`

### Étape 5 – Évaluation (Evaluation)

Les performances des trois modèles sont évaluées à l'aide de plusieurs indicateurs :

- **Accuracy :** proportion de prédictions correctes.
- **Precision :** proportion de prédictions positives correctes pour chaque classe.
- **Recall :** capacité à retrouver les observations appartenant à chaque classe.
- **F1-score :** équilibre entre Precision et Recall.
- **Matrice de confusion :** visualisation des prédictions correctes et incorrectes.

Une validation croisée à 5 plis (*StratifiedKFold*) est également utilisée afin d'évaluer la stabilité des modèles sur plusieurs découpages des données d'entraînement.

## 5. Résultats et comparaison des modèles

Les trois modèles ont été entraînés sur les 124 vins d'entraînement et évalués sur les 54 vins de test.

### Résultats sur les données de test

| Modèle | Accuracy | Precision macro | Recall macro | F1-score macro |
|---|---:|---:|---:|---:|
| Régression logistique | 98,1 % | 98,2 % | 98,4 % | 98,3 % |
| KNN (k=5) | 94,4 % | 94,4 % | 95,2 % | 94,4 % |
| Random Forest | 100 % | 100 % | 100 % | 100 % |

### Résultats de la validation croisée

| Modèle | Accuracy moyenne | Écart-type |
|---|---:|---:|
| Régression logistique | 98,4 % | 2,0 % |
| KNN (k=5) | 96,8 % | 3,0 % |
| Random Forest | 97,6 % | 3,2 % |

### Interprétation

Sur le jeu de test, le modèle Random Forest obtient les meilleurs résultats avec une accuracy de 100 %.

La régression logistique obtient également de très bonnes performances avec 98,1 % d'accuracy.

Le modèle KNN obtient une accuracy de 94,4 %.

Cependant, la validation croisée montre que la régression logistique possède la meilleure accuracy moyenne (98,4 %), devant Random Forest (97,6 %).

Ces résultats montrent qu'il est important de ne pas se baser uniquement sur un seul découpage des données pour choisir un modèle.

## 6. Démonstration : prédiction d'un vin

Une démonstration de prédiction est réalisée à partir d'un vin sélectionné dans les 54 observations du jeu de test.

Les trois modèles utilisent les caractéristiques chimiques de ce vin pour prédire sa classe.

Exemple de code :

```python
# Sélectionner un vin dans les données de test
numero_vin = 0
un_vin = X_test.iloc[[numero_vin]]

# Afficher sa vraie classe
print("Vraie classe :", y_test.iloc[numero_vin])

# Effectuer les prédictions avec les trois modèles
for nom, modele in modeles.items():
    prediction = modele.predict(un_vin)[0]
    print(f"{nom} : classe prédite = {prediction}")
```

Pour cet exemple, les trois modèles prédisent la classe 1, qui correspond à la vraie classe du vin.

Le numéro du vin peut être modifié pour tester d'autres observations du jeu de test, de 0 à 53.

## 7. Structure du projet

Le dépôt GitHub est organisé de la manière suivante :

```text
wine_datamining/
│
├── Projet_wine.ipynb
│   └── Exploration et préparation des données
│
├── models.ipynb
│   └── Entraînement, prédictions et évaluation
│       des trois modèles de classification
│
└── README.md
    └── Documentation du projet
```

## 8. Installation et exécution du projet

### Prérequis

- Python 3
- Visual Studio Code
- Extension Jupyter dans VS Code
- Une connexion Internet pour télécharger le dataset depuis UCI

### Installation des bibliothèques

Exécuter la commande suivante dans le terminal :

```bash
pip install pandas numpy matplotlib scikit-learn ucimlrepo
```

### Exécution

1. Cloner ou télécharger le dépôt GitHub.
2. Ouvrir le dossier du projet dans VS Code.
3. Ouvrir `Projet_wine.ipynb`.
4. Exécuter les cellules dans l'ordre pour explorer et préparer les données.
5. Ouvrir `models.ipynb`.
6. Exécuter les cellules dans l'ordre pour entraîner, tester et comparer les trois modèles.

**Remarque :** le notebook `models.ipynb` recharge le dataset et réalise lui-même la séparation Train/Test. Il peut donc être exécuté indépendamment du premier notebook.

## 9. Conclusion

Ce projet nous a permis de mettre en pratique les différentes étapes d'un processus de Data Mining, depuis l'exploration et la préparation des données jusqu'à la construction et l'évaluation de modèles de classification.

Nous avons comparé trois algorithmes : la régression logistique, KNN et Random Forest.

Les résultats obtenus montrent que Random Forest atteint 100 % d'accuracy sur notre jeu de test de 54 observations. La régression logistique présente toutefois la meilleure moyenne en validation croisée.

Ce travail met en évidence l'intérêt de comparer plusieurs algorithmes et d'utiliser différentes méthodes d'évaluation pour choisir un modèle adapté à un problème de classification.
