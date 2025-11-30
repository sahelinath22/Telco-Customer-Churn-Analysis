
# 📘 TELCO Customer Churn Analysis — Exploratory Data Analysis (EDA)

This repository contains a complete exploratory data analysis (EDA) on Telco Customer Churn, performed using Python, Pandas, Matplotlib, Seaborn, and Jupyter Notebook. The goal of this project is to understand the key factors contributing to customer churn and reveal actionable business insights using data visualization, statistical patterns, and feature-level churn behavior.

📂 **Project Structure**

 ├── Telco Customer Churn Analysis.ipynb # Jupyter Notebook containing full EDA ├── Telco Customer Churn Data.csv # Raw dataset used for analysis ├── Telco Customer Churn Analysis Summary.pdf# Executive summary of findings └── README.md # Project documentation

🎯 **Project Objective**

The objective of this project is to identify:

💠What types of customers are churning?

💠Which services or combinations of services lead to higher churn?

💠How do contract type, tenure, payment method, and demographics influence churn?

💠What actionable strategies can help reduce churn?

This analysis is intended for business decision-makers, data professionals, and stakeholders who want to understand churn behavior in the telecom industry.

🛠️ **Tools & Technologies**

✅Python 3

✅Pandas & NumPy – Data cleaning and manipulation

✅Matplotlib & Seaborn – Data visualization

✅Jupyter Notebook – Interactive analysis

✅CSV Dataset – Telco Customer Churn Data

📊 **Key Steps in the EDA**

✔️ **A) Data Cleaning**

👉🏻Handling missing values

👉🏻Standardizing categorical data

👉🏻Encoding and preprocessing customer attributes

✔️ **B) Exploratory Visualizations**

👉🏻Count plots

👉🏻Distribution plots

👉🏻Histograms

👉🏻Segmented churn bar charts

👉🏻Service-wise churn comparisons

✔️ **C) Insights Extraction**

👉🏻Identifying high-risk customer segments

👉🏻Understanding churn drivers

👉🏻Relationship between demographics, services, and billing patterns

📈 **Executive Summary of Insights (With Percentages)**

🔹 **1. Overall Churn Level**

Approximately 26%–30% of customers have churned.

Churn is strongly concentrated within certain service and contract categories.

🔹 **2. Internet Service Impact**

Fiber Optic users have the highest churn rate: 40%–45%, nearly double that of DSL users (20%–25%).

Customers with no internet service churn significantly less.

Indicates potential dissatisfaction with fiber-optic service quality or pricing.

🔹 **3. Lack of Support/Security Features**

Customers without value-added services show high churn:

Online Security, Backup, Device Protection, Tech Support → Churn: 35%–40%

Customers with these features churn far less (15%–20%).

Support services are clearly retention-boosting features.

🔹 **4. Contract Type Influence**

Contract type is one of the strongest churn predictors:

Month-to-month contract churn: 40%+

One-year or two-year contract churn: 10%–15%

Long-term contract customers are significantly more stable.

🔹 **5. Billing & Payment Method**

Customers paying via Electronic Check have the highest churn (40%+).

Customers paying through:

Credit card

Bank transfer

Mailed checks have churn rates below 20%.

Payment friction or customer profile may impact churn here.

🔹 **6. Demographics**

Senior Citizens churn at ~40%, much higher than the 20%–25% churn rate among non-seniors.

Customers without partners or dependents show higher churn rates, potentially due to stronger price sensitivity.

🧠 **Business Recommendations**

Based on the analysis:

✔️ **i) Improve Fiber Optic service experience**

Reduce price-service gap and address service reliability issues.

✔️ **ii) Bundle security & support features**

Providing Online Security, Tech Support, etc., could reduce churn by 15%–20%.

✔️ **iii) Target month-to-month customers**

Offer:

Discounts

Contract upgrade incentives

Loyalty benefits

✔️ **iv) Address Electronic Check payment issues**

Simplify payment options or migrate customers to lower-churn methods like credit/debit cards.

✔️ **v) Create retention plans for Senior Citizens**

Provide better assistance, discounts, or personalized care.

📁 **Dataset Information**

The dataset used contains detailed customer-level information such as:

Demographics (gender, senior citizen, partner, dependents)

Account information (tenure, contract type, billing method)

Service subscriptions (internet, security services, tech support)

Monthly and total charges

Churn label (Yes/No)

▶️ **How to Run the Analysis**

1. Clone the repository:

git clone https://github.com//.git

2. Install dependencies:

pip install -r requirements.txt

3. Open the notebook:

jupyter notebook "Telco Customer Churn Analysis.ipynb"

📝 **Conclusion**

This project provides a data-driven understanding of customer churn behavior in the telecom sector. Through detailed visualization and statistical patterns, it highlights the customer segments and service factors most vulnerable to churn and proposes actionable strategies to improve retention.

👩‍💻 **Author**

Saheli Nath

📧 **LinkedIn Profile:** [https://www.linkedin.com/in/saheli-nath28/]

**Email:** [nathsaheli1999@gmail.com]



