
# E-Commerce Sales Data Analytics

## Project Overview

An end-to-end data analytics project focused on analyzing e-commerce sales data, customer behaviour, product performance, and business trends to generate meaningful insights using SQL, Python (Pandas), and Power BI.

This project explores sales performance, customer purchasing patterns, product categories, regional performance, and monthly sales trends to support data-driven business decisions.

## Project Objectives

- Analyze overall sales and profit performance.
- Identify top-performing products and categories.
- Analyze customer purchasing behaviour.
- Compare sales performance across different regions.
- Identify monthly sales trends.
- Understand payment method preferences.
- Explore relationships between sales, profit, quantity, and discounts.
- Generate meaningful business insights and recommendations.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL | Data querying and analysis |
| Python | Data analysis |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Python development environment |
| Power BI | Interactive dashboard development |

## Repository Structure

```text
Ecommerce-Sales-Data-Analytics/
│
├── SQL/
│   └── SQL_Project_Report.docx
│
├── Python-Pandas/
│   ├── Ecommerce_Sales_Analysis.ipynb
│   └── Python_Project_Report.docx
│
├── PowerBI/
│   ├── Ecommerce_Sales_Dashboard.pbix
│   └── PowerBI_Project_Report.docx
│
├── Dataset/
│   └── ecommerce_sales.csv
│
└── README.md

## Dataset Description

The dataset contains e-commerce transaction data from 2025–2026.

- Total Records: 10,000
- Total Columns: 14

### Dataset Columns

| Column | Description |
|---|---|
| Order_ID | Unique order identification number |
| Order_Date | Date of the order |
| Customer_ID | Unique customer identification number |
| Region | Customer/order region |
| Segment | Customer segment |
| Category | Product category |
| Product | Product name |
| Product_ID | Unique product identification number |
| Quantity | Number of units purchased |
| Unit_Price | Price per unit |
| Discount | Discount applied |
| Sales | Total sales amount |
| Profit | Profit generated |
| Payment_Method | Payment method used |

## 1. SQL Data Analysis

SQL was used to analyze sales, customers, products, revenue, profit, and business performance.

### SQL Concepts Used

- SELECT, WHERE
- GROUP BY, ORDER BY
- JOIN
- HAVING
- Subqueries
- Common Table Expressions (CTEs)
- CASE statements
- Aggregate Functions
- RANK()
- DENSE_RANK()
- ROW_NUMBER()
- LAG()
- Window Functions

### Key Insights

- Total sales generated were approximately **17.66M** across 10,000 orders.
- Electronics was the highest-performing category, contributing **49.33%** of total sales.
- Laptop was the highest-revenue product, generating approximately **1.81M**.
- South was the top-performing region, contributing **24.60%** of total sales.
- Home Office was the highest-sales customer segment in the SQL analysis.
- December 2025 recorded the highest monthly sales of approximately **1.04M**.

## 2. Python Data Analysis using Pandas

Python and Pandas were used for data loading, cleaning, exploratory data analysis (EDA), statistical analysis, and visualization.

### Data Cleaning

- Loaded the dataset using Pandas.
- Inspected rows, columns, and data types.
- Checked for missing values.
- Checked for duplicate records.
- Standardized column names.
- Converted the order_date column into datetime format.

### Data Quality Results

- Total Records: 10,000
- Total Columns: 14
- Missing Values: None identified
- Duplicate Records: None identified

### Analysis Performed

- Univariate Analysis
- Bivariate Analysis
- Categorical Analysis
- Regional Sales Analysis
- Product Category Analysis
- Customer Segment Analysis
- Payment Method Analysis
- Time-Series Analysis
- Correlation Analysis

### Key Insights

- Electronics generated the highest category sales of approximately **8.71M**.
- South recorded the highest regional sales of approximately **4.35M**.
- East recorded the lowest regional sales of approximately **2.65M**.
- Consumer was the highest-performing customer segment in the Python analysis.
- UPI was the most frequently used payment method, with **2,982 orders**.
- Sales and Profit showed a strong positive correlation of **0.953**.
- Unit Price and Sales showed a strong positive correlation of **0.8086**.
- Discount and Profit showed a very weak negative correlation of **-0.0408**.

## 3. Power BI Dashboard Development

Power BI was used to develop an interactive E-Commerce Sales Dashboard to monitor business performance and generate meaningful insights.

### Power BI Concepts Used
- Power Query for data cleaning and transformation.
- Data Modelling using Date Table and relationships.
- DAX Measures for KPI calculations.
- Interactive slicers and filters.
- Data visualization using charts and KPI cards.

### Key Dashboard Components
- Total Sales
- Total Profit
- Total Orders
- Total Quantity
- Average Order Value
- Profit Margin %
- Sales by Category
- Sales by Region
- Monthly Sales Trend
- Profit by Category
- Top 10 Products
- Sales by Payment Method

### Key Insights
- Electronics generated the highest sales and profit.
- South region contributed approximately 24.60% of total sales.
- December 2025 recorded the highest monthly sales of approximately ₹1.04 million.
- Office Supplies had comparatively fewer orders.

### Business Recommendations
- Focus on high-performing categories such as Electronics.
- Improve lower-performing category sales.
- Strengthen marketing strategies in high-performing regions.
- Monitor both sales and profit margins.
- Use monthly trends for business planning.

*Power BI project documentation is included in the repository.*
## Author
Arthi J

Skills: SQL | Python | Pandas | Data Analysis | Data Visualization | Power BI

**Arthi J**

**Skills:** SQL | Python | Pandas | Data Analysis | Data Visualization | Power BI
