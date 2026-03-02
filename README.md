# Task 2: Credit Risk Prediction

## Overview
This project focuses on predicting loan approval (credit risk) using **Logistic Regression**.  
The main goal is to explore the dataset, preprocess it, train a predictive model, and evaluate its performance.

---

## Dataset
The dataset (`loan_data.csv`) contains customer information and loan approval status.  
It includes both numerical and categorical features relevant to predicting loan approval.

**Key features include:**
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Gender, Married, Education, Self_Employed, Property_Area (categorical features)

**Target variable:**  
- `loan_approved` (Yes / No)

---

## Steps in this Project
1. Load the dataset using **Pandas**.
2. Handle missing values (fill with mode for categorical and median/mean for numerical features).
3. Convert categorical variables using **one-hot encoding**.
4. Split data into **training** and **testing** sets.
5. Scale numerical features using **StandardScaler**.
6. Train **Logistic Regression** model on the training set.
7. Evaluate the model using:
   - **Accuracy**
   - **Confusion Matrix**
   - **Classification Report**
8. Draw insights and conclusions from model predictions.

---

## Tools & Libraries
- **Python**
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning, preprocessing, and evaluation

---

## How to Run
1. Clone the repository:

```bash
git clone https://github.com/saadwarraich888/Task-2-Credit-Risk-Prediction.git