# PageLeaf – Customer Churn Prediction

## Project Overview
PageLeaf Customer Churn Prediction is a machine learning project that analyses subscription customer data and predicts whether customers are likely to leave the service.

## Objective
To explore customer subscription data, identify churn patterns and build a baseline machine learning classification model.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Dataset
The project uses the PageLeaf subscription dataset containing 800 fictional customer records.

## Project Workflow
1. Load the customer dataset.
2. Analyse missing values and churn distribution.
3. Perform exploratory data analysis.
4. Create three visualizations.
5. Handle missing values.
6. Encode categorical features.
7. Split data into 80% training and 20% testing.
8. Train a Logistic Regression model.
9. Evaluate the model using accuracy, precision, recall and confusion matrix.
10. Compare the model with a baseline classifier.

## Machine Learning Algorithm
Logistic Regression

## Model Evaluation
## Task 03 – Model Comparison and Tuning

### Objective
To compare different machine learning models and identify a suitable model for customer churn prediction.

### Models Used
- Logistic Regression
- Decision Tree
- Random Forest
- Tuned Random Forest

### Techniques
- 5-Fold Stratified Cross-Validation
- Grid Search Hyperparameter Tuning
- Train-Test Split (80:20)

### Evaluation Metrics
- Precision
- Recall
- F1 Score
- ROC-AUC

### Conclusion
The models were compared using evaluation metrics and cross-validation. Hyperparameter tuning was performed using Grid Search to identify improved Random Forest settings. The final model selection was based on the observed evaluation results.
The notebook contains the evaluation results and comparison with the baseline model.

## Conclusion
This project demonstrates the basic machine learning workflow for customer churn prediction, including data exploration, preprocessing, model training and evaluation.
