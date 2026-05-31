# Project 3: SQL Data Analysis

This project focuses on querying relational database tables using SQL commands in Python via the `sqlite3` engine. The goals are to filter dataset records, group transactions by specific criteria, and perform basic business aggregations.

## Features
* **Data Prep:** Cleans up missing coupon codes and standardizes date columns before passing the data to the database.
* **SQL Environment:** Creates a temporary, in-memory SQL database from an Excel spreadsheet.
* **Database Queries:** Runs structured queries using native syntax (`SELECT`, `FROM`, `WHERE`, `GROUP BY`, `ORDER BY`).

## Repository Layout
* `Dataset for Data Analytics.xlsx` - Raw transaction dataset.
* `sql_analysis.py` - Main Google Colab Python script containing the SQL queries.
* `README.md` - Project documentation.

## Running the Code in Google Colab
1. Upload your file to your Colab session and name it exactly: `Dataset for Data Analytics.xlsx`
2. Run the script cell to spin up the local SQL database and print the results.

## Summary of SQL Query Deliverables

### 1. Basic Connection Test
Extracts a handful of core data columns (`OrderID`, `CustomerID`, `Product`, `TotalPrice`) using a strict row limit to verify that the table structure loaded correctly.

### 2. Funnel Filtering (`WHERE`)
Filters out noise to catch transactions that represent higher sales values (orders over $2,000) and ensures they are limited to entries already marked as `Shipped`.

### 3. Aggregations & Grouping (`GROUP BY`)
Groups the 1,200 transaction rows into distinct product categories (Printers, Chairs, Laptops, etc.). It calculates the total number of orders using `COUNT`, total items sold using `SUM`, and averages the sale amounts using `AVG` to highlight volume trends.
