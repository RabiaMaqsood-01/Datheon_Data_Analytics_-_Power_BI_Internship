# Datheon: Data Analytics & Power BI Internship
# Task 2: Interactive Power BI Executive Sales & Profit Dashboard

An interactive three-page Power BI dashboard that turns raw Superstore sales records into an executive view of sales, profit, products and customers.

**Tools:** Power BI Desktop · DAX · Power Query
**Dataset:** original Superstore sales CSV, included in the [Dataset folder](Dataset)

## Deliverables

| File | Description |
|------|-------------|
| `Executive_Sale_and_Profit_Dashboard.pbix` | Power BI report (open with Power BI Desktop) |
| `Executive_Sale_and_Profit_Dashboard.pdf` | Exported dashboard report, all three pages |
| [`DAX_Measures.txt`](DAX_Measures.txt) | All DAX measures, calculated columns and the date table |
| `Dataset/` | Original Superstore sales CSV |
| `Screenshorts/` | One image per dashboard page |

## Data Cleaning (Power Query)

The raw CSV contained three sheets stacked in one file: Orders, plus People and Returns below them. The steps below prepared a clean orders table before modelling.

| # | Step | What it does |
|---|------|--------------|
| 1 | **Source** | Connected to `superstore_sales.csv` (10,800 rows, 21 columns) |
| 2 | **Promoted Headers** | Used the first row as column names |
| 3 | **Filtered Rows (Remove Empty)** | Removed the 806 blank rows that came from the People and Returns sheets, leaving **9,994 order rows** |
| 4 | **Changed Type with Locale** | Converted `Order Date` and `Ship Date` to Date using the English (United States) locale, because the source dates are month/day/year |
| 5 | **Changed Type** | `Row ID` and `Quantity` to Whole Number; `Sales`, `Discount` and `Profit` to Decimal Number; `Postal Code` to Text |
| 6 | **Filled missing Postal Codes** | Replaced the 11 missing postal codes (all Burlington, Vermont) with `05401` and kept the column as text |
| 7 | **Removed and renamed columns** | Dropped the old Postal Code column and renamed the corrected one back to `Postal Code` |
| 8 | **Data profiling check** | Checked column quality and distribution on the entire dataset: 0 errors, 0 empty values, and `Row ID` is unique for all 9,994 rows |
| 9 | **Staging query** | Kept this cleaned query as a staging table (load disabled) and built the model tables from it |

**Model tables built from the staging query:**

| Query | Steps |
|-------|-------|
| **Fact Orders** | Reference of the staging query, then **Choose Columns**: the 16 columns needed for analysis (IDs, dates, ship mode, location, sales, quantity, discount, profit) |
| **Dim Customer** | Reference, **Remove Other Columns** (`Customer ID`, `Customer Name`, `Segment`), then **Remove Duplicates** on `Customer ID`: 793 customers |
| **Dim Product** | Reference, **Remove Other Columns** (`Product ID`, `Category`, `Sub-Category`, `Product Name`), then **Remove Duplicates** on `Product ID`: one row per product ID |
| **Dim Date** | Calculated table in DAX: one row per day from 1 Jan 2015 to 31 Dec 2018 (1,461 rows), marked as the date table |

## Data Model (Star Schema)

| Table | Type | Contents |
|-------|------|----------|
| Fact Orders | Fact | Sales, profit, quantity, discount, dates, customer and product keys, location |
| Dim Customer | Dimension | Customer ID, name, segment |
| Dim Product | Dimension | Product ID, category, sub-category, product name |
| Dim Date | Dimension | Calendar table, 2015 to 2018 |

**Relationships:** `Dim Customer[Customer ID]`, `Dim Product[Product ID]` and `Dim Date[Date]` each connect one-to-many to Fact Orders (`Customer ID`, `Product ID` and `Order Date`).

## Key DAX Measures

Total Sales, Total Profit, Profit Margin %, Total Orders, YoY Sales Growth % and more. All formulas are in [DAX_Measures.txt](DAX_Measures.txt).

## Dashboard Pages

### 1. Executive Overview

![Executive Overview](Screenshorts/Page_01_Executive_Sales_and_Profit_Dashboard_Overview.png)

- Four KPI cards show total sales (2.30M), total profit (286K), profit margin (12.5%) and total orders (5,009), filtered by date, region and segment.
- Sales and profit have grown every year since 2016, but the margin dipped from 13.4% in 2017 to 12.7% in 2018.
- West is the largest region by sales (725K), and Central earns the weakest margin.
- Consumer customers generate about 51% of sales, and the state map is coloured by profit margin.

### 2. Product Profitability

![Product Profitability](Screenshorts/Page_02_Product_Profitability.png)

- Profit margin falls as the discount rises: it is positive up to a 20% discount and negative in every band above it, down to -119.2% in the 51-80% band.
- The profit waterfall shows Copiers, Phones and Accessories as the top earners, while Tables, Bookcases and Supplies lose money.
- Furniture earns only a 2.5% margin, compared with about 17% for Technology and Office Supplies.
- The matrix drills down from category to sub-category, with sales, profit, margin and average discount side by side.

### 3. Customer Insights

![Customer Insights](Screenshorts/Page_03_Customer_Insights.png)

- The business has 793 customers, who place about 6.3 orders each, with an average order value of about 459.
- The 10 least profitable customers each lose between 1.7K and 6.6K, and the scatter plot shows how some large customers still generate losses.
- Three sub-categories (Bookcases, Supplies and Tables) lose about 22.4K in total.
- Consumer is the most profitable segment in total profit, followed by Corporate and Home Office.

## Key Insights

- **Overall:** sales of about 2.30M and profit of about 286K, a 12.5% profit margin across 5,009 orders and 793 customers.
- **Discounts:** margin falls from 29.5% with no discount to negative in every band above 20%.
- **Products:** Tables, Bookcases and Supplies lose money, and Furniture earns only a 2.5% margin.
- **Regions:** Central has the weakest margin (7.9%), while West is the strongest.

## Folder Structure

```
Task_2_Interactive_Power_BI_Executive_Sales_and_Profit_Dashboard/
├── README.md
├── DAX_Measures.txt
├── Executive_Sale_and_Profit_Dashboard.pbix
├── Executive_Sale_and_Profit_Dashboard.pdf
├── Dataset/
│   └── superstore_sales.csv
└── Screenshorts/
    ├── Page_01_Executive_Sales_and_Profit_Dashboard_Overview.png
    ├── Page_02_Product_Profitability.png
    └── Page_03_Customer_Insights.png
```

## How to Open
Download `Executive_Sale_and_Profit_Dashboard.pbix` and open it with Power BI Desktop (Windows). The PDF shows all three pages without Power BI.
