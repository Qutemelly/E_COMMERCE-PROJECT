# E-Commerce Data Analysis Project — MySQL

## Project Overview

This project uses **MySQL** to explore and analyse an e-commerce database. The SQL work covers database inspection, data preparation, customer behaviour, product and category performance, and sales and revenue analysis.

The project is designed to turn transactional data into useful business insights that can support decisions around customer engagement, product performance, and revenue growth.

## Tools Used

- **MySQL**
- **MySQL Workbench**
- **SQL**

## Database Structure

The database is named `ecommerce_main` and contains seven tables:

1. `categories`
2. `customers`
3. `products`
4. `orders`
5. `order_items`
6. `payments`
7. `returns`

## Project Workflow

### 1. Database setup and data preparation

The SQL script:

- Creates and selects the `ecommerce_main` database.
- Renames imported ID columns that contain an unwanted character-order mark (`ï»¿`).
- Adds new date and datetime columns.
- Converts customer signup dates and order/shipping timestamps into SQL date formats.
- Checks blank shipping-date values and compares the original and converted columns.

### 2. Database understanding

The queries inspect the database tables and columns, count records in the main tables, and examine primary-key and foreign-key definitions.

### 3. Customer analysis

The customer queries explore:

- Customer names and email addresses.
- Customer registrations by year.
- Customer distribution by country.
- The countries with the most registered customers.
- Loyalty-tier distribution and customers without a loyalty tier.
- Marketing opt-in status.
- Duplicate email addresses.
- Customers who have never placed an order.
- Customers with the highest number of orders.

### 4. Product and category analysis

The product queries explore:

- Products and their category names.
- Product counts by category.
- The most expensive products.
- Average product prices by category.
- Discontinued and currently available products.
- Product profit and profit margin.
- Categories with the most products.
- Differences between current and historical product prices.
- Parent categories and subcategories.

### 5. Sales and revenue analysis

The sales queries calculate:

- Total quantity of products sold.
- Gross revenue from order items.
- Revenue by product and category.
- The highest-revenue products.
- Monthly revenue and the month with the highest revenue.
- Average order value.
- Total discounts given.
- Customers generating the highest revenue.

## SQL Script

The complete SQL script used for the work is included below. Run it in MySQL Workbench after importing the seven source tables into your MySQL environment.

> **Note:** The script reflects the queries and preparation steps in this project file. It includes Sections A–D and the question numbers present in the original script.

