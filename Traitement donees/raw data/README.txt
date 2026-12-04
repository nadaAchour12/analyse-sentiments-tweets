==============================================================================
DONNEES BRUTES - Projet "Analyse de sentiments des tweets de compagnies
aériennes" 
==============================================================================

IMPORTANT : ne jamais modifier les fichiers de ce dossier.
Toutes les transformations sont faites par le notebook (code/), qui écrit ses
résultats dans data/processed/. Ce dossier contient donc uniquement les données
telles qu'elles ont été reçues.

------------------------------------------------------------------------------
1. CONTENU
------------------------------------------------------------------------------
Tweets.csv    Fichier unique du jeu de données (environ 14 600 tweets,
              15 colonnes, format CSV, encodage UTF-8).

------------------------------------------------------------------------------
2. SOURCE
------------------------------------------------------------------------------
Jeu de données : Twitter US Airline Sentiment
Publie sur Kaggle par CrowdFlower (devenu Figure Eight)
Lien : https://www.kaggle.com/datasets/crowdflower/twitter-airline-sentiment
Date de téléchargement : 27/10/2026

Collecte : les tweets ont été recueillis en février 2015 et concernent six
compagnies aériennes américaines. Aucune collecte complémentaire n'a été faite
dans ce projet : nous utilisons uniquement le fichier fourni.
Annotation : le sentiment (positive / neutral / negative) et, pour certains
tweets négatifs, le motif de mécontentement ont été annotes par des
annotateurs humains (annotation fournie avec le jeu, non réalisée par nous).

------------------------------------------------------------------------------
3. LICENCE
------------------------------------------------------------------------------
CC BY-NC-SA 4.0 (selon la fiche Kaggle) :
- Attribution      : citer la source (CrowdFlower / Figure Eight, via Kaggle)
- Non commercial   : usage commercial interdit
- Partage a l'identique : toute redistribution doit garder la meme licence
Ce projet est realise dans un cadre pédagogique, sans usage commercial.

------------------------------------------------------------------------------
4. DESCRIPTION DES COLONNES (a confirmer dans le notebook, section 1)
------------------------------------------------------------------------------
tweet_id                      Identifiant du tweet
airline_sentiment             Sentiment annote (cible) : negative / neutral / positive
airline_sentiment_confidence  Niveau de confiance de l'annotation du sentiment
negativereason                Motif de mécontentement (certains tweets négatifs)
negativereason_confidence     Niveau de confiance de l'annotation du motif
airline                       Compagnie aérienne concernée
airline_sentiment_gold        Annotation de reference complémentaire (très peu renseignée)
name                          Nom ou identifiant affiche de l'auteur
negativereason_gold           Annotation de reference du motif (très peu renseignée)
retweet_count                 Nombre de retweets
text                          Texte du tweet (variable explicative principale)
tweet_coord                   Coordonnées géographiques (rarement renseignées)
tweet_created                 Date et heure de publication
tweet_location                Localisation déclarée par l'auteur
user_timezone                 Fuseau horaire declare par l'auteur

------------------------------------------------------------------------------
5. LIMITES A GARDER EN TETE
------------------------------------------------------------------------------
- Données de février 2015 : elles ne décrivent pas nécessairement le ressenti
  actuel des clients.
- Seules les personnes qui publient sur Twitter sont representees (biais de
  selection) ; le jeu couvre six compagnies américaines uniquement.
- Les résultats portent sur ce jeu de données, pas sur l'ensemble des
  passagers.

------------------------------------------------------------------------------
6. ARBORESCENCE DU PROJET
------------------------------------------------------------------------------
Traitement données/
|-- raw data/            Tweets.csv + README.txt (ce fichier)
|-- data/processed/      données nettoyées, train/test, TF-IDF (crées par le notebook)
|-- plots/               01_exploration, 02_qualite, 03_preparation
|-- code/                projet_analyse_sentiments.ipynb
`-- report/              rapport (15-20 pages) et presentation
