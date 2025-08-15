# 📊 Task 8 - SuperStore Sales Dashboard - Power BI

This repository contains an interactive **Sales Dashboard** built using Power BI as part of **Task 8** of my internship. The dashboard provides a comprehensive view of sales performance using KPIs, trends, regional insights, and interactive filters.

---

## ✅ Task Objective
Analyze and visualize key sales data using Power BI, focusing on:
- Total Sales
- Total Profit
- Profit Margin
- Yearly months and Regional Sales Trends
- Category-wise Sales 

The dashboard enables interactive insights using slicers and visual elements.

---

## 📁 Dataset
- **Find it attached in the repository**
- **Fields Included:** Order Date, Region, Category, Sales, Profit.
- **Calculated Fields (DAX):**
  - `MonthYear = FORMAT(Superstore_Sales[Order Date],"MMM-YYYY")`
  - `ProfitMargin = DIVIDE(SUM('Superstore_Sales'[Profit]), SUM('Superstore_Sales'[Sales]), 0) * 100`
    
---

## 📌 Key Features

### KPIs
- **Total Sales:** 259.94K
- **Total Profit:** 64.74K
- **Profit Margin:** 24.90%

### Visuals
- **Line Chart:** Months (Yearly) Sales Trend
- **Bar Chart:** Sales by Region
- **Donut Chart:** Sales by Category
- **Insight Card:** Highlights key insights 
- **Interactive Slicers:** Filter by Region & Category

### Insights (from the dashboard)
- **West leads sales:** 75K, Central lowest at 55K
- **Tech tops categories:** 35.9% of total sales
- **Healthy profit margin:** ~25%
- **Seasonal spikes:** Sales peak in March 2024

---

## 📷 Dashboard Snapshot
![SuperStore Dashboard](ssdashboard.jpg)

---

## 🙋‍♂️ Author
- **Name:** Sahil Wasta  
- **Internship Task:** Task 8 - Power BI Sales Dashboard  
- **Tools Used:** Power BI Desktop
