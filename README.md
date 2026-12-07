# Sales & Profit Analysis Dashboard (Power BI)

An interactive Power BI dashboard that shows where a retail store makes money, where it loses it, and what discounts cost.

## Overview

A retail store sold **2.30M** across **5,009 orders** and earned **286.4K** in profit, a **12%** margin. This project answers a simple business question: where does the profit come from, and where is it lost?

The dashboard uses the public **Superstore sample dataset** (2014-2017), so the findings show the analysis method, not a real business.

## Dashboard features

- **Filters:** year and month slicers
- **KPI cards:** Total Sales, Total Orders, Total Profit, Average Delivery Time, Profit Margin
- **Charts:**
  - Total Sales by Region
  - Total Profit by Category
  - Profit Margin by Discount Band
  - Total Sales by Ship Mode
  - Total Profit by Month
  - Top 5 Customers by Profit

## What I did

- Built a Date table to filter the report by year and month
- Wrote DAX measures: Total Sales, Total Orders, Total Profit, Profit Margin, Average Delivery Time
- Created a Discount Band column (0%, 1-10%, 11-20%, 21-30%, 31-40%, 41-50%, 50%+) to measure how discounts affect profit
- Designed a one-page dashboard with six charts and five KPI cards
- [Add your data preparation steps here, e.g. cleaning in Power Query. Delete this line if you did none.]

## Key findings

Figures are approximate, read from the dashboard.

- **Discounts decide profitability.** Profit margin stays positive up to a 20% discount (about +12% in the 11-20% band), turns negative from the 21-30% band, and falls sharply above 50%.
- **Regions:** West and East lead in sales (about 0.72M and 0.68M); Central and South trail.
- **Categories:** Technology and Office Supplies generate almost all of the profit; Furniture adds only about 6%.
- **Shipping:** Standard Class carries about 59% of total sales.
- **Seasonality:** monthly profit is lowest in January and February (about 9-10K) and highest in December (about 44K). September to December together bring about half of total profit.

## Recommendations

These are suggestions to test, not conclusions the data proves.

1. Cap discounts at around 20% and review every deeper discount before approving it.
2. Add a product or sub-category view to find where the deepest discounts are given.
3. Look into why Furniture brings only about 6% of profit.

## Limitations

- The data is a public sample dataset, not a real company's records.
- The discount finding shows an association between discount level and margin. It does not prove that discounts alone cause the loss.

## Tools

Power BI Desktop · DAX · Data Visualization · Data Analysis

## How to use

1. Download `Sales_Profit_Dashboard.pbix` from this repository.
2. Open it in **Power BI Desktop** (Windows).
3. Use the year and month slicers to explore the data.

## Repository contents

- `Sales_Profit_Dashboard.pbix`: the Power BI report
- `images/dashboard.png`: dashboard screenshot
- `README.md`: this file

## Author

**[AbdallahBasbar]**
[https://www.linkedin.com/in/abdallahbadraldin] · [https://www.freelancer.com/u/Momedani]
7
