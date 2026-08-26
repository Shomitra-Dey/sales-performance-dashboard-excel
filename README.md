# Sales Performance Dashboard (Excel: Power Query, Power Pivot & DAX)

An end-to-end sales analytics dashboard built entirely in Excel, using Power Query for data prep, Power Pivot for data modeling, and DAX for calculated measures.

![Dashboard overview](screenshots/overview.png)

## Overview

This project takes raw Sales, Products, and Customers datasets and turns them into an interactive dashboard with KPI cards, trend analysis, and category/region breakdowns — built to answer real business questions about performance and profitability.

## Tools & Techniques

- **Power Query** — imported and cleaned all datasets (verified no duplicates/nulls), fixed data types, derived Year/Month columns from `OrderDate`, and merged Sales with Products into a single working table.
- **Power Pivot** — built a star-schema data model: `Sales` as the fact table, with `Customers`, `Products`, and `Date` as dimension tables, joined on `CustomerID`, `ProductID`, and `Date`.
- **DAX Measures**:
  - `Total Sales := SUMX(Sales, Sales[Quantity] * Sales[UnitPrice])`
  - `Total Profit := SUMX(Sales, (Sales[UnitPrice] - Sales[UnitCost]) * Sales[Quantity])`
  - `Profit Margin % := DIVIDE([Total Profit], [Total Sales])`
  - `YTD Sales := TOTALYTD([Total Sales], 'Date'[Date])`
  - `MoM Growth` — month-over-month sales growth using `DATEADD`

## Dashboard Features

- KPI cards for Total Sales, Total Profit, and Profit Margin
- Sales trend by date
- Sales by category and by region
- Top 5 products by sales
- Interactive slicers for Date, Region, and Category

## Interactive Filtering

The dashboard updates live as slicers are applied. A few examples:

**Filtered by East region:**
![Filtered by East region](screenshots/filter-east.png)

**Filtered by North region:**
![Filtered by North region](screenshots/filter-north.png)

**Live demo:**
![Slicer demo](screenshots/slicers-demo.gif)

## Key Business Insights

- **Electronics** is the best-performing category by sales.
- The **South** region generates the highest profit (23,292).
- Sales peak in **April** (37,184) and stay strong through May–July, with **June** the weakest month (12,966).

## Recommendations

1. Increase promotion and inventory investment in Electronics, the top revenue driver.
2. Strengthen marketing and distribution in the South region to build on its lead in profitability.

## How to View

Open `sales-dashboard.xlsx` in Excel. The `Dashboard` sheet contains the interactive report; use the slicers to filter by date, region, or category.
