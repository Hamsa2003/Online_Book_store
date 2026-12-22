## 📌 Project Overview

The Online Bookstore Sales Analysis project is an SQL-based data analytics project designed to analyse bookstore sales, customer purchasing behaviour, book inventory, and revenue performance.

The project uses a relational database consisting of Books, Customers, and Orders tables. It demonstrates the application of basic and advanced SQL queries to transform raw data into meaningful business insights and support data-driven decision-making.

## 🎯 Project Objectives

- Analyse bookstore sales and revenue performance.
- Understand customer purchasing behaviour.
- Identify frequently ordered books and popular genres.
- Evaluate book pricing and inventory availability.
- Identify high-value and repeat customers.
- Monitor remaining stock after order fulfilment.
- Apply SQL concepts to real-world business problems.

## 🛠️ Tools and Technologies

| Technology | Purpose |
|------------|---------|
| SQL | Data querying and analysis |
| PostgreSQL | Relational database management |
| CSV | Dataset storage |
| GitHub | Version control and project documentation |

## 📂 Dataset Description

The project primarily consists of three interconnected datasets.

### 1. Books Dataset

Contains information about books available in the bookstore.

| Column | Description |
|--------|-------------|
| Book_ID | Unique book identifier |
| Title | Name of the book |
| Author | Author of the book |
| Genre | Book category |
| Published_Year | Publication year |
| Price | Price of the book |
| Stock | Available inventory |

### 2. Customers Dataset

Contains customer information and geographical details.

| Column | Description |
|--------|-------------|
| Customer_ID | Unique customer identifier |
| Name | Customer name |
| Email | Email address |
| Phone | Contact number |
| City | Customer city |
| Country | Customer country |

### 3. Orders Dataset

Contains bookstore transaction details.

| Column | Description |
|--------|-------------|
| Order_ID | Unique order identifier |
| Customer_ID | Customer reference |
| Book_ID | Book reference |
| Order_Date | Date of purchase |
| Quantity | Number of books ordered |
| Total_Amount | Total order value |

## 🗄️ Database Architecture

```mermaid
erDiagram
    BOOKS ||--o{ ORDERS : contains
    CUSTOMERS ||--o{ ORDERS : places

    BOOKS {
        int Book_ID PK
        varchar Title
        varchar Author
        varchar Genre
        int Published_Year
        decimal Price
        int Stock
    }

    CUSTOMERS {
        int Customer_ID PK
        varchar Name
        varchar Email
        varchar Phone
        varchar City
        varchar Country
    }

    ORDERS {
        int Order_ID PK
        int Customer_ID FK
        int Book_ID FK
        date Order_Date
        int Quantity
        decimal Total_Amount
    }
```

The database uses primary and foreign keys to establish relationships between books, customers, and orders.

## 🔍 SQL Analysis

The project contains 20 analytical SQL queries divided into basic and advanced analysis.

### Basic SQL Analysis

1. Retrieve books belonging to the Fiction genre.
2. Identify books published after 1950.
3. Retrieve customers located in Canada.
4. Analyse orders placed in November 2023.
5. Calculate total available book inventory.
6. Identify the most expensive book.
7. Retrieve orders containing multiple copies of a book.
8. Identify orders exceeding $20.
9. Retrieve all unique book genres.
10. Identify the book with the lowest stock.
11. Calculate total sales revenue.

### Advanced SQL Analysis

1. Calculate total books sold by genre.
2. Determine the average price of Fantasy books.
3. Identify customers who placed at least two orders.
4. Identify the most frequently ordered book.
5. Retrieve the three highest-priced Fantasy books.
6. Analyse total book sales by author.
7. Identify cities associated with orders exceeding $30.
8. Identify the customer with the highest total spending.
9. Calculate remaining inventory after order fulfilment.

## 💻 SQL Concepts Implemented

- Database and table creation
- Primary and foreign keys
- SELECT statements
- WHERE conditions
- DISTINCT
- ORDER BY
- LIMIT
- BETWEEN operator
- GROUP BY
- HAVING clause
- INNER JOIN
- LEFT JOIN
- Aggregate functions: SUM, AVG, COUNT
- COALESCE function
- Data filtering and aggregation
- Relational database management

## 📊 Sample SQL Queries

### Total Sales Revenue

```sql
SELECT SUM(total_amount) AS total_revenue
FROM Orders;
```

