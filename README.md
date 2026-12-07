# SQL Business Reporting & Cohort Analysis

## Project Overview
A collection of practical SQL queries solving real-world business analytics tasks: customer retention, revenue growth (MoM), RFM segmentation, and top-performing product ranking.

## Tech Stack
* **SQL Dialects:** PostgreSQL / SQLite
* **Key Techniques:** CTEs (`WITH`), Window Functions (`LAG`, `RANK`, `SUM() OVER`), Self-Joins, Conditional Aggregation (`CASE WHEN`)

---

### 1. Month-over-Month (MoM) Revenue Growth
Calculates monthly revenue and percentage growth compared to the previous month using the `LAG()` window function.

```sql
WITH MonthlySales AS (
    SELECT 
        DATE_TRUNC('month', order_date) AS sales_month,
        SUM(total_amount) AS revenue
    FROM orders
    WHERE status = 'completed'
    GROUP BY 1
)
SELECT 
    sales_month,
    revenue,
    LAG(revenue) OVER (ORDER BY sales_month) AS prev_month_revenue,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY sales_month)) * 100.0 / 
        NULLIF(LAG(revenue) OVER (ORDER BY sales_month), 0), 
        2
    ) AS mom_growth_pct
FROM MonthlySales
ORDER BY sales_month;
```

### 2. Customer Retention (Cohort Analysis)
Tracks how many users return to make a repeat purchase in the months following their first order.

```sql
WITH FirstOrder AS (
    SELECT 
        customer_id,
        DATE_TRUNC('month', MIN(order_date)) AS cohort_month
    FROM orders
    GROUP BY customer_id
),
UserActivities AS (
    SELECT 
        o.customer_id,
        f.cohort_month,
        EXTRACT(MONTH FROM AGE(DATE_TRUNC('month', o.order_date), f.cohort_month)) AS month_number
    FROM orders o
    JOIN FirstOrder f ON o.customer_id = f.customer_id
)
SELECT 
    cohort_month,
    month_number,
    COUNT(DISTINCT customer_id) AS active_users
FROM UserActivities
GROUP BY 1, 2
ORDER BY 1, 2;
```

### 3. Top-3 Products per Category
Ranks products within each category by total revenue without collapsing rows using `DENSE_RANK()`.

```sql
WITH ProductStats AS (
    SELECT 
        category,
        product_name,
        SUM(quantity * unit_price) AS total_revenue,
        DENSE_RANK() OVER (PARTITION BY category ORDER BY SUM(quantity * unit_price) DESC) AS rnk
    FROM order_items
    GROUP BY category, product_name
)
SELECT category, product_name, total_revenue, rnk
FROM ProductStats
WHERE rnk <= 3;
```
