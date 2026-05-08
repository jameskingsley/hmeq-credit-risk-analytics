# HMEQ Credit Risk Command Center: End-to-End Analytics Pipeline

##  Project Overview
This project addresses the high-risk lending environment (20% historical default rate) of a home equity loan portfolio. By integrating automated data cleaning, statistical analysis, and interactive business intelligence, I developed a framework to identify high-risk applicants before approval.

###  Live Interactive Dashboard
**[View the Looker Studio Dashboard Here](https://datastudio.google.com/reporting/e8d3d657-e8a6-4645-9913-eb1acbb440a4)**

---

##  The Tech Stack
*   **Analysis:** Python (Pandas, NumPy, Scipy)
*   **Visualizations:** Matplotlib, Seaborn
*   **Business Intelligence:** Google Looker Studio
*   **Domain Focus:** Credit Risk Modeling (PD, LTV, DTI Analysis)

---

##  Key Insights & Methodology

### 1. Automated Data Cleaning & Engineering
*   **Missing Value Imputation:** Applied domain-logic imputation rather than simple mean/mode, specifically targeting high-null columns like `Debtinc` and `Derog`.
*   **Feature Engineering:** Calculated **Loan-to-Value (LTV)** ratios to assess collateral coverage and categorized risk levels based on behavioral thresholds.

### 2. Risk Discovery (Python Analysis)
*   **The "Smoking Gun":** Identified a near-linear correlation between delinquency and default. Applicants with ≥6 delinquent lines showed a 100% default probability.
*   **Economic Thresholds:** Validated that a **Debt-to-Income (DTI) ratio exceeding 45%** serves as a primary breaking point for repayment capacity.
*   **Occupational Risk:** Uncovered that **Sales** and **Self-Employed** segments carry nearly double the risk profile of "Professional" or "Office" roles.

### 3. The Command Center (Looker Studio)
Designed a professional "FinTech" dark-mode dashboard to enable real-time risk monitoring:
*   **Executive Scorecards:** Instant visibility into Portfolio Default Rate and Total Volume.
*   **Risk Tree-Map:** Visualizes capital exposure vs. default probability by Job category.
*   **Behavioral Heatmap:** A matrix cross-referencing job types and delinquent history to provide instant "Approve/Decline" signals.

---

##  Strategic Recommendations
Based on the data, the following credit policies were recommended:
1.  **Hard Stops:** Automated rejection for applicants with `Delinq >= 2` or `DTI > 45%`.
2.  **Tiered Pricing:** Risk-based interest rate loading for high-volatility job segments (Sales/Self-Employed).
3.  **LTV Sweet Spot:** Incentivizing the 50-80% LTV bracket which demonstrated the highest stability.

---

##  Repository Structure
*   `notebooks/`: Exploratory Data Analysis & Cleaning scripts.
*   `data/`: Cleaned dataset (hmeq_cleaned.csv).
*   `README.md`: Project documentation.

---
**Author:** James Kingsley Philip
*Data Scientist | ML Engineer | Python Instructor*
