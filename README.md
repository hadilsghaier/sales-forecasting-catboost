# Sales Forecasting avec CatBoost

## Présentation du projet

Ce projet consiste à développer un modèle de Machine Learning capable de prédire les ventes du lendemain (J+1) à partir des données historiques et de différentes variables explicatives.

L'objectif est d'aider à anticiper la demande et à améliorer la prise de décision grâce à la prévision des ventes.

Le modèle utilisé est **CatBoost Regressor**, un algorithme de Gradient Boosting adapté aux problèmes de régression.

## Objectifs

- Explorer et analyser les données historiques de ventes.
- Préparer les données pour l'entraînement du modèle.
- Éviter les problèmes de Data Leakage.
- Construire un modèle de prévision des ventes à J+1.
- Évaluer les performances du modèle.
- Analyser la qualité des prédictions.

## Dataset

Le projet utilise un dataset de ventes contenant des informations historiques et des variables temporelles et contextuelles.

Les données ont été divisées chronologiquement en trois ensembles :

| Ensemble | Période | Nombre de lignes |
|---|---|---:|
| Train | 29/01/2013 – 16/09/2016 | 2 359 368 |
| Validation | 17/09/2016 – 02/03/2017 | 295 812 |
| Test | 03/03/2017 – 15/08/2017 | 295 812 |

Cette séparation chronologique permet d'évaluer le modèle sur des données futures sans utiliser d'informations provenant du futur pendant l'entraînement.

## Technologies utilisées

- **Python** : développement et manipulation des données.
- **Pandas** : préparation et analyse des données.
- **CatBoost** : entraînement du modèle de régression.
- **Scikit-learn** : évaluation des performances.
- **Matplotlib** : visualisation des résultats.
- **Google Colab** : environnement de développement.

## Méthodologie

1. Chargement et exploration du dataset.
2. Analyse des données et préparation des variables.
3. Nettoyage et sélection des caractéristiques.
4. Audit et prévention du Data Leakage.
5. Séparation chronologique des données en Train, Validation et Test.
6. Entraînement du modèle CatBoost Regressor.
7. Optimisation des hyperparamètres.
8. Évaluation des performances sur le jeu de test.

## Résultats

Les performances obtenues sur le jeu de test sont :

| Métrique | Résultat |
|---|---:|
| MAE | 72,38 |
| RMSE | 286,39 |
| R² Score | 0,9554 |
| Best Iteration | 277 |

Le modèle obtient un coefficient de détermination de **0,9554**, indiquant qu'il explique une grande partie de la variabilité des ventes sur le jeu de test.

## Prévention du Data Leakage

Une attention particulière a été accordée à la prévention du Data Leakage afin de garantir une évaluation fiable.

Les variables suivantes ont été exclues du modèle :

- `id`
- `transactions`
- `dcoilwtico`
- `oil_change`
- `oil_pct_change`
- `is_transferred_original`

Cette étape permet d'éviter l'utilisation d'informations non disponibles au moment de la prédiction.

## Structure du projet

```text
sales-forecasting-catboost/
│
├── README.md
├── notebooks/
│   └── sales_forecasting.ipynb
├── presentation/
│   ├── presentation.pptx


## Conclusion

Ce projet met en évidence l'utilisation de CatBoost pour la prévision des ventes à court terme. La séparation chronologique des données et l'audit du Data Leakage contribuent à rendre l'évaluation du modèle plus fiable.

## Auteur

Projet académique réalisé dans le cadre de la formation en Data Science.

**Domaine :** Machine Learning & Data Science  
**Problématique :** Prévision des ventes à J+1  
**Modèle :** CatBoost Regressor
