# Hyperparameter Tuning and Model Selection

## Overview
This project explores the process of automating model optimization using `GridSearchCV`. Using a Loan Approval dataset, it demonstrates how to effectively search through hyperparameter spaces and compare different machine learning algorithms side-by-side to find the best-performing classifier.

## Key Skills & Technologies Demonstrated
* **Python Libraries:** `pandas`, `scikit-learn`
* **Classification Models:** K-Nearest Neighbors (KNN), Logistic Regression, Random Forest
* **Model Optimization:** Hyperparameter Tuning, `GridSearchCV`, Cross-Validation
* **Evaluation Metrics:** Accuracy, Confusion Matrices, Classification Reports

## Project Stages
1. **Default KNN:** Establishing a baseline using a standard K-Nearest Neighbors classifier.
2. **Tuned KNN:** Utilizing `GridSearchCV` to automatically iterate through parameters and find the optimal number of neighbors (`n_neighbors`).
3. **Multi-Model Showdown:** A comprehensive grid search pitting KNN, Logistic Regression, and Random Forest against each other simultaneously to find the absolute best model and parameter combination.

## Key Takeaways
The exercise highlights the critical importance of evaluating model selection alongside hyperparameter tuning. While `GridSearchCV` successfully improved the baseline KNN, expanding the search across different algorithm families ultimately identified the best tool for the job. Additionally, it reinforced the concept of a "data ceiling"—recognizing when a single dominant feature (like Credit History) determines the upper limit of predictive accuracy, regardless of the algorithm's complexity.
