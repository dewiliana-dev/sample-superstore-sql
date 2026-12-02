
-- =====================================================
-- PROJECT 01: SAMPLE SUPERSTORE SQL ANALYSIS
-- Database: superstore_project
-- Table: superstore_full_test
-- Total Records: 9,994
-- =====================================================

USE superstore_project;


-- 1. OVERALL DATA OVERVIEW
SELECT
    COUNT(*) AS Total_Records,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit,
    ROUND(AVG(Sales), 2) AS Average_Sales
FROM superstore_full_test;


-- 2. SALES AND PROFIT BY CATEGORY
SELECT
    Category,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM superstore_full_test
GROUP BY Category
ORDER BY Total_Profit DESC;


-- 3. PROFIT AND LOSS CLASSIFICATION
SELECT
    CASE
        WHEN Profit > 0 THEN 'Profit'
        WHEN Profit < 0 THEN 'Loss'
        ELSE 'Break Even'
    END AS Profit_Status,
    COUNT(*) AS Total_Records
FROM superstore_full_test
GROUP BY Profit_Status
ORDER BY Total_Records DESC;


-- 4. PROFITABLE TRANSACTIONS BY CATEGORY
SELECT
    Category,
    COUNT(*) AS Profitable_Transactions,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM superstore_full_test
WHERE Profit > 0
GROUP BY Category
ORDER BY Total_Profit DESC;


-- 5. LOSS-MAKING TRANSACTIONS BY CATEGORY
SELECT
    Category,
    COUNT(*) AS Loss_Transactions,
    ROUND(SUM(Profit), 2) AS Total_Loss
FROM superstore_full_test
WHERE Profit < 0
GROUP BY Category
ORDER BY Total_Loss ASC;


-- 6. ANNUAL SALES AND PROFIT
SELECT
    YEAR(DATE_ADD('1899-12-30', INTERVAL `Order Date` DAY)) AS Order_Year,
    ROUND(SUM(Sales), 2) AS Annual_Sales,
    ROUND(SUM(Profit), 2) AS Annual_Profit
FROM superstore_full_test
GROUP BY Order_Year
ORDER BY Order_Year;


-- 7. MONTHLY SALES AND PROFIT
SELECT
    YEAR(DATE_ADD('1899-12-30', INTERVAL `Order Date` DAY)) AS Order_Year,
    MONTH(DATE_ADD('1899-12-30', INTERVAL `Order Date` DAY)) AS Order_Month,
    ROUND(SUM(Sales), 2) AS Monthly_Sales,
    ROUND(SUM(Profit), 2) AS Monthly_Profit
FROM superstore_full_test
GROUP BY
    Order_Year,
    Order_Month
ORDER BY
    Order_Year,
    Order_Month;


-- 8. DISCOUNT LEVEL ANALYSIS
SELECT
    CASE
        WHEN Discount = 0 THEN 'No Discount'
        WHEN Discount <= 0.2 THEN 'Low Discount'
        WHEN Discount <= 0.5 THEN 'Medium Discount'
        ELSE 'High Discount'
    END AS Discount_Level,
    COUNT(*) AS Total_Transactions,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit,
    ROUND(AVG(Profit), 2) AS Average_Profit
FROM superstore_full_test
GROUP BY Discount_Level
ORDER BY Total_Profit DESC;


-- 9. SHIPPING MODE ANALYSIS
SELECT
    `Ship Mode`,
    COUNT(*) AS Total_Transactions,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit,
    ROUND(AVG(Profit), 2) AS Average_Profit
FROM superstore_full_test
GROUP BY `Ship Mode`
ORDER BY Total_Sales DESC;


-- 10. TOP 10 CUSTOMERS BY SALES
SELECT
    `Customer ID`,
    COUNT(*) AS Total_Records,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM superstore_full_test
GROUP BY `Customer ID`
ORDER BY Total_Sales DESC
LIMIT 10;


-- 11. TOP 10 CUSTOMERS BY PROFIT
SELECT
    `Customer ID`,
    COUNT(*) AS Total_Records,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM superstore_full_test
GROUP BY `Customer ID`
ORDER BY Total_Profit DESC
LIMIT 10;


-- 12. TOP 10 PRODUCTS BY PROFIT
SELECT
    `Product Name`,
    COUNT(*) AS Total_Records,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM superstore_full_test
GROUP BY `Product Name`
ORDER BY Total_Profit DESC
LIMIT 10;


-- 13. TOP 10 PRODUCTS WITH THE BIGGEST LOSSES
SELECT
    `Product Name`,
    COUNT(*) AS Total_Records,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM superstore_full_test
GROUP BY `Product Name`
HAVING SUM(Profit) < 0
ORDER BY Total_Profit ASC
LIMIT 10;


-- 14. SALES AND PROFIT BY REGION
SELECT
    Region,
    COUNT(*) AS Total_Records,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM superstore_full_test
GROUP BY Region
ORDER BY Total_Sales DESC;


-- 15. REGION AND CATEGORY PERFORMANCE
SELECT
    Region,
    Category,
    COUNT(*) AS Total_Records,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM superstore_full_test
GROUP BY Region, Category
ORDER BY Region, Total_Profit DESC;


-- 16. CUSTOMER SEGMENT ANALYSIS
SELECT
    Segment,
    COUNT(*) AS Total_Records,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit,
    ROUND(AVG(Profit), 2) AS Average_Profit
FROM superstore_full_test
GROUP BY Segment
ORDER BY Total_Sales DESC;
