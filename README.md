# 📊 Sales Trend Analysis Using Aggregations

## 🧠 Objective
Analyze monthly revenue and order volume from the `online_sales` dataset to uncover sales trends over time.

## 🛠️ Tools Used
- SQL (PostgreSQL / MySQL / SQLite)
- Dataset: `online_sales` (table: `orders`)

## 📁 Dataset Overview
The `orders` table contains:
- `order_date` (DATE): Date of the order
- `amount` (NUMERIC): Revenue from the order
- `product_id` (INT): Product identifier

## 📌 Task Description
Perform time-based aggregation to:
- Calculate **monthly revenue** using `SUM(amount)`
- Calculate **monthly order volume** using `COUNT(DISTINCT order_id)`
- Group results by **year and month**
- Sort results chronologically
- Optionally filter for specific time periods
