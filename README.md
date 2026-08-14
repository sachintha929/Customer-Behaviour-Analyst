# Customer Shopping Behavior Analysis

### An End-to-End Data Analytics Project Using Python, PostgreSQL, SQL & Power BI

---

## 📌 Project Overview

This project analyzes customer shopping behavior using a transactional dataset containing **3,900 purchase records** across multiple product categories.

The project follows an end-to-end data analytics workflow, starting from raw data inspection, cleaning, and transformation using **Python and Pandas**, followed by structured data storage and business analysis using **PostgreSQL and SQL**.

The final analytical results are presented through an interactive **Power BI dashboard**, providing a clear view of customer behavior, purchasing patterns, product performance, discounts, subscription behavior, and customer loyalty.

The main purpose of this project is to transform raw customer transaction data into meaningful business insights that can support data-driven decision-making.

---

## 🎯 Business Problem

A retail company wants to better understand its customers' shopping behavior in order to improve sales, customer engagement, and long-term customer loyalty.

The company is interested in identifying patterns related to:

- Customer spending
- Product preferences
- Product categories
- Discount usage
- Customer loyalty
- Subscription behavior
- Purchasing frequency
- Customer demographics
- Product ratings
- Shipping preferences

### Main Business Question

> **How can the company leverage customer shopping data to identify purchasing trends, improve customer engagement, and optimize marketing, promotional, and product strategies?**

---

## 🎯 Project Objectives

The main objectives of this project are to:

- Clean and prepare the raw customer shopping dataset using Python and Pandas.
- Handle missing values and improve data quality.
- Transform the dataset into an analysis-ready format.
- Create additional analytical features such as customer age groups and purchase frequency in days.
- Store the prepared dataset in a PostgreSQL database.
- Analyze customer behavior using SQL.
- Identify customer spending and revenue patterns.
- Analyze product performance and customer ratings.
- Evaluate discount and promotional purchasing behavior.
- Segment customers based on previous purchasing behavior.
- Analyze subscription and repeat purchasing behavior.
- Build an interactive Power BI dashboard.
- Generate business insights from the analysis.
- Provide actionable business recommendations.

---

## 📊 Dataset Description

The dataset contains **3,900 customer shopping transactions** and **18 original variables**.

### Main Variables

| Variable | Description |
|---|---|
| Customer ID | Unique customer identifier |
| Age | Customer age |
| Gender | Customer gender |
| Item Purchased | Product purchased |
| Category | Product category |
| Purchase Amount (USD) | Amount spent on the purchase |
| Location | Customer location |
| Size | Product size |
| Color | Product color |
| Season | Season of purchase |
| Review Rating | Customer review rating |
| Subscription Status | Customer subscription status |
| Shipping Type | Selected shipping method |
| Discount Applied | Whether a discount was applied |
| Promo Code Used | Whether a promotional code was used |
| Previous Purchases | Number of previous purchases |
| Payment Method | Payment method used |
| Frequency of Purchases | Customer purchasing frequency |

---

## 🛠️ Tools & Technologies

### Programming & Data Preparation
- Python
- Pandas
- NumPy
- Jupyter Notebook

### Database & SQL
- PostgreSQL
- SQL
- SQLAlchemy
- psycopg2

### Data Visualization
- Power BI

### Version Control
- Git
- GitHub

---

## 🔄 Project Workflow

```text
Raw Dataset
     ↓
Data Inspection
     ↓
Data Cleaning
     ↓
Data Transformation
     ↓
Feature Engineering
     ↓
PostgreSQL Database
     ↓
SQL Business Analysis
     ↓
Power BI Dashboard
     ↓
Business Insights
     ↓
Business Recommendations
```

---

# 🐍 1. Data Preparation Using Python

Python and Pandas were used to inspect, clean, and transform the raw customer shopping dataset.

### Main Data Preparation Steps

