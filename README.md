# 📉 Customer Churn Prediction using Machine Learning

A robust classical Machine Learning solution to predict whether a customer will leave a bank (churn) or stay. This project utilizes an **XGBoost, Random Forest & Decisiong Tree algorithms** to analyze customer behavior and demographics.


## 📖 Overview
Customer churn is a critical metric for businesses. This project aims to solve a binary classification problem: identifying customers likely to exit based on historical data. By predicting churn, businesses can take proactive measures to retain valuable clients.

The model processes features like credit score, geography, gender, and account details to output a probability of churn.

## 📊 Dataset
The dataset used is the popular **Churn Modelling** dataset (often found on Kaggle).
[Dataset Link](https://www.kaggle.com/datasets/maqeel732/wa-fn-usec-telco-customer-churn-csv)

* **Input Features:** Credit Score, Geography, Gender, Age, Tenure, Balance, Number of Products, Has Credit Card, Is Active Member, Estimated Salary.
* **Target Variable:** `Exited` (1 = Churned, 0 = Stayed).

## 🛠️ Tech Stack
* **Machine Learning:** XGBoost, Decision Tree, Random Forest
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib (for loss/accuracy plots)
* **Preprocessing:** Scikit-Learn (LabelEncoding, OneHotEncoding, StandardScaler)

**Key Techniques Used:**
* **One-Hot Encoding:** To handle categorical variables like 'Geography' and 'Gender'.
* **Feature Scaling:** StandardScaler used to normalize numerical inputs for faster convergence.
* **Train-Test Split:** 80% Training, 20% Testing.