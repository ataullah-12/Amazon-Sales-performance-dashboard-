# 🛒 Amazon E-Commerce Analytics Dashboard

### End-to-End Data Analytics Project using Python, AWS S3, and AWS QuickSight

---

## 📌 Project Overview

This project presents an end-to-end analytics solution built using real-world Amazon e-commerce sales data. The objective is to transform raw transactional data into meaningful business insights through data cleaning, feature engineering, and interactive dashboard development.

The solution demonstrates how modern analytics tools such as Python, AWS S3, and AWS QuickSight can be used to analyze sales performance, customer trends, geographic distribution, and operational efficiency.

This project showcases practical skills in data analytics, cloud integration, and business intelligence dashboard design.

---

## 🎯 Business Objectives

This dashboard answers key business questions such as:

• What is the overall sales and profit trend over time?
• Which states and cities generate the highest revenue?
• Which product categories perform best?
• How fulfilment methods impact sales performance?
• What is the profit margin distribution across orders?

These insights help businesses optimize operations, pricing, and regional strategies.

---

## 🧰 Tools and Technologies Used

| Tool           | Purpose                                |
| -------------- | -------------------------------------- |
| Python         | Data cleaning and feature engineering  |
| Pandas         | Data manipulation and preprocessing    |
| AWS S3         | Cloud storage for cleaned dataset      |
| AWS QuickSight | Interactive dashboard creation         |

---

## 🧹 Data Cleaning and Feature Engineering (Python)

The raw dataset was cleaned and enhanced using Python and Pandas.

### Cleaning Steps:

• Converted Date column to proper datetime format
• Converted Amount and Quantity to numeric format
• Removed null and invalid records
• Created Year and Month columns for time analysis
• Created Profit column using realistic profit margin simulation
• Created Profit Margin column for profitability analysis

### Example Code:

```python
import pandas as pd
import numpy as np

df = pd.read_csv("amazon_sale_report.csv", encoding="latin1")

df['Date'] = pd.to_datetime(df['Date'], errors='coerce')
df['Amount'] = pd.to_numeric(df['Amount'], errors='coerce')

df = df.dropna(subset=['Amount'])

df['Year'] = df['Date'].dt.year
df['Month'] = df['Date'].dt.month

df['Profit_Margin'] = np.random.uniform(8, 32, len(df))
df['Profit'] = df['Amount'] * df['Profit_Margin'] / 100

df.to_csv("clean_amazon_sales.csv", index=False)
```

---

## ☁️ Cloud Architecture

```
   Dataset
      ↓
Python Data Cleaning (Pandas)
      ↓
Clean CSV File
      ↓
Upload to AWS S3
      ↓
Connect AWS QuickSight
      ↓
Build Interactive Dashboard
```

---

## 📊 Dashboard Features

The dashboard consists of four analytical sections:

---

### 1️⃣ Executive Overview

• Total Sales KPI
• Total Profit KPI
• Total Orders KPI
• Sales Trend Line Chart
• Sales by Category Bar Chart

---

### 2️⃣ Geographic Analysis

• Sales by State
• Sales by City
• State vs Category Heatmap

---

### 3️⃣ Product Performance

• Category-wise Sales Treemap
• Profit vs Sales Scatter Plot
• Product Performance Table

---

### 4️⃣ Operational Analysis

• Fulfilment Performance
• Operational Sales Trends

---

## 🎛 Interactive Filters

Global filters were implemented across all dashboard tabs:

• Date
• State
• Category
• Fulfilment

These filters enable dynamic and interactive analysis.

---

## 📈 Key Insights Generated

• Identified top-performing states and cities
• Analyzed category-level revenue contribution
• Evaluated fulfilment efficiency
• Visualized profit margin distribution
• Detected seasonal sales patterns

---

## 🔄 How to Reproduce

1. Download dataset from Kaggle
2. Run Python cleaning script
3. Upload cleaned CSV to AWS S3
4. Connect dataset to AWS QuickSight
5. Create calculated fields
6. Build visuals and dashboard
7. Publish dashboard

---

## 💡 Skills Demonstrated

• Data Cleaning
• Feature Engineering
• Data Visualization
• Dashboard Development
• Cloud Analytics
• Business Intelligence
• Python Programming
• AWS Analytics Services

---

## 🚀 Project Value

This project demonstrates the ability to design and implement a complete analytics pipeline, from raw data processing to interactive business intelligence dashboards.

It reflects real-world analytics workflows used in modern data-driven organizations.

---

## 👤 Author

**Mohd Ataullah (Atah)**
Business Analyst at Amazon | Data Analytics Enthusiast

Skilled in:

Python • AWS • ETL • QuickSight • Data Analytics • Automation

---

## ⭐ If you found this project useful, consider giving it a star!

