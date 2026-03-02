# Customer Churn Prediction

## Overview
This project predicts customer churn using machine learning models (Logistic Regression and Random Forest). The goal is to identify customers likely to leave so that businesses can take preventive action.

## Dataset
- **Telco Customer Churn dataset** from Kaggle
- Contains customer demographics, service usage, contract type, and billing info
- Target variable: `Churn` (Yes=1, No=0)

## Workflow
1. Data Preprocessing: Missing values handled, categorical encoding, scaling
2. EDA: Churn distribution, feature importance, relationships (Monthly Charges, Tenure)
3. Model Training: Logistic Regression, Random Forest
4. Model Evaluation: Accuracy, Confusion Matrix, Recall, ROC-AUC
5. Model Improvement: Class balancing to improve recall
6. Business Insights: High-risk segments and actionable recommendations

## Results
- Final Model: Logistic Regression with class_weight='balanced'
- Accuracy: 82%
- Churn Recall: 0.60 → improved with class balancing
- ROC-AUC: 0.75

## How to Run
1. Clone the repository
2. Install requirements: `pip install -r requirements.txt`
3. Open `notebooks/Customer_Churn_Prediction.ipynb` and run all cells[Customer_Churn_Prediction_Report_Jamshaid_Aslam.pdf.pdf](https://github.com/user-attachments/files/25681621/Customer_Churn_Prediction_Report_Jamshaid_Aslam.pdf.pdf)
[Customer_Churn_Prediction_Jamshaid_Aslam.ipynb](https://github.com/user-attachments/files/25681620/Customer_Churn_Prediction_Jamshaid_Aslam.ipynb)
