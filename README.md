# Plant Co. Performance Dashboard

A Power BI dashboard project analyzing plant company performance using **sales, product, account, country, and profitability metrics** from Excel-based business data.

This project demonstrates how raw business data can be transformed into an interactive dashboard that helps stakeholders monitor sales performance, compare year-over-year results, identify underperforming regions, and understand gross profit trends.

---

## Overview

Business teams often need a clear view of how sales, quantity, and profitability are performing across different countries, products, and accounts.

This project builds an interactive Power BI report for a plant company dataset. The dashboard provides a business-friendly view of key performance indicators such as year-to-date sales, prior year-to-date sales, gross profit percentage, and performance variance.

The goal is to turn Excel-based operational data into a clean executive dashboard for performance tracking and decision-making.

---

## Problem Statement

Plant companies manage multiple products, customer accounts, and regional markets. Without a centralized dashboard, it becomes difficult to answer questions such as:

- Which countries are underperforming compared to the previous year?
- Which products contribute most to sales and profitability?
- How are sales, quantity, and gross profit changing over time?
- Which customer accounts drive the highest value?
- Where should business teams focus attention for improvement?

This dashboard helps solve those problems by providing an interactive performance reporting layer in Power BI.

---

## Key Features

- Interactive Power BI dashboard
- Year-to-date performance tracking
- Prior year comparison
- Sales, quantity, and gross profit analysis
- Country-level performance breakdown
- Product-level performance insights
- Account-level profitability analysis
- Dynamic filtering and slicing
- Executive-ready KPI cards
- Visual comparison of current year vs previous year
- Excel-based data source integration

---

## Tech Stack

| Category | Tools / Technologies |
|---|---|
| BI Tool | Power BI |
| Data Source | Microsoft Excel |
| Data Modeling | Power BI Data Model |
| Data Transformation | Power Query |
| Metrics / Calculations | DAX |
| Visualization | Power BI Charts, Cards, Slicers |
| File Types | `.pbix`, `.xls` |

---

## Dashboard Metrics

The dashboard focuses on key business metrics such as:

| Metric | Description |
|---|---|
| Sales | Total revenue generated |
| Quantity | Number of units sold |
| Gross Profit | Profit after cost deduction |
| Gross Profit Percentage | Profitability ratio |
| YTD | Year-to-date performance |
| PYTD | Prior year-to-date performance |
| Variance | Difference between current and previous year performance |

---

## Dashboard Workflow

    Excel Business Data
          ↓
    Power Query Data Cleaning
          ↓
    Data Model Creation
          ↓
    DAX Measure Development
          ↓
    KPI and Visual Design
          ↓
    Interactive Power BI Dashboard
          ↓
    Business Performance Insights

## Data Source

The project uses an Excel dataset containing plant company business data.

Repository files include:

plant-co-performance-dashboard/
│
├── Performance Report.pbix
├── Plant_DTS.xls
└── README.md

The Excel file is used as the source dataset, and the .pbix file contains the full Power BI dashboard report.

## Dashboard Pages

The Power BI report is designed to help users analyze performance from multiple business angles.

**1. Executive KPI View**

Provides a quick snapshot of key metrics such as sales, quantity, gross profit, and gross profit percentage.

**2. Country Performance View**

Highlights countries or regions that are performing above or below expectations compared to the previous year.

**3. Product Performance View**

Shows how different product categories or products contribute to overall sales and profitability.

**4. Account Profitability View**

Helps identify customer accounts with strong or weak contribution to business performance.

## Example Business Questions Answered

This dashboard can help answer:

Which countries had the largest decline in sales?
Which products generated the most revenue?
Which customer accounts are most profitable?
How does current year performance compare with prior year performance?
Is the company improving in sales volume but losing profitability?
Which areas need attention from sales or operations teams?

## Power BI Concepts Used

This project demonstrates practical Power BI skills including:

Data loading from Excel
Data cleaning using Power Query
Data model creation
Relationship management
DAX measures
KPI cards
Slicers and filters
Time intelligence calculations
Conditional formatting
Business dashboard design

## DAX Measures

The dashboard can include DAX measures such as:

    YTD Sales = TOTALYTD(SUM(Sales[Sales]), DateTable[Date])
    PYTD Sales = CALCULATE([YTD Sales], SAMEPERIODLASTYEAR(DateTable[Date]))
    Gross Profit % = DIVIDE([Gross Profit], [Sales])
    YTD vs PYTD = [YTD Sales] - [PYTD Sales]

These measures help compare business performance across time periods.

## How to Open the Project
**1. Clone the Repository**
git clone https://github.com/Shreevikas-BJ/plant-co-performance-dashboard.git
cd plant-co-performance-dashboard

**2. Open the Power BI File**

Open the following file in Power BI Desktop:

Performance Report.pbix

**3. Refresh the Data**

Make sure the Excel file is available in the same project folder:

Plant_DTS.xls

Then refresh the report inside Power BI Desktop.

## Recommended Repository Description
Power BI dashboard project analyzing plant company performance using sales, product, account, country, and profitability metrics from Excel-based business data.

## Business Value

This dashboard helps business stakeholders:

Monitor sales performance
Track year-over-year growth or decline
Identify underperforming countries
Understand product-level contribution
Analyze account profitability
Improve decision-making with interactive visuals
Replace static Excel reporting with dynamic BI insights

## Key Learnings

This project demonstrates:

How to build a business dashboard from Excel data
How to create interactive Power BI reports
How to design KPIs for executive users
How to use DAX for time-based calculations
How to compare current and prior year performance
How to convert raw operational data into decision-ready insights

## Future Improvements
Add a dedicated date table for advanced time intelligence
Add more detailed product hierarchy analysis
Add drill-through pages for country and account-level details
Add forecasting visuals
Add Power BI Service deployment
Add row-level security for regional teams
Add automated data refresh from cloud storage
Add dashboard screenshots to this README
Add documentation for all DAX measures

## Author

Shreevikas Bangalore Jagadish
Graduate Student, Information Technology and Management
Illinois Institute of Technology

    GitHub: Shreevikas-BJ
    LinkedIn: shreevikasbj
    Portfolio: datascienceportfol.io/shreevikasbj
    
## Repository

    https://github.com/Shreevikas-BJ/plant-co-performance-dashboard
