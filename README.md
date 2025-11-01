# Titanic Survival Prediction

Predicting passenger survival on the Titanic using Machine Learning (Kaggle dataset).

---

## Overview
This project analyzes the **Titanic dataset** to predict whether a passenger survived or not.  
Two models were implemented — **Logistic Regression** and **Random Forest** — both achieving around **79% accuracy**.

---

## Workflow
- Data cleaning and preprocessing  
- Encoding categorical features (`Sex`, `Embarked`)  
- Feature engineering (`Title`, `FamilySize`, `IsAlone`)  
- Model training (Logistic Regression & Random Forest)  
- Evaluation and accuracy comparison  
- Kaggle submission generation  

---

##  Results

Logistic Regression Score: 0.77511
Random Forest Sampling Score: 0.78947

---

## Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn

---

##  How to Run
```bash
pip install -r requirements.txt
jupyter notebook RandomForestingandLogisticRegression.ipynb
