# High Traffic Detection – Classification Task

## Problem Statement
This project addresses a binary classification problem focused on detecting high traffic conditions
based on aggregated usage and performance features.

The objective is to classify whether a given observation corresponds to a high traffic scenario,
which is a common task in monitoring, capacity planning, and operational analytics.

---

## Dataset
The dataset contains structured features related to traffic intensity, usage patterns,
and system performance indicators.

The target variable represents whether the observed traffic level is considered high or not.

---

## Approach
The workflow follows a standard supervised classification pipeline:
- Data preprocessing and feature selection
- Baseline classification model
- Comparison of multiple classification algorithms
- Hyperparameter tuning where applicable
- Model evaluation using classification metrics

The emphasis is placed on methodological clarity, reproducibility, and sound evaluation practices.

---

## Evaluation
Models are evaluated using:
- Accuracy
- Precision / Recall
- Confusion Matrix

Metric selection reflects the importance of correctly identifying high traffic events,
where false negatives may carry higher operational risk.

---

## Results
The selected model achieves stable and consistent performance across validation splits.

The analysis highlights trade-offs between model simplicity and predictive performance,
as well as the impact of feature selection on classification results.

The final selected model is a Random Forest Classifier, achieving a 66.48% better ROC AUC score than the baseline.
The model achieves a recall of 0.83, compared to approximately 0.60 for the baseline model.

---

## Notebook
- Online version (Colab): [Notebook](https://colab.research.google.com/drive/1aJsVADIL6wK5pp6fgj_afo7V7OKnWTYe)

---

## Key Takeaways
- Baseline models provide an essential performance reference
- Feature preprocessing significantly impacts classification quality
- Clear metric selection is critical in operational classification problems
