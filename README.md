# 🚦 Analyse et Prédiction de la Gravité des Accidents de la Route

Ce projet utilise des techniques de **Machine Learning** pour analyser les facteurs influençant la gravité des accidents de la route et prédire les risques associés.

---

## 📌 Aperçu du Projet

### Contexte
Les accidents de la route sont un enjeu mondial majeur, causant des milliers de décès et des pertes économiques importantes. Ce projet vise à améliorer la sécurité routière grâce à une analyse prédictive des données d'accidents.

### Objectifs
- Identifier les facteurs influençant la gravité des accidents
- Prédire les périodes et situations à haut risque
- Proposer des stratégies préventives basées sur les données

---

## 🛠️ Méthodologie

### Étapes du processus Machine Learning
1. **Collecte des données** : Données publiques sur les accidents (format CSV)
2. **Prétraitement** : Nettoyage, encodage, normalisation
3. **Exploration (EDA)** : Visualisations et analyse statistique
4. **Modélisation** : Utilisation de Random Forest et Gradient Boosting
5. **Évaluation** : Métriques de performance (Accuracy, Precision, Recall, F1-score)

### Variables importantes utilisées
- `Accident_severity` (cible)
- `Time`, `Weather_conditions`, `Road_surface_type`
- `Type_of_collision`, `Number_of_vehicles_involved`
- `Age_band_of_driver`, `Cause_of_accident`

---

## 📊 Résultats

### Modèles testés
- **RandomForestClassifier** : Précision = 81,82%
- **GradientBoostingClassifier** : Précision = 83,99%

### Performances
- Meilleure précision globale avec Gradient Boosting
- Problème de déséquilibre des classes (performances faibles sur les classes minoritaires)
- Visualisation de l'importance des caractéristiques disponible

---

## 🖥️ Technologies utilisées

- **Langage** : Python
- **Bibliothèques** : Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Plotly
- **Modèles** : Random Forest, Gradient Boosting
- **Outils** : Jupyter Notebook, Google Colab

---

👥 Auteurs
            HAJAR BOUTAYEB