# Disease Prediction Model

## Project Overview

This project predicts whether a patient is likely to have diabetes using Machine Learning classification algorithms.

## Dataset

- Dataset: diabetes.csv
- Total Records: 768
- Features Used: 8

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## Machine Learning Models

- Logistic Regression
- Random Forest Classifier

## Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 75.32% |
| Random Forest | 73.38% |

## Steps Performed

- Data Loading
- Data Exploration
- Missing Value Handling
- Feature Scaling
- Train-Test Split
- Logistic Regression Training
- Random Forest Training
- Model Evaluation
- Confusion Matrix Visualization
- Feature Importance Visualization
- Model Saving

## Output

The trained Random Forest model is saved at:

```text
models/disease_prediction_model.pkl
```