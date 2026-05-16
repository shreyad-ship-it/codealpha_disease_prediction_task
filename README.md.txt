# Disease Prediction Using Machine Learning

## 📌 Project Overview
This project predicts the possibility of diseases using Machine Learning algorithms based on patient medical data. The project uses two medical datasets: Heart Disease Dataset and Diabetes Dataset. Different classification models are trained and evaluated to predict disease occurrence.

The aim is to compare machine learning models and analyze their performance in disease prediction.

---

## 🎯 Objective
To build machine learning models capable of predicting diseases from structured medical datasets and evaluate their accuracy.

---

## 🩺 Diseases Included
1. Heart Disease Prediction
2. Diabetes Prediction

---

## 📂 Datasets Used

### 1. Heart Disease Dataset
Features include:
- Age
- Sex
- Chest Pain Type
- Blood Pressure
- Cholesterol
- Maximum Heart Rate
- Exercise Induced Angina
- Other medical parameters

Target:
- 0 → No Heart Disease
- 1 → Heart Disease

Dataset file:
`heart.csv`

---

### 2. Diabetes Dataset
Features include:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

Target:
- 0 → No Diabetes
- 1 → Diabetes

Dataset file:
`diabetes.csv`

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## 🤖 Machine Learning Algorithms Used

### Logistic Regression
Used for binary classification problems.

### Random Forest Classifier
Used for improving prediction accuracy through ensemble learning.

---

## ⚙ Project Workflow

1. Import dataset
2. Data preprocessing
3. Exploratory Data Analysis
4. Feature selection
5. Data splitting (Training & Testing)
6. Feature scaling
7. Model training
8. Prediction
9. Model evaluation
10. Performance comparison

---

## 📊 Evaluation Metrics

The models are evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix
- Feature Importance

---

## 📈 Results

The trained models successfully predicted diseases using patient medical information. Random Forest generally achieved better prediction performance compared to Logistic Regression.

---

## 📁 Project Structure

```plaintext
Multiple-Disease-Prediction-ML/
│
├── datasets/
│   ├── heart.csv
│   └── diabetes.csv
│
├── notebooks/
│   ├── Heart_Disease_Prediction.ipynb
│   └── Diabetes_Prediction.ipynb
│
├── screenshots/
│   ├── heart_results.png
│   ├── diabetes_results.png
│   └── confusion_matrix.png
│
├── README.md
│
└── requirements.txt
```

---

## ▶ How to Run the Project

### Step 1:
Download datasets:
- Heart Disease Dataset
- Diabetes Dataset

### Step 2:
Open Google Colab

### Step 3:
Upload dataset files

### Step 4:
Run all cells

### Step 5:
View prediction results and evaluation metrics

---

## Future Improvements

Possible improvements:

- Add Breast Cancer prediction
- Deploy using Streamlit
- Improve accuracy using XGBoost
- Create web application interface

---

## Author

Project developed as part of Machine Learning Internship Task.

Topic:
**Multiple Disease Prediction Using Machine Learning**
