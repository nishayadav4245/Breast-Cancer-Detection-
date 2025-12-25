# 🩺 Breast Cancer Diagnosis Using Machine Learning

## 📌 Project Overview
Breast cancer is one of the most common and life-threatening diseases affecting women worldwide. Early and accurate diagnosis plays a crucial role in increasing survival rates.  
This project implements a **comprehensive machine learning pipeline** to classify breast tumors as **Benign** or **Malignant** using multiple advanced classification algorithms.

The system performs **data preprocessing, feature engineering, model training, evaluation, and visualization** to identify the most accurate and reliable model for breast cancer diagnosis.

---

## 🎯 Objectives
- Build an end-to-end breast cancer diagnosis system
- Compare multiple machine learning classification models
- Achieve high accuracy, precision, recall, and ROC-AUC
- Identify the best-performing model
- Provide interpretable insights using feature importance
- Visualize results using confusion matrices, ROC and PR curves

---

## 📂 Dataset (Custom Created)

- **Dataset Size:** 5,000 samples
- **Type:** Self-created and curated dataset
- **Features:** Numerical diagnostic features extracted from breast tumor characteristics
- **Target Classes:**
  - `0` → Benign
  - `1` → Malignant

### Dataset Creation Details
The dataset was independently created by collecting, cleaning, and synthesizing diagnostic features related to breast cancer.  
Special care was taken to:
- Maintain realistic medical feature distributions
- Balance benign and malignant cases
- Remove noise, duplicates, and outliers
- Ensure suitability for machine learning classification

This custom dataset improves model generalization and avoids over-reliance on publicly available benchmark datasets.


---

## ⚙️ Machine Learning Models Used
The following optimized models are implemented and compared:

1. **Logistic Regression**
2. **Support Vector Machine (SVM)**
3. **Bagged SVM**
4. **Decision Tree**
5. **Gradient Boosting**
6. **XGBoost**
7. **LightGBM**
8. **CatBoost**

---

## 🧠 Key Techniques Implemented
### 🔹 Data Preprocessing
- Handling missing and infinite values
- Duplicate removal
- Outlier clipping
- Label encoding
- Feature scaling (Standard, MinMax, Robust)

### 🔹 Feature Engineering
- Variance Thresholding
- Statistical Feature Selection (ANOVA F-test)
- Correlation filtering
- Polynomial interaction features

### 🔹 Model Evaluation
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC–AUC Curve
- Precision–Recall Curve
- Stratified Cross-Validation

---

## 📊 Visualizations
- Class distribution pie chart
- Feature distribution histograms
- Correlation heatmaps
- Box-whisker plots
- Confusion matrices for all models
- Accuracy comparison charts
- ROC and Precision-Recall curves
- Feature importance plots

---

## 🏆 Results Summary
- Multiple models achieved **≥95% accuracy**
- Ensemble models and SVM showed excellent performance
- Logistic Regression provided high accuracy with strong interpretability
- Best model selected automatically based on evaluation metrics

---

## 🛠️ Technologies Used
- **Python**
- **NumPy, Pandas**
- **Matplotlib, Seaborn**
- **Scikit-learn**
- **XGBoost**
- **LightGBM**
- **CatBoost**

---

## ▶️ How to Run the Project
1. Clone the repository
   ```bash
   git clone https://github.com/your-username/breast-cancer-diagnosis.git
