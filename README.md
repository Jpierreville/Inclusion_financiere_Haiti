# Analyse territoriale de l'inclusion financière en Haïti

### Segmentation des communes par Analyse en Composantes Principales et classification non supervisée

## 1. Présentation du projet

Ce projet a été réalisé dans le cadre du Programme de Formation pour le Renforcement du Secteur Technologique en Haïti (FRST), à la Faculté des Sciences de l'Université d'État d'Haïti (FDS-UEH) avec l’appui financier de la Banque de la République d’Haïti (BRH).

Ce projet final mobilise des techniques de Data Science et de Machine Learning non supervisé pour analyser les disparités territoriales de l'inclusion financière en Haïti.

## 2. Contexte et problématique

L'accès aux services financiers demeure inégalement réparti sur le territoire haïtien. Cette étude explore les disparités entre les communes en tenant compte de leurs caractéristiques socioéconomiques, démographiques et financières.

## 3. Objectifs

- Analyser les disparités territoriales de l'inclusion financière.
- Identifier les principales dimensions de l'inclusion financière.
- Construire des profils homogènes de communes.
- Comparer plusieurs méthodes de classification non supervisée.
- Proposer des pistes de réflexion pour le ciblage des interventions.

## 4. Jeu de données

- Unités d'analyse : 146 communes.
- Nombre de variables initiales : 35.
- Couverture géographique : 10 départements.
- Nature des données : données simulées et calibrées à partir de statistiques nationales disponibles.

## 5. Méthodologie

1. Audit et contrôle qualité des données.
2. Nettoyage et prétraitement des données.
3. Analyse exploratoire des données (EDA).
4. Sélection et standardisation des variables.
5. Analyse en Composantes Principales (ACP).
6. Classification non supervisée :
   - K-Means
   - Classification Hiérarchique Ascendante (CHA)
   - DBSCAN
7. Évaluation et comparaison des partitions.
8. Visualisation et interprétation des profils territoriaux.

## 6. Technologies utilisées

- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 7. Principaux résultats

L'analyse permet d'explorer différentes typologies territoriales d'inclusion financière et de mettre en évidence les disparités entre les communes.

Les résultats quantitatifs détaillés seront actualisés après la vérification de la cohérence méthodologique et de la reproductibilité du notebook.

## 8. Structure prévue du dépôt

    Inclusion_financiere_Haiti/
    ├── README.md
    ├── requirements.txt
    ├── .gitignore
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── notebooks/
    ├── reports/
    ├── figures/
    └── outputs/

## 9. Limites de l'étude

Les données utilisées sont simulées. Les résultats ont donc une vocation analytique, pédagogique et exploratoire. Ils ne constituent pas des estimations officielles de l'inclusion financière en Haïti.

## 10. Auteurs

Projet académique collectif — Groupe G9

- Fabrice HERARD — Coordonnateur
- Jameson PIERREVILLE
- Steve CALIXTE

Encadrant académique : Dr. Evens TOUSSAINT

## 11. Cadre institutionnel

- Université d'État d'Haïti (UEH)
- Faculté des Sciences (FDS)
- Programme FRST
- Sciences des Données, Intelligence Artificielle et Fondements Mathématiques
- Juillet 2026

## 12. Statut du projet

Projet académique réalisé, en cours de révision technique et de préparation pour publication sur GitHub.
