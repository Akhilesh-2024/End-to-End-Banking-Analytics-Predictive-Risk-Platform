# 🚀 End-to-End Banking Analytics & Predictive Risk Platform

![Banking Analytics Dashboard](./Demo.png)

An end-to-end banking analytics project combining **Python, SQL, Machine Learning, Data Visualization, and Streamlit** to analyze customer behavior, detect suspicious transactions, evaluate credit risk, and generate actionable business insights.

---

## 🎯 Project Overview

This project simulates a real-world banking analytics platform using synthetic customer, transaction, and loan data.

The platform focuses on four major business objectives:

1. **Customer Churn Prediction** — Identify customers who may become inactive.
2. **Fraud Detection** — Detect unusual and potentially fraudulent transactions.
3. **Credit Risk Analysis** — Analyze loan defaults and customer risk.
4. **Revenue Analysis** — Understand transaction and revenue distribution across customer segments.

The complete workflow follows:

**Data Generation → Data Processing → SQL Analysis → Machine Learning → Statistical Analysis → Data Visualization → Streamlit Dashboard**

---

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing |
| Scikit-learn | Machine learning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQL | Relational data analysis |
| Streamlit | Interactive web application |

---

## 🏗️ Database Architecture

The platform uses three related datasets connected through `CustomerID`.

```text
                 Customer Profiles
                       │
                   CustomerID
                    /       \
                   /         \
                  ▼           ▼
           Loan Records   Transaction History
```

## 📁 Project Structure
```text
banking-analytics-platform/
│
├── data/
│   ├── customer_profiles.csv
│   ├── transaction_history.csv
│   └── loan_records.csv
│
├── scripts/
│   ├── data_generator.py
│   ├── churn_predictor.py
│   └── dashboard_plot.py
│
├── database/
│   └── banking_queries.sql
│
├── streamlit_app.py
├── banking_powerbi_dashboard.png
└── README.md
```

## 🧠 Core Features

### 1. Data Generation

The data generation module creates a synthetic banking dataset containing:

- Customer demographic information
- Age and income
- Credit categories
- Transaction history
- Loan records
- Spending behavior
- Potential fraudulent transactions

Transaction amounts are generated using statistical distributions to simulate realistic customer spending patterns.

A small percentage of high-value transactions are also generated as potential fraud outliers.

---

### 2. Customer Churn Prediction

The machine learning pipeline analyzes customer transaction behavior to estimate churn risk.

#### Behavioral Features

- **Recency** — Days since the customer's last transaction
- **Transaction Frequency** — Number of transactions
- **Transaction Amount** — Overall spending activity
- Customer financial characteristics
- Customer demographic characteristics

A **Random Forest Classifier** is used to predict customer churn.

A synthetic oversampling strategy is also applied to improve model learning when churn cases are underrepresented.

---

### 3. Fraud Detection

Transaction data is analyzed to identify unusual spending behavior.

The fraud detection analysis uses statistical outlier detection techniques, including **Z-Score analysis**.

Transactions with unusually high values or abnormal behavior can be flagged for further investigation.

```text
Normal Transactions
        │
        ▼
Calculate Z-Score
        │
        ▼
Identify Outliers
        │
        ▼
Potential Fraud Transactions
```

## 🔄 End-to-End Workflow
```
                 ┌──────────────────────┐
                 │   Synthetic Data     │
                 │      Generation      │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Data Processing    │
                 │    & Preparation     │
                 └──────────┬───────────┘
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
       ┌────────────┐ ┌────────────┐ ┌──────────────┐
       │ SQL        │ │ Machine    │ │ Statistical  │
       │ Analytics  │ │ Learning   │ │ Analysis     │
       └─────┬──────┘ └─────┬──────┘ └──────┬───────┘
             │              │               │
             └──────────────┼───────────────┘
                            ▼
                 ┌──────────────────────┐
                 │  Business Insights   │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Executive Dashboard  │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Streamlit Application│
                 └──────────────────────┘
```

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Akhilesh-2024/End-to-End-Banking-Analytics-Predictive-Risk-Platform.git
cd banking-analytics-platform
```

### 2. Install Dependencies
```bash
pip install -r requirement.txt
```

### 3. Generate the Banking Dataset
```bash
python scripts/data_generator.py
```

### 4. Run the Churn Prediction Model
```bash
python scripts/churn_predictor.py
```

### 5. Generate the Executive Dashboard
```bash
python scripts/dashboard_plot.py
```

### 6. Launch the Streamlit Application
```bash
streamlit run app.py
```

## ⚠️ Disclaimer

This project uses synthetic data and is intended for educational, analytical, and portfolio purposes.
The fraud detection, churn prediction, and credit risk models are demonstrations and should not be used as the sole basis for real-world banking, lending, or financial decisions.
Real-world financial systems require validated datasets, regulatory compliance, security controls, model governance, fairness assessments, privacy protection, and appropriate risk management.