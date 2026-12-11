# Smart Outcome Predictor – Ensemble Learning

## Project Overview
This project focuses on implementing and comparing different Ensemble Learning techniques using the Smart Outcome Predictor dataset.

The main objective is to predict student course completion status using Classification models and predict final scores using Regression models.

## Dataset Information
- Dataset Name: Smart Outcome Predictor Dataset
- Total Records: 5200
- Total Columns: 19
- File Format: CSV

### Target Variables
- Classification: `completion_status`
- Regression: `final_score`

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- XGBoost

## Project Tasks

### Part A: Conceptual Foundation
- Ensemble Learning Methods
- Bagging, Boosting and Voting
- Bias-Variance Trade-off
- Voting Classifier and Stacking Ensemble
- Comparison of Boosting Algorithms

### Part B: Dataset Preparation
- Feature and target identification
- Train-test split
- Missing value handling
- Feature scaling
- Categorical encoding

### Part C: Bagging
- Bagging Classifier
- Bagging Regressor
- Comparison with single Decision Tree models

### Part D: Boosting Algorithms
- AdaBoost Classifier and Regressor
- Gradient Boosting Classifier and Regressor
- LightGBM Classifier and Regressor
- XGBoost Classifier and Regressor

### Part E: Voting and Stacking
- Voting Classifier
- Hard Voting vs Soft Voting
- Stacking Classifier
- Stacking Regressor

### Part F: Model Evaluation and Comparison

**Classification Metrics:**
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

**Regression Metrics:**
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R2 Score

## Machine Learning Models

| Classification | Regression |
|---|---|
| Decision Tree | Decision Tree |
| Bagging Classifier | Bagging Regressor |
| AdaBoost | AdaBoost |
| Gradient Boosting | Gradient Boosting |
| LightGBM | LightGBM |
| XGBoost | XGBoost |
| Voting Classifier | Stacking Regressor |
| Stacking Classifier | |

## Installation

Install the required libraries:

```bash
pip install pandas numpy scikit-learn xgboost lightgbm jupyter
```

## How to Run

1. Download or clone the project.
2. Keep the CSV dataset and Jupyter Notebook in the same folder.
3. Install the required libraries.
4. Open `pr_5.ipynb` in Jupyter Notebook or VS Code.
5. Run all cells sequentially.
6. View the evaluation and comparison results.

## Project Objectives

- Understand Ensemble Learning techniques.
- Implement different classification and regression algorithms.
- Compare individual models with ensemble models.
- Evaluate model performance using appropriate metrics.
- Identify the best-performing models for both tasks.

## Conclusion

This project demonstrates the application of Bagging, Boosting, Voting and Stacking techniques for student outcome prediction.

Different machine learning models are evaluated and compared to understand their performance and effectiveness in classification and regression tasks.

## Project Details

- Project: Smart Outcome Predictor
- Domain: Machine Learning
- Topic: Ensemble Learning
- Notebook: `pr_5.ipynb`
- Dataset: Smart Outcome Predictor Dataset
