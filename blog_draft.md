# Understanding Transaction Fraud Through Data Analysis and Machine Learning

## Introduction

Financial institutions process thousands of transactions every day, making it important to identify potentially fraudulent activities. Machine Learning can help analyze transaction patterns and support the identification of suspicious activity. As part of this project, I developed a basic Transaction Fraud Analysis and Prediction System using Python and Machine Learning.

## Exploring the Dataset

The project used a transaction dataset containing 50 records and six columns, including transaction amount, transaction type, international status, cardholder age, and reported fraud status.

I started by inspecting the dataset, checking for missing values and duplicate records. The dataset contained no missing values or duplicate rows.

During Exploratory Data Analysis (EDA), I investigated several questions: Which transaction types had more reported-fraud labels? Were international transactions more likely to be labelled as fraud? Did transaction amount or cardholder age show noticeable differences?

The analysis revealed that POS transactions had the highest proportion of reported-fraud labels, approximately 69%. Interestingly, domestic transactions had a slightly higher reported-fraud proportion than international transactions. Transaction amounts and cardholder ages showed relatively similar patterns across both groups.

These findings helped demonstrate how data analysis can uncover patterns that might not be immediately obvious.

## Building the Machine Learning Model

After completing the analysis, I developed a basic classification model using Logistic Regression. I separated the input features from the target variable, converted categorical values into numerical form using One-Hot Encoding, and divided the dataset into training and testing sets using an 80/20 split.

The model was trained on 40 transactions and tested on 10 unseen transactions.

## Results and Challenges

The Logistic Regression model achieved an accuracy of 30% on the test dataset. Its classification report and confusion matrix showed that it struggled to distinguish between the two classes.

One of the biggest challenges was working with a very small dataset. With only 50 records, the model had limited information to learn from, and its evaluation results were highly sensitive to the train-test split.

This experience taught me that building a Machine Learning model is not just about training an algorithm. Understanding the data, selecting appropriate features, and evaluating results honestly are equally important.

## Conclusion and Future Improvements

This project provided practical experience in data cleaning, exploratory analysis, feature preparation, classification, and model evaluation.

In the future, I would like to work with a larger and more diverse transaction dataset, explore additional relevant features, and experiment with other classification algorithms to improve prediction performance.

The most important takeaway was that meaningful Machine Learning starts with understanding the data and recognizing its limitations.