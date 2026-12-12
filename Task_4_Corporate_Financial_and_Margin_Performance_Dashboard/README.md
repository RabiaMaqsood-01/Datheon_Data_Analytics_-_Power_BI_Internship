# Datheon: Data Analytics & Power BI Internship
# Task 4: Corporate Financial & Margin Performance Dashboard

An interactive Power BI dashboard that tracks revenue, COGS, discounts and margins, and compares actual sales with budget across segments, countries and products. It includes scenario sliders for volume, discounts, COGS and operating expenses.

![Dashboard](Screenshot/Corporate_Financial_and_Margin_Performance_Dashboard.png)

The dashboard follows the income statement from Gross Sales to Gross Profit, shows how discounts and manufacturing costs erode revenue, and updates every visual instantly when you move a slider.

---

## Tools
Power BI Desktop, Power Query, DAX

---

## Dataset
Microsoft Financial Sample: 700 rows, Sep 2013 to Dec 2014, with 5 segments, 5 countries, 6 products and 4 discount bands.

- [Dataset](Dataset/)

---

## Data Model (Star Schema)
- **Fact table:** `FactFinancials`
- **Dimension tables:** `DimSegment`, `DimCountry`, `DimProduct`, `DimDiscountBand`, `Date`

Income statement: Gross Sales -> Discounts -> Net Sales -> COGS -> Gross Profit

---

## DAX Measures
All measures, with their formulas, are in [DAX_Measures.md](DAX_Measures.md).

---

## Dashboard Features
- **KPI cards:** Net Sales, Gross Profit, Gross Profit %, COGS Ratio, Discount Rate, Net Sales vs Budget
- **Trends:** quarterly Net Sales, COGS and Discounts with Gross Profit %, and monthly Net Sales vs budget
- **Waterfall chart:** revenue erosion from Gross Sales through Discounts and COGS to Gross Profit
- **Variance analysis:** Actual vs Budget and Variance % by Segment, Country or Product
- **Margin and cost analysis:** Segment Margin, Net Sales mix, COGS by product and a discount band table
- **Scenario sliders:** volume, discount, COGS, OpEx rate and budget growth

---

## Key Insights (2014)
- Net Sales of $92.3M are 5.9% above budget, and Gross Profit is $13.0M (14.1% margin).
- Margin falls from 21.4% with no discount to 9.6% in the High discount band.
- Enterprise has a negative gross margin (-2.7%).
- Paseo is the largest cost centre, with $23.4M of COGS.
- Germany is 15.9% below budget.

---

## Project Links
- [Dataset](Dataset/)
- [Power BI Dashboard & PDF Report](Dashboard/)
- [Dashboard Screenshot](Screenshot/)
- [DAX Measures](DAX_Measures.md)

---
## Repository Structure

```
Task_4_Corporate_Financial_and_Margin_Performance_Dashboard/
├── Dashboard/
│   ├── Corporate Financial & Margin Performance Dashboard.pbix
│   └── Corporate Financial & Margin Performance Dashboard.pdf
├── Dataset/
│   └── financial_sample.xlsx
├── Screenshot/
│   └── Corporate_Financial_and_Margin_Performance_Dashboard.png
├── DAX_Measures.md
└── README.md
```

## Author
Rabia Maqsood ([@RabiaMaqsood-01](https://github.com/RabiaMaqsood-01)), Datheon Data Analytics & Power BI Internship, Task 4.
