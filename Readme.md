# 🛍️ Myntra E-Commerce Sales & Business Performance Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-E91E63?style=for-the-badge&logo=databricks&logoColor=white)
![Business Intelligence](https://img.shields.io/badge/Business_Intelligence-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 Project Overview
This project presents an interactive, multi-page **Power BI Business Intelligence Dashboard** designed to analyze **Myntra's** e-commerce operations from **2023 to 2025**. The dashboard transforms raw transactional, product, logistics, and seasonal datasets into actionable executive insights across **5 dedicated analytical views**.

---

## 🏗️ Data Pipeline & Analytics Architecture

The following workflow illustrates the end-to-end data processing, modeling, and visualization architecture behind this report:

```mermaid
flowchart TD
    A[(Raw E-Commerce Data<br/>Orders, Products, Customers, Returns)] --> B[Power Query ETL<br/>Data Cleaning & Normalization]
    B --> C{Star Schema<br/>Data Modeling}
    C --> D[Fact Table: Sales & Orders]
    C --> E[Dim Table: Products & Brands]
    C --> F[Dim Table: Geography & City Tiers]
    C --> G[Dim Table: Calendar & Seasons]
    D & E & F & G --> H[DAX Calculations & KPIs<br/>Revenue, AOV, Return Rates]
    H --> I[Interactive Power BI Report<br/>5 Analytical Pages]
```

---

## 🧭 Dashboard Navigation & User Flow

```mermaid
graph LR
    Start([📊 Myntra BI Report]) --> P1[1. Executive Overview]
    Start --> P2[2. Sales Performance Analysis]
    Start --> P3[3. Product Analysis]
    Start --> P4[4. Order & Return Analysis]
    Start --> P5[5. Seasonal Analysis]

    P1 --> P1_D[Total Revenue: ₹1.19bn<br/>Orders: 180K | Returns: 45K]
    P2 --> P2_D[AOV: ₹6.61K | Discount: ₹253.01M<br/>City Tier Breakdown]
    P3 --> P3_D[3K Products | 10 Brands<br/>Avg Price: ₹3.78K]
    P4 --> P4_D[Delivery & Cancellation Split<br/>Category Return Rates]
    P5 --> P5_D[Festive, Summer & Winter<br/>Monthly Order Trends]
```

---

## 📊 Dashboard Pages & Key Insights

### 1️⃣ Executive Overview
Provides C-level stakeholders with a high-level pulse of business health and operational efficiency.
* **Key Metrics:**
  * **Total Revenue:** `₹1.19 Billion`
  * **Total Orders:** `180K`
  * **Products Sold:** `450K`
  * **Return Orders:** `45K`
* **Visual Highlights:**
  * **Monthly Revenue Trend:** Tracks revenue trajectory from 2023 (`₹0.51bn`) through 2024 (`₹0.51bn`) into 2025 (`₹0.17bn`).
  * **Top Revenue Categories:** *Kids Wear* (`₹158M`) and *School Shoes* (`₹142M`) lead category revenue, followed by *Face Wash* (`₹106M`).
  * **Payment Mode Distribution:** Evenly distributed across **Debit Card** (`20.16%`), **Credit Card** (`20.06%`), **COD** (`20.05%`), **Wallet** (`19.99%`), and **UPI** (`19.74%`).

### 2️⃣ Sales Performance Analysis
Deep-dives into regional revenue drivers, discounting impact, and customer basket sizes.
* **Key Metrics:**
  * **Average Order Value (AOV):** `₹6.61K`
  * **Total Discount Given:** `₹253.01M`
* **Visual Highlights:**
  * **Revenue by City Tier:** **Tier 2** cities generate the highest revenue share (~`₹0.6bn`), outperforming **Tier 1** (~`₹0.45bn`) and **Tier 3** (~`₹0.15bn`).
  * **City-Wise Performance:** Tracks sales across major Indian hubs including *Indore, Rajkot, Bengaluru, Mumbai, Ahmedabad, Delhi, Lucknow,* and *Surat*.

### 3️⃣ Product Analysis
Evaluates catalog assortment, brand dominance, pricing tiers, and demographic targeting.
* **Key Metrics:**
  * **Total Catalog Size:** `3,000 Products` across `10 Brands`
  * **Average Product Price:** `₹3.78K`
* **Visual Highlights:**
  * **Top Brands by Catalog Volume:** *Nike* (`270`), *H&M* (`262`), *HRX* (`261`), and *Zara* (`254`).
  * **Gender-Wise Product Split:** Balanced catalog targeting **Men** (`26.64%`), **Kids** (`25.44%`), **Women** (`24.04%`), and **Beauty** (`23.88%`).
  * **Category-Wise Average Price:** *Kids Wear* and *School Shoes* command the highest average price points.

### 4️⃣ Order & Return Analysis
Monitors fulfillment efficiency, order lifecycle statuses, and reverse-logistics bottlenecks.
* **Key Metrics:**
  * **Delivered Orders:** `45K` (`25.0%`)
  * **Shipped Orders:** `45K` (`25.0%`)
  * **Cancelled Orders:** `45K` (`25.0%`)
  * **Returned Orders:** `45K` (`25.0%`)
* **Visual Highlights:**
  * **Monthly Order Volume:** Steady volume averaging `5.9K – 6.7K` orders per month between Jan 2023 and Apr 2025.
  * **Top Returned Categories:** *School Shoes* record the highest return volume (`>20K`), followed by *T-Shirts*, *Sneakers*, *Tops*, and *Shirts*.

### 5️⃣ Seasonal Analysis
Examines demand fluctuations and pricing elasticity across **Festive**, **Summer**, and **Winter** shopping cycles.
* **Key Metrics:**
  * **Total Seasonal Orders:** `44.569K`
  * **Season Breakdown:** `45K` across Festive, Summer, and Winter segments.
* **Visual Highlights:**
  * **Season-Wise Category Demand:** *Kids Wear*, *School Shoes*, and *Face Wash* experience peak festive spikes.
  * **Seasonal Average Price:** Stacked comparative pricing analysis across Festive, Winter, and Summer collections.

---

## 📂 Dataset Files

This project uses the following six CSV datasets for data cleaning, transformation, analysis, and dashboard development.

1. 📄 [Dataset 1 – myntra_festive_orders.csv](https://drive.google.com/file/d/1iySJWMq4GyN2CysmPudPmDvrMicoLH_r/view?usp=sharing)
2. 📄 [Dataset 2 –  myntra_orders_masters.csv](https://drive.google.com/file/d/1t9z0zwLZ4uE9DTreoBrPI2yfIQBIyJtS/view?usp=sharing)
3. 📄 [Dataset 3 – myntra_products_catlog.csv](https://drive.google.com/file/d/1hiGoRuK9VS6qDr9v0Aoi5R1JobUSB-Jq/view?usp=sharing)
4. 📄 [Dataset 4 – myntra_summer_orders.csv](https://drive.google.com/file/d/1NKO3QMTSn4gHn1TXbxOnNkC3VGfvTAJl/view?usp=sharing)
5. 📄 [Dataset 5 – myntra_web_catlog.csv](https://drive.google.com/file/d/1gNMiNGCzmraT3fXFx-IR2gv_PdzRLdcO/view?usp=sharing)
6. 📄 [Dataset 6 – myntra_winters_orders.csv](https://drive.google.com/file/d/1FBa0yRe-q_Ljxo2l1FR8boki5q166yrQ/view?usp=sharing)

All datasets are included in this repository and are available for download and reference.

## Project Explaination Video Link: 

[Myntra_Dashboard](https://drive.google.com/file/d/1gumj1tz4TUPu0rqr_P5zZ2k3Kf6X8J5_/view?usp=sharing)

## 🛠️ Tools & Technologies Used
* **Visualization & BI:** Microsoft Power BI Desktop
* **Data Modeling & ETL:** Power Query (M Language), Star Schema Modeling
* **Calculations:** DAX (Data Analysis Expressions)
* **Design & UI/UX:** Custom Myntra-themed color palette (`#E91E63`, `#FF3F6C`), KPI cards, custom icons, and interactive slicers (*Date, City, Category, Brand, Gender, Order Status, Season*).

---

## 📂 Repository Structure
```text
├── 📁 Assets/
│   ├── Executive Overview.png
│   ├── Sales Performance.png
│   ├── Product Analysis.png
│   ├── Order & Return Analysis.png
│   └── Seasonal Analysis.png
├── 📄 Myntra_Sales_Dashboard.pbix
└── 📄 README.md
```

---

## 🚀 How to Use
1. Clone or download this repository to your local machine.
2. Open `Myntra_Sales_Dashboard.pbix` using **Microsoft Power BI Desktop**.
3. Use the top navigation slicers (**Date, City, Category, Brand, Gender, Season**) on each report page to dynamically filter visuals and drill down into specific business segments.

---

## 👨‍💻 Author
**Armin Khareghat**  
*Data Analyst & Business Intelligence Developer*

---
*If you found this project helpful, feel free to ⭐ star the repository or connect for collaboration!*
