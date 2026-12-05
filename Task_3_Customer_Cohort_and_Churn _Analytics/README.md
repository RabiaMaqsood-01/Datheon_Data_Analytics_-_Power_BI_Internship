# Datheon: Data Analytics & Power BI Internship
# Task 3: Customer Cohort & Churn Analytics
An end-to-end churn analysis of 7,043 telecom customers (IBM Telco Customer Churn dataset). The project segments customers by tenure cohort, contract, payment method and service type, builds retention curves, quantifies the drivers of churn with a logistic regression, and turns the findings into retention recommendations, an interactive Power BI dashboard and a written report.

---

## Dashboard Preview

![Customer Churn & Cohort Analytics Dashboard](Screenshot/Customer_Churn_and_Cohort_Analysis_Dashboard.png)

A single-page, interactive Power BI dashboard with five KPI cards, six slicers (Internet Service, Tech Support, Contract, Senior Citizen, Gender, Add-on Services) and visuals for churn by contract, tenure cohort, payment method and tenure month. Three heatmap matrices (tenure x contract, payment x contract, internet service x tech support) and a donut chart show where churn is concentrated. Every number in the dashboard was checked against the Python analysis.

---

## Key Findings

| Finding | Result |
|---|---|
| Baseline churn rate | **26.5%** (1,869 of 7,043 customers) |
| Revenue lost to churn | **$139,131** per month, **30.5%** of monthly revenue |
| Contract type | Month-to-month **42.7%**, one-year **11.3%**, two-year **2.8%** |
| First year of tenure | **47.4%** churn; holds **55%** of all churners |
| Highest-risk segment | Fiber optic, no tech support, month-to-month: **58%** churn, about **63%** of lost monthly revenue |
| Payment method | Electronic check **45.3%** vs 15% to 19% for other methods |
| Model quality | Logistic regression AUC = **0.84** |

**Churn drivers (odds ratios, all other factors held constant):** a two-year contract lowers churn odds by 75% (0.25) and a one-year contract by about 50% (0.51), compared with month-to-month. Fiber optic roughly doubles the odds versus DSL (1.97). Electronic check (1.47), paperless billing (1.48) and senior citizen status (1.30) raise the odds, while tech support (0.68) and longer tenure lower them.

---

## Visual Results

### 1. Cohort Retention Matrix: Churn by Tenure and Contract
<p align="center">
  <img src="Graphs/01_heatmap_tenure_contract.png" alt="Churn rate by tenure cohort and contract type" width="650">
</p>

Contract type matters more than tenure: month-to-month churn is 51.4% in the first year and still 22.2% after five years, while two-year contracts stay below 4% at every tenure.

### 2. Churn by Internet Service and Tech Support
<p align="center">
  <img src="Graphs/02_heatmap_internet_techsupport.png" alt="Churn rate by internet service and tech support" width="650">
</p>

Fiber optic customers without tech support churn at 49.4%, against 22.6% for Fiber customers with it. DSL shows the same pattern (27.8% vs 9.7%).

### 3. Churn by Payment Method and Contract
<p align="center">
  <img src="Graphs/03_heatmap_payment_contract.png" alt="Churn rate by payment method and contract type" width="650">
</p>

Electronic check has the highest churn in every contract type (53.7% month-to-month, 18.4% one-year, 7.7% two-year).

### 4. Retention Curves by Contract
<p align="center">
  <img src="Graphs/04_retention_by_contract.png" alt="Kaplan-Meier retention curves by contract type" width="650">
</p>

After 12 months, 70.3% of month-to-month customers remain, against 99.1% on one-year and 100% on two-year contracts. At 48 months the figures are 39.7%, 91.7% and 99.6%.

### 5. Retention Curves by Internet Service
<p align="center">
  <img src="Graphs/05_retention_by_internet.png" alt="Kaplan-Meier retention curves by internet service" width="650">
</p>

Fiber optic customers retain worse than DSL: 58.1% remain at 48 months, against 78.5% for DSL.

### 6. Retention Curves by Payment Method
<p align="center">
  <img src="Graphs/06_retention_by_payment.png" alt="Kaplan-Meier retention curves by payment method" width="650">
</p>

Electronic check customers retain worst (49.3% at 48 months), while automatic payment methods retain 84.7% to 85.5%.

### 7. Churn Drivers: Odds Ratios from Logistic Regression
<p align="center">
  <img src="Graphs/07_churn_drivers_odds_ratio.png" alt="Odds ratios from logistic regression" width="650">
</p>

Contract type and Fiber optic are the strongest drivers. Red marks higher churn risk, blue lower risk, and gray no reliable effect.

---

## Retention Recommendations

