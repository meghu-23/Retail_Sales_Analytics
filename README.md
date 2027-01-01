# Retail Sales Analytics

**An End-to-End Data Analytics Project Using Python, MySQL and Power BI**

## Project Overview

This project focuses on analysing retail sales and inventory data to understand business performance across different stores and product categories.

I worked with four datasets covering store information, weekly sales, promotional activities and stock records. Using Python, MySQL, SQL and Power BI, I cleaned and prepared the data, performed business-focused analysis, and developed an interactive dashboard to present the findings.

The main objective was to examine sales trends, compare store performance, understand promotional sales patterns and identify areas where inventory management could be improved.

## Tools and Technologies

- Python: Pandas, NumPy and Matplotlib
- Database and Querying: MySQL and SQL
- Business Intelligence and Visualisation: Microsoft Power BI
- Calculations and Data Modelling: DAX
- Development Environment: Jupyter Notebook

## Dataset Description

The project uses four datasets containing a total of 1,201 records.

| Dataset | Records | Description |
|---|---:|---|
| Stores | 12 | Store details, locations and formats |
| Sales | 775 | Weekly sales, product categories and units sold |
| Promotions | 8 | Promotional periods and offers by category |
| Stock | 406 | Store-level inventory check records |
| Total | 1,201 | |

## Project Workflow

### 1. Python – Data Cleaning and Exploratory Data Analysis

- Loaded and explored all four datasets using Pandas.
- Examined dataset structures, missing values and duplicate records.
- Converted date columns into appropriate datetime formats.
- Standardised inventory status values.
- Created an `on_promotion` indicator by matching sales categories with promotion periods.
- Calculated revenue, units sold and average sales values.
- Analysed category-wise revenue contribution and weekly sales trends.
- Compared store-level sales performance.
- Examined promotional and non-promotional sales patterns.
- Analysed inventory availability and product-level stock shortages.
- Created data visualisations using Matplotlib.

### 2. MySQL and SQL – Database Management and Analysis

- Imported the cleaned datasets into a MySQL database.
- Created four relational tables: Stores, Sales, Promotions and Stock.
- Established primary and foreign key relationships between relevant tables.
- Developed 18 SQL query blocks organised into eight analysis sections.
- Applied joins, aggregate functions, subqueries, CTEs, grouping and window-function concepts.
- Analysed overall revenue and category-wise sales contribution.
- Identified top-performing stores and compared store revenue against average performance.
- Compared promotional and non-promotional sales records.
- Analysed stock availability and identified inventory shortages.

### 3. Power BI – Interactive Dashboard Development

- Connected Power BI to the MySQL database.
- Established relationships between the relevant data tables.
- Created 10 DAX measures for business calculations and performance analysis.
- Developed an interactive dashboard containing four KPI cards and six analytical visuals.
- Presented revenue by product category, weekly sales trends and store-wise performance.
- Compared promotional and non-promotional sales.
- Visualised stock availability and inventory shortage analysis.
- Implemented a field parameter slicer to switch between product-wise and store-wise inventory views.

## Key Business Findings

| Metric | Result |
|---|---:|
| Total Revenue | 6.04 million |
| Total Units Sold | 1.53 million |
| Highest Revenue Category | Produce |
| Produce Revenue Contribution | 28.03% |
| Highest Revenue-Generating Store | Store 3 |
| Highest Observed Promotional Sales Increase | Snacks – 32.28% |
| Overall Out-of-Stock Rate | 10.10% |

### Business Observations

- Produce generated the highest revenue contribution among the five product categories.
- Store 3 recorded the highest total revenue among the 12 stores.
- Snacks showed the highest observed sales increase when comparing promotional and non-promotional periods.
- The inventory analysis identified an overall out-of-stock rate of 10.10%, highlighting an area for closer stock monitoring.

Note: Promotional comparisons are descriptive and do not establish that promotions directly caused the observed sales changes.

## Repository Structure

```text
Retail_Sales_Analytics/
│
├── Notebooks/
│   └── Retail_Sales_Analytics.ipynb
│
├── data/
│   ├── stores.csv
│   ├── weekly_sales.csv
│   ├── promotions.csv
│   └── stock_checks.csv
│
├── outputs/
│   ├── stores_cleaned.csv
│   ├── sales_cleaned.csv
│   ├── promotions_cleaned.csv
│   └── stock_cleaned.csv
│
├── powerbi/
│   └── Retail_Sales_Analytics.pbix
│
├── sql/
│   └── retail_sales_analysis.sql
│
├── .gitignore
└── README.md
```

## Project Outcome

This project provided practical experience in completing the major stages of a data analytics workflow, from preparing raw datasets and performing exploratory analysis to writing SQL queries and developing an interactive Power BI dashboard.

It brought together Python, database management, SQL and Power BI to examine retail business performance, identify patterns and present the findings in a structured and understandable manner.
