
## 📌 Project Overview

Online Bookstore Analytics is an end-to-end Data Analytics and Business Intelligence project designed to analyse bookstore sales, customer behaviour, book performance, inventory availability and revenue trends.

The project combines SQL-based data analysis with interactive Power BI dashboards to transform raw transactional data into meaningful and actionable business insights.

A five-page interactive Power BI report was developed using data cleaning, Power Query, star schema data modelling, DAX calculations, time intelligence and advanced visualisation techniques.

The dashboard enables business stakeholders to monitor key performance indicators, identify sales opportunities, understand customer purchasing patterns and improve inventory management.

---

## 🎯 Business Objectives

- Analyse overall bookstore revenue and sales performance.
- Identify monthly, quarterly and yearly sales trends.
- Determine top-performing books, authors and genres.
- Understand customer behaviour and purchasing patterns.
- Measure customer retention and repeat purchase rates.
- Identify low-stock and out-of-stock books.
- Analyse geographical sales and customer distribution.
- Provide transaction-level insights through interactive reporting.
- Support data-driven business decision-making.

---

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| SQL | Data querying, aggregation and business analysis |
| Power BI Desktop | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and time intelligence |
| CSV | Source datasets |
| Data Modelling | Star schema and table relationships |
| GitHub | Version control and project documentation |

---

## 📂 Dataset Description

The project uses three primary datasets containing bookstore information, customer details and transactional records.

### 1. Books Dataset

Contains information about 500 books.

| Column | Description |
|---|---|
| Book_ID | Unique book identifier |
| Title | Name of the book |
| Author | Author of the book |
| Genre | Book category |
| Published_Year | Year of publication |
| Price | Selling price of the book |
| Stock | Available inventory quantity |

### 2. Customers Dataset

Contains information about 500 registered customers.

| Column | Description |
|---|---|
| Customer_ID | Unique customer identifier |
| Name | Customer name |
| Email | Customer email address |
| Phone | Customer contact number |
| City | Customer city |
| Country | Customer country |

### 3. Orders Dataset

Contains 500 order records.

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Customer_ID | Customer reference |
| Book_ID | Book reference |
| Order_Date | Date of purchase |
| Quantity | Number of books purchased |
| Total_Amount | Total transaction amount |

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[Raw CSV Datasets] --> B[Data Cleaning and Validation]
    B --> C[SQL Data Analysis]
    B --> D[Power Query Transformation]
    D --> E[Star Schema Data Modelling]
    E --> F[DAX Measures and Calculations]
    F --> G[Power BI Dashboard Development]
    G --> H[Interactive Reporting]
    C --> I[Business Insights]
    H --> I
    I --> J[Data-Driven Decision Making]
