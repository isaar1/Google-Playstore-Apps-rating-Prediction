# 📱 Google Play Store Rating Prediction — ML Analysis

An end-to-end machine learning project designed to model and predict **Google Play Store app ratings** using structured metadata. This repository delivers a streamlined, insight-driven workflow aligned with modern analytics and product-intelligence standards.

---

## 🚀 Project Overview
This initiative analyzes **10,841 Play Store apps** to understand the key drivers of app ratings and build a predictive regression model. The pipeline covers data cleaning, feature engineering, model training, and insight generation.

**Student:** Mohd Isaar  
**Organization:** Unified Mentor Pvt. Ltd  
**Date:** 20th July 2025  

---

## 🔍 Key Objectives
- Identify critical metadata influencing app ratings  
- Build a clean, scalable ML workflow  
- Benchmark multiple regression models  
- Translate findings into actionable insights for developers  

---

## 🛠 Methodology Snapshot
- **Dataset:** Kaggle (13 metadata features)  
- **Processing:** Imputation, encoding, scaling, 80/20 split  
- **Models Tested:**  
  - Linear Regression  
  - Random Forest  
  - K-Nearest Neighbors  
  - Gradient Boosting  
- **Metrics:** MAE, RMSE, R²  

---

## 📊 Model Performance (Summary)

| Model              | MAE  | R²   |
|-------------------|------|------|
| Linear Regression  | 0.45 | 0.68 |
| Random Forest      | 0.38 | 0.75 |
| K-Neighbors        | 0.42 | 0.71 |
| Gradient Boosting  | **0.36** | **0.77** |

**Best Models:** Gradient Boosting & Random Forest  

---

## 💡 Insights Delivered
- Apps sized **10–50MB** perform optimally  
- Regular updates correlate with higher, more stable ratings  
- Review count strongly influences rating stability  
- Free apps show higher rating variance  

---

## 🏁 Conclusion
The project demonstrates strong predictive capability using ensemble models and highlights actionable levers for app developers. Future enhancements include integrating **NLP sentiment analysis**, **deep learning**, and **cross-platform datasets**.

---

## 📁 Project Structure
```
📦 Google_Play_Rating_Prediction
│
├── Dataset/
├── Notebook/
├── Documentation/
└── README.md
```

---

## ✔ Deliverable
A concise, production-aligned machine learning pipeline delivering rating predictions and strategic app-performance insights.
