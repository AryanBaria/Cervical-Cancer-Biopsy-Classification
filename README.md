# Cervical Cancer Biopsy Prediction — Machine Learning Project

## 👥 Contributers
Dilraj Deogan, Aryan Baria, Fatima Seddieg, Ward Alatief.

## 🧠 Description
This project builds supervised machine learning models to predict **cervical cancer biopsy outcomes** (negative vs. positive) using the *Cervical Cancer Risk Factors* dataset.  
The analysis includes data preprocessing, exploratory data analysis (EDA), class imbalance handling, model training, hyperparameter tuning, and evaluation.

## 📌 Project Overview
- **Goal:** Predict whether a patient’s biopsy result is positive for cervical cancer based on demographic, behavioural, and clinical features.
- **Task Type:** Binary classification (0 = Negative, 1 = Positive)
- **Dataset:** Kaggle Cervical Cancer Risk Factors dataset: https://www.kaggle.com/datasets/loveall/cervical-cancer-risk-classification/data 
- **Language:** Python

## 📊 Methods & Models
The workflow includes:
- Missing value handling and median imputation  
- Exploratory Data Analysis (EDA): missingness, correlations, imbalance  
- Stratified train–test split  
- Class imbalance handling:
  - `class_weight='balanced'`
  - `scale_pos_weight` in XGBoost
  - SMOTE oversampling (experimental)
- Model training:
  - **XGBoost**
  - **Support Vector Machine (SVM, RBF kernel)**
  - **Decision Tree**
- Hyperparameter tuning using **GridSearchCV**
- Evaluation using:
  - Accuracy  
  - Precision  
  - AUC  
  - Confusion matrices (raw + normalized)
  - ROC curves
  - Classification reports

## 🏆 Key Findings
- Tuned **XGBoost** achieved the strongest AUC performance and stable precision–recall.
- All tuned models produced **only 2 false negatives**, an important property for medical screening.
- SMOTE improved recall slightly but reduced model stability.

## 📁 Repository Structure
- **notebooks/** → Jupyter notebook containing full analysis  
- **data/** → Dataset (not included in repo)  
- **requirements.txt** → Python dependencies  
- **README.md** → Project overview

## ▶️ How to Run the Project
### **1. Install Dependencies**
Ensure you have Python 3.8+ installed:

pip install -r requirements.txt

### **2. Download the Dataset**
Download the Dataset from https://www.kaggle.com/datasets/loveall/cervical-cancer-risk-classification/data
Place inside the directory:

`data/raw/risk_factors_cervical_cancer.csv`

Folder structure should look like the following:

`data/`  
`    raw/`  
`        risk_factors_cervical_cancer.csv`  
`notebooks/`  
`    01_eda.ipynb`  
`requirements.txt`  
`README.md`

### **3. Run the Notebook**
Start Jupyter Notebook, open `notebooks/01_eda.ipynb` and run all cells to reproduce preprocessing, EDA, class imbalance handling, model training, tuning, and full evaluation.