1. **Bundle tech support with Fiber optic plans** to target the highest-risk segment.
2. **Move month-to-month customers to longer contracts** with a discount, starting with the first 12 months.
3. **Move electronic check payers to autopay** with a small switching credit.
4. **Launch a first-year onboarding program** with outreach at months 1, 3 and 6.

Expected impacts are estimates and should be confirmed with a pilot and a control group. Full detail, including the finding, expected impact and KPI for each recommendation, is in the [Churn Analysis Report (PDF)](Report/Telco_Churn_Analysis_Report.pdf).

---

## Approach

1. Loaded and cleaned the data (11 blank `TotalCharges` values belong to new customers with zero tenure and were set to 0).
2. Calculated the baseline churn rate and the monthly revenue lost to churn.
3. Grouped customers into tenure cohorts (0-12, 13-24, ... 61-72 months), contract types, payment methods and monthly charge bands.
4. Built three churn heatmaps, including the main cohort retention matrix (tenure x contract).
5. Estimated Kaplan-Meier retention curves by contract, internet service and payment method.
6. Identified high-risk segments (minimum 50 customers) with revenue at risk.
7. Quantified churn drivers with a logistic regression.
8. Built the Power BI dashboard and wrote the churn analysis report.

---

## DAX Measures

All measures behind the dashboard (churn rate, baseline churn rate, churn vs baseline, total, churned and active monthly revenue) are listed with comments in [DAX_Measures.txt](DAX_Measures.txt).

---

## Tools

Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly, Lifelines, Statsmodels, scikit-learn), Power BI Desktop (DAX measures, matrices, slicers), Google Colab / Jupyter Notebook.

---

## Project Structure

```
Task_3_Customer_Cohort_and_Churn_Analytics/
├── README.md
├── requirements.txt
├── DAX_Measures.txt
├── Dataset/
│   └── telco_customer_churn.csv
├── Clean Dataset/
│   └── Clean_telco_customer_churn.csv
├── Notebook/
│   └── Task_3_Customer_Cohort_and_Churn__Analytics.ipynb
├── Graphs/
│   ├── 01_heatmap_tenure_contract.png
│   ├── 02_heatmap_internet_techsupport.png
│   ├── 03_heatmap_payment_contract.png
│   ├── 04_retention_by_contract.png
│   ├── 05_retention_by_internet.png
│   ├── 06_retention_by_payment.png
│   └── 07_churn_drivers_odds_ratio.png
├── Dashboard/
│   ├── Customer Cohort & Churn Analytics.pbix
│   └── Customer Cohort & Churn Analytics.pdf
├── Report/
│   └── Telco_Churn_Analysis_Report.pdf
└── Screenshot/
    └── Customer_Churn_and_Cohort_Analysis_Dashboard.png
```

---

## Deliverables

| Deliverable | File |
|---|---|
| Cohort retention matrix visualization | [Tenure x contract heatmap](Graphs/01_heatmap_tenure_contract.png), [retention curves](Graphs/04_retention_by_contract.png) |
| Churn analysis report with recommendations | [Report (PDF)](Report/Telco_Churn_Analysis_Report.pdf) |
| Power BI dashboard | [PDF export](Dashboard/Customer%20Cohort%20%26%20Churn%20Analytics.pdf), [.pbix file](Dashboard/Customer%20Cohort%20%26%20Churn%20Analytics.pbix) (open in Power BI Desktop) |
| DAX measures used in the dashboard | [DAX_Measures.txt](DAX_Measures.txt) |
| Full analysis | [Notebook](Notebook/Task_3_Customer_Cohort_and_Churn__Analytics.ipynb) |

---

## How to Run

1. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
2. Open the notebook in `Notebook/` (Jupyter or Google Colab) and place `telco_customer_churn.csv` from `Dataset/` in the same working folder.
3. Run all cells. Charts are saved to a `charts/` folder.
4. To explore the dashboard, open the `.pbix` file in Power BI Desktop (free download from Microsoft, Windows only). A PDF export and a screenshot are also included if you do not have Power BI.

---

## Data Source

IBM Telco Customer Churn dataset, provided by Datheon ([original download link](https://www.datheon.in/datasets/telco_customer_churn.csv)).

| File | Description |
|---|---|
| [Dataset/telco_customer_churn.csv](Dataset/telco_customer_churn.csv) | Original dataset (7,043 customers, 21 columns) |
| [Clean Dataset/Clean_telco_customer_churn.csv](Clean%20Dataset/Clean_telco_customer_churn.csv) | Cleaned dataset used for the Power BI dashboard (includes tenure cohorts, charge bands and the churn flag) |

---

*Prepared by Rabia Maqsood | Datheon Data Analytics & Power BI Internship*
