#  Titanic Survival Prediction – Machine Learning

## 📌 Project Overview

This project is part of my Week 3 Machine Learning Internship Task. It uses the Titanic dataset to predict passenger survival using two classification algorithms:

- Logistic Regression
- Random Forest Classifier

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Handle missing values and encode categorical features.
- Train two machine learning models.
- Evaluate and compare model performance.

## 📊 Dataset

**Source:** [Kaggle Titanic Dataset](https://www.kaggle.com/competitions/titanic/data)

**Target variable:** `Survived`
- 0 – Did not survive
- 1 – Survived

**Features:** Pclass, Sex, Age, SibSp, Parch, Fare and Embarked.

## 📈 Visualizations

The notebook includes:
1. Passenger survival distribution.
2. Passenger age distribution.
3. Survival rate by gender.
4. Survival rate by passenger class.
5. Model performance comparison.
6. Confusion matrices.

## ⚙️ Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## 🤖 Model Evaluation

Both models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The model with the higher F1-score is considered better, using accuracy as a tie-breaker.

## 🚀 How to Run

1. Clone or download this repository.
2. Download `train.csv` from Kaggle.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Upload `train.csv`.
5. Run all cells to generate charts and model results.

## 🎓 Learning Outcomes

Learned data preprocessing, visualization, classification, model training, evaluation and comparison.
