# Projet Machine Learning - Classification de tweets scientifiques

Projet de machine learning portant sur la classification de tweets selon leur lien avec la science. Le travail compare plusieurs modeles supervises sur trois niveaux de classification, avec pretraitement NLP et vectorisation TF-IDF.

## Objectifs

- Distinguer les tweets scientifiques des tweets non scientifiques.
- Classer les tweets scientifiques entre `CLAIM/REF` et `CONTEXT`.
- Traiter la classification multilabel `CLAIM`, `REFERENCE` et `CONTEXT`.

## Contenu du depot

- `Projet_ML.ipynb` : notebook principal avec le chargement des donnees, l'EDA, les pretraitements, l'entrainement et l'evaluation des modeles.
- `rapport_projet_ML.pdf` : rapport de synthese du projet.
- `projet_ML_notebook.pdf` : export PDF du notebook.
- `lien_video_soutenance.txt` : lien vers la video de soutenance.
- `Soutenance Projet Machine Learning M1.mp4` : video de soutenance.

## Methodologie

Le notebook teste plusieurs pipelines de nettoyage de texte : nettoyage basique, suppression des stop words, lemmatisation, puis vectorisation TF-IDF en unigrammes, bigrammes et trigrammes.

Les modeles compares sont :

- K-NN
- Random Forest
- Naive Bayes
- SVM lineaire
- Arbre de decision

L'evaluation repose principalement sur le F1 macro, avec matrices de confusion, rapports de classification et comparaison des pipelines.

## Donnees

Le notebook attend un fichier `scitweets_export.tsv` contenant les tweets et leurs labels. Dans la version actuelle, le chemin de chargement pointe vers Google Drive :

```python
/content/gdrive/My Drive/Colab Notebooks/Projet_ML/scitweets_export.tsv
```

Le fichier de donnees n'est pas inclus dans ce depot.

## Execution

Le projet a ete realise sous Google Colab. Pour le relancer :

1. Ouvrir `Projet_ML.ipynb` dans Colab.
2. Placer `scitweets_export.tsv` dans le dossier Google Drive attendu, ou modifier le chemin de chargement dans le notebook.
3. Executer les cellules dans l'ordre.

Dependances principales :

```text
pandas
numpy
scikit-learn
imbalanced-learn
nltk
matplotlib
seaborn
scipy
```

## Resultats principaux

Les meilleurs resultats varient selon la tache :

- Tache 1 : SVM lineaire, F1 macro autour de 0.834.
- Tache 2 : K-NN, F1 macro autour de 0.819.
- Tache 3 : Naive Bayes, meilleur comportement global sur les labels fins.

La combinaison lemmatisation + trigrammes fait partie des pipelines les plus performants.

## Auteurs

- Chbicheb Sami
- Hachem Reda Aly
- Soufyani Anouar
- Hammar Sofiane
- El Khoumri Samir
