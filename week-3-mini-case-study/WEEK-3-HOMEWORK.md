
# Mini Case Study: A Day at RetailCo

@author: Rail Sakhaviev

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

### Task 3: Save and Share Your Work Using Git

To complete the workflow, you will use Git to manage and share your work.

In this task, you will:

* Create a GitHub repository for the case study
* Add your cleaned dataset and SQL queries
* Commit and push your work to the repository

__Outcome__: A GitHub repository containing your final files, ready to be shared and reviewed.


### Submission Checklist (Optional for Practice)

* Use this checklist to review your work before discussion or sharing.
* Case study objective and data challenges are clearly understood
* Data cleaning steps and assumptions were clearly applied in Excel
* SQL queries correctly answer the stated business questions
* Results interpreted using revenue, volume, and trend-based insights
* Key data limitations and assumptions identified
* GitHub repository created and files committed correctly
* (Optional) Summary or screenshots prepared for sharing

###  Final Reflection

Reflect on the end-to-end workflow and your analytical decisions.

1. What did this case study reveal about the importance of data cleaning before analysis?
2. How did Excel, SQL, and Git each contribute to reliable decision-making?
3. Which insights would be most valuable to a sales manager, and why?
4. What additional data would improve the quality of analysis and recommendations?
5. How could this workflow be scaled or automated in a real organization?