- Loaded the raw CSV dataset using Pandas.
- Inspected the dataset structure using `head()` and `info()`.
- Performed descriptive statistical analysis using `describe()`.
- Checked for missing values.
- Identified missing values in the `Review Rating` column.
- Filled missing review ratings using the mean rating of the corresponding product category.
- Standardized column names.
- Removed redundant columns.
- Created customer age groups.
- Converted purchasing frequency into an approximate number of days.
- Connected Python to PostgreSQL using SQLAlchemy.
- Loaded the prepared dataset into PostgreSQL.

### Feature Engineering

Two additional analytical features were created:

**Age Group**

Customers were divided into four age groups:

- Young Adult
- Adult
- Middle-aged
- Senior

**Purchase Frequency in Days**

Purchasing frequency categories were converted into approximate day intervals to support further analysis.

---

# 🗄️ 2. PostgreSQL Database

The cleaned and transformed dataset was stored in a PostgreSQL database named:

```text
customer_shopping
```

The main table created for analysis was:

```text
customer
```

Python and SQLAlchemy were used to load the prepared dataset into PostgreSQL.

---

# 📊 3. SQL Data Analysis

SQL was used to answer key business questions and identify customer and product trends.

The analysis included:

### 3.1 Revenue Generated by Gender

Compared the number of purchase records and total revenue generated by male and female customers.

### 3.2 Discount Users with Above-Average Spending

Identified customers who used discounts while spending more than the overall average purchase amount.

### 3.3 Top 5 Products by Average Review Rating

Identified the five products with the highest average customer review ratings.

### 3.4 Average Purchase Amount by Shipping Type

Compared the average purchase amount between Standard and Express shipping customers.

### 3.5 Subscriber vs. Non-Subscriber Spending

Compared:

- Average spending
- Total revenue
- Number of customers

between subscribers and non-subscribers.

### 3.6 Products with the Highest Discount Rate

Identified products with the highest percentage of purchases made using discounts.

### 3.7 Customer Segmentation Based on Previous Purchases

Customers were segmented into:

- **New** – 1 previous purchase
- **Returning** – 2–10 previous purchases
- **Loyal** – More than 10 previous purchases

### 3.8 Top 3 Products Within Each Category

Identified the most frequently purchased products within each product category.

### 3.9 Repeat Buyers and Subscription Behavior

Analyzed whether customers with more than five previous purchases were more likely to subscribe.

### 3.10 Revenue Contribution by Age Group

Compared total revenue generated by different customer age groups.

Detailed SQL queries, outputs, and interpretations are available in:

```text
sql/customer_analysis.sql
sql/SQL_Analysis_Results.md
```

---

# 📈 4. Power BI Dashboard

The prepared customer shopping dataset was connected to **Power BI** to create an interactive dashboard for visualizing customer behavior and business performance.

The dashboard provides an overview of:

- Total revenue
- Customer purchasing behavior
- Customer demographics
- Product performance
- Discount usage
- Subscription behavior
- Customer loyalty
- Purchasing patterns

Interactive filters and visualizations allow users to explore the data from different perspectives.

The Power BI dashboard file is available in:

```text
powerbi/Customer_Shopping_Behavior_Dashboard.pbix
```

---

# 🔎 5. Key Findings

The analysis generated several important findings from the customer shopping dataset.

### Revenue by Gender

Male customers generated higher total revenue than female customers, with:

- **Male:** $157,890
- **Female:** $75,191

Male customers also represented a larger number of purchase records.

### Product Ratings

The five products with the highest average review ratings were:

| Product | Average Rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

### Shipping Behavior

Customers using Express Shipping had a slightly higher average purchase amount:

- **Express:** $60.48
- **Standard:** $58.46

### Subscription Behavior

Non-subscribers had a slightly higher average spending amount:

- **Non-subscribers:** $59.87
- **Subscribers:** $59.49

Therefore, subscribers did not spend more on average in this dataset.

### Customer Loyalty

The customer segmentation showed:

| Customer Segment | Customers |
|---|---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

The dataset contains a large proportion of repeat and loyal customers.

