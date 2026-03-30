# 🛒 Zepto Data Analysis Project

A **SQL-based data analysis project** that explores product inventory, pricing patterns, discounts, and stock availability using a dataset inspired by the quick-commerce platform Zepto.

This project demonstrates how **data analysts work with real-world e-commerce datasets** by performing **data cleaning, exploration, and business insight generation using SQL**.

---

# 📌 Project Overview

The goal of this project is to analyze an **e-commerce product dataset** and extract meaningful insights that can help businesses improve **pricing strategies, inventory management, and product availability**.

This project simulates a real-world **data analyst workflow**, including:

- Creating and structuring a database
- Cleaning and preparing raw data
- Performing Exploratory Data Analysis (EDA)
- Writing SQL queries to generate business insights
- Understanding pricing and inventory trends

---

# 📂 Repository Structure

```
zepto-data-analysis-project
│
├── zepto.csv
│   Raw dataset containing product inventory data
│
├── SQL Zepto Data Analysis Project.sql
│   SQL queries used for data analysis and insights
│
└── README.md
    Project documentation
```

---

# 📊 Dataset Description

The dataset represents an **e-commerce inventory system** where each row corresponds to a **product SKU (Stock Keeping Unit)**.

### Dataset Columns

| Column | Description |
|------|-------------|
| sku_id | Unique identifier for each product |
| name | Product name |
| category | Product category |
| mrp | Maximum Retail Price |
| discountPercent | Discount percentage applied |
| discountedSellingPrice | Final price after discount |
| availableQuantity | Available stock quantity |
| weightInGms | Product weight in grams |
| outOfStock | Indicates if the product is out of stock |
| quantity | Number of units per package |

---

# ⚙️ Project Workflow

## 1️⃣ Database Creation

A SQL table was created to store the dataset.

```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150),
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  availableQuantity INTEGER,
  discountedSellingPrice NUMERIC(8,2),
  weightInGms INTEGER,
  outOfStock BOOLEAN,
  quantity INTEGER
);
```

---

# 🔍 Exploratory Data Analysis (EDA)

The following exploratory steps were performed:

- Checking total number of products
- Identifying unique product categories
- Finding products that are out of stock
- Detecting duplicate product names
- Understanding price ranges across categories

---

# 🧹 Data Cleaning

Data cleaning steps included:

- Removing products with invalid prices
- Handling missing values
- Validating discount calculations
- Checking stock availability consistency

---

# 📈 Business Insights Generated

Several analytical queries were written to generate business insights such as:

### 🏷️ Top Discounted Products
Identify products with the highest discount percentages.

### 📦 Out-of-Stock High Value Products
Find expensive products that are currently unavailable.

### 💰 Category Revenue Potential
Estimate revenue opportunities by category.

### 📊 Average Discount by Category
Analyze which product categories receive the highest discounts.

### ⚖️ Best Value Products
Identify products with the best **price per gram value**.

### 📦 Inventory Distribution
Understand stock distribution across different categories.

---

# 🛠️ Tools & Technologies Used

- **SQL**
- **PostgreSQL / MySQL / SQL Server**
- **CSV Dataset**
- **Database Query Tools**

---

# 🎯 Skills Demonstrated

This project showcases key **Data Analyst skills**, including:

- SQL Query Writing
- Data Cleaning
- Exploratory Data Analysis
- Business Insight Generation
- Database Design
- Analytical Thinking

---

# 🚀 How to Run This Project

### 1️⃣ Clone the repository

```bash
git clone https://github.com/rajaparupa2004-bit/zepto-data-analysis-project.git
```

### 2️⃣ Import the dataset

Import the `zepto.csv` file into your SQL database.

### 3️⃣ Run the SQL queries

Execute the SQL file:

```
SQL Zepto Data Analysis Project.sql
```

### 4️⃣ Explore insights

Run the queries to analyze pricing, discounts, and inventory patterns.

---

# 📌 Future Improvements

Possible extensions of this project:

- Create **Power BI or Tableau dashboards**
- Perform deeper analysis using **Python (Pandas)**
- Build **sales forecasting models**
- Create **inventory optimization insights**

---



⭐ If you found this project useful, feel free to **star the repository**!
