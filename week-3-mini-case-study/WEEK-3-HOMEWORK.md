
# Mini Case Study: A Day at RetailCo

**Author:** Rail Sakhaviev  
**Submission:** Week 3 Mini Case Study — *A Day at RetailCo*

This document presents my completed work for the RetailCo case study. It walks through the full analytics workflow: cleaning messy sales data in Excel, loading and querying a MySQL database with SQL, and documenting the process for sharing via Git.

## Introduction

__Note__: This is a practice-based mini case study and will not be graded. Its purpose is to help you apply core data analysis skills using commonly used industry tools—Excel, SQL, and Git—in a realistic business scenario.

### What This Activity Is About

This activity is designed as a hands-on practice exercise. It is not graded, but it mirrors real-world data workflows commonly used in analytics teams.

### SQL: Querying a Live Database Datasets:

* [customers](datasets/customers.csv)
* [order_items](datasets/order_items.csv)
* [orders](datasets/orders.csv)
* [products](datasets/products.csv)

###  Excel: Data Cleaning Datasets:

* [Excel Demo messy customer data](datasets/source.xlsx)

## Tasks

Complete the following three tasks in order. Each task reflects a real-world step in a typical data analysis workflow.

### Task 1: Clean the Sales Data Using Excel

You are provided with a raw sales dataset that contains duplicates, inconsistent naming, formatting issues, and mixed date formats.

In this task, you will:

* Identify and remove duplicate records
* Standardize product categories, regions, and salesperson names
* Resolve spacing and capitalization issues
* Convert all dates into a consistent format

__Outcome__: A clean, structured dataset ready for analysis, saved as a new Excel file.

**Results**

Cleaning was applied to the raw [Excel Demo messy customer data](datasets/source.xlsx) file. The structured output is saved as [Clean Customer Data](result/cleaned.xlsx).

**Screenshots**

**Cleaned customer data**

![Cleaned customer data](result/excel-cleaned-customer-data.png)

**Data analysis**

![Data analysis](result/excel-data-anylisis.png)

**Pivot table**

![Pivot table](result/excel-pivot-table.png)

**Top 3 customers**

![Top 3 customers](result/excel-top-3-customers.png)

###  Task 2: Analyze Sales Performance Using SQL
Once the data is cleaned, you will analyse it using SQL in a MySQL environment.

* In this task, you will:
* Query total revenue by product category
* Identify top-selling products based on revenue and volume
* Analyze monthly sales trends to identify seasonal patterns

__Outcome__: SQL queries that answer key business questions and support data-driven insights.

The full set of SQL exercises for this task - including demo questions, practice questions, and the bonus challenge - is documented in [SQL Exercise](sql-exercise.docx).

**Results**

**Step 1: Create the database and tables**

Before running analytical queries, import the CSV datasets into MySQL and create the schema. The tables can be set up as follows:

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS shop_db
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE shop_db;

-- Create customers table
CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    city VARCHAR(100),
    join_date DATE
) ENGINE=InnoDB;

-- Create products table
CREATE TABLE products (
    product_id VARCHAR(10) PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    category VARCHAR(100),
    price DECIMAL(10, 2) NOT NULL
) ENGINE=InnoDB;

-- Create orders table
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE,
    total_amount DECIMAL(10, 2),
    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
) ENGINE=InnoDB;

