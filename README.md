#  Zepto SQL Data Analysis Project

##  Project Overview
This project performs exploratory data analysis and business insights extraction 
on Zepto product data using PostgreSQL.

The objective is to analyze pricing, discounts, stock availability, 
and revenue trends using advanced SQL queries.

---

##  Dataset
- zepto_v2.csv
- Contains product-level data including:
  - Category
  - MRP
  - Discount percentage
  - Available quantity
  - Product weight
  - Stock status

---

## SQL Concepts Used
- Table creation & constraints
- Data cleaning (DELETE, UPDATE)
- Aggregate functions (SUM, AVG, COUNT)
- GROUP BY & HAVING
- CASE statements
- CTE (Common Table Expression)
- Window Functions (RANK)
- Correlated Subqueries
- Sorting & Filtering

---

##  Key Business Insights Extracted
1. Top 10 best-value products by discount
2. High-MRP products currently out of stock
3. Revenue estimation per category
4. Categories offering highest average discount
5. Premium products priced above category average
6. Inventory weight distribution by category

---

##  Database Schema

Table: `zepto`

| Column Name | Data Type |
|------------|----------|
| sku_id | SERIAL PRIMARY KEY |
| category | VARCHAR |
| name | VARCHAR |
| mrp | NUMERIC |
| discountPercent | NUMERIC |
| availableQuantity | INTEGER |
| discountedSellingPrice | NUMERIC |
| weightInGms | INTEGER |
| outOfStock | BOOLEAN |
| quantity | INTEGER |

---

##  Tools Used
- PostgreSQL
- pgAdmin
- Git & GitHub

---

##  Author
Vamshi Raj
