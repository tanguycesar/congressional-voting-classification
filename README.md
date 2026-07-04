# Projet – Analyse des votes du Congrès américain (Congressional Voting Records)

Ce dépôt contient le travail réalisé dans le cadre du projet d'analyse de données qualitatives, appliqué au jeu de données **Congressional Voting Records** (UCI Machine Learning Repository, ID: 105).

## Objectifs du projet

L'objectif est de prédire l'affiliation politique (démocrate/républicain) des membres du Congrès américain à partir de leurs votes sur 16 questions clés, en utilisant plusieurs méthodes d'analyse :

1. **Analyse des Correspondances Multiples (ACM)** pour visualiser et réduire la dimensionnalité
2. **Classification Ascendante Hiérarchique (CAH)** pour identifier des groupes homogènes
3. **Analyse Discriminante Linéaire (ADL)** pour la classification supervisée

---

## Contenu du dépôt

```
Projet/
├── report/
│   ├── Figures/                        # 10 figures (PNG + PDF)
│   ├── Rapport_Voting_CESAR.tex        # Rapport LaTeX
│   └── Rapport_Voting_CESAR.pdf        # Rapport compilé (19 pages)
│
├── Projet_Voting_CESAR.ipynb           # Notebook Python complet
├── PROJET_2025_26.pdf                  # Énoncé du projet
└── README.md                           # Ce fichier
```

---

## Méthodologie

1. **Chargement et exploration des données**
   - Analyse de la distribution des partis
   - Détection et traitement des valeurs manquantes

2. **Analyse exploratoire**
   - Test du Chi² pour l'indépendance
   - Calcul du V de Cramér pour mesurer les associations
   - Identification des votes les plus discriminants

3. **Analyse des Correspondances Multiples (ACM)**
   - Réduction de dimensionnalité (48 modalités → 2 axes principaux)
   - Visualisation des individus et des modalités
   - Interprétation des axes factoriels

4. **Classification Ascendante Hiérarchique (CAH)**
   - Clustering sur les 5 premières composantes ACM
   - Méthode de Ward avec distance euclidienne
   - Évaluation de la pureté des clusters

5. **Analyse Discriminante Linéaire (ADL)**
   - Entraînement sur les composantes ACM
   - Validation croisée 5-fold
   - Évaluation des performances (précision, matrice de confusion)

---

## Environnement utilisé

- **Python 3.x**
- **Librairies principales** :
  - `pandas`, `numpy` : manipulation de données
  - `matplotlib`, `seaborn` : visualisation
  - `prince` : Analyse des Correspondances Multiples
  - `scikit-learn` : CAH, ADL, métriques
  - `scipy` : test du Chi²

---

## Remarque

Ce dépôt est destiné à un usage académique et pédagogique dans le cadre d'un cours d'analyse de données qualitatives.

---

## Référence du dataset

[UCI Machine Learning Repository - Congressional Voting Records](https://archive.ics.uci.edu/dataset/105/congressional+voting+records)
