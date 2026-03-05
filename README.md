# SQL-Case-Study-Sam-s-Diner
Helping Mr. Sam save his restaurant! An analytical deep-dive into customer spending and product popularity using SQL to drive data-driven business decisions.

Case Study: Sam's Diner 

**Business Task**

Mr. Sam opened a small restaurant in early 2021 selling Sushi, Curry, and Ramen. He has captured basic transaction data but needs help analyzing customer visiting patterns, spending habits, and favorite menu items to decide whether to expand his customer loyalty program.

**Dataset Overview**

The database consists of three key tables:

sales: Tracks customer_id, order_date, and product_id.

menu: Maps product_id to product_name and price.

members: Records the join_date for customers in the loyalty program.

**Key Questions & Solutions**

1. Total Amount Spent by Each Customer
How much has each customer spent in total?

SELECT 
    s.customer_id, 
    SUM(m.price) AS total_spent
FROM sales s
JOIN menu m ON s.product_id = m.product_id
GROUP BY s.customer_id;

2. Customer Visit Frequency
How many unique days has each customer visited?

SELECT 
    customer_id, 
    COUNT(DISTINCT order_date) AS days_visited
FROM sales
GROUP BY customer_id;

3. First Item Purchased
What was the first item on the menu purchased by each customer?
(Using Window Functions to handle multiple items on the first day)

WITH ordered_sales AS (
    SELECT 
        s.customer_id, 
        m.product_name,
        DENSE_RANK() OVER(PARTITION BY s.customer_id ORDER BY s.order_date) AS rank
    FROM sales s
    JOIN menu m ON s.product_id = m.product_id
)
SELECT DISTINCT customer_id, product_name
FROM ordered_sales
WHERE rank = 1;

**Insights for Mr. Sam**

Customer Loyalty: Customers A and B joined the loyalty program early, while Customer C remains a casual visitor.

Popularity: Ramen is the most-purchased item overall, making it a great candidate for promotional "loyalty points" bonuses.

Spending: Customer A is the highest spender, largely due to frequent visits in their first week.

**Tech Stack**

Database: SQL Server

Concepts: Joins, Aggregations, CTEs, Window Functions (DENSE_RANK)

**How to Use This Repo**

Run the schema.sql file to create the tables and insert sample data.

Run solutions.sql to see the analytical queries in action.
