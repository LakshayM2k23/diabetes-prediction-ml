<div align="center">

# 🩺 Diabetes Prediction using Machine Learning

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Accuracy](https://img.shields.io/badge/Accuracy-85%25+-00D9FF?style=for-the-badge)]()
[![Dataset](https://img.shields.io/badge/Dataset-PIMA_Indian-ff6b35?style=for-the-badge)]()

> **Predicting diabetes onset using classical ML — 85%+ accuracy with full EDA & model comparison**

</div>

---

## 🎯 Overview

A comprehensive ML pipeline built on the **PIMA Indian Diabetes Dataset**. Compares Logistic Regression, SVM, and Random Forest with full preprocessing, EDA, and evaluation using ROC-AUC and F1-Score metrics.

---

## 📊 Dataset

- **Source:** PIMA Indian Diabetes Dataset (Kaggle)
- **Samples:** 768 patients
- **Features:** 8 medical predictors (Glucose, BMI, Age, Insulin, etc.)
- **Target:** Binary — Diabetic (1) / Non-Diabetic (0)

---

## 🔬 ML Pipeline

```
Raw Data
   │
   ▼
Data Cleaning (handle zeros/nulls)
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Feature Scaling (StandardScaler)
   │
   ▼
Train/Test Split (80/20)
   │
   ├──► Logistic Regression
   ├──► Support Vector Machine
   └──► Random Forest
            │
            ▼
      Model Evaluation
   (ROC-AUC · F1 · Precision · Recall)
```

---

## 📈 Results

| Model | Accuracy | ROC-AUC | F1-Score |
|-------|----------|---------|---------|
| Logistic Regression | 78.2% | 0.83 | 0.76 |
| SVM | 81.4% | 0.86 | 0.79 |
| **Random Forest** | **85.7%** | **0.91** | **0.84** |

---

## 🛠️ Tech Stack

`Python` · `Scikit-learn` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn`

---

## 🚀 Run Locally

```bash
git clone https://github.com/LakshayM2k23/diabetes-prediction-ml.git
cd diabetes-prediction-ml
pip install -r requirements.txt
jupyter notebook diabetes_prediction.ipynb
```

---

## 📁 Project Structure

```
diabetes-prediction-ml/
├── data/
│   └── diabetes.csv
├── notebooks/
│   └── diabetes_prediction.ipynb
├── src/
│   ├── preprocessing.py
│   ├── models.py
│   └── evaluate.py
├── requirements.txt
└── README.md
```

---

<div align="center">
Made with ❤️ by <a href="https://github.com/LakshayM2k23">Lakshay Mittal</a> · Research Intern @ IIT Ropar
</div>
