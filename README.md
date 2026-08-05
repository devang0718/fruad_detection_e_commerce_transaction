# Fraud Detection Using Machine Learning

## Project Overview

Fraud is one of the biggest challenges for online businesses. Fraudulent transactions can lead to financial loss, chargebacks, and a poor customer experience.

In this project, I built a machine learning model to identify fraudulent e-commerce transactions before they are processed. The project follows a complete machine learning workflow, including data cleaning, exploratory data analysis, feature engineering, model building, and evaluation.

The dataset contains around **1.5 million e-commerce transactions**, making it a realistic machine learning problem.

---

## Business Problem

Fraud detection is different from many other machine learning problems because fraud cases are rare.

If only 5% of transactions are fraudulent, a model that predicts every transaction as legitimate would still achieve around 95% accuracy while completely failing to detect fraud.

Because of this, the model is evaluated using:

- Precision
- Recall
- F1 Score
- Confusion Matrix

These metrics provide a much better understanding of fraud detection performance than accuracy alone.

---

## Dataset

**Source:** Kaggle

https://www.kaggle.com/datasets/shriyashjagtap/fraudulent-e-commerce-transactions

### Dataset Information

- Around 1.5 Million Transactions
- Two CSV Files
- 16 Features
- Binary Classification Problem

Some important features include:

- Transaction Amount
- Payment Method
- Product Category
- Customer Age
- Device Used
- Account Age
- Transaction Hour
- Fraud Label

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Workflow

- Loaded and combined both transaction datasets
- Cleaned invalid customer age values
- Performed exploratory data analysis
- Explored fraud patterns across payment methods, product categories and transaction hours
- Converted categorical features using One-Hot Encoding
- Built a Random Forest Classifier
- Evaluated the model using Precision, Recall and F1 Score
- Identified the most important features contributing to fraud detection

---

## Machine Learning Model

Model Used:

- Random Forest Classifier

To handle the imbalanced dataset, the model was trained using balanced class weights.

---

## Model Evaluation

The model was evaluated using:

- Precision
- Recall
- F1 Score
- Confusion Matrix

These metrics are more suitable than accuracy because fraud detection is an imbalanced classification problem.

---

## Key Findings

Some important insights from the analysis include:

- Fraud rates vary across different payment methods.
- Some product categories experience higher fraud rates than others.
- Fraud activity changes depending on the transaction hour.
- Transaction Amount, Account Age, and Transaction Hour were among the most important features for prediction.

---

# Project Snapshots

## Fraud Rate by Payment Method

![Fraud by Payment Method](images/fraud_by_payment.png)

This chart shows the fraud rate across different payment methods.

## Fraud Rate by Product Category

![Fraud by Category](images/fraud_by_category.png)

This visualization compares fraud rates across different product categories.


## Fraud Rate by Transaction Hour

![Fraud by Hour](images/fraud_by_hour.png)

This graph shows how fraud activity changes throughout the day.

## Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

The confusion matrix summarizes the model's prediction performance.

## Top 10 Important Features

![Feature Importance](images/feature_importance.png)

This chart shows the most important features used by the Random Forest model.

## Limitations

- The model is trained on historical data only.
- Fraud patterns change over time, so the model should be retrained regularly.
- This project does not perform real-time fraud detection.
- No cost analysis has been included for false positives and false negatives.


## Future Improvements

Some possible improvements include:

- Compare multiple machine learning models such as XGBoost and LightGBM.
- Perform hyperparameter tuning.
- Add SHAP for model explainability.
- Build a real-time fraud detection API.
- Deploy the model using Flask or FastAPI.
- Monitor model performance and retrain it regularly.
