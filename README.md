# 📊 Telco Customer Churn Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c8cbf)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

This project analyzes customer churn in a telecommunications company using Python and JupyterLab.

The goal is to understand **who is leaving, which customer segments have the highest churn risk, what factors are associated with churn, and what actions management can take to improve customer retention**.

This project was completed as **Week 1 of the AnalystLab_Africa Internship**.

## 🎯 Business Objectives

The analysis answers these questions:

1. What does the customer base look like?
2. Which customer segments have the highest churn?
3. Does contract type influence retention?
4. Does tenure affect customer loyalty?
5. Which services are associated with higher churn?
6. Which payment methods show higher churn?
7. What actions can management take to reduce churn?

## 📂 Dataset

**File:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

The dataset contains customer-level information covering demographics, account details, services, contracts, payment methods, charges and churn status.

### Important Variables

| Column | Description |
|---|---|
| `customerID` | Unique customer identifier |
| `gender` | Customer gender |
| `SeniorCitizen` | Senior-citizen indicator |
| `Partner` | Whether the customer has a partner |
| `Dependents` | Whether the customer has dependents |
| `tenure` | Number of months with the company |
| `PhoneService` | Phone service subscription |
| `InternetService` | Internet service type |
| `Contract` | Contract type |
| `PaymentMethod` | Payment method |
| `MonthlyCharges` | Monthly charge |
| `TotalCharges` | Total customer charges |
| `Churn` | Whether the customer left |

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- JupyterLab

## 🔍 Analysis Workflow

### 1. Data Loading

```python
import pandas as pd

df = pd.read_csv("WA_Fn-UseC_-Telco-Customer-Churn.csv")
```

### 2. Dataset Inspection

The dataset was examined using:

- `df.head()`
- `df.shape`
- `df.info()`
- `df.describe()`
- Missing-value checks
- Duplicate checks
- Category/value inspection

### 3. Data Cleaning

Key cleaning steps included:

- Checking missing values
- Checking duplicates
- Converting `TotalCharges` to numeric
- Handling missing `TotalCharges`
- Standardizing service categories
- Converting `No phone service` and `No internet service` to `No` where appropriate

### 4. Exploratory Data Analysis

Churn was analyzed across:

- Gender
- Contract type
- Internet service
- Payment method
- Customer tenure
- Monthly charges
- Total charges
- Customer segments

### 5. Visualization

The project includes an executive-style dashboard containing KPI cards and charts for:

- Customer churn distribution
- Gender distribution
- Contract distribution
- Internet service distribution
- Payment method distribution
- Tenure analysis

## 📊 Executive Dashboard

The dashboard presents key business KPIs including:

- **Total Customers**
- **Churn Rate**
- **Retention Rate**
- **Total Revenue**
- **Revenue Lost**
- **Average Tenure**
- **Average Monthly Charges**

The dashboard was designed to make the analysis understandable to both technical and non-technical stakeholders.

## 🔎 Key Insights

### 1. Customer Churn
The analysis identified customer churn as a significant business issue, with the dashboard showing a churn rate of approximately **26.5%**.

### 2. Contract Type
**Month-to-month customers** show substantially higher churn than customers on longer-term contracts.

### 3. Customer Tenure
Customers with **shorter tenure** are more likely to churn, making early-stage customer engagement important.

### 4. Payment Method
Churn varies across payment methods, suggesting that payment experience and customer behavior may contribute to retention.

### 5. Internet Service
Churn differs across internet-service categories, indicating that service type and customer experience may influence churn risk.

## 💡 Recommendations

1. **Target high-risk customers** with proactive retention campaigns.
2. **Strengthen onboarding** during the first few months of the customer lifecycle.
3. **Promote long-term contracts** using attractive incentives.
4. **Investigate high-churn services** and address service-quality issues.
5. **Improve payment experience** for customers using higher-risk payment methods.
6. **Use customer segmentation** to deliver personalized retention offers.

## 📈 Business Impact

Reducing churn can help the company:

- Increase customer lifetime value
- Protect recurring revenue
- Improve customer loyalty
- Reduce pressure to continuously acquire new customers
- Improve marketing efficiency
- Support targeted retention campaigns

## 📁 Recommended Repository Structure

```text
Telco-Customer-Churn-Analysis/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── Telco_Customer_Churn_Analysis.ipynb
│
├── reports/
│   └── Dataset_Inspection_Report.docx
│
├── visuals/
│   ├── Telco_Dashboard.png
│   └── Telco_Dashboard.pdf
│
├── README.md
└── requirements.txt
```

> If the dataset has redistribution restrictions, do not upload the raw CSV to a public repository. Instead, explain where it can be obtained.

## ⚙️ Installation & Setup

### Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Telco-Customer-Churn-Analysis.git
cd Telco-Customer-Churn-Analysis
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch JupyterLab

```bash
jupyter lab
```

Then open:

```text
notebooks/Telco_Customer_Churn_Analysis.ipynb
```

Run the notebook cells from top to bottom.

## 📦 Requirements

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

## 🖼️ Dashboard Preview

After uploading your dashboard image to the `visuals` folder, add:

```markdown
![Telco Customer Churn Dashboard](visuals/Telco_Dashboard.png)
```

This will display the dashboard directly on your GitHub repository page.

## 📋 Dataset Inspection Summary

| Area | Result |
|---|---|
| Dataset | Telco Customer Churn |
| Analysis Environment | Python / JupyterLab |
| Main Analysis Library | Pandas |
| Visualization | Matplotlib / Seaborn |
| Target Variable | `Churn` |
| Business Problem | Customer retention |
| Major Risk Segment | Month-to-month customers |
| Important Factor | Customer tenure |
| Recommended Strategy | Targeted retention + long-term contracts |

## 🚀 Future Improvements

Future versions could include:

- Churn prediction using Machine Learning
- Customer segmentation
- Feature-importance analysis
- Logistic Regression
- Random Forest
- XGBoost
- Customer Lifetime Value analysis
- Interactive Power BI dashboard
- Automated churn-risk scoring

## 👨‍💻 Author

**Oyi﻿oha Benedict**

**Data Analyst | Python | Excel | Power BI**

### Internship

**Week 1 — AnalystLab_Africa Internship**

## 📜 Acknowledgement

This project was completed for practical data-analysis experience, portfolio development and learning during the **AnalystLab_Africa Internship**.

## ⭐ Project Focus

**Data Cleaning → Exploratory Data Analysis → Visualization → Business Insights → Recommendations**

## 🏷️ Tags

`#DataAnalytics` `#Python` `#Pandas` `#JupyterLab` `#DataVisualization` `#CustomerChurn` `#BusinessIntelligence` `#AnalystLabAfrica`
