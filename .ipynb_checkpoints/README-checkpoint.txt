# SQL Business Analytics Project

## Overview
Analyzed a simulated retail business database (customers + orders) using SQL 
to extract business insights — revenue trends, top customers, and city-level performance.

## Tools Used
- SQLite (database)
- Python (sqlite3, pandas)
- Jupyter Notebook

## Key SQL Techniques
- Table joins (customers + orders)
- Aggregations with GROUP BY
- Window functions (RANK)
- Common Table Expressions (CTEs)

## Key Insights
- Identified top 10 customers by total spend using window functions
- Calculated revenue breakdown by product category
- Found customers spending above the average using a CTE
- Analyzed revenue distribution across cities

## Sample Query — Top Spenders Above Average
```sql
WITH customer_totals AS (
    SELECT c.name, SUM(o.quantity * o.price) AS total_spent
    FROM orders o
    JOIN customers c ON c.customer_id = o.customer_id
    GROUP BY c.name
)
SELECT * FROM customer_totals
WHERE total_spent > (SELECT AVG(total_spent) FROM customer_totals)
ORDER BY total_spent DESC
```

## How to Run
1. Clone this repo
2. Open `sql_business_analytics.ipynb` in Jupyter
3. Run all cells — the database is created and populated automatically