# Earthquake Damage Grade Prediction

### A Machine Learning Approach to Building Damage Classification

## Overview

This project develops a machine learning classification system to predict the damage grade of buildings affected by earthquakes using structural, construction, and geographical features.

The project uses the **Richter's Predictor: Modeling Earthquake Damage** dataset and classifies buildings into three damage categories: Grade 1 (Low), Grade 2 (Medium), and Grade 3 (Severe).

## Project Details

- **Project Code:** PRCP-1015
- **Problem Type:** Multiclass Classification
- **Training Dataset:** 260,601 records
- **Input Features:** 38
- **Target Variable:** `damage_grade`
- **Final Model Candidate:** Logistic Regression

## Key Features

- Dataset loading and data quality assessment
- Exploratory Data Analysis (EDA)
- Data preprocessing and feature engineering
- Model development and comparison
- Classification evaluation using F1-score and other metrics
- Model serialization using Joblib
- Input validation and safe prediction workflow
- Competition test prediction and submission validation

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Development | Jupyter Notebook |
| Model Serialization | Joblib |

## Machine Learning Workflow

1. Project setup and configuration
2. Dataset understanding and validation
3. Exploratory data analysis
4. Data preprocessing
5. Feature engineering and transformation
6. Model training and comparison
7. Final model selection
8. Model serialization
9. Prediction pipeline development
10. Test prediction and submission validation

## Final Model

Logistic Regression was selected as the final model candidate after comparing multiple classification algorithms.

- Transformed feature space: 13,105 features
- Maximum iterations: 1,000
- Model version: 1.0.0

## Prediction Output

The final prediction workflow generated predictions for 86,868 competition test records and produced a `submission.csv` file.

The submission passed structural validation checks for required columns, missing values, duplicate building IDs, valid damage grades, and ID order.

External competition scoring has not yet been confirmed.

## Limitations

- Independent geographical validation is still required.
- Competition test labels are unavailable for direct performance evaluation.
- Cloud deployment and live monitoring have not been implemented.
- Predictions should not replace professional structural engineering inspections.

## Dataset Source

DrivenData — Richter's Predictor: Modeling Earthquake Damage.

## Author

**Swayam Sadlapurkar**

GitHub: https://github.com/swayamsadlapurkar77-ops

LinkedIn: https://www.linkedin.com/in/swayam-sadlapurkar
