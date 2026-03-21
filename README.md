# Heart Disease Prediction Dashboard 🩺

An end-to-end Machine Learning project designed to predict the presence of heart disease using clinical parameters. This repository contains a **Logistic Regression** model trained on the UCI Heart Disease dataset, with plans to evolve into a full-stack web application.

## 🚀 Project Overview
This project uses a predictive model to analyze 13 key health indicators (age, cholesterol, heart rate, etc.) to determine the likelihood of heart disease.

*   **Training Accuracy:** ~85%
*   **Test Accuracy:** ~82%
*   **Algorithm:** Logistic Regression (Scikit-Learn)
*   **Future Stack:** React (Frontend) + FastAPI (Backend)

## 📊 Dataset Information
The model is trained on the [UCI Heart Disease Dataset](https://archive.ics.uci.edu).
### Key Features:
- **Age**: Age in years
- **Sex**: (1 = male; 0 = female)
- **CP**: Chest pain type (0-3)
- **Trestbps**: Resting blood pressure
- **Chol**: Serum cholesterol in mg/dl
- **Thalach**: Maximum heart rate achieved
- **Target**: 0 = No Heart Disease, 1 = Heart Disease

## 🛠️ Current Implementation
The current Python implementation handles:
1.  **Data Processing:** CSV loading and exploratory data analysis (EDA) using `pandas`.
2.  **Splitting:** Stratified 80/20 train-test split for balanced target distribution.
3.  **Training:** Logistic Regression model fitting.
4.  **Evaluation:** Performance check using `accuracy_score`.
5.  **Prediction:** A manual test function for real-time input data.

## 📂 Repository Structure
```text
├── heart_disease_data.csv    # The clinical dataset
├── heart_disease_model.py    # ML Training script (Logistic Regression)
└── README.md                 # Project documentation


