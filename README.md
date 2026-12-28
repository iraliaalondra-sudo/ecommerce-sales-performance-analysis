# E-Commerce Sales Performance Analysis

## Project Overview

This project analyzes e-commerce sales performance from 2021–2025 using Microsoft SQL Server and Power BI.

The objective is to evaluate business performance, identify trends, and understand the factors contributing to sales and profitability through interactive reporting and data visualization.

The report provides insights into financial performance, product profitability, and sales channels based on year, region, product groups, and customer segment.

## Business Objectives

- Evaluate total net revenue, profit, profit margin, and order performance.
- Compare current-year performance against the previous year.
- Identify monthly sales and order trends.
- Analyze net revenue generated across sales channels.
- Understand the relationship between discounts and profit margins.
- Identify the most profitable product groups and individual products.
- Evaluate product performance through detailed metrics.

## Tools & Technologies

- Microsoft SQL Server
- T-SQL
- Microsoft Power BI
- Power Query
- DAX

## Report Overview

### 1. Introduction

Provides an overview of the report's purpose, navigation, business metrics, and technologies used.

![Report Introduction](REPORT/Report-Introduction.png)

### 2. Sales Performance

Analyzes overall financial performance, including:

- Total Net Revenue
- Total Profit
- Profit Margin
- Total Orders
- Monthly order trends and growth
- Net revenue by sales channel
- Discount impact on profit margin

![Sales Performance](REPORT/Sales-Performance-Analysis.png)

### 3. Product Details

Provides a more detailed analysis of product and category performance, including:

- Net Revenue and Profit
- Units Sold
- Customer Volume
- Monthly financial performance
- Profit by Product Group
- Profit change by Product Group
- Individual product performance

![Product Details](REPORT/Product-Details.png)

## Interactive Features

The report includes:

- Dynamic filtering by year, region, customer segment, and product category.
- Year-over-year performance comparisons.
- Monthly financial and order trend analysis.
- Product-level drill-down functionality.
- Interactive visualizations that respond to selected filters.

## Reporting Notes

- Figures include completed orders only.
- Reporting period: 2021–2025.
- Users can apply drop-down filters to explore different segments of the business.

## Project Documentation

This two-page Power BI report analyzes e-commerce sales and profit from 2021 to 2025, including performance by sales channel and product. I prepared the data using SQL Server views and Power Query, then built DAX measures to compare results and track trends.
Additional documentation is available in the `REPORT` folder.

## Key Business Findings
From 2024, all regions, and all customer segments.
- **Performance was flat.** Net revenue was $31.24M (down by 0.22%), while profit was $13.03M (up by 0.58%).
- **Bigger discounts likely contributed to lower profit margins.** In November and December, discounts were about 32% and profit margin was about 31%, compared with margins of about 46–47% in most earlier months.
- **Holiday revenue rose, but profit didn't.** November and December had much higher revenue than October, with about the same or slightly less profit.
- **Two channels dominated.** Mobile App and Website brought in about 74% of net revenue.
- **Three categories lead profit.** Electronics, Jewelry, and Home Appliances earned about 42% of it.

*To be completed with verified findings from the analysis.*

## Conclusion

This project demonstrates the use of SQL Server and Power BI to analyze e-commerce performance and transform business data into meaningful insights through interactive reporting, financial analysis, and product performance evaluation.
