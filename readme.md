# 🛒 Sales Analysis Dashboard – Multi‑Year Business Performance

## 📌 Brief One-Line Summary  
Built an interactive Power BI dashboard from a single Excel file (Orders, Products, Customers, Returns) to analyze KPIs, trends, customer segments, and returns, enabling data‑driven sales and inventory decisions.  

---

## 📖 Overview  
This project evaluated supermarket sales performance across multiple years (2021–2025) using a unified Excel source file. The workflow involved cleaning and modeling data in Power Query, creating DAX measures for KPIs, and designing interactive Power BI dashboards. The goal was to provide leadership with visibility into sales trends, profitability, customer behavior, and product returns.  

---

## ❗ Business Problem  
Retail businesses often struggle with fragmented reporting and lack of visibility into:  
- Sales and profit trends over time.  
- Category and region‑wise performance.  
- Customer segment contributions.  
- High‑return products impacting margins.  
- Actionable KPIs for decision‑making.  

This project aimed to unify these insights into one dashboard.  

---

## 📂 Dataset  
Single Excel file with four sheets:  
- **Orders**: Order ID, Date, Customer ID, Product ID, Sales, Quantity, Discount, Profit.  
- **Products**: Product ID, Product Name, Category, Sub‑Category.  
- **Customers**: Customer ID, Customer Name, Segment, Region.  
- **Returns**: Order ID, Return Status.  

---

## 🛠️ Tools & Technologies  
- **Excel** → Source file containing all data sheets.  
- **Power Query** → Data cleaning, transformation, and integration.  
- **Power BI** → Data modeling, DAX measures, interactive dashboard design.  

---

## 🧹 Data Cleaning & Preparation  
- Removed duplicates and standardized date formats.  
- Validated IDs across Orders, Products, and Customers.  
- Ensured consistency in product categories and regions.  
- Linked Returns data to Orders for return tracking.  

---

## ❓ Research Questions & Key Findings  
- Which categories drive the most revenue? → Furniture and Technology.  
- Which regions perform best? → East and Central.  
- How do customer segments contribute? → Corporate and Consumer segments lead.  
- Which products have high return rates? → Identified SKUs with frequent returns.  
- What is the average order value trend? → Declining in recent months, requiring pricing strategy review.  

---

## 📊 Dashboard  
Power BI Dashboard includes:  
- KPI Cards (Sales, Profit, Orders, Quantity, AOV).  
- Line Chart (Monthly trends 2021–2025).  
- Bar Charts (Category & Region performance, Quantity by SKU).  
- Pie Chart (Customer segment contribution).  
- Gauge Chart (Profit Margin vs Target).  
- Returns Analysis (Products and regions with high return rates).  
- Interactive Filters (Category, Region, Date Range, Segment).  

![Sales Analytics Dashboard](images/sales.png)

---

## ▶️ How to Run This Project  
1. Load the Excel file (`sales_data.xlsx`) into Power BI.  
2. Use Power Query for cleaning and transformations.  
3. Create relationships between Orders, Products, Customers, and Returns.  
4. Build DAX measures for KPIs (Sales, Profit, AOV, Return Rate).  
5. Design visuals and publish the dashboard (`sales_analysis_dashboard.pbix`).  

---

## 📈 Results & Conclusion  
- Delivered unified visibility into sales, profit, and customer behavior.  
- Identified seasonal sales patterns and profitability drivers.  
- Highlighted high‑return products for corrective action.  
- Enabled leadership to make **data‑driven decisions** in marketing, inventory, and operations.  

