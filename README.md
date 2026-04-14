# 🔋 EV Battery Cell Quality Prediction using Machine Learning & Deep Learning

## 📌 Project Overview

This project focuses on predicting the **quality of lithium-ion battery cells (Pass/Fail)** using machine learning and deep learning techniques. It simulates a real-world **EV battery manufacturing quality control system**.

The goal is to build models that can identify defective battery cells based on manufacturing parameters and electrochemical measurements.

---

## 🚀 Objectives

- Predict battery cell quality (**Pass / Fail**)
- Compare performance of:
  - Logistic Regression (baseline)
  - Neural Network (advanced)
- Perform data analysis and feature interpretation
- Deploy the model as a web application

---

## 📊 Dataset Information

- **Total Samples:** 500  
- **Features:** 20+  
- **Target Variable:** `Cell_Quality` (Pass / Fail)  
- **Domain:** EV Battery Manufacturing  

### Key Features:
- Moisture Content (ppm)
- Internal Resistance (mOhm)
- Capacity Retention (%)
- Coulombic Efficiency (%)
- Self Discharge (%/month)
- Energy Density (Wh/kg)

---

## 🧠 Machine Learning Workflow

1. Data Loading  
2. Data Cleaning & Preprocessing  
3. Exploratory Data Analysis (EDA)  
4. Feature Selection  
5. Z-score Normalization  
6. Model Training:
   - Logistic Regression  
   - Neural Network  
7. Model Evaluation  
8. Model Deployment  

---

## ⚙️ Technologies Used

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- TensorFlow / Keras  
- Streamlit (for deployment)

---

## 📈 Model Performance

| Model | Accuracy | AUC Score |
|------|---------|----------|
| Logistic Regression | 93% | 0.93 |
| Neural Network | **94%** | **0.94** |

### Confusion Matrix (Neural Network)
[[56 4]
[ 2 38]]


✔ High accuracy with minimal prediction errors  
✔ Neural network performs slightly better due to non-linear learning  

---

## 🔍 Key Insights

- High **Moisture Content** → Increases failure rate  
- High **Internal Resistance** → Poor battery performance  
- High **Capacity Retention** → Better quality  
- High **Coulombic Efficiency** → Stable battery  

👉 These insights align with real-world battery behavior

---

## 📊 Visualizations

- Correlation Heatmap  
- Feature Distributions  
- Model Accuracy Graph  
- Confusion Matrix  
