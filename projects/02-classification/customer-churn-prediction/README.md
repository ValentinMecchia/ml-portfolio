# Customer Churn Prediction for a Telecom Company

## Problem Statement
Customer churn is a critical business problem for telecom companies.
The objective of this project is to predict whether a customer is likely to churn based on historical usage, contract, and demographic information.

---

## Dataset
The dataset contains customer-level information such as:
- Contract and service details
- Usage patterns
- Demographic attributes
- Churn indicator (target variable)

The dataset is publicly available and commonly used for churn modeling benchmarks.

---

## Approach
The project follows a structured classification workflow:
- Data cleaning and preprocessing
- Exploratory analysis and feature understanding
- Baseline model (logistic regression & k-nearest neighbors)
- Tree-based, boosting & ensemble models for non-linear relationships
- Cross-validation and hyperparameter tuning

---

## Evaluation
Model performance is evaluated using:
- ROC Curve & ROC-AUC
- Precision / Recall, F1-score, Accuracy
- Confusion Matrix

Metric selection reflects the asymmetric cost of false positives vs false negatives in churn prediction.

---

## Results
The final model shows a clear improvement over the baseline in terms of ROC-AUC and recall for the churn class.

Feature importance analysis highlights contract-related variables as key churn drivers.

The final selected model is a Random Forest Classifier, achieving a ROC-AUC score of 0.932.
The model shows strong predictive power with an F1-score of 0.84 for churned customers and 0.98 for non-churned customers.

---

## Notebook
- Online version (Colab): [Notebook](https://colab.research.google.com/drive/1MmH_quLTdsOFnNbUFDGzKCc6t_8vodne)