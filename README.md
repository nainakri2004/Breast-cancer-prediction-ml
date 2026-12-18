# Breast Cancer Prediction using Machine Learning

This project applies various machine learning algorithms to predict whether a breast tumor is malignant or benign based on clinical and diagnostic measurements. The workflow includes data exploration, preprocessing, model training, evaluation, hyperparameter tuning, and making predictions for new patients. The goal is to provide a robust, interpretable, and practical tool to assist in early breast cancer detection and support clinical decision-making.


## Project Files

- `breast_cancer_prediction.ipynb` — Jupyter Notebook: Complete workflow with code, explanations, and visualizations.
- `breast_cancer_prediction.py` — Python script: Main code for training, evaluating, and using the model.
- breast_cancer_dataset.csv — CSV File: The dataset contains clinical features (e.g., tumor size, texture, perimeter) and a target variable `diagnosis` (Malignant or Benign)
- `README.md` — Project documentation.

## Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- Jupyter or Google Colab

## How to Run

### 1. Jupyter Notebook (`.ipynb`)

- Open [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
- Upload and open `breast_cancer_prediction.ipynb` and CSV file.
- Run the cells in order to reproduce the analysis, visualizations, and predictions.

### 2. Python Script (`.py`)

- Place `breast_cancer_prediction.py` and the dataset in the same folder.
- Open a terminal in that folder.
- Run: python breast_cancer_prediction.py

## Features

- Data exploration and visualization
- Data cleaning, handling missing values, and feature scaling
- Training and comparison of multiple models: Logistic Regression, SVM, Decision Tree, Random Forest, KNN
- Model evaluation using accuracy, precision, recall, F1-score, AUC, confusion matrix, and ROC curve
- Hyperparameter tuning for Random Forest using GridSearchCV
- Prediction for new patients with probability scores

