# 📊 SQL Sales Analysis Project

## 📌 Project Overview
This project is focused on performing data analysis using SQL.  
The main objective is to extract meaningful business insights from relational data using SQL queries such as JOINs, aggregations, filtering, and grouping.

This project demonstrates practical SQL skills required for a Data Analyst role.

---

## 🎯 Objectives
- Analyze customer and order data
- Identify repeat and high-value customers
- Understand purchasing behavior
- Perform data extraction using SQL queries
- Practice real-world SQL problem solving

---

## 🗂️ Dataset Description

This project uses two main tables:

### 1. Customers Table
Contains customer-related information such as:
- customer_id (Primary Key)
- customer_name
- city
- other attributes

### 2. Orders Table
Contains order-related information such as:
- order_id (Primary Key)
- customer_id (Foreign Key)
- order_date
- total_amount

---

## 🛠️ Tools & Technologies Used
- SQL (MySQL / PostgreSQL)
- Database Management System
- GitHub for version control

---

## 🔍 SQL Concepts Used
- SELECT statements
- WHERE filtering
- GROUP BY clause
- HAVING clause
- Aggregate functions (SUM, COUNT, AVG)
- JOIN operations (INNER JOIN, LEFT JOIN)

---

## 📊 Key SQL Tasks Performed

### 1. Customer Order Analysis
- Identified customers who placed multiple orders using `GROUP BY` and `COUNT()`.

### 2. High-Value Customers
- Found customers whose total spending is greater than a specific threshold.

### 3. City-wise Customer Analysis
- Used `JOIN` to combine customer and order data and analyze city-wise distribution.

### 4. Missing Data Handling
- Used `LEFT JOIN` to include customers who may not have placed any orders.

---

## 📈 Key Insights
- Identified repeat customers based on order frequency
- Found high-spending customers contributing most revenue
- Observed customer distribution across different cities
- Included customers with no orders using LEFT JOIN for complete analysis

---

## 🚀 How to Run This Project

1. Clone this repository:
```bash
git clone https://github.com/sakshiraut30/sql project - sales analysis.git


