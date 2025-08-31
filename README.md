

# 📊 Telco Customer Churn Prediction with Feature Engineering

This project focuses on identifying customers who are likely to **churn** from a telecom service provider. I performed a full **feature engineering workflow** and built a machine learning model to make accurate predictions.

---

## Objective

To predict customer churn using feature-rich telecom data. The goal is to:

- Understand customer behavior through EDA,
- Engineer meaningful new features,
- Handle outliers and missing values,
- Apply encoding & scaling,
- Build a reliable model using **CatBoostClassifier**.

---

## 📁 Dataset

The dataset is from a fictional telecom company and contains information about:

- Customer account details
- Services they use
- Demographics
- Churn status

Make sure your data is located as follows:

```
📁 datasets/
    └── Telco-Customer-Churn.csv
```

---

## ⚙️ Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- CatBoost

---

## Main Steps

- ✔️ **Exploratory Data Analysis (EDA)**  
  - Overview of data structure  
  - Identification of variable types  
  - Analysis of numerical & categorical features  
  - Outlier detection and correlation checks

- ✔️ **Feature Engineering**  
  - Handling missing values (e.g., `TotalCharges`)  
  - Outlier treatment using IQR  
  - Creation of meaningful new features  
  - Label and One-Hot Encoding

- ✔️ **Model Building**  
  - Train/test split  
  - Classification using CatBoost  
  - Evaluation using key metrics

---

## 🔎 Engineered Features

Some new features added include:

- `NEW_TENURE_YEAR`: Binned version of `tenure`  
- `NEW_Engaged`: Contract-based engagement flag  
- `NEW_noProt`: Lack of protection services  
- `NEW_AVG_Charges`: Average monthly charge  
- `NEW_AVG_Service_Fee`: Charge per service, and more.

---

## 📊 Model Performance

Using CatBoost Classifier with 30% test split:

```
Accuracy : 0.80
Recall   : 0.66
Precision: 0.51
F1 Score : 0.58
AUC      : 0.75
```

(Initial base model had lower performance:
Accuracy: 0.78, F1: 0.55)

---

## How to Run

Make sure you have Python and the required libraries installed.

If you don’t have the required libraries, install them using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn catboost
```

Then simply run the Python script:

```bash
python Telco_Customer_Churn_Feature_Engineering.py
```

---

## ✅ Notes

This project is part of my journey into advanced **data preprocessing** and **machine learning model development**. It gave me hands-on experience with:

- Real-world data cleaning,
- Feature generation strategies,
- High-performance modeling with CatBoost.