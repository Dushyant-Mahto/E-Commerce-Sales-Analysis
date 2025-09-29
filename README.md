<img width="1241" height="699" alt="2025-09-29_19-49-20" src="https://github.com/user-attachments/assets/0384e9c8-760b-4cfa-a5dd-f39df8250a52" /># 🛒 E-Commerce Sales Analysis with Power BI  

This project analyzes sales performance using an Indian E-Commerce dataset.  
It includes **data cleaning, modeling with a star schema, and an interactive Power BI dashboard** that provides insights into sales, profit, targets, customer trends, and regional distribution.  

---

## 📊 Dataset  

The project uses three datasets:  
- **Orders** → Order ID, Order Date, Customer Name, State, City  
- **Order Details** → Order ID, Amount, Profit, Quantity, Category, Sub-Category  
- **Sales Target** → Month of Order Date, Category, Target  

---

## 🛠️ Steps Performed  

1. **Data Cleaning & Preprocessing (Python)**  
   - Handled missing values & duplicates  
   - Converted dates into proper datetime format  
   - Standardized product categories and sub-categories  

2. **Data Modeling (Star Schema)**  
   - Created **fact_orders** and dimension tables (**dim_customer**, **dim_product**, **dim_time**, **dim_sales_target**)  
   - Established relationships (Many-to-One from fact to dimension)  

3. **Power BI Dashboard**  
   - KPIs: Total Sales, Total Profit, Total Target, Sales vs Target %, Total Quantity  
   - Visuals:  
     - Sales by Category (Bar Chart)  
     - Monthly Sales Trend (Line Chart)  
     - Sales by State (Map)  
     - Customer & Product Insights (Matrix)  
   - Interactive slicers: Category, State, Month/Year, Customer  

---

## 📷 Dashboard Preview  

👉 Add your dashboard image here once exported:  

![Power BI Dashboard](powerbi-dashboard/dashboard-preview.png)  

*(To add your image: export dashboard screenshot → save it inside `powerbi-dashboard/` → update the path above.)*  

---

## ⚡ Insights from Dashboard  

- **Electronics & Clothing** drive majority of sales.  
- Profit margins vary by category, with some sub-categories underperforming.  
- Sales are concentrated in metro cities (Maharashtra, Gujarat, West Bengal).  
- Seasonal patterns visible across months compared to targets.  

---

## 🚀 Tools & Technologies  

- **Python (Pandas, NumPy)** → Data cleaning & transformation  
- **Power BI** → Dashboard & visualization  
- **Excel/CSV** → Raw datasets  <img width="1241" height="699" alt="2025-09-29_19-49-20" src="https://github.com/user-attachments/assets/802dde58-0166-4581-ba18-58015b2e2e82" />

