# Titanic Survival Prediction – Machine Learning Project

##  Project Overview

This project focuses on predicting passenger survival from the **Titanic disaster** using classical machine learning techniques. It follows a complete, end‑to‑end data science workflow including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and final prediction submission to Kaggle.

The project was developed with academic rigor and is suitable for coursework evaluation, viva examinations, and as a portfolio project for data science or AI internships.

---

##  Dataset

* **Source:** Kaggle – *Titanic: Machine Learning from Disaster*
* **Files Used:**

  * `train.csv` – model training and evaluation
  * `test.csv` – final prediction

The dataset contains demographic and socio‑economic information of passengers, with `Survived` as the target variable.

---

##  Problem Statement

Given passenger information such as age, gender, ticket class, fare, and family relations, the goal is to **predict whether a passenger survived (1) or not (0)**.

This is formulated as a **binary classification problem**.

---

##  Exploratory Data Analysis (EDA)

Key EDA steps included:

* Survival distribution analysis
* Survival comparison by gender, passenger class, and embarkation port
* Age distribution and fare analysis
* Correlation heatmap to understand feature relationships

Insights from EDA showed that:

* Females had a higher survival rate than males
* Higher passenger class strongly correlated with survival
* Fare and family size influenced survival probability

---

##  Data Preprocessing

* Dropped high‑missing or irrelevant columns (`Cabin`, `Ticket`, `Name`, `PassengerId`)
* Filled missing values:

  * `Age` → median
  * `Embarked` → mode
* Encoded categorical variables using one‑hot encoding
* Applied feature scaling for Logistic Regression

---

##  Feature Engineering

* Created a new feature **FamilySize** by combining `SibSp` and `Parch`
* Removed original family relation columns after feature creation

---

##  Models Implemented

The following models were trained and evaluated:

1. Logistic Regression (baseline)
2. Decision Tree
3. Random Forest (default)
4. Random Forest (hyperparameter tuned using GridSearchCV)

---

##  Model Evaluation

Models were evaluated using multiple metrics due to mild class imbalance:

* Accuracy
* Precision
* Recall
* F1‑Score
* ROC–AUC

Cross‑validation and train‑test performance comparison were used to assess generalization and overfitting.

###  Final Model Selection

Although hyperparameter tuning improved precision, it reduced recall and overall F1‑score. The **default Random Forest model** achieved the best balance across metrics and was selected as the final model.

---

##  Key Visualizations

* Survival count plots
* Categorical feature vs survival plots
* Numerical feature distributions
* Correlation heatmap
* Confusion matrices for each model
* Model comparison bar charts (Accuracy & ROC–AUC)

These visualizations support model selection and are suitable for academic defense.

---

##  Kaggle Submission

Predictions were generated using the final selected model and exported as a CSV file in the required Kaggle format:

```
PassengerId,Survived
```

The submission file contains predictions for all test passengers without refitting preprocessing steps.

---

##  Tools & Libraries

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit‑learn

---

##  Conclusion

This project demonstrates a structured and principled machine learning workflow. Model selection was based on balanced performance and generalization rather than accuracy alone, ensuring robustness and interpretability.

---

##  Author

**Sanuli Yehansa**
Data Science & AI Undergraduate

---

##  Notes

This project is intended for educational and portfolio purposes and follows best practices suitable for academic evaluation and entry‑level data science roles.
