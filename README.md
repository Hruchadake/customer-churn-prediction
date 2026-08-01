# 📊 Telecom Customer Churn Analysis

## 📌 Project Overview

Customer churn is one of the most important challenges faced by subscription-based businesses, as retaining existing customers is generally more cost-effective than acquiring new ones. This project analyzes the IBM Telco Customer Churn dataset to identify the factors associated with customer churn and develop data-driven strategies for customer retention.

The project follows a complete end-to-end data science workflow, including data understanding, data cleaning, exploratory data analysis (EDA), statistical analysis, feature engineering, predictive machine learning, and customer segmentation using K-Means clustering. The objective is not only to predict customer churn but also to generate actionable business insights for improving customer retention.

---

## 🎯 Objectives

- Understand customer demographics, account information, and subscribed services.
- Perform data cleaning and preprocessing.
- Explore customer churn patterns using exploratory data analysis.
- Validate important relationships using statistical hypothesis testing.
- Develop and compare multiple machine learning models for churn prediction.
- Segment churned customers using K-Means clustering.
- Generate business recommendations for improving customer retention.

---

## 📂 Dataset

This project uses the **IBM Telco Customer Churn Dataset**.

### Dataset Summary

- Dataset: IBM Telco Customer Churn
- Original Records: 7,043 customers
- Records after Data Cleaning: 7,032 customers
- Target Variable: **Churn Value**
- Features used for modeling: **21**

The dataset contains customer demographic information, service subscriptions, account details, billing information, Customer Lifetime Value (CLTV), and churn status.

---

## 🛠️ Technologies Used

| Category | Tools & Libraries |
|------------|----------------|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy |
| Machine Learning | Scikit-learn, XGBoost |
| Dimensionality Reduction | PCA |
| Clustering | K-Means |
| Development Environment | Jupyter Notebook |

---

## 📈 Project Workflow

The project follows the following workflow:

1. Data Understanding
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Statistical Analysis
5. Feature Engineering & Preprocessing
6. Machine Learning Model Development
7. Model Evaluation & Comparison
8. Customer Segmentation using K-Means Clustering
9. Business Insights & Recommendations

---

## 🤖 Machine Learning

The following supervised learning models were developed and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

Model performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC Score
- Confusion Matrix

Hyperparameter tuning was performed using **GridSearchCV**.

---

## 👥 Customer Segmentation

K-Means clustering was applied to churned customers to identify distinct customer segments.

Each cluster was profiled using:

- Customer demographics
- Contract type
- Internet service
- Monthly & Total Charges
- Customer Lifetime Value (CLTV)
- Churn Reasons

The segmentation analysis provides actionable insights for targeted customer retention strategies.

---


## Dashboard
![alt text](image-1.png)

---


## 💡 Key Findings

- Month-to-month contracts exhibited significantly higher churn than long-term contracts.
- Fiber Optic customers experienced higher churn despite generating greater monthly revenue.
- Customers without Online Security and Tech Support services were more likely to churn.
- Short-tenure customers showed substantially higher churn rates.
- Logistic Regression achieved the best overall predictive performance among the evaluated models.
- K-Means clustering identified four distinct customer segments.
- Cluster 0 represented approximately **60.7%** of churned customers and should be prioritized for retention efforts.
- Cluster 2 contained customers with the highest average Customer Lifetime Value (CLTV).

---

## 📁 Repository Structure

```text
Project 01 - Telecom Customer Churn Analysis/
│
├── data/
│   ├── raw/
│   │   └── Telco_customer_churn.xlsx
│   │
│   └── processed/
│       ├── cleaned_telecom_churn.csv
│       └── model_data/
│           ├── X_train_encoded.csv
│           ├── X_test_encoded.csv
│           ├── y_train.csv
│           └── y_test.csv
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_feature_engineering_and_preprocessing.ipynb
│   ├── 05_model_building.ipynb
│   └── 06_customer_segmentation.ipynb
│
├── dashboard/
│
├── docs/
│   └── insights.md
│
└── README.md
```

---

## 🚀 Future Improvements

- Explore additional machine learning algorithms.
- Address class imbalance using resampling techniques.
- Develop an interactive dashboard.
- Deploy the best-performing model as a web application.
- Incorporate additional customer behavioral data.

---

## 👤 Author

**Hrucha Dake**

This project was developed as part of my Data Science portfolio to demonstrate practical skills in data cleaning, exploratory data analysis, statistical analysis, machine learning, customer segmentation, and business analytics.