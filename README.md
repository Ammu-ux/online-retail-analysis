# online-retail-analysis
Exploratory Data Analysis of the Online Retail dataset (2010–2011). Includes data cleaning, sales trends, customer insights, and visualizations.
# 🛒 Online Retail Exploratory Data Analysis (EDA)

This project explores the **Online Retail Dataset (2010–2011)**, a real-world transactional dataset from a UK-based online store. The goal is to uncover insights about customer behaviour, sales trends, product performance, and operational patterns using Python and data analysis techniques.

---

## 📌 Project Objectives
- Clean and prepare raw retail transaction data  
- Explore sales trends over time  
- Identify top-selling products and high-value customers  
- Detect anomalies and outliers  
- Provide data-driven insights and recommendations  

---

## 📂 Dataset Description
The dataset includes:
- **InvoiceNo** – Transaction ID  
- **StockCode** – Product code  
- **Description** – Product name  
- **Quantity** – Number of items purchased  
- **InvoiceDate** – Timestamp of purchase  
- **UnitPrice** – Price per item  
- **CustomerID** – Unique customer identifier  
- **Country** – Customer location  

---

## 🧹 Data Cleaning Steps
- Removed missing `CustomerID` values  
- Filtered out negative quantities (returns)  
- Removed zero or negative prices  
- Converted `InvoiceDate` to datetime  
- Added new features: Month, Day of Week, Hour, TotalPrice  

---

## 📊 Key Analyses
### ✔ Sales Trends  
- Monthly revenue patterns  
- Busiest days of the week  
- Hourly purchase behaviour  

### ✔ Product Insights  
- Top products by quantity  
- Top products by revenue  

### ✔ Customer Insights  
- Highest-spending customers  
- Country-level revenue distribution  

### ✔ Outlier Detection  
- Extreme quantities  
- Unusual pricing patterns  

---

## 📈 Tools & Libraries
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

---

## 📝 Project Structure