-- Create order_items table
CREATE TABLE order_items (
    order_item_id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    product_id VARCHAR(10) NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL,
    CONSTRAINT fk_order_items_order
        FOREIGN KEY (order_id) REFERENCES orders(order_id),
    CONSTRAINT fk_order_items_product
        FOREIGN KEY (product_id) REFERENCES products(product_id)
) ENGINE=InnoDB;
```

**Step 2: Import CSV data into the tables**

After creating the schema, the CSV files from the [datasets](datasets/) folder were loaded into MySQL using the **Table Data Import Wizard** in MySQL Workbench:

1. Connect to the `shop_db` database in MySQL Workbench.
2. In the **Navigator** panel, expand `shop_db` → **Tables**.
3. Right-click the target table (e.g. `customers`) and select **Table Data Import Wizard**.
4. Click **Browse**, select the corresponding CSV file, then click **Next**.
5. Review the data preview and confirm that the delimiter (`,`) and encoding are correct, then click **Next**.
6. Choose **Use existing table** (the tables were already created in Step 1) and verify that the correct table is selected.
7. On the **Column Mapping** step, confirm that CSV columns match the table columns by name and order, then click **Next**.
8. Click **Next**, wait for the import to complete, then click **Finish**.

Repeat these steps for each table. Because of foreign key constraints, the tables must be imported in this order:

1. [customers](datasets/customers.csv) → `customers`
2. [products](datasets/products.csv) → `products`
3. [orders](datasets/orders.csv) → `orders` (depends on `customers`)
4. [order_items](datasets/order_items.csv) → `order_items` (depends on `orders` and `products`)

**Step 3: Questions**

**Demo Question 1: Which city has the most customers?**

**Expected result:** List of cities sorted by customer count (highest first).

**SQL query:**

```sql
SELECT
    city,
    COUNT(customer_id) AS customer_count
FROM customers
GROUP BY city
ORDER BY customer_count DESC;
```

**Result:**

| city | customer_count |
|------|----------------|
| Los Angeles | 17 |
| Boston | 15 |
| Austin | 13 |
| Chicago | 9 |
| Atlanta | 9 |
| New York | 8 |
| Miami | 8 |
| San Francisco | 8 |
| Denver | 7 |
| Seattle | 6 |

**Demo Question 2: Total revenue by product category**

**Expected result:** Electronics, Furniture, and Stationery with their total revenue.

**SQL query:**

```sql
SELECT
    p.category,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM products p
         LEFT JOIN order_items oi ON oi.product_id = p.product_id
GROUP BY p.category
ORDER BY revenue DESC;
```

**Result:**

| category | revenue |
|----------|---------|
| Electronics | 220,994.55 |
| Furniture | 106,634.82 |
| Stationery | 23,723.90 |

**Question 1: Top 5 customers by total spending**

**Concepts:** JOIN, SUM, GROUP BY, ORDER BY, LIMIT

**Expected result:** Top 5 customers with their names, cities, and total spending.

**SQL query:**

```sql
SELECT
    c.customer_id,
    c.name,
    c.city,
    SUM(o.total_amount) AS total_spending
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name, c.city
ORDER BY total_spending DESC
LIMIT 5;
```

**Result:**

| customer_id | name | city | total_spending |
|-------------|------|------|----------------|
| 97 | Amy Taylor | Austin | 11,701.32 |
| 74 | Brian Smith | Miami | 11,328.15 |
| 35 | Laura Torres | Boston | 9,628.15 |
| 83 | Amy Evans | Los Angeles | 8,774.37 |
| 96 | Gregory Taylor | Chicago | 8,687.13 |

**Question 2: Most ordered product**

**Expected result:** The single most ordered product with its category and quantity sold.

**SQL query:**

```sql
SELECT
    p.category,
    p.product_name,
    SUM(oi.quantity) AS quantity
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
GROUP BY p.product_id, p.product_name, p.category
ORDER BY quantity DESC
LIMIT 1;
```

**Result:**

| category | product_name | quantity |
|----------|--------------|----------|
| Stationery | Envelopes (100) | 140 |

**Question 3: Orders per month in 2023**

**Expected result:** 12 rows showing each month of 2023 with order counts.

**SQL query:**

```sql
SELECT
    MONTH(order_date) AS month_number,
    MONTHNAME(order_date) AS month_name,
    COUNT(*) AS order_count
