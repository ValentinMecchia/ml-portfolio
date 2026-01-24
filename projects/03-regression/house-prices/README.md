# House Prices Prediction

## Problem Statement
The objective of this project is to predict house sale prices based on a wide range of property characteristics.
This is a supervised regression problem where the target variable is continuous.

The project focuses on feature engineering, model regularization, and proper evaluation of regression models.

---

## Dataset
The dataset is the well-known House Prices dataset, which includes:
- Structural attributes of houses
- Location-related features
- Quality and condition indicators
- Sale price as the target variable

The dataset contains a mix of numerical and categorical features, as well as missing values.

---

## Approach
The modeling pipeline includes:
- Data cleaning and preprocessing
- Handling of missing values
- Encoding of categorical variables
- Feature scaling where appropriate
- Baseline linear regression model
- Regularized models (Ridge, Lasso)
- XGBoost tree-based regression models

---

## Evaluation
Model performance is evaluated using:
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R-squared)

Cross-validation is used to ensure robust performance estimation.

---

## Results
Regularized linear models significantly reduce overfitting compared to the baseline.
Tree-based models capture non-linear relationships and further improve predictive performance.

Error analysis highlights specific feature groups that strongly influence house prices.

---

## Notebook
- Online version (Colab): [Notebook](https://colab.research.google.com/drive/16b_WYFI7S-juZ6T503JUMpnJKfuBQoBZ)

---

## Key Takeaways
- Feature engineering has a major impact on regression performance
- Regularization is critical in high-dimensional feature spaces
- Proper cross-validation is essential to avoid optimistic error estimates
