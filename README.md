# Customer Shopping Behavior Analysis 📊

An end-to-end Data Analytics project focused on analyzing customer shopping behavior using **Python, MySQL, SQL, and Power BI**. The project workflow includes data cleaning and feature engineering using Python, storing the processed data into a MySQL database, performing SQL-based business analysis, and building an interactive Power BI dashboard for business insights and visualization.

---

# 🚀 Project Workflow

```text
CSV Dataset → Python Data Cleaning → MySQL Database Integration → SQL Analysis → Power BI Dashboard
```

---

# ❓ Business Question

Which customer segments and product categories should marketing focus on, and do subscriptions or discounts go with higher spending?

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

# ▶️ How to Run

1. Install the libraries: `pip install -r requirements.txt`
2. Create the database in MySQL: `CREATE DATABASE customer_behavior;`
3. Run `customer_behavior_analysis.ipynb` from top to bottom and enter your MySQL password when asked.
4. In MySQL, run `USE customer_behavior;` and then `customer_shopping_behavior_analysis.sql`.
5. Open `customer_behavior_dashboard.pbix` in Power BI Desktop.

---

# 📂 Project Files

```text
customer_behavior_analysis.ipynb
customer_shopping_behavior_analysis.sql
customer_behavior_dashboard.pbix
customer_shopping_behavior.csv
dashboard.png
requirements.txt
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
- Category Performance & Product Insights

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

# 💡 Key Findings

*Based on synthetic data: these show the analysis method, not real market behaviour.*

| Area | Finding |
|---|---|
| Overall | 3,900 purchases, $233,081 revenue, $59.76 average purchase |
| Category | Clothing gives 44.7% of revenue and Accessories 31.8% |
| Order value | Category revenue differs mainly because of order count; average order value is $57 to $60 |
| Gender | Male revenue ($157,890) is about twice female revenue ($75,191) because there are more male customers; average purchase is similar ($59.54 vs $60.25) |
| Subscription | 27% of customers subscribe; their average purchase ($59.49) is close to non-subscribers ($59.87) |
| Repeat buyers | 93.1% of subscribers and 90.7% of non-subscribers have 5+ previous purchases |
| Statistical tests | No significant difference in average purchase across gender, subscription, discount, shipping, age group, category or season (Welch t-test / ANOVA with Bonferroni correction) |
| Age group | Revenue ranges from $55,763 to $62,143, with similar average purchases across groups |

---

# ✅ Recommendations

*These show how the analysis would guide decisions. The data is synthetic, so test them on real data before acting.*

1. **Protect stock and visibility for Clothing and Accessories.** Together they give 76.6% of revenue.
2. **Do not assume discounts or subscriptions raise spending.** Average purchase amounts are similar with and without them. Run an A/B test before expanding either.
3. **Collect better data.** Add transaction dates and product cost, and record several purchases per customer, to measure retention and profit.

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