```sql
create database ecommerce_main;
use ecommerce_main;

-- Renaming the column ids correctly

 ALTER TABLE categories
RENAME COLUMN ï»¿category_id To category_id;

ALTER TABLE customers
RENAME COLUMN ï»¿customer_id TO customer_id;

ALTER TABLE products
RENAME COLUMN ï»¿product_id TO product_id;

ALTER TABLE orders
RENAME COLUMN ï»¿order_id TO order_id;

ALTER TABLE order_items
RENAME COLUMN ï»¿order_item_id TO order_item_id;

ALTER TABLE payments
RENAME COLUMN ï»¿payment_id TO payment_id;

ALTER TABLE returns
RENAME COLUMN ï»¿return_id TO return_id;

-- adding new columns and changing the date formats

ALTER TABLE customers
ADD COLUMN signup_date_new DATE;

UPDATE customers
SET signup_date_new =
    STR_TO_DATE(signup_date, '%W, %M %e, %Y');
 
 use ecommerce_main;
SELECT
    signup_date,
    signup_date_new
FROM customers
LIMIT 10;

ALTER TABLE orders
ADD COLUMN ordered_at_new DATETIME,
ADD COLUMN shipped_at_new DATETIME;

alter table orders
modify column ordered_at_new datetime,
modify column shipped_at_new datetime;

UPDATE orders
SET ordered_at_new = DATE_FORMAT(
    STR_TO_DATE(ordered_at, '%m/%d/%Y %H:%i'),
    '%Y-%m-%d %H:%i:%s'
);
    
    
UPDATE orders
SET shipped_at_new = DATE_FORMAT(
    STR_TO_DATE(shipped_at, '%m/%d/%Y %H:%i'),
    '%Y-%m-%d %H:%i:%s'
);

SELECT COUNT(*)
FROM orders
WHERE shipped_at = '';

DESCRIBE orders;

SELECT shipped_at,
shipped_at_new
FROM orders
LIMIT 20;

UPDATE orders
SET shipped_at_new = CASE
    WHEN shipped_at IS NULL OR TRIM(shipped_at) = '' THEN NULL
    ELSE DATE_FORMAT(
        STR_TO_DATE(shipped_at, '%m/%d/%Y %H:%i'),
        '%Y-%m-%d %H:%i:%s'
    )
END;

-- SECTION A: DATABASE UNDERSTANDING
-- Q1.Display all seven tables in the database.

USE ecommerce_main;
SHOW TABLES;

-- Q2.Display all columns in the customers table.
describe customers;
show columns from customers;
show full columns from customers;

-- Q3. Count the total number of customers
SELECT COUNT(*) AS total_customers FROM customers;

-- Q4. Count the total number of products
SELECT COUNT(*) AS total_products FROM products;

-- Q5. Count the total number of orders
SELECT COUNT(*) AS total_orders FROM orders;

-- Q6. Count the total number of order_items
SELECT COUNT(*) AS total_order_items FROM order_items;

-- Q7. Count the total number of payment attempts
SELECT COUNT(*) AS total_payments FROM payments;

-- Q8. Count the total number of returned items
SELECT COUNT(*) AS total_returns FROM returns;

-- Q9. Identify the primary keys and foreign keys in all seven tables.
show create table categories;
show create table customers;
show create table products;
show create table orders;
show create table order_items;
show create table payments;
show create table returns;


-- SECTION B: CUSTOMER ANALYSIS
-- Q11.Display the full names and email addresses of all customers.

select concat(first_name," ",last_name) as full_name,
email
from customers;


-- Q12. Find customers who registered within a particular year.
select *
from customers
where signup_date_new >= '2023-01-01'
and signup_date_new < '2024-01-01';

select count(*) as total_customers
from customers
where signup_date_new >= '2023-01-01'
and signup_date_new < '2024-01-01';


-- Q13. Count the number of customers in each country.
select country,
count(*) as total_customers
from customers
group by country
order by total_customers desc;


-- Q14. Find the five countries with the highest number of registered customers.
select country,
count(*) as total_customers
from customers
group by country
order by total_customers desc
limit 5;


-- Q15. Count customers according to their loyalty tier.
select loyalty_tier,
count(*) as total_customers
from customers
group by loyalty_tier
order by total_customers desc;


-- Q16. Find customers who have not enrolled in the loyalty programme.
select customer_id,
first_name,
last_name,
email
from customers
where loyalty_tier is null
OR TRIM(loyalty_tier) = '';


-- Q17. Identify customers who have opted into marketing.
SELECT DISTINCT marketing_opt_in
FROM customers;

select marketing_opt_in,
count(*) as total_customers
from customers
group by marketing_opt_in;

select *
from customers
where marketing_opt_in = 'true';


-- Q18. Identify email addresses associated with more than one customer account.
select email,
COUNT(*) AS email_count
from customers
group by email
having count(*) > 1
ORDER BY email_count DESC;


-- Q19. Find customers who have never placed an order.
select *
from customers
left join orders
on customers.customer_id = orders.customer_id
where orders.customer_id is NULL;


-- Q20. Find the top 20 customers based on the number of orders they have placed.
select customers.customer_id,
first_name,
last_name,
count(orders.customer_id) as total_orders
from customers
inner join orders
on customers.customer_id = orders.customer_id
group by customers.customer_id,
first_name,
last_name
ORDER BY total_orders DESC
LIMIT 20;


-- SECTION C: PRODUCT AND CATEGORY ANALYSIS
-- Q21. Display all products alongside their category names.
select product_id,
product_name,
category_name
from products
inner join categories
on products.category_id = categories.category_id;


-- Q22. Count the number of products in each category.
select category_name,
count(products.product_id) as total_products
from categories
left join products
on categories.category_id = products.category_id
group by categories.category_id,
category_name
order by total_products desc;


-- Q23. Find the 10 most expensive products
select *
from products
order by unit_price desc
limit 10;


-- Q24. Calculate the average product price for each category.
select categories.category_id,
category_name,
avg(products.unit_price) as average_price
from categories
inner join products
on categories.category_id = products.category_id
group by categories.category_id,
category_name
order by average_price desc;


-- Q25. Identify products that have been discontinued
SELECT
    product_id,
    product_name,
    discontinued_at
FROM products
WHERE discontinued_at IS NOT NULL
  AND TRIM(discontinued_at) <> '';
  
  
-- Q26. Find products that are still available for sale.
SELECT
    product_id,
    product_name,
    unit_price
FROM products
WHERE discontinued_at IS NULL
   OR TRIM(discontinued_at) = '';
   
   
-- Q27. Calculate the profit margin of each product using
SELECT
    product_id,
    product_name,
    unit_price,
    unit_cost,
    (unit_price - unit_cost) AS profit,
    ((unit_price - unit_cost) / unit_price) * 100 AS profit_margin
FROM products
WHERE unit_price > 0
ORDER BY profit_margin DESC;


-- Q28. Identify the five categories with the highest number of products.
SELECT category_name,
    COUNT(product_id) AS total_products
FROM categories
INNER JOIN products
    ON categories.category_id = products.category_id
GROUP BY category_name
ORDER BY total_products DESC
LIMIT 5;


-- Q29. Find products whose current selling price differs from their historical selling price in order_items
SELECT DISTINCT
    products.product_id,
    product_name,
    products.unit_price AS current_price,
    order_items.unit_price AS historical_price
FROM products 
INNER JOIN order_items 
    ON products.product_id = order_items.product_id
WHERE products.unit_price <> order_items.unit_price
ORDER BY product_name;


-- Q30. Display the parent categories and their respective subcategories.
SELECT
    parent.category_name AS parent_category,
    child.category_name AS subcategory
FROM categories AS parent
LEFT JOIN categories AS child
    ON parent.category_id = child.parent_category_id
ORDER BY parent.category_name;



-- SECTION D: SALES AND REVENUE ANALYSIS
-- Q41. Calculate the total quantity of products sold.
SELECT
    SUM(quantity) AS total_quantity_sold
FROM order_items;


-- Q42. Calculate the gross revenue generated from all order items.
SELECT
    SUM(quantity * unit_price) AS gross_revenue
FROM order_items;


-- Q43. Calculate revenue generated by each product.
SELECT
    products.product_id AS product_id,
    products.product_name,
    SUM(order_items.quantity * order_items.unit_price) AS total_revenue
FROM products
INNER JOIN order_items
    ON products.product_id = order_items.product_id
GROUP BY
    products.product_id,
    products.product_name
ORDER BY total_revenue DESC;


-- Q44. Calculate revenue generated by each category.
SELECT
    categories.category_name,
    SUM(order_items.quantity * order_items.unit_price) AS total_revenue
FROM categories
INNER JOIN products
    ON categories.category_id = products.category_id
INNER JOIN order_items
    ON products.product_id = order_items.product_id
GROUP BY categories.category_name
ORDER BY total_revenue DESC;


-- Q45. Identify the 10 highest-revenue products.
SELECT
    products.product_id,
    products.product_name,
    SUM(order_items.quantity * order_items.unit_price) AS total_revenue
FROM products
INNER JOIN order_items
    ON products.product_id = order_items.product_id
GROUP BY
    products.product_id,
    products.product_name
ORDER BY total_revenue DESC
LIMIT 10;


-- Q46. Calculate monthly revenue.
SELECT
    DATE_FORMAT(
        STR_TO_DATE(orders.ordered_at, '%m/%d/%Y %H:%i'),
        '%Y-%m'
    ) AS sales_month,
    SUM(order_items.quantity * order_items.unit_price) AS monthly_revenue
FROM orders
INNER JOIN order_items
    ON orders.order_id = order_items.order_id
GROUP BY sales_month
ORDER BY sales_month;


-- Q47. Identify the month with the highest revenue
SELECT
    DATE_FORMAT(
        STR_TO_DATE(orders.ordered_at, '%m/%d/%Y %H:%i'),
        '%Y-%m'
    ) AS sales_month,
    SUM(order_items.quantity * order_items.unit_price) AS monthly_revenue
FROM orders
INNER JOIN order_items
    ON orders.order_id = order_items.order_id
GROUP BY sales_month
ORDER BY monthly_revenue DESC
LIMIT 1;


-- Q48. Calculate the average order value
SELECT
    SUM(order_items.quantity * order_items.unit_price)
    / COUNT(DISTINCT orders.order_id) AS average_order_value
FROM orders
INNER JOIN order_items
    ON orders.order_id = order_items.order_id;
    
    
-- Q49. Calculate the total discount given to customers
SELECT
    SUM(discount_amount) AS total_discount_given
FROM order_items;


-- Q50. Identify customers who have generated the highest revenue
SELECT
    customers.customer_id,
    customers.first_name,
    customers.last_name,
    SUM(order_items.quantity * order_items.unit_price) AS total_revenue
FROM customers
INNER JOIN orders
    ON customers.customer_id = orders.customer_id
INNER JOIN order_items
    ON orders.order_id = order_items.order_id
GROUP BY
    customers.customer_id,
    customers.first_name,
    customers.last_name
ORDER BY total_revenue DESC
LIMIT 10;
```

## Key SQL Concepts Demonstrated

- Database and table management: `CREATE DATABASE`, `USE`, `SHOW TABLES`, `DESCRIBE`, `ALTER TABLE`
- Data cleaning and conversion: `STR_TO_DATE`, `DATE_FORMAT`, `TRIM`, `CASE`
- Aggregation: `COUNT`, `SUM`, `AVG`
- Filtering and sorting: `WHERE`, `HAVING`, `ORDER BY`, `LIMIT`
- Table relationships: `INNER JOIN`, `LEFT JOIN`
- Grouping: `GROUP BY`
- Data quality checks: duplicate email checks, blank date checks, and null-value checks
- Calculated metrics: profit, profit margin, revenue, and average order value

## Business Value

The analysis can help an e-commerce business understand its customer base, identify valuable customers, monitor product and category performance, evaluate revenue trends, and review discount activity. These insights can inform customer-retention initiatives, product decisions, and sales planning.

## Author

**Finance Professional | Data Analyst**

Interested in using data to solve business problems and support better decision-making through SQL, Excel, and Power BI.
