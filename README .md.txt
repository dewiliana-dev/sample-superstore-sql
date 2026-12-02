# Project 01 — Sample Superstore SQL Analysis

## 1. Project Overview

This project analyzes the Sample Superstore dataset using SQL and MySQL to explore sales performance, profitability, customer behavior, product performance, regional performance, and business trends.

The goal is to transform raw retail data into meaningful business insights that can support better business decisions.

## 2. Dataset Information

- **Dataset:** Sample Superstore
- **Total Records:** 9,994 rows
- **Database:** MySQL
- **Main Table:** `superstore_full_test`

The dataset contains information about orders, customers, products, sales, profit, discounts, shipping methods, and regions.

## 3. Tools Used

- MySQL
- MySQL Workbench
- SQL

## 4. SQL Skills Demonstrated

The project applies the following SQL concepts:

- SELECT and WHERE
- ORDER BY and LIMIT
- GROUP BY
- Aggregate Functions: SUM, COUNT, AVG
- ROUND
- CASE WHEN
- Date Conversion and Date Functions
- Business Data Analysis

## 5. Analysis Performed

The analysis covers:

1. Overall Sales and Profit Analysis
2. Category Performance Analysis
3. Profit and Loss Analysis
4. Customer Analysis
5. Product Performance Analysis
6. Regional Analysis
7. Monthly and Annual Sales Trends
8. Discount Analysis
9. Shipping Mode Analysis
10. Customer Segment Analysis

## 6. Key Business Insights

### Sales and Profit by Category

- Technology recorded the highest sales at approximately 836,154.03.
- Technology also generated the highest total profit among the three categories.
- Furniture generated the lowest total profit.

### Profitability

- 8,058 records were classified as profitable.
- 1,871 records were classified as loss-making.
- 65 records were classified as break-even.

### Annual Performance

- Sales declined in 2015 compared with 2014.
- Sales and profit increased in both 2016 and 2017.
- 2017 recorded the highest annual sales and profit.

### Discount Analysis

- Transactions without discounts generated the highest total profit.
- Medium and high discount groups recorded negative total profit.
- Discount levels are associated with differences in profitability and deserve further investigation.

### Customer Analysis

- Customer `TC-20980` ranked highest in the top 10 customers by profit.
- Customer `SM-20320` had the highest sales among the top 10 customers by sales, but recorded a negative total profit.

### Product Analysis

- Canon imageCLASS 2200 Advanced Copier generated the highest product profit.
- Cubify CubeX 3D Printer Double Head Print recorded the largest product loss in the analysis.

### Regional Analysis

- West generated the highest regional sales and profit.
- Central Furniture recorded a negative total profit.

### Customer Segment Analysis

- Consumer generated the highest total sales and total profit.
- Home Office recorded the highest average profit per dataset record.

## 7. Project Conclusion

The analysis shows differences in sales and profitability across product categories, customers, regions, discounts, shipping modes, and customer segments.

These findings can help identify strong-performing areas and areas that may require further investigation.

## 8. Project Structure

```text
Sample_Superstore_SQL/
│
├── README.md
├── queries.sql
├── results/
└── insights/
```

## 9. Author

Data Analytics Portfolio Project — Project 01

**Focus:** SQL Data Analysis