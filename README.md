# Projet NLP

Projet du module NLP.

- Réalisé par : Hamza Oukhacha
- Encadré par : Pr. Mohamed Benaddy

## C'est quoi ce projet ?

Dans ce projet, j'ai récupéré des textes du site [data.gov.ma](https://data.gov.ma), je les ai nettoyés, puis je les ai convertis en nombres. J'ai suivi trois tutos du livre *Natural Language Processing Recipes*.

## Les notebooks

| Notebook | Contenu |
|---|---|
| `Tuto_1.ipynb` | API, PDF, Word, JSON, HTML, regex, scraping |
| `Tuto_2.ipynb` | Nettoyage et exploration du texte |
| `Tuto_3.ipynb` | One hot, count, TF-IDF, word2vec, fastText |

Le rapport du projet est dans `Raport_of_NLP_data_gov_ma.pdf`.

## Les données

- `corpus.csv` : 759 textes (titres et descriptions)
- `corpus_propre.csv` : les textes après nettoyage
- `scraping_datagov.csv` : 60 titres récupérés par scraping

## Comment lancer le projet

1. Télécharger le projet :

```bash
git clone https://github.com/hamzaoukha/nlp-data-gov-ma.git
cd nlp-data-gov-ma
```

2. Installer et ouvrir Jupyter :

```bash
pip install notebook pandas requests matplotlib scikit-learn
jupyter notebook
```

3. Lancer les notebooks dans l'ordre : 1, 2, 3. Les autres bibliothèques s'installent dans la première cellule.
## Quelques résultats

- Le nettoyage a supprimé 42 % des mots
- Le mot le plus fréquent est « région » (327 fois)
- Avec TF-IDF, la recherche « eau barrage » trouve bien les barrages du Tensift

