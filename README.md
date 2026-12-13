# Datheon_Data_Analytics_-_Power_BI_Internship

Projects completed by **Rabia Maqsood** for the Datheon Data Analytics & Power BI Internship. Each task has its own folder with a detailed README.

## Projects

| Task | Project | Tools | Status |
|------|---------|-------|--------|
| 1 | [Exploratory Data Analysis on Superstore Retail Sales](Task-1_Exploratory_Data_Analysis_EDA_on_Superstore_Retail_Sales) | Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook | Completed |
| 2 | [Interactive Power BI Executive Sales & Profit Dashboard](Task_2_Interactive_Power_BI_Executive_Sales_and_Profit%20_Dashboard) | Power BI, DAX, Power Query | Completed |
| 3 | [Customer Cohort & Churn Analytics](Task_3_Customer_Cohort_and_Churn%20_Analytics) | Python, Pandas, Lifelines, Statsmodels, Scikit-learn, Power BI, DAX | Completed |
| 4 | [Corporate Financial & Margin Performance Dashboard](Task_4_Corporate_Financial_and_Margin_Performance_Dashboard) | Power BI, DAX, Power Query | Completed |

---

## Task 1: Exploratory Data Analysis on Superstore Retail Sales

Cleaned the Superstore sales data (the raw CSV had three sheets stacked in one file) and analysed customers, seasonality, categories and discounts, ending with 5 executive takeaways.

**Main findings**
- Discounts above 20% lose money: margin is 29.5% with no discount and negative in every band above 20%.
- Furniture is about 32% of sales but only about 6% of profit, mainly because of Tables and Bookcases.
- September, November and December give about 43% of a typical year's sales.

[View Task 1 details, charts and notebook](Task-1_Exploratory_Data_Analysis_EDA_on_Superstore_Retail_Sales)

---

## Task 2: Interactive Power BI Executive Sales & Profit Dashboard

A three-page interactive Power BI dashboard (Executive Overview, Product Profitability, Customer Insights) built on a star schema with Fact Orders, Dim Customer, Dim Product and Dim Date, cleaned in Power Query and driven by DAX measures.

**Main points**
- KPI cards, date, region and segment slicers, monthly trend, regional treemap, state map and a profitability matrix.
- 2.30M in sales and 286K in profit (12.5% margin) across 5,009 orders and 793 customers.
- Margin turns negative above a 20% discount, and Tables, Bookcases and Supplies are the loss-making sub-categories.

[View Task 2 details, screenshots, PDF and Power BI file](Task_2_Interactive_Power_BI_Executive_Sales_and_Profit%20_Dashboard)

---

## Task 3: Customer Cohort & Churn Analytics

Analysed telecom customer retention, cohort behaviour and churn drivers across 7,043 customers using survival analysis and logistic regression (AUC = 0.84) in Python alongside an interactive Power BI dashboard.

**Main findings**
- Overall churn rate is 26.5% (1,869 customers), costing \$139,131 per month (30.5% of monthly revenue), with 47.4% churn in the first year of tenure holding 55% of all churners.
- Month-to-month contracts churn at 42.7% vs. 11.3% (one-year) and 2.8% (two-year); the highest-risk segment (fiber optic, no tech support, month-to-month) hits 58% churn and accounts for ~63% of lost monthly revenue.
- Electronic check users churn at 45.3% (vs. 15%–19% for other methods); controlling for all factors, two-year contracts cut churn odds by 75% (OR 0.25) while fiber optic nearly doubles them (OR 1.97).

[View Task 3 details, notebooks, charts and Power BI dashboard](Task_3_Customer_Cohort_and_Churn%20_Analytics)

---

## Task 4: Corporate Financial & Margin Performance Dashboard

An executive Power BI dashboard tracking 2014 corporate financial performance, budget variance, discount impact and product/regional profitability using Power Query and DAX.

**Main insights (2014)**
- Net Sales reached \$92.3M (5.9% above budget) with \$13.0M in Gross Profit (14.1% margin), while Germany trailed budget by 15.9%.
- Gross margin drops from 21.4% with no discount to 9.6% in the High discount band.
- Enterprise segment runs a negative gross margin (-2.7%), and Paseo is the largest cost centre with \$23.4M in COGS.

[View Task 4 details, dashboard files and screenshots](Task_4_Corporate_Financial_and_Margin_Performance_Dashboard)

---

## Repository Structure

```text
Datheon_Data_Analytics_-_Power_BI_Internship/
├── README.md
├── requirements.txt
├── Task-1_Exploratory_Data_Analysis_EDA_on_Superstore_Retail_Sales/
│   ├── README.md
│   ├── (Jupyter notebook)
│   ├── Executive_Takeaways.md
│   ├── Charts/
│   └── Data Set/
├── Task_2_Interactive_Power_BI_Executive_Sales_and_Profit_Dashboard/
│   ├── README.md
│   ├── DAX_Measures.txt
│   ├── Executive_Sale_and_Profit_Dashboard.pbix
│   ├── Executive_Sale_and_Profit_Dashboard.pdf
│   ├── Dataset/
│   │   └── superstore_sales.csv
│   └── Screenshorts/
│       ├── Page_01_Executive_Sales_and_Profit_Dashboard_Overview.png
│       ├── Page_02_Product_Profitability.png
│       └── Page_03_Customer_Insights.png
├── Task_3_Customer_Cohort_and_Churn_Analytics/
│   ├── README.md
│   ├── requirements.txt
│   ├── DAX_Measures.txt
│   ├── Dataset/
│   │   └── telco_customer_churn.csv
│   ├── Clean Dataset/
│   │   └── Clean_telco_customer_churn.csv
│   ├── Notebook/
│   │   └── Task_3_Customer_Cohort_and_Churn__Analytics.ipynb
│   ├── Graphs/
│   │   ├── 01_heatmap_tenure_contract.png
│   │   ├── 02_heatmap_internet_techsupport.png
│   │   ├── 03_heatmap_payment_contract.png
│   │   ├── 04_retention_by_contract.png
│   │   ├── 05_retention_by_internet.png
│   │   ├── 06_retention_by_payment.png
│   │   └── 07_churn_drivers_odds_ratio.png
│   ├── Dashboard/
│   │   ├── Customer Cohort & Churn Analytics.pbix
│   │   └── Customer Cohort & Churn Analytics.pdf
│   ├── Report/
│   │   └── Telco_Churn_Analysis_Report.pdf
│   └── Screenshot/
│       └── Customer_Churn_and_Cohort_Analysis_Dashboard.png
└── Task_4_Corporate_Financial_and_Margin_Performance_Dashboard/
    ├── README.md
    ├── DAX_Measures.md
    ├── Dashboard/
    │   ├── Corporate Financial & Margin Performance Dashboard.pbix
    │   └── Corporate Financial & Margin Performance Dashboard.pdf
    ├── Dataset/
    │   └── financial_sample.xlsx
    └── Screenshot/
        └── Corporate_Financial_and_Margin_Performance_Dashboard.png
```

## Author
**Rabia Maqsood** · [GitHub](https://github.com)
