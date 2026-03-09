# ARTI 308 – Lab 2: ML Problem Identification & Methodology

## Dataset: Titanic – Machine Learning from Disaster

**Source:** [Kaggle – Titanic Dataset](https://www.kaggle.com/competitions/titanic/data)  
**Format:** CSV  
**Rows:** 891 passengers | **Columns:** 12 features

The Titanic dataset contains information about passengers aboard the RMS Titanic, which sank in April 1912. It includes demographic data (age, sex), socioeconomic data (passenger class, fare), and family information (number of siblings/parents on board).

---

## Machine Learning Problem

**Problem Type:** Binary Classification

**Problem Statement:**  
Given a set of passenger features, predict whether a passenger **survived** the Titanic disaster.

- **Target Variable:** `Survived` → 0 (did not survive) or 1 (survived)
- **Input Features:** `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`

This is a **classification** problem because the output is a discrete category (survived or not), not a continuous numerical value.

---

## Repository Contents

| File | Description |
|------|-------------|
| `README.md` | This summary file |
| `titanic.csv` | The dataset (CSV format) |
| `Lab2_Titanic_Classification.ipynb` | Jupyter Notebook – data loading & inspection |
| `methodology_diagram.png` | ML workflow diagram |

---

## Methodology Overview

1. **Dataset Selection** – Titanic CSV from Kaggle
2. **Data Loading** – Using Pandas `read_csv()`
3. **Data Preprocessing** – Handle nulls, encode Sex & Embarked
4. **Train/Test Split** – 80% train / 20% test
5. **Model Training** – Logistic Regression or Decision Tree
6. **Model Evaluation** – Accuracy, Precision, Recall, F1-Score
7. **Results** – Interpret predictions and report insights
