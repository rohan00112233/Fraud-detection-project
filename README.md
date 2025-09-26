# Fraud-detection-project
A machine learning model to detect fraudulent financial transactions using a Random Forest classifier.

# Fraud Detection Model for Financial Transactions

## Project Overview
This project involves the development of a machine learning model to detect fraudulent transactions in a financial dataset. The dataset contains over 6.3 million simulated transactions. The primary goal is to build a highly accurate classifier and use its insights to recommend preventative measures. This project was completed as an assignment for Accredian.

## Dataset
The dataset used is a synthetic financial dataset from a simulation, containing transactions of various types such as `CASH_OUT`, `TRANSFER`, `PAYMENT`, etc. Key features include transaction amount, account balances before and after the transaction, and the transaction type.

## Methodology
1.  **Data Cleaning & EDA:** The data was first cleaned and explored to understand its structure. Key findings include a severe class imbalance and the fact that fraud only occurs in `TRANSFER` and `CASH_OUT` transaction types.
2.  **Feature Engineering:** New features were created to improve model performance, such as `errorBalanceOrig` to capture inconsistencies in account balances and `hour_of_day` to find time-based patterns.
3.  **Model Training:** A **Random Forest Classifier** was trained on the preprocessed data.
4.  **Evaluation:** The model was evaluated on an unseen test set to measure its performance.

## Key Findings & Model Performance
The trained model demonstrated outstanding performance in detecting fraudulent transactions.
* **Recall:** The model achieved **99.9% recall** on the test set, meaning it successfully identified 818 out of 819 fraudulent transactions.
* **Precision:** The model had a precision of **100%** for the fraud class, indicating that when it predicted a transaction was fraudulent, it was correct every time.
* **Key Predictive Factors:** The most important features for detecting fraud were `newbalanceDest`, `newbalanceOrig`, and the engineered `errorBalanceOrig` feature, highlighting that inconsistencies in account balances are the strongest predictors.

## Recommendations
Based on the model's findings, the following preventative measures are recommended:
* Implement a real-time alert for any `CASH_OUT` transaction that results in the recipient's account balance (`newbalanceDest`) becoming zero.
* Flag any `TRANSFER` that drains over 95% of the originator's account balance for manual review.

## How to Run
1.  Ensure you have a Python environment with libraries like `pandas`, `scikit-learn`, and `seaborn` installed.
2.  Open the `.ipynb` file in Jupyter Notebook, VS Code, or Google Colab.
3.  Run the cells sequentially to reproduce the analysis and results.
