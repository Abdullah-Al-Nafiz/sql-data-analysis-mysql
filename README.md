# SQL for Data Analysis (MySQL)

SQL assignments from the **AI Driven Data Analytics Career Track** at [Ostad](https://ostad.app). They go from basic querying on a real sample database to joins, aggregation and subqueries for business reporting.

| Module | Topic | Database | Skills |
|---|---|---|---|
| [Module 8](module-08-sql-fundamentals) | SQL fundamentals | Maven Movies (MySQL sample DB) | `SELECT`, `WHERE`, `AND`, `BETWEEN`, `ORDER BY` |
| [Module 9](module-09-advanced-sql) | Advanced SQL for analysis | `module9_sql`, built from scratch | `CREATE TABLE`, keys, `INNER/LEFT JOIN`, `GROUP BY`, `HAVING`, subqueries |

**Tools:** MySQL 8 · MySQL Workbench

---

## Module 8: SQL Fundamentals (Maven Movies)

**Goal:** explore an unfamiliar database and answer simple business questions about a DVD-rental company's film catalogue.

**File:** [`module-8-sql-assignment.sql`](module-08-sql-fundamentals/module-8-sql-assignment.sql)

| # | Business question | SQL used |
|---|---|---|
| 1 | What tables are in the database? | `SHOW TABLES`, `SELECT *` |
| 2 | Show the catalogue, then only title, rating and rental rate | `SELECT` with chosen columns |
| 3 | Which films are rated **PG**? | `WHERE =` |
| 4 | Which films are longer than **150 minutes**? | `WHERE >` |
| 5 | Which films cost **15–20** to replace? | `BETWEEN` |
| 6 | Which **R-rated** films rent at the premium **4.99** rate? | `WHERE … AND …` |
| 7 | Rank films from longest to shortest, and list titles A–Z | `ORDER BY DESC / ASC` |
| 8 | **Combined:** long (>120 min) PG films, longest first | `SELECT` + `WHERE` + `AND` + `ORDER BY` |

Example, the combined query:

```sql
SELECT title, rating, length, rental_rate, replacement_cost
FROM film
WHERE rating = 'PG'
  AND length > 120
ORDER BY length DESC;
```

---

## Module 9: Advanced SQL for Sales Analysis

**Goal:** design a small sales database for an electronics shop in Bangladesh, then use SQL to answer the questions a sales manager would ask.

**File:** [`module-9-advanced-sql-assignment.sql`](module-09-advanced-sql/module-9-advanced-sql-assignment.sql)

### Data model

```
Customers (Customer_ID PK, Customer_Name, City)       12 customers in 10 cities
     │ 1
     │
     │ many
Orders (Order_ID PK, Customer_ID FK, Product, Quantity, Price)   20 orders
```

The foreign key `FK_Orders_Customers` makes sure every order belongs to a real customer. Two customers have no orders on purpose, so the `LEFT JOIN` has something to show.

### Analysis and results

**1. Which products bring in the most revenue?** (`SUM(Quantity * Price)`, `GROUP BY`, `ORDER BY`)

| Product | Total Sales (Tk) |
|---|---:|
| Laptop | 370,000 |
| Smartphone | 350,000 |
| Monitor | 112,000 |
| Printer | 86,000 |
| Headphones | 22,500 |
| Router | 21,500 |
| Keyboard | 9,500 |
| Mouse | 5,550 |

> **Insight:** Laptops and smartphones make up **~67%** of total revenue (Tk 1,082,550). Accessories sell in similar quantities but add very little revenue.

**2. Which products pass Tk 100,000 in sales?** (`HAVING`) → Laptop, Smartphone, Monitor.

**3. Who are the top customers?** (`INNER JOIN` + `GROUP BY`)

| Customer | Total Sales (Tk) |
|---|---:|
| Jamil Iqbal | 215,000 |
| Rahim Islam | 172,550 |
| Tanvir Islam | 137,000 |
| Fahim Kabir | 133,000 |
| Labib Siddiq | 113,000 |

**4. Which customers spend more than the average customer?** (nested subquery)

```sql
SELECT c.Customer_Name, SUM(o.Quantity * o.Price) AS Total_Sales
FROM Customers AS c
INNER JOIN Orders AS o ON c.Customer_ID = o.Customer_ID
GROUP BY c.Customer_ID, c.Customer_Name
HAVING SUM(o.Quantity * o.Price) > (
    SELECT AVG(Customer_Total)
    FROM (SELECT SUM(Quantity * Price) AS Customer_Total
          FROM Orders
          GROUP BY Customer_ID) AS t
)
ORDER BY Total_Sales DESC;
```

The average customer spends **Tk 108,255**. The 5 customers above are above that average, and they bring in **71%** of revenue.

**5. Which customers have never ordered?** (`LEFT JOIN`) → *Sumaiya Islam* and *Moniya Begum* (Rangpur). These are good targets for a re-engagement campaign.

### Other queries in the file
- `INNER JOIN` listing every order with customer name and city
- Quantity sold per product (`SUM(Quantity)`)
- Final summary: revenue per **customer × product**, highest first

---

## How to run

1. Install [MySQL](https://dev.mysql.com/downloads/) and MySQL Workbench.
2. **Module 9:** open `module-9-advanced-sql-assignment.sql` and run it all. It creates the database, tables and data, then runs every query.
3. **Module 8:** first import the *Maven Movies* sample database (provided in the course), then run `module-8-sql-assignment.sql`.

## What I learned
- How to read an unfamiliar schema and turn a business question into a query
- How to design tables with primary and foreign keys so the data stays consistent
- The difference between `WHERE` (filters rows) and `HAVING` (filters groups)
- How a nested subquery can compare each customer with the average customer

---
*Author: **Abdullah Al Nafiz**, BBA (MIS), BRAC University*