### Total Books Sold by Genre

```sql
SELECT
    b.Genre,
    SUM(o.Quantity) AS Total_Books_Sold
FROM Orders o
JOIN Books b
    ON o.Book_ID = b.Book_ID
GROUP BY b.Genre
ORDER BY Total_Books_Sold DESC;
```

### Highest-Spending Customer

```sql
SELECT
    c.Customer_ID,
    c.Name,
    SUM(o.Total_Amount) AS Total_Spent
FROM Customers c
JOIN Orders o
    ON c.Customer_ID = o.Customer_ID
GROUP BY c.Customer_ID, c.Name
ORDER BY Total_Spent DESC
LIMIT 1;
```

### Remaining Book Inventory

```sql
SELECT
    b.Book_ID,
    b.Title,
    b.Stock,
    COALESCE(SUM(o.Quantity), 0) AS Books_Sold,
    b.Stock - COALESCE(SUM(o.Quantity), 0)
        AS Remaining_Stock
FROM Books b
LEFT JOIN Orders o
    ON b.Book_ID = o.Book_ID
GROUP BY b.Book_ID, b.Title, b.Stock
ORDER BY Remaining_Stock;
```

## 📈 Key Performance Indicators

| KPI | Business Purpose |
|-----|------------------|
| Total Revenue | Measure sales performance |
| Books Sold | Evaluate product demand |
| Available Stock | Monitor inventory |
| Repeat Customers | Understand customer retention |
| Average Book Price | Evaluate pricing |
| Most Ordered Book | Identify popular products |
| Highest Customer Spending | Identify high-value customers |
| Genre-wise Sales | Understand category performance |

## 💡 Business Insights

The SQL analysis enables the bookstore to:

- Identify high-demand book categories.
- Understand customer purchasing patterns.
- Recognise valuable and repeat customers.
- Evaluate sales performance across authors and genres.
- Identify low-stock products requiring attention.
- Support inventory planning and pricing decisions.
- Develop targeted marketing strategies based on customer activity.

## 📁 Repository Structure

```text
Online_Book_store/
│
├── Books.csv
├── Customers.csv
├── Orders.csv
├── Queries.sql
├── employee_data.csv
├── employee_data with error.csv
└── README.md
```

The employee datasets are additional files included in the repository and are separate from the core bookstore analysis.

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/Hamsa2003/Online_Book_store.git
```

### Step 2: Create a Database

Open PostgreSQL or pgAdmin and create a database.

```sql
CREATE DATABASE online_bookstore;
```

### Step 3: Create Tables

Connect to the newly created database and execute the table creation statements provided in `Queries.sql`.

### Step 4: Import Datasets

Import the following CSV files into their respective tables using pgAdmin or PostgreSQL:

- Books.csv
- Customers.csv
- Orders.csv

Import Books and Customers before importing Orders to maintain foreign key relationships.

### Step 5: Execute SQL Queries

Run the remaining analytical queries in `Queries.sql` to explore sales, customer behaviour, revenue, and inventory performance.

## 🎓 Skills Demonstrated

- SQL Programming
- Data Analysis
- Exploratory Data Analysis
- Relational Database Design
- Database Management
- Business Intelligence
- Customer Analysis
- Sales Analysis
- Inventory Analysis
- Analytical Problem-Solving
- Data-Driven Decision-Making

## 🔮 Future Enhancements

- Develop an interactive Power BI dashboard.
- Implement monthly and yearly sales trend analysis.
- Perform customer segmentation using RFM analysis.
- Introduce advanced SQL window functions and CTEs.
- Develop automated inventory monitoring.
- Implement sales forecasting using Python.

## 📝 Conclusion

This project demonstrates how SQL can be used to analyse bookstore transactions and convert structured data into actionable business insights.

By combining database management, data querying, aggregation, and relational analysis, the project provides a foundation for understanding sales performance, customer behaviour, and inventory management.

## 👩‍💻 Author

**Hamsaveni P**

Aspiring Data Analyst | SQL | Python | Power BI | Excel

- GitHub: [Hamsa2003](https://github.com/Hamsa2003)
- LinkedIn: [Hamsaveni P](https://www.linkedin.com/in/hamsaveni-p-050ab02a9/)

---

⭐ If you find this project useful, consider giving this repository a star!
