# Heart Disease Prediction using Machine Learning

## Objective

The objective of this project is to predict whether a patient is likely to have heart disease based on medical attributes using machine learning classification algorithms.

---

## Dataset

Heart Disease UCI Dataset

- 1025 Records
- 13 Features
- 1 Target Variable

---

## Algorithms Used

- Logistic Regression
- Random Forest Classifier

---

## Project Workflow

1. Data Collection
2. Exploratory Data Analysis (EDA)
3. Data Visualization
4. Data Preprocessing
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Model Saving

---

## Model Comparison

| Algorithm | Accuracy |
|-----------|----------|
| Logistic Regression | 79.51% |
| Random Forest | 98.54% |

Random Forest was selected as the final model because it achieved significantly better performance.

---

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## Project Structure

```
CodeAlpha_DiseasePrediction/
│
├── dataset/
│   └── heart.csv
│
├── models/
│   └── heart_disease_model.pkl
│
├── notebooks/
│   └── DiseasePrediction.ipynb
│
├── screenshots/
│
├── README.md
├── requirements.txt
├── train.py
└── .gitignore
```

---

## Results

The Random Forest Classifier achieved an accuracy of **98.54%**, with excellent precision, recall, and F1-score, making it the best-performing model for this dataset.