```

---

## 🧹 Data Cleaning and Transformation

The datasets were prepared for analysis using Power Query.

Data preparation activities included:

- Importing CSV datasets into Power BI.
- Reviewing data quality and consistency.
- Checking duplicate records.
- Checking missing and null values.
- Assigning appropriate data types.
- Standardising date and numerical fields.
- Validating primary and foreign keys.
- Creating calculated columns.
- Creating a dedicated Date table.
- Preparing relationships between datasets.
- Creating inventory stock classifications.

---

## 🗄️ SQL Data Analysis

SQL was used to explore the bookstore datasets and answer business-related questions.

### Key SQL Concepts

- SELECT statements
- WHERE conditions
- GROUP BY and HAVING
- ORDER BY
- Aggregate functions
- Table joins
- Subqueries
- Revenue analysis
- Customer analysis
- Inventory analysis

### Business Analysis Areas

- Total bookstore revenue.
- Total books sold.
- Best-selling books and genres.
- Top-performing authors.
- Customer purchase behaviour.
- Customer spending patterns.
- Geographical sales distribution.
- Inventory availability.

The SQL queries are available in:

[View SQL Queries](Queries.sql)

---

## 🔗 Data Modelling

The Power BI report follows a Star Schema architecture to support efficient filtering, aggregation and analytical reporting.

### Fact Table

- Orders

### Dimension Tables

- Books
- Customers
- Date

```mermaid
erDiagram
    BOOKS ||--o{ ORDERS : contains
    CUSTOMERS ||--o{ ORDERS : places
    DATE ||--o{ ORDERS : records

    BOOKS {
        int Book_ID PK
        string Title
        string Author
        string Genre
        decimal Price
        int Stock
        int Published_Year
    }

    CUSTOMERS {
        int Customer_ID PK
        string Name
        string Country
        string City
    }

    ORDERS {
        int Order_ID PK
        int Book_ID FK
        int Customer_ID FK
        date Order_Date FK
        int Quantity
        decimal Total_Amount
    }

    DATE {
        date Date PK
        int Year
        string Month
        string Quarter
    }
```

### Table Relationships

| Dimension Table | Fact Table | Relationship |
|---|---|---|
| Books | Orders | One-to-Many |
| Customers | Orders | One-to-Many |
| Date | Orders | One-to-Many |

All relationships use single-direction filtering from dimension tables to the fact table.

---

## 🧮 DAX Measures and Calculations

DAX measures were developed to calculate key performance indicators and support dynamic business analysis.

### Total Revenue

```dax
Total Revenue =
SUM(Orders[Total_Amount])
```

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT(Orders[Order_ID])
```

### Total Books Sold

```dax
Total Books Sold =
SUM(Orders[Quantity])
```

### Active Customers

```dax
Active Customers =
DISTINCTCOUNT(Orders[Customer_ID])
```

### Average Order Value

```dax
Average Order Value =
DIVIDE([Total Revenue], [Total Orders], 0)
```

### Books per Order

```dax
Books per Order =
DIVIDE([Total Books Sold], [Total Orders], 0)
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(Customers[Customer_ID])
```

### Repeat Customers

```dax
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(Orders[Customer_ID]),
        CALCULATE(DISTINCTCOUNT(Orders[Order_ID])) > 1
    )
)
```

### Repeat Customer Rate

```dax
Repeat Customer Rate =
DIVIDE([Repeat Customers], [Active Customers], 0)
```

### Revenue per Active Customer

```dax
Revenue per Active Customer =
DIVIDE([Total Revenue], [Active Customers], 0)
```

### Available Stock

```dax
Available Stock =
SUM(Books[Stock])
```

### Inventory Value

```dax
Inventory Value =
SUMX(
    Books,
    Books[Price] * Books[Stock]
)
```

### Previous Year Revenue

```dax
Previous Year Revenue =
IF(
    HASONEVALUE('Date'[Year]),
    CALCULATE(
        [Total Revenue],
        SAMEPERIODLASTYEAR('Date'[Date])
    ),
    BLANK()
)
```

### Year-over-Year Growth

```dax
YoY Growth % =
VAR PreviousRevenue = [Previous Year Revenue]
RETURN
    IF(
        NOT ISBLANK(PreviousRevenue) &&
        PreviousRevenue <> 0,
        DIVIDE(
            [Total Revenue] - PreviousRevenue,
            PreviousRevenue
        ),
        BLANK()
    )
```

### Stock Status — Calculated Column

```dax
Stock Status =
SWITCH(
    TRUE(),
    Books[Stock] = 0, "Out of Stock",
    Books[Stock] <= 10, "Low Stock",
    "In Stock"
)
```

---

## 📊 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Revenue | 75.63K |
| Total Orders | 500 |
| Total Books Sold | 2,697 |
| Total Customers | 500 |
| Active Customers | 307 |
| Repeat Customers | 139 |
| One-Time Customers | 168 |
| Repeat Customer Rate | 45.28% |
| Average Order Value | 151.26 |
| Revenue per Active Customer | 246.35 |
| Orders per Active Customer | 1.63 |
| Books per Order | 5.39 |
| Total Book Titles | 500 |
| Available Stock | 25,056 |
| Average Book Price | 27.37 |
| Low Stock Books | 59 |
| Out of Stock Books | 5 |
| In Stock Books | 436 |
| Inventory Value at Selling Price | 684.64K |

---

## 📈 Power BI Dashboard

The Power BI report consists of five interactive dashboard pages designed using a professional black and teal colour theme.

### 1️⃣ Executive Overview

Provides a high-level overview of overall bookstore performance.

**Key Features:**

- Total Revenue
- Total Orders
- Total Books Sold
- Active Customers
- Average Order Value
- Available Stock
- Monthly Revenue Trend
- Revenue by Genre
- Best-Selling Books
- Top 5 Countries by Revenue

**Interactive Filters:**

Year, Month, Genre and Country.

<!-- Add Executive Overview screenshot here -->

---

### 2️⃣ Sales Analysis

Provides detailed insights into sales performance and revenue trends.

**Key Features:**

- Total Revenue
- Total Orders
- Total Books Sold
- Average Order Value
- Previous Year Revenue
- Year-over-Year Growth
- Quarterly Revenue Comparison
- Revenue vs Previous Year
- Best Authors by Revenue
- Books Sold by Genre

**Business Purpose:**

Identify revenue trends, seasonal patterns and high-performing book categories.

<!-- Add Sales Analysis screenshot here -->

---

### 3️⃣ Customer Analysis

Focuses on customer engagement, purchasing behaviour and retention.

**Key Features:**

- Total Customers
- Active Customers
- Repeat Customers
- Repeat Customer Rate
- Revenue per Active Customer
- Orders per Active Customer
- Monthly Active Customers
- Customer Segmentation
- Top 5 Customers by Revenue
- Top Countries by Active Customers

**Business Purpose:**

Identify valuable customers, understand repeat purchasing behaviour and support customer retention strategies.

<!-- Add Customer Analysis screenshot here -->

---

### 4️⃣ Books & Inventory Analysis

Provides insights into book availability, pricing and inventory management.

**Key Features:**

- Total Books
- Available Stock
- Average Book Price
- Low Stock Books
- Out of Stock Books
- Inventory Value
- Available Stock by Genre
- Stock Status Distribution
- Average Book Price by Genre
- Low and Out of Stock Books Table

**Stock Classification:**

| Stock Quantity | Status |
|---|---|
| 0 | Out of Stock |
| 1–10 | Low Stock |
| Above 10 | In Stock |

Conditional formatting is used to highlight inventory items requiring immediate attention.

**Business Purpose:**

Support inventory planning, stock replenishment and product availability.

<!-- Add Books and Inventory screenshot here -->

---

### 5️⃣ Detailed Transaction Report

Provides transaction-level information for deeper business analysis.

**Key Features:**

- Total Revenue
- Total Orders
- Total Books Sold
- Active Customers
- Average Order Value
- Books per Order

**Transaction Details:**

- Order ID
- Order Date
- Customer Name
- Country
- Book Title
- Author
- Genre
- Unit Price
- Quantity
- Revenue

The report includes interactive slicers, conditional formatting, revenue data bars and drill-through functionality.

**Business Purpose:**

Enable users to investigate individual transactions and analyse filtered sales records.

<!-- Add Detailed Report screenshot here -->

---

## ⚡ Advanced Power BI Features

### Interactive Slicers

Users can dynamically filter report visuals based on relevant fields, including:

- Year
- Month
- Genre
- Country
- Author
- Customer Name
- Book Title
- Published Year
- Stock Status

### Page Navigation

Navigation buttons allow users to move seamlessly between all five report pages.

### Clear All Filters

Each report page includes a Clear All Filters button to reset slicer selections.

### Drill-Through Functionality

Users can navigate from supported summary visuals to the Detailed Transaction Report for deeper analysis.

### Time Intelligence

DAX time intelligence calculations support previous-year revenue analysis and year-over-year comparisons.

### Conditional Formatting

Conditional formatting highlights inventory risks and improves the readability of transaction-level revenue values.

### Dynamic KPI Cards

KPI cards respond to applicable slicers and report interactions.

### Professional Dashboard Design

- Black background.
- Teal accent colours.
- Consistent typography.
- Structured visual layouts.
- Interactive charts and tables.
- User-friendly navigation.

---

## 💡 Key Business Insights

### Sales Performance

- The bookstore generated approximately 75.63K in total revenue across 500 orders.
- A total of 2,697 books were sold.
- Customers purchased approximately 5.39 books per order.
- The average order value was 151.26.

### Genre Performance

| Genre | Books Sold |
|---|---:|
| Mystery | 504 |
| Science Fiction | 447 |
| Fantasy | 446 |
| Romance | 439 |
| Non-Fiction | 351 |
| Biography | 285 |
| Fiction | 225 |

Mystery was the best-selling genre by quantity, followed by Science Fiction and Fantasy.

### Customer Behaviour

- Out of 500 registered customers, 307 placed orders.
- 139 active customers made repeat purchases.
- 168 active customers made a single purchase.
- The repeat customer rate was 45.28%.
- The average revenue per active customer was 246.35.

### Inventory Performance

- The bookstore has 25,056 available stock units.
- 436 book titles have sufficient stock.
- 59 book titles have low stock.
- 5 book titles are out of stock.
- The total inventory value at selling prices is approximately 684.64K.

---

## 📋 Business Recommendations

Based on the analysis, the following actions are recommended:

- Prioritise replenishment of low-stock and out-of-stock books.
- Maintain adequate inventory for high-demand genres such as Mystery.
- Introduce targeted loyalty programmes to encourage repeat purchases.
- Develop campaigns to re-engage customers who have not placed orders.
- Analyse high-revenue countries to identify potential growth opportunities.
- Use monthly and quarterly revenue trends to support promotional planning.
- Monitor inventory availability and sales performance regularly.

---

## 📁 Repository Structure

The core project files include:

```text
Online_Book_store/
│
├── Books.csv
├── Customers.csv
├── Orders.csv
├── Queries.sql
└── README.md
```

Additional Power BI deliverables:

- Power BI Desktop report (.pbix)
- Exported dashboard report (.pdf)
- Executive Overview screenshot
- Sales Analysis screenshot
- Customer Analysis screenshot
- Books & Inventory screenshot
- Detailed Report screenshot
- Data Model screenshot

---

## 🚀 How to Use This Project

### SQL Analysis

1. Clone the repository:

```bash
git clone https://github.com/Hamsa2003/Online_Book_store.git
```

2. Import the CSV datasets into a compatible SQL database.
3. Open the Queries.sql file.
4. Execute the queries to explore the bookstore data.

### Power BI Dashboard

1. Download the Power BI report file from the repository once uploaded.
2. Open the PBIX file using Power BI Desktop.
3. Update the dataset source paths if required.
4. Refresh the data.
5. Explore the five dashboard pages.
6. Use slicers, navigation buttons and drill-through functionality to interact with the report.

---

## 🎓 Skills Demonstrated

- Data Analysis
- Business Intelligence
- SQL Querying
- Data Cleaning
- Data Transformation
- Exploratory Data Analysis
- Power BI Dashboard Development
- Power Query
- DAX
- Star Schema Data Modelling
- Time Intelligence
- KPI Development
- Customer Segmentation
- Sales Analysis
- Inventory Management
- Data Visualisation
- Business Reporting
- Analytical Problem-Solving
- Data Storytelling

---

## 🔮 Future Enhancements

- Implement sales forecasting.
- Introduce RFM customer segmentation.
- Develop inventory demand forecasting.
- Integrate automated data refresh.
- Publish the report to Power BI Service.
- Implement Row-Level Security.
- Connect the dashboard to a live SQL database.
- Develop advanced customer retention analysis.

---

## 📝 Conclusion

The Online Bookstore Analytics project demonstrates how SQL and Power BI can be combined to transform raw transactional data into actionable business insights.

Through data preparation, star schema modelling, DAX calculations and interactive dashboard development, the project provides a comprehensive view of sales performance, customer behaviour and inventory availability.

The report supports informed business decisions while demonstrating practical skills in data analytics, business intelligence, data visualisation and analytical problem-solving.

---

## 👩‍💻 Author

**Hamsaveni P**

Aspiring Data Analyst | Business Intelligence Enthusiast

[![GitHub](https://img.shields.io/badge/GitHub-Hamsa2003-181717?style=for-the-badge&logo=github)](https://github.com/Hamsa2003)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hamsaveni%20P-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/hamsaveni-p-050ab02a9)

---

## ⭐ Support

If you found this project useful, consider giving the repository a star.

Thank you for exploring my Online Bookstore Analytics project!

---

<p align="center">
  Developed by Hamsaveni P | Data Analytics & Business Intelligence
</p>
