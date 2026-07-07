Practical Application III: Comparing Classifiers

**Overview**

This project compares several machine learning classification algorithms to predict whether a bank customer will subscribe to a term deposit using the UCI Bank Marketing dataset.

**Business Objective**

The goal is to build and compare classification models that can identify customers most likely to subscribe to a term deposit. These predictions can help banks improve marketing effectiveness, lower campaign costs, and increase conversion rates.

**Dataset**

Dataset: UCI Bank Marketing Dataset
Records: 41,188
Features: 20 input variables and 1 target variable
Target Variable: y (Whether the customer subscribed to a term deposit)

**Models Compared**

Logistic Regression
K-Nearest Neighbors (KNN)
Decision Tree
Support Vector Machine (SVM)

**Results**

ModelTest AccuracyLogistic Regression88.74%KNN87.75%Decision Tree86.33%SVM88.74%

**Key Findings**

The dataset has no explicit missing values (NaN).
Some categorical variables include the value "unknown", which indicates missing or unavailable data.
Categorical variables were encoded before training the models.
Logistic Regression and SVM reached the highest test accuracy.
KNN trained the fastest, while SVM took the longest training time.
The duration feature may lead to data leakage since it is only known after a marketing call ends.

**Technologies Used**
Python
Pandas
NumPy
Scikit-learn
Jupyter Notebook
Repository Contents

**Repository Contents**
prompt_III.ipynb
[README.md](http://README.md)
bank-additional-full.csv 

**Author**
Tanu Gera
