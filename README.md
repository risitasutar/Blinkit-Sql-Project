# 🛒 Blinkit SQL Project

## 📌 Overview
The **Blinkit SQL Project** focuses on analyzing sales, outlet, and product data using SQL to uncover actionable insights into business performance.  
This project demonstrates how SQL can be used for **data exploration, cleaning, and advanced analytics** using real-world retail data.

---

## 🎯 Objectives
- To analyze the sales performance of Blinkit across various outlets.  
- To identify top-performing products and outlets.  
- To understand the relationship between **outlet type, location, and size** with overall sales.  
- To apply **advanced SQL techniques** such as CTEs, subqueries, and window functions.  

---

## 🧩 Dataset Description
The dataset consists of around **8,000 records** with the following columns:

| Column Name | Description |
|--------------|-------------|
| `Item_Identifier` | Unique ID for each item |
| `Item_Fat_Content` | Fat content category (Low Fat / Regular) |
| `Item_Type` | Category/type of item sold |
| `Item_Weight` | Weight of the product |
| `Item_Visibility` | Visibility percentage of item in store |
| `Outlet_Identifier` | Unique ID for each outlet |
| `Outlet_Establishment_Year` | Year the outlet was established |
| `Outlet_Size` | Size of the outlet (Small / Medium / Large) |
| `Outlet_Location_Type` | Location category (Tier 1, Tier 2, Tier 3) |
| `Outlet_Type` | Type of outlet (Supermarket, Grocery Store, etc.) |
| `total_sales` | Total sales value |
| `Rating` | Average rating of the item |

---

## 🧠 SQL Analyses Performed

### 1. Overall Sales and Rating Summary  
**Objective:** Get total and average sales metrics for the entire dataset.  
```sql
SELECT SUM(total_sales) AS Total_Sales,
       AVG(Rating) AS Avg_Rating
FROM blinkit_data;
