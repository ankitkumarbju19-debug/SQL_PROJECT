# 🍕 Pizza Sales SQL Analysis Project

## 📌 Project Overview

This project analyzes a **Pizza Sales Dataset** using **SQL** to extract meaningful business insights.
The analysis focuses on order volume, revenue generation, popular pizza types, and category-level demand.

The goal of this project is to practice **SQL querying, aggregations, joins, and data analysis** while solving real-world business questions.

---

# 📂 Dataset Description

The dataset contains information about pizza sales and is divided into multiple related tables:

* **orders** – Stores order ID and order date/time
* **order_details** – Contains quantity and pizza ID for each order
* **pizzas** – Contains pizza ID, size, and price
* **pizza_types** – Contains pizza name and category

These tables are connected using **primary and foreign keys**, allowing relational analysis.

---

# 🔎 SQL Analysis Questions

## 🟢 Basic Analysis

### 1️⃣ Retrieve the total number of orders placed

```sql
SELECT COUNT(order_id) AS total_orders
FROM orders;
```

---

### 2️⃣ Calculate the total revenue generated from pizza sales

```sql
SELECT SUM(order_details.quantity * pizzas.price) AS total_revenue
FROM order_details
JOIN pizzas 
ON order_details.pizza_id = pizzas.pizza_id;
```

---

### 3️⃣ Identify the highest-priced pizza

```sql
SELECT pizza_types.name, pizzas.price
FROM pizzas
JOIN pizza_types 
ON pizzas.pizza_type_id = pizza_types.pizza_type_id
ORDER BY pizzas.price DESC
LIMIT 1;
```

---

### 4️⃣ Identify the most common pizza size ordered

```sql
SELECT pizzas.size, COUNT(order_details.order_details_id) AS order_count
FROM order_details
JOIN pizzas 
ON order_details.pizza_id = pizzas.pizza_id
GROUP BY pizzas.size
ORDER BY order_count DESC
LIMIT 1;
```

---

### 5️⃣ List the top 5 most ordered pizza types along with their quantities

```sql
SELECT pizza_types.name, SUM(order_details.quantity) AS total_quantity
FROM order_details
JOIN pizzas 
ON order_details.pizza_id = pizzas.pizza_id
JOIN pizza_types 
ON pizzas.pizza_type_id = pizza_types.pizza_type_id
GROUP BY pizza_types.name
ORDER BY total_quantity DESC
LIMIT 5;
```

---

# 🟡 Intermediate Analysis

### 6️⃣ Find the total quantity of each pizza category ordered

```sql
SELECT 
    pizza_types.category,
    SUM(order_details.quantity) AS quantity
FROM pizza_types
JOIN pizzas 
    ON pizza_types.pizza_type_id = pizzas.pizza_type_id
JOIN order_details 
    ON pizzas.pizza_id = order_details.pizza_id
GROUP BY pizza_types.category;
```

---

# 📊 Key Insights

* The dataset helps identify **best-selling pizza types**.
* We can determine **customer preference by pizza size**.
* Category analysis helps understand **which pizza category drives the most sales**.
* Revenue calculations allow **business performance evaluation**.

---

# 🛠 Tools Used

* **MySQL**
* **MySQL Workbench**
* **GitHub** (for version control and portfolio)

---

# 🚀 How to Use

1. Import the dataset into **MySQL**.
2. Create the required tables.
3. Run the SQL queries provided in this repository.
4. Modify queries to explore deeper insights.

---

# 🎯 Project Purpose

This project demonstrates:

* SQL **Joins**
* **Aggregations (SUM, COUNT)**
* **Grouping & Sorting**
* **Business Data Analysis**

It can be used as a **portfolio project for Data Analyst roles**.

---

⭐ If you like this project, feel free to fork or star the repository.
