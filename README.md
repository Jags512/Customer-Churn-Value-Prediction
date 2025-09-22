## 📌 Project Overview
This project focuses on **predicting customer churn value scores** using machine learning models.  
Churn value prediction helps businesses identify which customers are most likely to leave (churn) and take preventive actions such as offering promotions, personalized services, or targeted engagement.  

The notebook `churn_value_prediction.ipynb` walks through the entire workflow of building a churn prediction pipeline — from **data preprocessing, feature engineering, model training, and evaluation**.


## 🚀 Features
- Data preprocessing and cleaning  
- Exploratory Data Analysis (EDA)  
- Handling categorical and numerical features  
- Training machine learning models (e.g., Logistic Regression, KNN, SVM, Naïve Bayes, Decision Trees, etc.)  
- Evaluation using accuracy, precision, recall, F1-score, ROC-AUC, and regression metrics (if churn score is continuous)  
- Final model for **churn value scoring**  

---

## 🛠️ Tech Stack
- **Python** (pandas, numpy, matplotlib, seaborn)  
- **scikit-learn** (classification & regression models)  
- **Jupyter Notebook** for analysis and visualization  

---

## 📈 Model Evaluation
- Classification models: Accuracy, Precision, Recall, F1-Score, ROC-AUC  
- Regression models (if churn score treated as continuous): MSE, RMSE, R² Score  

---

## 📂 File Description
- `churn_value_prediction.ipynb` → Main notebook with the full implementation.  

---


In this project, multiple machine learning algorithms are applied to predict the customer churn value score. Each algorithm brings a different learning approach to regression:

Linear Regression – A simple and interpretable baseline model that assumes a linear relationship between input features and churn value.

Random Forest Regressor – An ensemble of decision trees that reduces overfitting and captures non-linear feature interactions effectively.

XGBoost Regressor – A powerful gradient boosting algorithm optimized for speed and performance, well-suited for handling complex tabular data.

Support Vector Regressor (SVR) – Uses support vector machines for regression by fitting the data within a margin of tolerance (epsilon), making it robust to outliers.

K-Nearest Neighbors Regressor (KNN) – A non-parametric method that predicts churn value based on the average of the nearest neighbors, capturing local data patterns.

Naïve Bayes (adapted for regression) – Although primarily used for classification, it can be extended to estimate continuous outcomes probabilistically, serving as an experimental regression approach.