### Discount Usage

The products with the highest discount rates were:

| Product | Discount Rate |
|---|---:|
| Hat | 50% |
| Sneakers | 49% |
| Coat | 49% |
| Sweater | 48% |
| Pants | 47% |

### Revenue by Age Group

| Age Group | Total Revenue |
|---|---:|
| Young Adult | $62,143 |
| Middle-aged | $59,197 |
| Adult | $55,978 |
| Senior | $55,763 |

Young Adults generated the highest total revenue among the four age groups.

### Repeat Buyers and Subscription

Among customers with more than five previous purchases:

- **Non-subscribers:** 2,518
- **Subscribers:** 958

Therefore, repeat purchasing did not automatically correspond to subscription membership in this dataset.

---

# 💡 6. Business Recommendations

Based on the analysis, the following recommendations can be considered:

### Strengthen Customer Loyalty Programs

Since the dataset contains a large number of loyal customers, the company should focus on retention strategies such as loyalty rewards, personalized offers, and exclusive benefits.

### Improve Subscription Value

Subscribers did not show higher average spending than non-subscribers. The company could review the benefits offered through the subscription program and introduce incentives that encourage higher spending and repeat purchases.

### Use Targeted Discount Strategies

Discount usage should be targeted toward products and customer segments where promotions can generate additional sales rather than relying on broad discounts across all products.

### Focus on High-Performing Products

Products with high purchase volumes and strong customer ratings should receive greater attention in marketing campaigns, inventory planning, and promotional strategies.

### Target High-Value Customer Segments

The Young Adult segment generated the highest total revenue. The company could develop targeted marketing campaigns and product offers specifically for this customer group.

### Encourage New Customers to Become Returning Customers

Only a small number of customers were classified as new customers. The company could use first-purchase incentives, personalized recommendations, and follow-up campaigns to encourage new customers to make additional purchases.

### Optimize Shipping Strategies

Since Express Shipping customers had a slightly higher average purchase amount, the company could investigate whether premium shipping options can be used as an additional revenue opportunity.

---

# ✅ 7. Conclusion

This project demonstrates an end-to-end data analytics workflow using Python, PostgreSQL, SQL, and Power BI to analyze customer shopping behavior.

The analysis transformed raw transactional data into structured and meaningful information about customer spending, product performance, discount usage, subscription behavior, purchasing frequency, and customer loyalty.

The SQL analysis provided answers to key business questions, while the Power BI dashboard transformed these findings into interactive visualizations for easier business interpretation.

Overall, the project demonstrates how data analytics can help organizations understand customer behavior, identify important purchasing trends, improve customer engagement, and support data-driven marketing and product decisions.

---

# 📁 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── python/
│   └── data_preparation.ipynb
│
├── sql/
│   ├── customer_analysis.sql
│   └── SQL_Analysis_Results.md
│
├── powerbi/
│   └── Customer_Shopping_Behavior_Dashboard.pbix
│
├── report/
│   └── Customer_Shopping_Behavior_Analysis.pdf
│
└── README.md
```

---

# 📄 Project Deliverables

| Deliverable | File |
|---|---|
| Python Data Preparation | `python/data_preparation.ipynb` |
| SQL Analysis | `sql/customer_analysis.sql` |
| SQL Results & Interpretation | `sql/SQL_Analysis_Results.md` |
| Power BI Dashboard | `powerbi/Customer_Shopping_Behavior_Dashboard.pbix` |
| Project Report | `report/Customer_Shopping_Behavior_Analysis.pdf` |
| Project Documentation | `README.md` |

---

# 👤 Author

**Sachintha Iduranga**

Financial Mathematics & Industrial Statistics

---

## ⭐ Project Summary

**Dataset:** 3,900 customer transactions  
**Main Tools:** Python, PostgreSQL, SQL, Power BI  
**Focus:** Customer Behavior, Sales Analysis, Product Analysis, Customer Loyalty & Business Insights
