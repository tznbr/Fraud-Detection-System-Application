# Fraud-Detection-System-Application

Detecting fraudulent financial transactions using **machine learning** with **94% accuracy**.  
This project includes **exploratory data analysis (EDA), feature engineering, model training, and a Streamlit web app** for real-time fraud prediction.

---

## 📊 Project Overview

- **Dataset:** 6.3M+ financial transactions with fields like `amount`, `type`, `oldbalanceOrg`, `newbalanceOrig`, etc.
- **Objective:** Identify potentially fraudulent transactions.
- **Challenges:**  
  - Highly imbalanced data (fraud rate 0.13%)  
  - Large-scale dataset (~6.3M rows)  
- **Approach:**  
  - Exploratory Data Analysis (EDA) to find patterns in transaction types and balances  
  - Feature engineering (`balanceDiffOrig`, `balanceDiffDest`)  
  - Logistic Regression with **class weighting**, scaling, and one-hot encoding  

---

## 🛠️ Tech Stack

- Python 3
- Pandas, Numpy
- Scikit-learn
- Matplotlib & Seaborn
- Streamlit (Web App)
- Joblib (for model serialization)

---

## 📈 Results

- **Accuracy:** 94%  
- **Confusion Matrix:** Model effectively detects fraud but has low precision due to imbalanced data  
- **Insights:** Fraud is most prevalent in `TRANSFER` and `CASH_OUT` transactions. High-value transactions often signal fraud.

---

## ✅ Notes
- Dataset Credit: Fraud Detection Dataset - Kaggle (https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset?resource=download)
- Project Walkthrough: Fraud Detection Using Machine Learning - Data Science with Onur (Youtube)
