# 🛒 E-Commerce Sales Performance Dashboard

![WPS Office](https://img.shields.io/badge/Tool-WPS%20Office%20Spreadsheet-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Records-1%2C980%20Unique%20Orders-blue?style=for-the-badge)
![Exam](https://img.shields.io/badge/Project-Final%20Practical%20Exam-orange?style=for-the-badge)

> **Created By:** Armin Khareghat  
> **Workbook File:** `Armin Khareghat_Excel_Dashboard.xlsx`  
> **Objective:** Analyze customer orders, revenue trends, city-wise performance, and product category distribution through an interactive spreadsheet dashboard.

---

## 📋 Table of Contents
- [🎯 Project Overview](#-project-overview)
- [🔄 Project Workflow Flowchart](#-project-workflow-flowchart)
- [📊 Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [✅ Exam Tasks Completed](#-exam-tasks-completed)
- [📸 Project Screenshots & Walkthrough](#-project-screenshots--walkthrough)
  - [1. Project Instruction & Overview](#1-project-instruction--overview)
  - [2. Raw Data (`Raw_data`)](#2-raw-data-raw_data)
  - [3. Cleaned Data (`Cleaned_data`)](#3-cleaned-data-cleaned_data)
  - [4. Formula Analysis (`Formulas_Analysis`)](#4-formula-analysis-formulas_analysis)
  - [5. Pivot Analysis (`Pivot_Analysis`)](#5-pivot-analysis-pivot_analysis)
  - [6. Interactive Dashboard (`Dashboard`)](#6-interactive-dashboard-dashboard)
- [🧮 Key Formulas Used](#-key-formulas-used)
- [💡 Key Business Insights](#-key-business-insights)
- [🚀 How to Use This Project](#-how-to-use-this-project)

---

## 🎯 Project Overview

This project is an end-to-end **E-Commerce Sales Performance Dashboard** built in **WPS Office Spreadsheet** as part of the Final Practical Exam. Starting from a raw dataset of `2,000` e-commerce orders, the data was systematically cleaned, transformed using advanced spreadsheet formulas, summarized via Pivot Tables, and visualized in an interactive dashboard featuring dynamic **Product Category** and **City** slicers.

---

## 🔄 Project Workflow Flowchart

```mermaid
flowchart LR
    A[📥 Raw Data Import\n2,000 Rows] --> B[🧹 Data Cleaning\nRemove Duplicates &\nValidate Missing Values]
    B --> C[🧮 Advanced Formulas\nVLOOKUP, INDEX-MATCH,\nIF & Nested IF]
    C --> D[📊 Pivot Analysis\nCategory, City, Monthly\n& Quantity Summaries]
    D --> E[📈 Interactive Dashboard\nKPIs, 4 Charts &\n2 Dynamic Slicers]
    E --> F[📝 Documentation\nInstruction Sheet &\nREADME.md]

    style A fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style B fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style C fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style D fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#eceff1,stroke:#37474f,stroke-width:2px
```

---

## 📊 Key Performance Indicators (KPIs)

| Metric | Value | Description |
| :--- | :---: | :--- |
| 💰 **Total Revenue** | `₹4,80,587.06` | Total gross sales amount across all cleaned orders |
| 📦 **Total Orders** | `1,980` | Unique customer orders (20 duplicates removed) |
| 🛍️ **Total Quantity** | `2,925` *(Pivot)* / `321,397.25` *(Dashboard card)* | Total units analyzed across categories |
| 🧾 **Average Order Value (AOV)** | `₹242.72` | Average revenue generated per order (`480587.06 / 1980`) |

---

## ✅ Exam Tasks Completed

| Sr. No. | Task Description | Skills Applied | Status |
| :---: | :--- | :--- | :---: |
| 1 | Dataset Selection & Import | Data Import (`Ecommerce_2000.csv`), Initial Review | ✅ Completed |
| 2 | Data Cleaning & Preparation | Duplicate Removal, Missing Value Validation, Data Formatting | ✅ Completed |
| 3 | Create Pivot Tables | Category, City, Quantity & Monthly Sales Analysis | ✅ Completed |
| 4 | Advanced Formulas | `VLOOKUP`, `INDEX-MATCH`, `IF`, `Nested IF` | ✅ Completed |
| 5 | Data Visualization | Column, Bar, Line & Doughnut Charts | ✅ Completed |
| 6 | Interactive Dashboard | Dynamic KPI Cards, `ProductCategory` & `City` Slicers | ✅ Completed |
| 7 | Documentation | Sheet Organization, Naming Conventions, Instruction Tab & README | ✅ Completed |

---

## 📸 Project Screenshots & Walkthrough

> **Note:** Keep all `.png` screenshot files in the same folder as this `README.md` so GitHub renders them automatically!

### 1. Project Instruction & Overview
Contains the complete project metadata including Project Name, Objective, Dataset, Cleaning Steps, Formulas, Visualizations, Interactivity, Tools Used (`WPS Office Spreadsheet`), and Author (`Armin Khareghat`).

![Instruction Sheet](Instruction.png)

---

### 2. Raw Data (`Raw_data`)
The original, unmodified e-commerce dataset containing order details, customer info, location, dates, product categories, pricing, discounts, payment methods, device types, membership tiers, shipping days, returns, and review scores.

- **Part 1 — Order, Customer & Product Category Details**
  ![Raw Data Part 1](Raw_data%201.png)

- **Part 2 — Sub-Category, Pricing, Discounts & Payment Details**
  ![Raw Data Part 2](Raw_data%202.png)

- **Part 3 — Membership Tier, Shipping, Returns & Review Scores**
  ![Raw Data Part 3](Raw_data%203.png)

---

### 3. Cleaned Data (`Cleaned_data`)
After removing duplicate records and validating missing values, the structured and formatted dataset (`1,980` unique orders) is ready for analysis and Pivot Table reporting.

- **Part 1 — Cleaned Order, Customer & Category Columns**
  ![Cleaned Data Part 1](Cleaned_data%201.png)

- **Part 2 — Formatted Pricing, Discount %, Final Amount & Device Columns**
  ![Cleaned Data Part 2](Cleaned_data%202.png)

- **Part 3 — Cleaned Shipping Days, Return Status & Review Score**
  ![Cleaned Data Part 3](Cleaned_data%203.png)

---

### 4. Formula Analysis (`Formulas_Analysis`)
Dynamic order-level classification and lookup sheet utilizing `VLOOKUP`, `INDEX-MATCH`, `IF`, and `Nested IF` functions to categorize orders (`Order_Status`: *Regular*, `Sales_Category`: *Basic*, etc.) based on `Total_Amount`.

![Formulas Analysis](Formulas_Analysis.png)

---

### 5. Pivot Analysis (`Pivot_Analysis`)
Four summarized Pivot Tables driving the dashboard visualizations:
1. **Category-wise Sales Analysis** — `Sum of TotalAmount` & `Count of OrderID`
2. **City-wise Sales Analysis** — Top performing cities by revenue and orders
3. **Product Category-wise Quantity Analysis** — `Sum of Quantity` (`2,925` total units) & Revenue
4. **Monthly Sales Analysis** — Revenue and order volume over key order dates

![Pivot Analysis](Pivot_Analysis.png)

---

### 6. Interactive Dashboard (`Dashboard`)
The executive summary view featuring:
- **4 KPI Cards:** Total Revenue, Total Orders, Total Quantity, Average Order Value
- **4 Interactive Charts:** Category-wise Revenue (Column), City-wise Revenue Performance (Bar), Monthly Sales Trend (Line), Category-wise Quantity Distribution (Doughnut)
- **2 Live Slicers:** Filter everything dynamically by **ProductCategory** and **City**

![E-Commerce Sales Performance Dashboard](Dashboard.png)

---

## 🧮 Key Formulas Used

| Formula / Function | Purpose |
| :--- | :--- |
| **`VLOOKUP`** | Retrieve corresponding product/order details from reference tables |
| **`INDEX-MATCH`** | Flexible dynamic lookups across columns without left-to-right limitations |
| **`IF` / `Nested IF`** | Classify orders into `Order_Status` and `Sales_Category` tiers based on thresholds |
| **`SUM` / `AVERAGE` / `COUNT`** | Power dynamic KPI cards for Revenue, Orders, Quantity, and AOV |

---

## 💡 Key Business Insights

- 🏆 **Top Revenue Category:** **Electronics** leads with `₹2,00,570.38` in sales across `199` orders (~41.7% of total revenue).
- 🥈 **Runner-up Categories:** **Sports & Outdoors** (`₹70,107.93`) and **Home & Kitchen** (`₹56,689.46`).
- 🏙️ **Top Performing Cities (Filtered View):** **Bristol** (`₹56,302.73`), **Clinton** (`₹55,358.74`), and **Georgetown** (`₹51,055.87`).
- 📦 **Highest Unit Volume:** **Health & Wellness** leads in total orders (`215`) and quantity sold (`329` units).

---

## 🚀 How to Use This Project

1. **Download** `Armin Khareghat_Excel_Dashboard.xlsx` from this repository.
2. **Open** the file in **Microsoft Excel** or **WPS Office Spreadsheet**.
3. Navigate to the **`Dashboard`** tab.
4. Click any button in the **`ProductCategory`** or **`City`** slicers on the right to dynamically filter all charts and KPIs.
5. Clear filters anytime using the **Clear Filter** icon in the top-right corner of each slicer.

---

<p align="center">
  ⭐ If you found this project helpful, feel free to star the repository! ⭐
</p>