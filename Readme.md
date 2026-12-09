# Diabetes Prediction System

A Machine Learning-based web application that predicts the possibility of diabetes using patient health information. The application is built using Python, Scikit-learn, Pandas, and Streamlit.

## Project Overview

This project uses Logistic Regression to classify whether a person is likely to have diabetes based on eight medical input features.

## Features

- Predict diabetes using machine learning.
- Interactive web interface built with Streamlit.
- Displays prediction results and estimated probability.
- Data preprocessing using median imputation and feature scaling.
- Trained model saved using Joblib.

## Dataset

- **Dataset:** Pima Indians Diabetes Dataset
- **Total Records:** 768
- **Input Features:** 8
- **Target Column:** Outcome
- **Source:** [Plotly Datasets](https://github.com/plotly/datasets/blob/master/diabetes.csv)

## Machine Learning Algorithm

**Logistic Regression**

The model uses a Scikit-learn Pipeline containing:

1. Simple Imputer (Median)
2. Standard Scaler
3. Logistic Regression Classifier

## Model Performance

- **Train-Test Split:** 80% Training / 20% Testing
- **Random State:** 42
- **Accuracy:** 70.78%

## Project Structure

```text
ML_model_deployment/
│
├── dataset/
│   └── diabetes.csv
│
├── app.py
├── train_model.py
├── model.pkl
├── requirements.txt
└── Readme.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/muhammadaqil-0504/Diabetes-Prediction-ML.git
```

### 2. Navigate to Project Directory

```bash
cd Diabetes-Prediction-ML
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser at:

`http://localhost:8501`

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Joblib
- Git and GitHub

## Disclaimer

This project is developed for educational purposes only. Its predictions are not a substitute for professional medical diagnosis.
