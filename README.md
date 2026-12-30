# Customer Shopping Behavior Analysis 📊

An end-to-end Data Analytics project focused on analyzing customer shopping behavior using **Python, MySQL, SQL, and Power BI**. The project workflow includes data cleaning and feature engineering using Python, storing the processed data into a MySQL database, performing SQL-based business analysis, and building an interactive Power BI dashboard for business insights and visualization.

---

# 🚀 Project Workflow

```text
CSV Dataset → Python Data Cleaning → MySQL Database Integration → SQL Analysis → Power BI Dashboard
```

---

# 🗂️ Data Source & Limitations

**Source:** [Customer Shopping Trends Dataset](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset) by Sourav Banerjee (Kaggle).

**This is synthetic data.** The dataset description states that it was generated using ChatGPT for learning and practice. The findings in this project demonstrate an analysis workflow and do not describe real customer behaviour.

**Size:** 3,900 rows and 18 columns, one record per customer.

**Limitations**

- **Gender, subscription and discounts are entangled.** No female customer is subscribed or received a discount, and every subscriber is male and received a discount. Their separate effects cannot be measured.
- **No dates.** Trends and customer retention cannot be analyzed.
- **No cost data.** Profit and the cost of discounts cannot be measured.
- **Assumption:** "Bi-Weekly" is treated as every 14 days.

---

# 🛠️ Tools & Technologies Used

- Python
- Pandas
- MySQL
- SQL
- SQLAlchemy
- PyMySQL
- Power BI
- VS Code Jupyter Notebook

---

# 📂 Project Files

```text
customer_behavior_analysis.ipynb
customer_shopping_behavior_analysis.sql
customer_behavior_dashboard.pbix
customer_shopping_behavior.csv
README.md
```

---

# ⚙️ Project Workflow Explained

## 1️⃣ Data Cleaning & Feature Engineering (Python)

Performed using Python and Pandas:

- Loaded dataset using Pandas
- Checked missing values and dataset information
- Filled missing values using category-wise median
- Renamed and formatted columns
- Created `age_group` feature using quartile segmentation
- Converted purchase frequency into number of days
- Removed redundant columns
- Prepared cleaned dataset for database integration

---

## 2️⃣ MySQL Database Integration

- Connected Python with MySQL using SQLAlchemy & PyMySQL
- Uploaded cleaned dataset into MySQL database
- Created structured database table for SQL analysis

---

## 3️⃣ SQL Business Analysis

Performed analytical SQL queries to generate business insights using:

- GROUP BY
- Aggregate Functions
- CASE WHEN
- Subqueries
- CTEs (Common Table Expressions)
- Window Functions
- Ranking Functions
- ORDER BY & LIMIT

---

# 🔍 Key Business Analysis Performed

- Revenue Analysis by Gender
- Customer Segmentation
- Subscription vs Non-Subscription Analysis
- Product Performance Analysis
- Discount Usage Analysis
- Revenue by Age Group
- Shipping Type Analysis
- Repeat Customer Analysis
- Top Customers & Product Insights

---

# 📊 Power BI Dashboard

Connected Power BI directly with the MySQL database to create an interactive business dashboard.

### Dashboard Features

- KPI Cards
- Donut Charts
- Revenue Analysis
- Customer Segmentation
- Product Performance Insights
- Interactive Slicers
- Data Labels
- Interactive Filtering

---

# 📈 Dashboard Preview

![Dashboard Screenshot](dashboard.png)

---

# 💡 Business Insights Generated

- Identified high revenue-generating product categories
- Compared spending behavior of subscribers vs non-subscribers
- Analyzed customer purchasing patterns
- Detected products with highest discount usage
- Segmented customers into New, Returning, and Loyal groups
- Evaluated customer behavior across different age groups

---

# 🎯 Project Outcome

This project demonstrates a complete end-to-end Data Analytics workflow involving:

- Data Cleaning
- Feature Engineering
- Database Integration
- SQL-Based Business Analysis
- Business Intelligence Dashboarding

The project showcases practical skills required for Data Analyst and Business Analyst roles.

---

# 👨‍💻 Author

## Himanshu

---
