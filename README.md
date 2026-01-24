# Machine Learning & Data Science Portfolio

## Overview
This repository contains a curated collection of end-to-end Data Science and Machine Learning projects.
The focus is on solving real-world problems using clean, reproducible, and well-documented ML workflows,
with an emphasis on modeling, evaluation, and ML engineering fundamentals.

The projects are designed to reflect industry-relevant practices rather than academic or competition-style solutions.

---

## About Me
I am a Systems Engineering student with a strong interest in Machine Learning, Data Science, and Artificial Intelligence.
My long-term goal is to work as a Machine Learning Engineer, focusing on building reliable, scalable, and well-evaluated ML systems.

---

## Technical Stack

### Programming & Software Foundations
- **Python** (data structures, OOP, modular code, scripting)
- **Git & GitHub** (version control, project structuring, reproducibility)
- **Linux / CLI** (basic workflow and environment management)

---

### Data Analysis & Processing
- **NumPy** (numerical computing, vectorization)
- **Pandas** (data cleaning, feature engineering, aggregation)
- **Data validation and preprocessing** (missing values, outliers, leakage prevention)

---

### Data Visualization & EDA
- **Matplotlib**
- **Seaborn**
- Exploratory analysis, distribution analysis, correlation analysis
- Business-oriented insights from data

---

### Machine Learning
- **scikit-learn**
  - Supervised learning (classification, regression)
  - Unsupervised learning (clustering)
  - Model selection and hyperparameter tuning
  - Cross-validation and proper evaluation
- **Tree-based models** (Random Forest, Gradient Boosting, XGBoost)
- **Regularization techniques**
- **Model evaluation & metrics**
  - ROC-AUC, Precision/Recall, F1
  - Regression metrics (MAE, RMSE)
- **Model interpretability**
  - Feature importance
  - Coefficients analysis

---

### Natural Language Processing (NLP)
- **Text preprocessing** (tokenization, normalization, stopwords)
- **TF-IDF and bag-of-words models**
- **spaCy** (linguistic preprocessing, pipelines)
- **Classical ML models for NLP**
- **Pretrained transformer models**
  - Usage and fine-tuning at a high level
  - Understanding embeddings and inference pipelines

---

### Deep Learning
- Neural network fundamentals
- Supervised deep learning models
- Model training, validation, and regularization
- Frameworks: PyTorch / TensorFlow (basic to intermediate usage)

---

### Recommender Systems
- Content-based recommendation systems
- Similarity-based methods
- Offline evaluation (ranking-based metrics)

---

### ML Engineering & Reproducibility
- **scikit-learn Pipelines**
- Feature engineering pipelines
- Configuration-driven experiments
- **Model serialization**
- Reproducible experiments
- Separation of training, evaluation, and inference code

---

### Deployment & Serving (Selected Projects)
- **FastAPI** for model inference APIs
- Basic **Docker** usage for packaging ML services
- Local deployment and testing

---

## How to Run (Quick Start)
Most projects are provided as notebooks (often compatible with Google Colab).
If a project requires an external dataset source (e.g., Kaggle), the README of the project will specify it.

Recommended local setup:
1. Create and activate a Python environment (venv/conda).
2. Install dependencies (if/when `requirements.txt` is provided).
3. Open the notebook in JupyterLab/VSCode.

---

## Projects Index
> Links go directly to each project folder.

### Exploratory Data Analysis
- [Customer Data – Exploratory Data Analysis](projects/01-exploratory-data-analysis/data-analysis-exam)

### Classification
- [Customer Churn Prediction for a Telecom Company](projects/02-classification/customer-churn-prediction)
- [High Traffic Detection – Classification Task](projects/02-classification/data-scientist-exam)

### Regression
- [House Prices Prediction](projects/03-regression/house-prices)

### Clustering / Unsupervised Learning
- [NBA Player Archetype Analysis – Clustering Task](projects/04-clustering/NBA-players-clustering)

### Natural Language Processing
- [Movie Recommendation System – Hybrid NLP Approach](projects/05-nlp/movies-recommendation-system)

---

## Repository Structure
```text
projects/
├── 01-exploratory-data-analysis
├── 02-classification
├── 03-regression
├── 04-clustering
├── 05-nlp
```