# 🚦 Analyse et Prédiction de la Gravité des Accidents de la Route

Ce projet utilise des techniques de **Machine Learning** pour analyser les facteurs influençant la gravité des accidents de la route et prédire les risques associés.

---

## 📌 Aperçu du Projet

### Contexte
Les accidents de la route constituent un enjeu mondial majeur, entraînant des pertes humaines et économiques importantes.  
Ce projet vise à analyser les données d’accidents afin de mieux comprendre les facteurs liés à leur gravité.

### Objectifs
- Identifier les facteurs influençant la gravité des accidents  
- Prédire les situations et périodes à haut risque  
- Appuyer l’analyse par des modèles de Machine Learning  

---

## 🛠️ Méthodologie

### Étapes du processus de Machine Learning
1. **Collecte des données** : données publiques sur les accidents (format CSV)  
2. **Prétraitement** : nettoyage, encodage et normalisation des variables  
3. **Analyse exploratoire (EDA)** : visualisations et analyse statistique  
4. **Modélisation** : Random Forest et Gradient Boosting  
5. **Évaluation** : Accuracy, Precision, Recall et F1-score  

### Variables principales utilisées
- `Accident_severity` (variable cible)  
- `Time`, `Weather_conditions`, `Road_surface_type`  
- `Type_of_collision`, `Number_of_vehicles_involved`  
- `Age_band_of_driver`, `Cause_of_accident`  

---

## 📊 Résultats

### Modèles évalués
- **Random Forest Classifier** : Accuracy = **81,82 %**  
- **Gradient Boosting Classifier** : Accuracy = **83,99 %**

### Observations
- Le modèle Gradient Boosting obtient les meilleures performances globales  
- Un déséquilibre des classes est observé, affectant les performances sur certaines catégories  
- L’analyse de l’importance des variables permet d’identifier les facteurs les plus influents  

---

## 🖥️ Technologies Utilisées

- **Langage** : Python  
- **Bibliothèques** : Pandas, NumPy, Scikit-learn  
- **Visualisation** : Matplotlib, Seaborn, Plotly  
- **Environnement** : Jupyter Notebook, Google Colab  

---

## 👥 Auteure

**Hajar Boutayeb**

📧 Email : hajarboutayeb3@gmail.com                                                                                                                                           
🔗 LinkedIn : https://www.linkedin.com/in/hajar-boutayeb-25bb90303/
