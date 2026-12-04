# 🍷 Projet Data Mining – Classification des vins

## 1. Présentation du projet

Ce projet universitaire de Data Mining consiste à appliquer les techniques d'apprentissage automatique (*Machine Learning*) sur le dataset **Wine**, provenant du dépôt UCI Machine Learning Repository.

L'objectif est de construire des modèles capables de prédire la classe d'un vin à partir de ses caractéristiques chimiques.

**Attention :** le projet porte sur la classification des variétés de vins (classes 1, 2 et 3), et non sur la prédiction de leur qualité gustative.

## 2. Dataset utilisé

- **Nom :** Wine Dataset
- **Source :** UCI Machine Learning Repository
- **Identifiant :** 109
- **Nombre d'observations :** 178
- **Nombre de caractéristiques :** 13 variables chimiques
- **Variable cible :** `class`
- **Nombre de classes :** 3

Les caractéristiques comprennent notamment :
- Alcohol
- Malic acid
- Ash
- Magnesium
- Total phenols
- Flavanoids
- Color intensity
- Proline

Lien du dataset : https://archive.ics.uci.edu/dataset/109/wine

## 3. Technologies et bibliothèques

Le projet est réalisé en Python avec les bibliothèques suivantes :

- Pandas : manipulation et analyse des données.
- NumPy : calcul numérique.
- Matplotlib et Seaborn : visualisation des données.
- Scikit-learn : préparation des données, entraînement et évaluation des modèles.
- ucimlrepo : récupération du dataset UCI.

## 4. Méthodologie CRISP-DM

Le projet suit les principales étapes de la méthodologie CRISP-DM :

1. **Compréhension du problème :** définir l'objectif de classification des vins.
2. **Compréhension des données :** explorer les caractéristiques et les classes du dataset.
3. **Préparation des données :** vérifier les valeurs manquantes, préparer les variables et séparer les données.
4. **Modélisation :** entraîner deux modèles de classification.
5. **Évaluation :** comparer les performances des modèles.

## 5. Modèles de classification

Deux algorithmes sont étudiés :

- **Régression logistique (Logistic Regression)** : algorithme de classification permettant de prédire la classe d'un vin.
- **Arbre de décision (Decision Tree)** : algorithme qui utilise des règles de décision pour classer les vins.

## 6. Évaluation des modèles

Les modèles sont évalués à l'aide des indicateurs suivants :

- Accuracy
- Precision
- Recall
- F1-score
- Matrice de confusion

Une comparaison entre les performances sur les données d'entraînement et de test permet également d'étudier le surapprentissage (*overfitting*).

## 7. Répartition des données

Le dataset est divisé en deux ensembles :

- 70 % pour l'entraînement : 124 observations.
- 30 % pour le test : 54 observations.

La séparation est réalisée avec `train_test_split`, en conservant la répartition des trois classes grâce à `stratify`.

## 8. Installation et exécution

Installer les bibliothèques nécessaires :

```bash
pip install pandas numpy matplotlib seaborn scikit-learn ucimlrepo
```

Ouvrir ensuite le notebook Jupyter dans VS Code et exécuter les cellules dans l'ordre.

## 9. Résultat attendu

À la fin du projet, les deux modèles permettent de prédire la classe d'un vin à partir de ses caractéristiques chimiques.

Leurs performances sont comparées afin d'identifier le modèle le plus performant sur les données de test.

## 10. Auteurs

Projet réalisé dans le cadre d'un travail universitaire en Data Mining.

**Groupe :** 3 étudiants.
