# ✈️ Analyse de sentiments des tweets de compagnies aériennes

## 📌 1. Présentation du projet

Ce projet a pour objectif de réaliser une analyse de sentiments (*Sentiment Analysis*) sur des tweets concernant des compagnies aériennes.

L'objectif est de développer un modèle de Machine Learning capable de classifier automatiquement les tweets en trois catégories :

- 🔴 **Negative** : sentiment négatif.
- 🟡 **Neutral** : sentiment neutre.
- 🟢 **Positive** : sentiment positif.

Le projet couvre les différentes étapes d'un processus de Data Science : exploration des données, nettoyage des textes, Feature Engineering, modélisation et évaluation.

## 📊 2. Dataset

Le projet utilise le dataset **Twitter US Airline Sentiment**, publié sur Kaggle.

**Caractéristiques du dataset :**
- Nombre initial de tweets : 14 640.
- Nombre de compagnies aériennes : 6.
- Nombre de classes : 3.
- Période : février 2015.

**Principales variables utilisées :**
- `tweet_id` : identifiant du tweet.
- `airline_sentiment` : sentiment associé au tweet.
- `airline` : compagnie aérienne concernée.
- `text` : contenu du tweet.
- `airline_sentiment_confidence` : confiance de l'annotation.
- `negativereason` : motif du sentiment négatif.

**Source du dataset :**

https://www.kaggle.com/datasets/crowdflower/twitter-airline-sentiment

Le fichier `Tweets.csv` doit être téléchargé depuis la source et placé dans le dossier `raw data/`.

## ⚙️ 3. Méthodologie

Le travail est organisé en trois phases principales.

### Phase 1 : Exploration et préparation des données

- Chargement et exploration du dataset.
- Analyse descriptive et visualisation des données.
- Étude de la qualité des données.
- Traitement des valeurs manquantes et des doublons.
- Nettoyage et normalisation des textes.
- Encodage des sentiments.
- Séparation des données en ensembles d'entraînement et de test.

### Phase 2 : Data Engineering et Feature Engineering

- Vérification de l'intégrité des données.
- Transformation des textes avec TF-IDF.
- Extraction de variables numériques à partir des tweets.
- Construction de différentes représentations des caractéristiques.
- Comparaison des jeux de variables avec une validation croisée stratifiée.
- Sélection de la meilleure représentation.

### Phase 3 : Modélisation et évaluation

- Comparaison de plusieurs modèles de Machine Learning.
- Utilisation de baselines pour établir une référence.
- Validation croisée stratifiée à 5 plis.
- Optimisation des hyperparamètres avec GridSearchCV.
- Évaluation finale sur les données de test.
- Analyse de la matrice de confusion et des erreurs.
- Estimation de l'intervalle de confiance avec Bootstrap.

## 🤖 4. Modèles utilisés

Plusieurs modèles ont été comparés :

- DummyClassifier
- Logistic Regression
- Linear Support Vector Machine (LinearSVC)
- Complement Naive Bayes
- Random Forest

Après comparaison et optimisation, le modèle retenu est **LinearSVC**.

**Configuration finale :**

| Paramètre | Valeur |
|---|---|
| Modèle | LinearSVC |
| C | 0.1 |
| class_weight | balanced |
| Représentation | TF-IDF mots + caractères |

## 📈 5. Résultats obtenus

Les résultats du modèle final sur l'ensemble de test sont :

| Métrique | Résultat |
|---|---:|
| Accuracy | 82.39 % |
| F1-score macro | 0.7707 |
| F1-score pondéré | 0.8236 |

**Intervalle de confiance à 95 % du F1-score macro :**

[0.7529 ; 0.7880]

Cet intervalle a été estimé avec 1 000 répétitions Bootstrap.

## 🛠️ 6. Technologies utilisées

- **Python** : langage de programmation.
- **Pandas** : manipulation des données.
- **NumPy** : calcul numérique.
- **Matplotlib** : visualisation.
- **Scikit-learn** : préparation, modélisation et évaluation.
- **SciPy** : manipulation des matrices creuses.
- **Joblib** : sauvegarde des modèles.
- **Jupyter Notebook** : environnement de développement.

## 📁 7. Structure du projet

```text
analyse-sentiments-tweets/
│
├── Traitement donees/
│   ├── code/
│   │   └── projet_analyse_sentiments.ipynb
│   │
│   ├── raw data/
│   │   └── README.txt
│   │
│   ├── data/
│   │   └── processed/
│   │
│   ├── models/
│   │
│   ├── plots/
│   │   ├── 01_exploration/
│   │   ├── 02_qualite/
│   │   ├── 03_preparation/
│   │   ├── 04_features/
│   │   ├── 05_modeles/
│   │   ├── 06_evaluation/
│   │   └── 07_explicabilite/
│   │
│   └── rapport/
│       ├── Rapport.docx
│       └── Presentation.pptx
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 🚀 8. Installation et exécution

### Prérequis

- Python 3
- Git
- Jupyter Notebook

### Étape 1 : Cloner le dépôt

```bash
git clone https://github.com/nadaAchour12/analyse-sentiments-tweets.git
```

### Étape 2 : Accéder au projet

```bash
cd analyse-sentiments-tweets
```

### Étape 3 : Installer les dépendances

```bash
pip install -r requirements.txt
```

### Étape 4 : Télécharger les données

Télécharger `Tweets.csv` depuis Kaggle et le placer dans le dossier :

```text
Traitement donees/raw data/Tweets.csv
```

### Étape 5 : Lancer le notebook

Ouvrir le dossier contenant le notebook et exécuter :

```bash
jupyter notebook
```

Ouvrir ensuite `projet_analyse_sentiments.ipynb` et exécuter les cellules dans l'ordre.

**Remarque :** les chemins d'accès aux données doivent correspondre à l'organisation réelle des dossiers du projet.

## ⚠️ 9. Limites du projet

- Le dataset concerne uniquement six compagnies aériennes américaines.
- Les tweets datent de février 2015.
- Les résultats dépendent de la qualité des annotations et des données disponibles.
- Le modèle peut rencontrer des difficultés avec les expressions ambiguës, le sarcasme et les sentiments mixtes.

## 👥 10. Auteurs

Projet réalisé par :

- **Nada Achour**
- **Zayneb Koubaa**

Dans le cadre d'un projet académique de Data Science.

---

⭐ **Merci de consulter notre projet !**
