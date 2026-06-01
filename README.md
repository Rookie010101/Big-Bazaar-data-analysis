# 🛒 Big Bazaar Sales Intelligence Dashboard
### Power BI · Retail Analytics · End-to-End Data Project

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-FF6B35?style=for-the-badge&logo=databricks&logoColor=white)

---

![Big Bazaar Analysis Dashboard](dashboard.png)

---

## 📌 Project Overview

A **comprehensive retail sales analytics dashboard** built for Big Bazaar — one of India's largest hypermarket chains. This project transforms **85,000+ raw transaction records** spanning 3 years into a fully interactive Power BI intelligence suite, enabling data-driven decisions across sales performance, customer behaviour, and store operations.

> **Goal:** Give retail stakeholders a single pane of glass to monitor revenue trends, product performance, and customer satisfaction — without writing a single SQL query.

---

## 🗂️ Dataset Summary

| Attribute | Details |
|---|---|
| **Records** | 85,000 transactions |
| **Time Period** | 2023 – 2025 |
| **Stores** |8 Big Bazaar locations across India |
| **Store Formats** | Hypermarket · FBB · Easyday |
| **Departments** | Electronics · Fashion · Groceries · Beauty · Home & Kitchen |
| **Categories** | 16 (Mobiles, TVs, Laptops, Women Wear, Cookware, Skin Care, and more) |
| **Brands** | Samsung · LG · Nike · Puma · Patanjali · Nestle · Local Brand |
| **Payment Modes** | Cash · UPI · Credit Card · Debit Card · Wallet |
| **Total Net Revenue** | ₹84.5 Crore |

### Dataset Columns (19 Features)

```
Transaction_ID · POS_ID · Transaction_Date · Month · Date · Year
Store_Name · Store_Format · Department · Category · Product_Name · Brand
Quantity · Unit_Price · Gross_Sales · Discount · Net_Revenue
Payment_Mode · Customer_Rating
```

---

## 📊 Dashboard Features

### 1. 🏠 Executive Summary Page
- **Total Revenue KPI card** at a glance
- Weekly revenue trend line (2023–2025)
- Monthly Sales trend line (2023-2025)

### 2. 🛍️ Product & Category Analysis
- Sales Breakdown by Category

### 3. 💳 Payment & Customer Insights
- Payment mode distribution (UPI, Cash, Cards, Wallet)

---

## 🔧 Technical Implementation

### Tools & Skills Applied
- **Power Query (M Language)** — Data cleaning, type casting, null handling, column transformations
- **Visualization Design** — Custom color themes, tooltips, drill-through pages, bookmarks

---

## 📁 Repository Structure

```
📦 BigBazaar-Sales-Dashboard/
├── 📊 Bigbazaar_Dashboard.pbix       # Main Power BI report file
├── 📄 BigBazaar_Sales_Dataset.csv    # Raw dataset (85,000 records)
└── 📝 README.md                      # Project documentation
```

---

## 🚀 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/BigBazaar-Sales-Dashboard.git
   ```

2. **Open the dashboard**
   - Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
   - Open `Bigbazaar_Dashboard.pbix`

3. **Explore the data**
   - Use slicers to filter by Year, Store, Department, or Payment Mode
   - Drill through store pages for granular POS-level insights
   - Hover over visuals for detailed tooltips

> ⚠️ If data doesn't load, go to **Transform Data → Data Source Settings** and re-point to `BigBazaar_Sales_Dataset.csv` on your local machine.

---

## 💡 Key Business Insights

- 📈 **Revenue grew** consistently across 2023–2025, with Electronics and Fashion being the top revenue contributors
- 🏙️ **Metro stores** (Mumbai, Delhi, Bengaluru) outperform Tier-2 cities in both volume and average transaction value
- 💳 **UPI and Wallet payments** are rapidly overtaking Cash — indicating a digital-first customer base
- ⭐ **Average Customer Rating of 3.75/5** with Electronics scoring highest and Groceries needing improvement

---

## 🎯 Skills Demonstrated

| Skill | Application |
|---|---|
| Data Cleaning | Handled missing values, standardized date formats, removed duplicates in Power Query |
| Storytelling | Structured dashboard with logical page flow for business users |
| Domain Knowledge | Retail KPIs — Gross Margin, Discount Rate, Basket Size, Customer Rating |
| UX Design | Intuitive navigation, consistent color coding, executive-friendly layout |

---

## 📬 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chirag-modi-3001rookie) [![GitHub](https://img.shields.io/badge/GitHub-Rookie010101-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rookie010101) [![Email](https://img.shields.io/badge/Email-Reach%20Out-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chiragmodi2027@gmail.com)

---

<div align="center">

**⭐ If you found this project useful, please consider starring the repo!**

*Built with ❤️ using Power BI · Dataset simulates real-world retail operations*

</div>
