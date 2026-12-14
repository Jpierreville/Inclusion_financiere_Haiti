
# Analyse territoriale de l'inclusion financière en Haïti

### Segmentation des communes par ACP et classification non supervisée

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E)
![Data](https://img.shields.io/badge/Data-Simulated-lightgrey)

## 1. Présentation du projet

Ce projet a été réalisé dans le cadre du Programme de Formation pour le Renforcement du Secteur Technologique en Haïti (FRST), à la Faculté des Sciences de l'Université d'État d'Haïti (FDS-UEH), avec l'appui financier de la Banque de la République d'Haïti (BRH).

Il vise à explorer les disparités territoriales de l'inclusion financière en Haïti en mobilisant des méthodes d'analyse statistique multivariée et d'apprentissage automatique non supervisé.

L'approche consiste à identifier les principales dimensions de l'inclusion financière, puis à regrouper les communes selon leurs caractéristiques socioéconomiques, démographiques et financières.

## 2. Objectifs

- Analyser les disparités territoriales de l'inclusion financière.
- Identifier les principales dimensions structurant ces disparités.
- Construire une typologie des communes haïtiennes.
- Comparer plusieurs méthodes de classification non supervisée.
- Identifier les communes présentant des profils atypiques.

## 3. Données

| Caractéristique | Valeur |
|---|---:|
| Communes étudiées | 146 |
| Départements couverts | 10 |
| Variables initiales | 35 |
| Variables actives | 20 |
| Nature des données | Simulées et calibrées |

En raison de la disponibilité limitée des données institutionnelles à l'échelle communale, la majorité des variables a été simulée et calibrée à partir de statistiques nationales, notamment celles de FinScope Haïti, du CONATEL et de la BRH.

## 4. Méthodologie

La démarche analytique s'articule autour des étapes suivantes :

1. Audit, nettoyage et contrôle qualité des données.
2. Traitement des valeurs manquantes et des incohérences.
3. Analyse exploratoire des données (EDA).
4. Sélection et mise à l'échelle des variables actives.
5. Analyse en Composantes Principales (ACP).
6. Classification non supervisée : K-Means, CHA (méthode de Ward) et DBSCAN.
7. Évaluation comparative des partitions.
8. Profilage et visualisation territoriale des résultats.

## 5. Principaux résultats

### Analyse en Composantes Principales

L'ACP appliquée aux 20 variables actives a permis de retenir quatre composantes principales expliquant 81,17 % de la variance totale, dont 59,96 % pour la première composante.

### Classification non supervisée

La partition K-Means en quatre clusters a été retenue pour son intérêt interprétatif, malgré un indice de silhouette supérieur pour la partition en deux clusters.

| Indicateur | Résultat |
|---|---:|
| Nombre de clusters retenus | 4 |
| Silhouette Score | 0,6452 |
| Davies-Bouldin Index | 0,5779 |
| Calinski-Harabasz Index | 186,45 |
| Concordance K-Means / CHA (ARI) | 1,0000 |

### Profils territoriaux obtenus

| Cluster | Profil | Communes | Score moyen /100 |
|---|---|---:|---:|
| C1 | Exclusion critique | 121 | 17,0 |
| C2 | Inclusion avancée | 9 | 95,7 |
| C3 | Inclusion partielle | 1 | 61,5 |
| C4 | Exclusion modérée | 15 | 38,2 |

La Classification Hiérarchique Ascendante reproduit la partition obtenue par K-Means. DBSCAN, pour les paramètres retenus, identifie Port-au-Prince comme une observation atypique.

Ces résultats mettent en évidence la cohérence interne de la segmentation sur le jeu de données simulées.

## 6. Technologies utilisées

- Python
- Pandas et NumPy
- Scikit-learn et SciPy
- Matplotlib et Seaborn
- Openpyxl
- Jupyter Notebook
- Git et GitHub

## 7. Architecture du dépôt

```text
Inclusion_financiere_Haiti/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── figures/
├── notebooks/
├── results/
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```

## 8. Installation et exécution

Cloner le dépôt et créer un environnement virtuel :

```bash
git clone https://github.com/Jpierreville/Inclusion_financiere_Haiti.git
cd Inclusion_financiere_Haiti
python -m venv .venv
```

Activer l'environnement sous Windows PowerShell :

```powershell
.\.venv\Scripts\Activate.ps1
```

Sous Linux ou macOS :

```bash
source .venv/bin/activate
```

Installer les dépendances et lancer Jupyter Notebook :

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Ouvrir le notebook disponible dans le dossier `notebooks/`.

**Note :** les chemins d'accès aux données doivent être adaptés à l'architecture du dépôt. La reproductibilité intégrale dans un nouvel environnement reste à valider.

## 9. Documentation

- [Notebook d'analyse](notebooks/)
- [Rapport scientifique et présentation](docs/)
- [Données brutes et traitées](data/)

## 10. Limites et perspectives

L'utilisation de données simulées constitue la principale limite de cette étude. Les résultats ont une portée académique, méthodologique et exploratoire et ne constituent pas des estimations officielles de l'inclusion financière en Haïti.

L'intégration de données institutionnelles observées permettrait d'approfondir l'analyse et d'évaluer la stabilité des profils territoriaux identifiés.

## 11. Auteurs et encadrement

**Projet académique collectif — Groupe G9**

- Fabrice HERARD — Coordonnateur
- Jameson PIERREVILLE
- Steve CALIXTE

**Encadrant académique :** Dr. Evens TOUSSAINT

**Formation :** Sciences des Données, Intelligence Artificielle et Fondements Mathématiques.

**Institution :** Faculté des Sciences — Université d'État d'Haïti.

**Date de réalisation :** juillet 2026.

---

*Projet académique — FDS-UEH | FRST | 2026*
émique réalisé, en cours de révision technique et de préparation pour publication sur GitHub.