FROM orders
WHERE YEAR(order_date) = 2023
GROUP BY MONTH(order_date), MONTHNAME(order_date)
ORDER BY MONTH(order_date);
```

**Result:**

| month_name | order_count |
|------------|-------------|
| January | 28 |
| February | 19 |
| March | 20 |
| April | 25 |
| May | 31 |
| June | 20 |
| July | 20 |
| August | 17 |
| September | 17 |
| October | 23 |
| November | 27 |
| December | 24 |

**Bonus: Average order value by city**

**Expected result:** 10 cities with their order count and average order value.

**SQL query:**

```sql
SELECT
    c.city,
    COUNT(o.order_id) AS order_count,
    ROUND(AVG(o.total_amount), 2) AS avg_order_value
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.city
ORDER BY avg_order_value DESC
LIMIT 10;
```

**Result:**

| city | order_count | avg_order_value |
|------|-------------|-----------------|
| Denver | 31 | 972.87 |
| Miami | 43 | 935.54 |
| Los Angeles | 75 | 840.58 |
| Austin | 63 | 783.84 |
| Atlanta | 38 | 703.28 |
| New York | 50 | 659.85 |
| San Francisco | 35 | 601.20 |
| Chicago | 54 | 589.50 |
| Seattle | 26 | 507.77 |
| Boston | 85 | 502.90 |

### Task 3: Save and Share Your Work Using Git

To complete the workflow, you will use Git to manage and share your work.

In this task, you will:

* Create a GitHub repository for the case study
* Add your cleaned dataset and SQL queries
* Commit and push your work to the repository

__Outcome__: A GitHub repository containing your final files, ready to be shared and reviewed.

**Results**

All Week 3 deliverables are version-controlled in the [advanced-program-in-generative-ai-and-ml](https://github.com/sahaviev/advanced-program-in-generative-ai-and-ml) repository. Work was committed in two pull requests:

1. [PR #1 — WEEK-3: excel homework + initial](https://github.com/sahaviev/advanced-program-in-generative-ai-and-ml/pull/1) — initial repository setup, cleaned Excel dataset (`result/cleaned.xlsx`), and Task 1 screenshots.
2. [PR #2 — WEEK-3: sql homework](https://github.com/sahaviev/advanced-program-in-generative-ai-and-ml/pull/2) — SQL exercise documentation (`sql-exercise.docx`) and Task 2 query results in this homework file.

Both PRs were merged into `main`, making the repository ready for review and sharing.

### Submission Checklist (Optional for Practice)

Use this checklist to review your work before discussion or sharing.

- [x] Case study objective and data challenges are clearly understood
- [x] Data cleaning steps and assumptions were clearly applied in Excel
- [x] SQL queries correctly answer the stated business questions
- [x] Results interpreted using revenue, volume, and trend-based insights
- [x] Key data limitations and assumptions identified
- [x] GitHub repository created and files committed correctly
- [x] (Optional) Summary or screenshots prepared for sharing

###  Final Reflection

Reflect on the end-to-end workflow and your analytical decisions.

1. **What did this case study reveal about the importance of data cleaning before analysis?**

   Raw data had duplicates, inconsistent categories, mixed date formats, and spacing issues. Without cleaning first, aggregations and rankings would be unreliable — for example, the same customer could appear multiple times and inflate spending totals. Cleaning in Excel created a trustworthy foundation before any SQL analysis.

2. **How did Excel, SQL, and Git each contribute to reliable decision-making?**

   Excel handled exploratory cleaning and quick visual checks (pivot tables, top customers). SQL scaled the analysis across normalized tables with joins and aggregations — revenue by category, monthly trends, and customer rankings. Git preserved the full workflow in version control, with separate PRs for Excel and SQL work, so results are reproducible and easy to review.

3. **Which insights would be most valuable to a sales manager, and why?**

   Revenue by category (Electronics at ~$221K vs. Stationery at ~$24K) shows where to focus sales effort. Top customers by spending (e.g. Amy Taylor, Brian Smith) highlight accounts worth retaining. Monthly order trends (peak in May, dip in August–September) support staffing and campaign timing. Average order value by city (Denver highest at ~$973) suggests where high-value selling strategies work best.

4. **What additional data would improve the quality of analysis and recommendations?**

   Product margins, return/cancellation rates, and salesperson or channel attribution would separate revenue from profitability. Customer acquisition dates and repeat-purchase flags would clarify loyalty vs. one-time buyers. Inventory levels and promotion calendars would explain seasonal dips and volume spikes (e.g. why Envelopes lead by units but not revenue).

5. **How could this workflow be scaled or automated in a real organization?**

   Replace manual Excel cleaning with scripted ETL (Python/pandas or dbt) on a schedule. Load data into a warehouse (e.g. Snowflake or BigQuery) and run SQL via dashboards or BI tools. Use CI/CD on Git for query tests and documentation. A pipeline from source systems → staging → analytics tables would keep insights current without repeating manual imports.