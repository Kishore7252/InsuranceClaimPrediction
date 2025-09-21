# PRCP-1010: Insurance Claim Prediction Capstone Project

## 📌 Project Overview
This project focuses on predicting the likelihood of **insurance claim payments** using machine learning models.  
The dataset consists of anonymized features (due to privacy concerns), and the goal is to help the **insurance marketing team** identify which customers are more likely to purchase the product.

The main objectives are:
1. **Build predictive models** to classify customers.  
2. **Provide insights and suggestions** to the insurance marketing team for better targeting.  

---

## 📊 Dataset Information
- **Source:** [Insurance Claim Prediction Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1010-InsClaimPred.zip)  
- **Rows:** 595,212  
- **Features:** 59 anonymized input features  
- **Target Variable:** Claim Payment (binary classification: `1` → Claim, `0` → No Claim)  
- **Domain:** Finance / Insurance  

> ⚠️ Note: Feature names are not provided due to privacy. Hence, **EDA is skipped** and the focus is on **feature engineering and modeling**.

---

## 🧾 Tasks Completed
### Task 1 – Predictive Modeling
- Data preprocessing (handling missing values, scaling, encoding if needed).  
- Model building and evaluation:  
  - Logistic Regression  
  - Decision Tree  
  - Random Forest  
  - Gradient Boosting (XGBoost / LightGBM)  
- Performance metrics: Accuracy, Precision, Recall, F1-score, ROC-AUC.  
- Final model selection for production deployment.  

### Task 2 – Business Suggestions
- Identify high-risk vs low-risk customers.  
- Help marketing team focus on segments with higher claim likelihood.  
- Reduce unnecessary costs in targeting unqualified customers.  

---

## 📈 Model Comparison Report
| Model               | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|----------------------|----------|-----------|--------|----------|---------|
| Logistic Regression  | xx%      | xx%       | xx%    | xx%      | xx%     |
| Decision Tree        | xx%      | xx%       | xx%    | xx%      | xx%     |
| Random Forest        | xx%      | xx%       | xx%    | xx%      | xx%     |
| XGBoost / LightGBM   | xx%      | xx%       | xx%    | xx%      | xx%     |

*(Fill in actual numbers after model evaluation.)*

---

## 🚀 Challenges & Solutions
- **Anonymized Features:** Lack of feature names prevented deep domain EDA → Focused on **pure ML modeling**.  
- **Large Dataset (595K+ rows):** Required **efficient memory handling** and **batch processing**.  
- **Imbalanced Target Variable:** Applied **SMOTE / Class weights** to balance classes.  
- **Overfitting Risk:** Used **cross-validation** and **regularization techniques**.  

---

## 📂 Project Structure
