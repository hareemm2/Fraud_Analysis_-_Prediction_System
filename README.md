# Transaction Fraud Analysis & Prediction System

## Project Overview

This project focuses on analyzing financial transaction data to identify patterns associated with reported fraud and developing a basic Machine Learning classification model to predict reported-fraud labels.

Using Python and its data analysis and Machine Learning libraries, the project explores transaction characteristics and evaluates how effectively a Logistic Regression model can classify transactions.

## Objectives

- Explore and understand transaction data.
- Identify patterns associated with reported fraud.
- Analyze transaction characteristics and their relationship with fraud labels.
- Build a basic classification model using Logistic Regression.
- Evaluate model performance using classification metrics.

## Dataset Description

The dataset contains **50 transaction records and 6 columns**.

The features include:

| Column | Description |
|---|---|
| TransactionID | Unique transaction identifier |
| Amount | Transaction amount |
| TransactionType | Type of transaction (ATM, Online, POS) |
| IsInternational | Indicates whether a transaction is international |
| CardHolderAge | Age of the cardholder |
| FraudReported | Target variable indicating reported fraud (Yes/No) |

The dataset contains no missing values or duplicate records.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Project Workflow

### 1. Data Loading & Inspection
- Loaded transaction data using Pandas.
- Examined dataset structure, columns, and data types.
- Checked missing values and duplicate records.

### 2. Exploratory Data Analysis (EDA)
Performed analysis to understand patterns in the dataset:

- Distribution of reported fraud.
- Reported fraud by transaction type.
- Reported fraud by international status.
- Transaction amount analysis.
- Cardholder age analysis.

Visualizations were created using Matplotlib and Seaborn.

### 3. Data Preprocessing
- Separated input features and target variable.
- Removed TransactionID from the input features.
- Converted categorical variables into numerical representations using One-Hot Encoding.
- Split the dataset into training (80%) and testing (20%) sets.

### 4. Machine Learning Model

A Logistic Regression classifier was implemented using Scikit-learn.

The model was trained on 40 transactions and tested on 10 unseen transactions.

### 5. Model Evaluation

The model was evaluated using:

- Accuracy Score
- Precision
- Recall
- Classification Report
- Confusion Matrix

**Model Accuracy: 30%**

The results indicate that the model has limited predictive performance and cannot reliably distinguish between reported-fraud and non-fraud transactions.

## Key Findings

- Out of 50 transactions, 29 (58%) were labelled as reported fraud.
- POS transactions had the highest proportion of reported-fraud labels in the dataset.
- Domestic transactions showed a slightly higher reported-fraud proportion than international transactions.
- Average transaction amounts were similar across both groups.
- Cardholder age did not show a strong relationship with reported fraud.
- The Logistic Regression model achieved 30% accuracy.

## Limitations

- The dataset contains only 50 records.
- Only a limited number of transaction features are available.
- The model was evaluated on just 10 test records.
- The model's predictive performance is limited.
- The target variable represents reported fraud, not independently verified fraudulent activity.

## Conclusion

This project provided practical experience in data inspection, exploratory data analysis, data preprocessing, Machine Learning model development, and model evaluation.

Although the Logistic Regression model achieved limited accuracy, the project helped demonstrate the complete workflow of a basic fraud analysis and prediction task.

Future improvements could include using a larger dataset, exploring additional transaction features, and experimenting with other classification algorithms.

## Repository Structure

```text
Transaction-Fraud-Analysis/
│
├── notebook.ipynb
├── fraud_transactions.json
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open `notebook.ipynb` in Google Colab or Jupyter Notebook.
3. Ensure `fraud_transactions.json` is available.
4. Run the notebook cells sequentially.
5. Review the analysis, visualizations, and model evaluation results.

**Note:** The notebook uses Google Colab's file upload functionality to load the dataset.

---

**Project Type:** Beginner Machine Learning / Data Analysis Project  
**Focus Areas:** Exploratory Data Analysis, Classification, Fraud Analysis, Machine Learning
