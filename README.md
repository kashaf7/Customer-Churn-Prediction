# 📊 Customer Churn Prediction

A Machine Learning project that predicts whether a telecom customer is likely to **churn (leave the company)** based on demographic, account, and service-related features.

## 🧠 Problem Statement

Customer churn is a major concern for businesses, especially in the telecom industry. Losing customers can result in revenue loss and increased costs for acquiring new customers.

The goal of this project is to build and compare multiple Machine Learning classification models to predict whether a customer will leave the company.

## 🎯 Objectives

* Perform data cleaning and preprocessing
* Handle missing values and check duplicate records
* Conduct Exploratory Data Analysis (EDA)
* Analyze relationships between customer features and churn
* Encode categorical features
* Scale numerical features
* Handle class imbalance using SMOTE
* Train and compare multiple Machine Learning models
* Evaluate models using classification metrics
* Perform hyperparameter tuning
* Select the best-performing model

## 📁 Dataset Features

The dataset contains customer demographic, service, and account information.

### Demographic Features

* Gender
* Senior Citizen
* Partner
* Dependents

### Account Information

* Tenure
* Contract Type
* Payment Method
* Paperless Billing
* Monthly Charges
* Total Charges

### Services

* Phone Service
* Multiple Lines
* Internet Service
* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming TV
* Streaming Movies

### Target Variable

* **Churn**

  * `Yes` → Customer left the company
  * `No` → Customer stayed with the company

## 🔄 Project Workflow

```text
Data Collection
       ↓
Data Cleaning
       ↓
Exploratory Data Analysis
       ↓
Feature Encoding
       ↓
Feature Scaling
       ↓
Train-Test Split
       ↓
SMOTE for Class Imbalance
       ↓
Model Training
       ↓
Model Evaluation
       ↓
Hyperparameter Tuning
       ↓
Best Model Selection
```

## 🤖 Machine Learning Models

The following classification algorithms were trained and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest
5. Support Vector Classifier (SVC)
6. Gradient Boosting
7. XGBoost

## ⚖️ Handling Class Imbalance

The target variable was imbalanced, with more customers staying than leaving.

To address this issue, **SMOTE (Synthetic Minority Over-sampling Technique)** was applied to the training data.

## 📈 Model Evaluation

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Confusion Matrix

## 🏆 Best Model

Based on the model comparison, **Gradient Boosting** achieved the best performance according to the F1 Score.

| Metric    |      Score |
| --------- | ---------: |
| Accuracy  |     74.95% |
| Precision |     51.91% |
| Recall    |     76.47% |
| F1 Score  | **61.84%** |
| ROC-AUC   | **83.85%** |

The Gradient Boosting model showed strong recall and the highest F1 Score among the evaluated models, making it the selected model for this project.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn
* XGBoost

## 📂 Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_Prediction.ipynb
├── telecom_churn_data.csv
└── README.md
```

## 🚀 How to Run the Project

1. Clone this repository.

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost
```

3. Open the Jupyter Notebook:

```text
Customer_Churn_Prediction.ipynb
```

4. Run all cells to reproduce the analysis and model results.

## 📌 Key Learnings

* Data preprocessing and feature preparation are important for building reliable ML models.
* Class imbalance can significantly affect classification performance.
* Accuracy alone is not sufficient for evaluating an imbalanced classification problem.
* Metrics such as Precision, Recall, F1 Score, and ROC-AUC provide a more complete evaluation.
* Comparing multiple models helps identify the most suitable model for the problem.

## 👩‍💻 Author

**Kashaf Fathima**

Aspiring Data Scientist / AI & Machine Learning Graduate

⭐ If you found this project useful, feel free to star the repository!
