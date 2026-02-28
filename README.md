# Travail à Rendre N°2 — Classification d'images avec KNN

Notebook Google Colab utilisant l'algorithme **K-Nearest Neighbors (KNN)** pour classer des images du dataset **CIFAR-10**, avec une évaluation par **5-folds cross-validation**.

## Objectif

Faire varier la valeur de **K** et observer son impact sur la précision du modèle, afin de retrouver la courbe suivante :

![Courbe CV sur K](cross_val_k.png)

> La meilleure précision est atteinte autour de **k = 7–10**, puis le modèle devient moins performant à mesure que K augmente.

## Dataset

**CIFAR-10** : un ensemble de 60 000 images couleur réparties en 10 catégories (avion, voiture, chat, chien...).

## Ce que fait le notebook

- Charge le dataset CIFAR-10
- Entraîne un classifieur KNN pour différentes valeurs de K
- Évalue les performances via une cross-validation à 5 folds
- Trace la courbe accuracy en fonction de K

## Structure

```
 projet/
 ┣  TAR2_KNN_CIFAR10.ipynb
 ┗  cross_val_k.png
```