# Apple-Ecosystem-Customer-Retention-Dashboard
Interactive Power BI dashboard analyzing Apple ecosystem loyalty, customer retention, and churn using Python and DAX.

# Apple Ecosystem Customer Retention Dashboard

An end-to-end Data Analytics Capstone Project focused on understanding customer loyalty, ecosystem engagement, and churn behavior within Apple's ecosystem.

This project demonstrates the complete analytics workflow:

- Data Cleaning using Python
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Modeling
- DAX Measures
- Interactive Power BI Dashboard
- Business Insights & Recommendations

---

# Dashboard Preview

(Add screenshots here)

Executive Overview

Churn Deep Dive

Ecosystem Engagement

Customer Segments

---

# Project Objective

Apple's biggest competitive advantage is its ecosystem.

This project analyzes how customer behavior, device ownership, iCloud subscriptions, Apple services, satisfaction, spending habits, and ecosystem engagement influence customer retention.

The goal is to identify:

- Customers likely to churn
- Key retention drivers
- Customer segments with highest churn risk
- Business opportunities to improve loyalty

---

# Business Problem

Traditional reports show hardware sales but don't explain:

- Why customers remain loyal
- Which users are likely to leave
- Which services increase ecosystem stickiness
- What factors reduce churn

This dashboard converts raw customer data into actionable business insights.

---

# Dataset

Synthetic dataset of Apple customers

Records:
100,000 Customers

Columns:
34 Features

Includes:

- Customer Demographics
- Device Ownership
- Apple Services Usage
- Apple One Subscription
- iCloud Tier
- Satisfaction Score
- Monthly Spend
- Lifetime Value
- Support Tickets
- Region
- Country
- Customer Status

Raw dataset intentionally contained:

- Missing Values
- Duplicate Records
- Inconsistent Categories
- Mixed Date Formats
- Currency Formatting
- Outliers
- Incorrect Boolean Values

---

# Data Cleaning

Performed entirely in Python using Pandas.

Cleaning steps included:

✔ Removed duplicate customers

✔ Standardized categorical values

✔ Parsed multiple date formats

✔ Converted currency columns

✔ Normalized boolean values

✔ Fixed country and region inconsistencies

✔ Handled missing values

✔ Removed impossible outliers

✔ Created analytical features

Output:
Clean dataset imported into Power BI.

---

# Tools & Technologies

Python

Pandas

NumPy

Jupyter Notebook

Power BI Desktop

Power Query

DAX

CSV

Git

GitHub

---

# Dashboard Pages

## 1 Executive Overview

KPIs

- Total Customers
- Retention Rate
- Churn Rate
- Average Devices
- Average Lifetime Value
- Apple One Adoption
- Satisfaction Score

Visuals

- Customer Status
- Regional Churn
- Interactive Filters

---

## 2 Churn Deep Dive

Analysis of:

- Device Ownership
- Ecosystem Tenure
- Satisfaction
- Support Tickets
- Lock-in Tier

---

## 3 Ecosystem Engagement

Analysis of:

- iCloud Storage
- Apple Services
- Device Ownership
- iMessage Usage
- AirDrop Usage
- Family Sharing
- Apple Watch
- Mac Ownership

---

## 4 Customer Segments

Analysis of:

- Country
- Income
- Age
- Switching Reasons
- Customer Distribution

---

# Key Insights

## Overall Retention Rate

84.53%

---

## Churn Rate

15.47%

---

## Average Devices Owned

3.06

---

## Average Customer Lifetime Value

$3.93K

---

## Major Findings

Customers owning 4+ Apple devices have significantly higher retention.

Premium iCloud users churn less than Free Tier users.

Higher ecosystem engagement leads to stronger customer loyalty.

Support tickets are an early indicator of churn.

Device pricing remains the biggest switching reason.

---

# Business Recommendations

• Offer device bundle promotions for single-device users.

• Provide free premium iCloud trials.

• Build retention campaigns for customers with multiple support tickets.

• Increase Apple One adoption.

• Encourage cross-device ownership to strengthen ecosystem lock-in.

---

# Repository Structure

```
Apple-Ecosystem-Customer-Retention-Dashboard/

│

├── Dataset/

│ ├── Apple Ecosystem Loyalty.csv

│ └── Apple_Ecosystem_Loyalty_CLEANED.csv

│

├── Notebook/

│ └── Apple_Ecosystem_Preprocessing_EDA.ipynb

│

├── Dashboard/

│ └── Apple_Ecosystem_Loyalty.pbix

│

├── Images/

│ ├── Executive Overview.png

│ ├── Churn Deep Dive.png

│ ├── Ecosystem Engagement.png

│ └── Customer Segments.png

│

├── Presentation/

│ ├── Capstone Project Proposal.docx

│ └── Presentation Script.pdf

│

├── README.md

└── LICENSE
```

---

# Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Power BI
- DAX
- Business Intelligence
- Dashboard Design
- Data Visualization
- Business Analytics
- Customer Retention Analysis
- Data Storytelling

---

# Future Improvements

- Machine Learning Churn Prediction
- Customer Segmentation using Clustering
- Power BI Service Deployment
- SQL Database Integration
- Real-time Data Refresh
- Predictive Analytics

___

# Author

**Rohan Mehta**

BCA Student

Aspiring Data Analyst

Mumbai, India

LinkedIn: (Add)

GitHub: (Add)

Email: (Optional)
