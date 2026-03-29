# 📊 Customer Churn Analysis Project

## 📌 Project Overview
This project focuses on analyzing customer churn behavior in a telecom business. The goal is to identify key factors influencing customer churn and provide data-driven recommendations to reduce churn and improve customer retention.

## 🎯 Business Problem
Customer churn is a major challenge for telecom companies. Losing customers leads to revenue loss and increased acquisition costs.

👉 **Objective:**  
- Identify patterns behind customer churn  
- Predict churn using machine learning  
- Provide actionable business strategies  

## 📂 Dataset Information
- **File Name:** `customer_churn.csv`
- **Records:** 500+ customers  
- **Features:**
  - CustomerID
  - Tenure
  - MonthlyCharges
  - TotalCharges
  - Contract
  - PaymentMethod
  - PaperlessBilling
  - SeniorCitizen
  - Churn (Target Variable)

## ⚙️ Technologies Used
- Python 🐍
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn
- SciPy

## 🛠️ Project Structure
data/
├── raw_data.csv
├── cleaned_data.csv

notebooks/
├── 1_data_cleaning.ipynb
├── 2_eda.ipynb
├── 3_analysis.ipynb

reports/
├── executive_summary.pdf
├── technical_report.pdf

presentations/
├── business_presentation.pptx

README.md


## 🔄 Project Workflow

### Phase 1: Project Planning
- Defined churn problem
- Set business objectives
- Identified success metrics

### Phase 2: Data Collection & Preparation
- Loaded dataset
- Handled missing values
- Encoded categorical variables

### Phase 3: Exploratory Data Analysis (EDA)
- Analyzed churn distribution
- Compared tenure & charges
- Created 5+ visualizations

### Phase 4: Advanced Analysis
- Logistic Regression (Prediction)
- T-Test (Hypothesis Testing)
- K-Means Clustering (Segmentation)

### Phase 5: Insights & Recommendations
- Identified high-risk customers
- Suggested retention strategies

## 📊 Key Insights
- 📉 Customers with **low tenure** are more likely to churn  
- 💸 Higher **monthly charges increase churn probability**  
- 📅 **Month-to-month contracts** have highest churn  
- 💳 **Electronic Check users churn more frequently**  

## 📈 Models Used

| Model                | Purpose                  |
|---------------------|--------------------------|
| Logistic Regression | Churn Prediction         |
| T-Test              | Statistical Validation   |
| K-Means             | Customer Segmentation    |

## 📉 Visualizations
- Churn Distribution
- Tenure vs Churn
- Monthly Charges vs Churn
- Contract Type Analysis
- Correlation Heatmap
- Customer Segmentation Plot

## 💡 Business Recommendations
1. Offer **discounts for long-term contracts**
2. Focus on **early-stage customers (low tenure)**
3. Improve **payment experience**
4. Introduce **loyalty programs**
5. Provide **personalized offers to high-risk customers**
