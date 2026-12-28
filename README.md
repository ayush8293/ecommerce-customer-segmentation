E-Commerce RFM & Cohort Retention Analyzer (ecommerce-rfm-cohort-analysis)

An end-to-end customer analytics project built in Python, Pandas, NumPy, Matplotlib, and Seaborn (JupyterLab) that cleans messy e-commerce transaction data, segments ~4,500 customers into actionable RFM tiers, and tracks repeat purchasing with a 12-month cohort retention heatmap.

Project Overview

Online stores generate huge volumes of messy transaction logs, but raw order rows don't tell a business who its most valuable customers are or when buyers stop returning. This project builds a complete, reproducible pipeline that:

Generates and audits 56,200+ messy synthetic e-commerce transactions (raw_ecommerce_transactions.csv) with missing values, duplicate rows, negative cancelled orders, and price outliers.

Cleans, imputes, filters outliers, and optimizes DataFrame memory usage using data-type downcasting.

Scores and segments ~4,500 unique customers into 6 RFM tiers (Champions, Loyal Customers, New / Promising, At Risk (High Value), Churned / Hibernating, and Need Attention) using vectorized NumPy (np.select) instead of slow row-by-row loops.

Builds a 12-month cohort retention matrix (pivot_table) tracking repeat-purchase percentages from Month 0 through Month 11.

Exports a high-resolution 300-DPI dashboard and a filtered win-back target list (at_risk_high_value_customers.csv) for CRM/marketing teams.

Repository Structure

ecommerce-rfm-cohort-analysis/
├── rfm_cohort_analysis.ipynb          # Complete step-by-step JupyterLab notebook
├── raw_ecommerce_transactions.csv     # Raw synthetic dataset (56,200+ messy rows)
├── customer_rfm_segments_full.csv     # Master customer table (~4,500 rows with RFM scores & segment)
├── at_risk_high_value_customers.csv   # Actionable win-back list sorted by total spend
├── rfm_cohort_dashboard.png           # 300-DPI revenue bar chart + cohort retention heatmap
└── README.md                          # Project documentation


(Note: Rename p.ipynb to rfm_cohort_analysis.ipynb before uploading to GitHub.)


Key Technical Highlights

Data Cleaning & Imputation (Pandas): Removed exact duplicate rows and cancelled orders (invoices prefixed with 'C' or quantity <= 0), imputed missing unit_price values using category-level medians (.groupby('category')['unit_price'].transform('median')), and capped extreme price typos at the 99th percentile per category.

Memory Optimization: Parsed string timestamps with pd.to_datetime, converted product categories to category dtype, and downcast numeric columns with pd.to_numeric(..., downcast=...).

Vectorized Segmentation (NumPy): Replaced row-level .apply() iteration with np.select over contiguous NumPy arrays (.to_numpy()), benchmarked directly against .apply() using time.perf_counter().

Cohort Analysis: Computed acquisition month (cohort_month) with .groupby('customer_id')['order_month'].transform('min'), derived elapsed cohort_index (0–11), and normalized counts against Month 0 cohort sizes to compute retention percentages.

Customer Segments Defined

Segment

Score Rule

Recommended Action

Champions

R >= 4, F >= 4, M >= 4

VIP rewards & early access (avoid unnecessary heavy discounts)

Loyal Customers

R >= 3, F >= 3

Upsell higher-value items and referral programs

New / Promising

R >= 4, F <= 2

Onboarding emails and second-order incentives

At Risk (High Value)

R == 2, F >= 3

High-priority personalized win-back campaigns (exported to CSV)

Churned / Hibernating

R <= 2, F <= 2

Low-cost automated re-engagement emails

Need Attention

Remaining combinations

Targeted product recommendations based on past categories

How to Run Locally

Clone the repository:

git clone https://github.com/ayush8293/ecommerce-rfm-cohort-analysis.git
cd ecommerce-rfm-cohort-analysis


Install required libraries:

pip install numpy pandas matplotlib seaborn jupyterlab


Launch JupyterLab and run the notebook:

jupyter lab


Open rfm_cohort_analysis.ipynb and run all cells (Run → Run All Cells).

Author

Ayush Singh — GitHub
