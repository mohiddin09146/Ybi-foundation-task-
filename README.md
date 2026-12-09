# Bank Customer Churn & Risk Prediction

## Project Overview
An end-to-end data analytics and machine learning project analyzing 10,000+ bank customer records to identify key drivers of account closure, predict high-risk customers, and visualize retention metrics in Power BI.

## Tech Stack
- **SQL:** Exploratory querying, churn rate segmentation by geography, product count, and active status.
- **Python (Pandas, NumPy, Scikit-Learn):** Data preprocessing, feature engineering, Logistic Regression, and Random Forest classification (~86% accuracy).
- **Power BI:** Interactive dashboard tracking Churn Rate, Revenue/Balance at Risk, and High-Risk Customer Segments.

## Key Insights
- **Age & Activity:** Older customers (45–60) and inactive members have significantly higher churn rates.
- **Geography:** Customers in Germany show nearly double the churn rate compared to France and Spain.
- **Product Count:** Customers holding 3 or 4 bank products exhibit severe attrition compared to those with 2 products.

## Repository Structure
- `Churn_Modelling.csv` — Raw dataset (10,000 records)
- `sql_analysis.sql` — SQL queries for customer segmentation & KPI extraction
- `churn_model.py` — ML pipeline & risk scoring script
- `powerbi_churn_predictions.csv` — Scored dataset powering the Power BI dashboard
