# Indian E-Commerce Transaction Analysis (EDA Capstone)

## Project Overview

This project focuses on **Exploratory Data Analysis (EDA) of Indian E-Commerce Transactions** containing approximately 2 million transaction records from 2022 to 2024.

The objective is to analyze business performance, customer purchasing behavior, payment preferences, product returns, delivery performance, regional sales, and seasonal trends. The project uses Python-based data analysis and statistical techniques to extract meaningful insights and provide data-driven business recommendations.

## Dataset Information

- **Dataset:** Indian E-Commerce Transactions
- **Time Period:** 2022–2024
- **Raw Records:** 2,030,000
- **Cleaned Records:** 2,000,000
- **Columns:** 30 raw columns (33 columns in the cleaned export)
- **Product Categories:** 8

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook / Google Colab

## Project Workflow

### 1. Data Cleaning and Preprocessing
- Removed 30,000 duplicate records.
- Handled missing values in important columns.
- Standardized date formats and categorical values.
- Handled invalid discounts and incorrect product prices.
- Identified and flagged data quality issues.
- Performed validation checks before exporting cleaned data.

### 2. Exploratory Data Analysis

The project covers eight major analytical areas:

| Section | Analysis |
|---|---|
| A | Return Analysis |
| B | Delivery Performance |
| C | Payment Mode Analysis |
| D | Regional Performance |
| E | Product Category Performance |
| F | Customer Segmentation & Lifetime Value |
| G | Time Series & Seasonality |
| H | Outliers & Data Anomalies |

### 3. Statistical Analysis
- Descriptive statistics
- Correlation analysis
- Chi-square hypothesis testing
- GroupBy and aggregation
- Cross-tabulation
- Trend and comparative analysis

## Key Business Insights

1. **Return Analysis:** Overall return rate is 15.03%. Electronics has the highest category return rate at 15.15%.

2. **Delivery Performance:** Delivery duration and on-time delivery metrics require further validation due to date inconsistencies.

3. **Payment Analysis:** COD leads known payment modes with 16.71%, while UPI accounts for 16.68%.

4. **Regional Analysis:** Maharashtra contributes approximately ₹184.95 crore in gross transaction value. Maharashtra and Delhi together account for 27.04% of regional revenue.

5. **Category Analysis:** Clothing leads category revenue contribution at 12.54%, while revenue is distributed relatively evenly across all eight categories.

6. **Customer Segmentation:** Basic, Standard, and Premium customers show relatively similar average order values.

7. **Seasonality:** Annual gross transaction value remains broadly stable across 2022, 2023, and 2024.

8. **Data Anomalies:** Identified 10,003 records with negative shipping costs, requiring further investigation.

## Business Recommendations

- Conduct a controlled COD-to-UPI migration pilot to evaluate potential payment handling cost savings.
- Investigate negative GST and shipping cost records.
- Improve delivery data quality and validate date conversions.
- Analyze product return reasons to identify improvement opportunities.
- Explore targeted marketing opportunities in lower-volume states.
- Monitor customer retention and repeat purchasing behavior.

## Project Reports

This repository includes the following project documentation:

- `01_data_cleaning_report.pdf` – Data cleaning process, validation, and data quality findings.
- `02_eda_report.pdf` – Detailed exploratory analysis and business insights.
- `03_executive_summary.pdf` – Management summary and business recommendations.
- `capstone_eda_detailed_observations.ipynb` – Detailed Python analysis notebook.

## Conclusion

This project demonstrates how Python and Exploratory Data Analysis can transform large e-commerce datasets into meaningful business insights. By analyzing 2 million transactions, the project identifies patterns in customer behavior, payment preferences, product returns, regional performance, and operational data quality.

The findings provide actionable recommendations to support business decision-making and improve operational efficiency.

---

**Project Type:** Data Analytics | Exploratory Data Analysis (EDA)  
**Domain:** Indian E-Commerce  
**Tools:** Python, Pandas, NumPy, Matplotlib, SciPy
