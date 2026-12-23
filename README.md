# Projet NLP - data.gov.ma

Réalisé par : Hamza Oukhacha

Ce projet contient 3 notebooks sur le traitement de texte. Les données viennent du site https://data.gov.ma/

## Les notebooks
- `Tuto_1_Extraction.ipynb` : récupérer du texte (API, PDF, Word, JSON, HTML, regex, scraping)
- `Tuto_2_Exploration.ipynb` : nettoyer et explorer le texte
- `Tuto_3_Features.ipynb` : transformer le texte en nombres (one hot, count, TF-IDF, word2vec, fastText...)

## Les données
- `corpus.csv` : titres et descriptions des jeux de données
- `corpus_propre.csv` : les mêmes textes après nettoyage
- `scraping_datagov.csv` : les 60 titres récupérés par scraping

## Comment exécuter
Lancer les notebooks dans l'ordre 1, 2, 3 avec Jupyter. Le tuto 1 doit être lancé sur un ordinateur en local, parce que Google Colab n'a pas réussi à se connecter à data.gov.ma.

## Ce que j'ai remarqué
- Le site contient 760 jeux de données. Le mot le plus fréquent est « région ».
- Le nettoyage a supprimé 42 % des mots.
- TF-IDF marche bien pour chercher un jeu de données, mais il ne comprend pas le sens des mots.
- fastText peut donner un vecteur à un mot qu'il n'a jamais vu, mais pas word2vec.

## Références
- Données : data.gov.ma (licence ODbL)
- Tutoriels : Natural Language Processing Recipes, Kulkarni et Shivananda, 2019
