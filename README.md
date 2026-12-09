# 🌍 Global Fashion Retail Analytics Dashboard
> **"Shop Smart. Return Less. Grow Globally."**

## 📖 Executive Summary
Welcome to the **Global Fashion Retail Analytics Dashboard**, a comprehensive, interactive business intelligence solution designed to transform raw retail data into actionable strategic insights. Built using **Power BI**, this project analyzes over **6.4 million transactions** across **35 global stores**, providing stakeholders with a 360-degree view of sales performance, return rates, promotional ROI, and customer loyalty.

---

## 📊 By The Numbers

| **Total Transactions** | 6,400,000+ | High-volume, enterprise-grade data processing |
| **Global Store Footprint** | 35 Locations | Multi-country, multi-currency analysis |
| **Dashboard Pages** | 6 Interactive Pages | Comprehensive coverage of retail KPIs |
| **Data Model Tables** | 6 (Star Schema) | Optimized for fast DAX calculations |
| **Custom DAX Measures** | 25+ | Advanced time intelligence & dynamic logic |

---

## 🖥️ Dashboard Walkthrough

### 1️⃣ Sales & Returns Overview
The executive landing page provides a high-level health check of the business, tracking net revenue against return rates to ensure profitable growth.
* **Key Metrics:** Total Revenue, Return Rate %, Average Basket Size.
* **Visuals:** Monthly Revenue Trend (with Forecast), Return Rate Gauge, Top Categories.

![Sales & Returns Overview](./images/page1-sales-returns.png)
*(📸 **Placeholder:** Replace this with your screenshot of Page 1)*

---

### 2️⃣ Geographic Insights
Analyzes market penetration and regional performance, allowing stakeholders to identify high-growth territories and underperforming regions.
* **Key Metrics:** Customers by Region, Avg Spend per Region, MoM/YoY Growth %.
* **Visuals:** Country Heat Map, City-Level Sales Comparison, Small Multiples Growth Trends.

![Geographic Insights](./images/page2-geographic.png)
*(📸 **Placeholder:** Replace this with your screenshot of Page 2)*

---

### 3️⃣ Category & Product Insights
Drills down into the merchandise mix, identifying which product categories drive revenue and which are plagued by high return rates.
* **Key Metrics:** Revenue Share %, Category Return Rate %, Active SKUs.
* **Visuals:** Category Treemap (Size=Rev, Color=Return Rate), Return Rate Bar Chart, Category Trends.

![Category & Product Insights](./images/page3-category-product.png)
*(📸 **Placeholder:** Replace this with your screenshot of Page 3)*

---

### 4️⃣ Promotion Effectiveness
Evaluates the ROI of marketing and pricing strategies, distinguishing between baseline sales and promotional lift to prevent margin erosion.
* **Key Metrics:** Sales Lift %, % of Sales Under Promotion, Avg Daily Revenue (Promo vs. Regular).
* **Visuals:** Discount Calendar Heat Map, Before/After Clustered Column, Promotion Impact by Category.

![Promotion Effectiveness](./images/page4-promotions.png)
*(📸 **Placeholder:** Replace this with your screenshot of Page 4)*

---

### 5️⃣ Customer Behavior
Focuses on brand loyalty and purchasing habits, proving the long-term value of customer retention over acquisition.
* **Key Metrics:** New vs. Repeat Ratio, AOV by Segment, % Revenue from Repeat Customers.
* **Visuals:** Customer Segment Donut Chart, Loyalty Trend Lines, Basket Size Analysis.

![Customer Behavior](./images/page5-customer-behavior.png)
*(📸 **Placeholder:** Replace this with your screenshot of Page 5)*

---

### 6️⃣ Strategic Recommendations (Summary)
The "So What?" page. Translates data into actionable business strategies using Smart Narratives and dynamic DAX text.
* **Focus Areas:** Reducing returns, optimizing inventory allocation, enhancing retention, and refining promotional tactics.

![Strategic Recommendations](./images/page6-insights.png)
*(📸 **Placeholder:** Replace this with your screenshot of Page 6)*

---

## 🏗️ Technical Architecture

### Data Model (Star Schema)
The backend is built on a highly optimized Star Schema to ensure fast query performance and accurate DAX calculations.
* **Fact Table:** `transactions` (6.4M+ rows)
* **Dimension Tables:** `customers`, `products`, `stores`, `discounts`, `employees`
* **Date Table:** Custom `DateTable` marked for Time Intelligence functions.

### Advanced DAX Implementation
* **Return Rate Logic:** Utilizes `CONTAINSSTRING` and `FILTER` to accurately isolate return invoices (e.g., "RET-US-...") without bloating the model with calculated columns.
* **Time Intelligence:** Robust `DATEADD` and `SAMEPERIODLASTYEAR` functions for MoM and YoY growth calculations, handling blank periods gracefully using `DIVIDE` and `BLANK()`.
* **Dynamic Text:** `SWITCH` and `SELECTEDVALUE` functions to generate auto-updating strategic alerts based on real-time metric thresholds.

---

## 🎨 Interactive Features
* **Global Slicers:** Synchronized Date and Country slicers across all pages for seamless cross-page filtering.
* **Drill-Through Capabilities:** Right-click any category or region to drill down into granular transaction-level details.
* **Custom Tooltips:** Hover over any visual to reveal a mini-dashboard with contextual metrics.
* **Collapsible Slicer Panels:** Clean UI design using Bookmarks to hide/show filters, maximizing screen real estate for visuals.

---

## 🚀 Business Impact & Strategic Insights
This dashboard empowers decision-makers to:
1. **Reduce Return Rates:** Identify specific categories, sizes, or colors with >8% return rates to trigger immediate quality control or sizing guide updates.
2. **Optimize Inventory:** Reallocate stock from underperforming regions to high-demand markets based on geographic heat maps.
3. **Protect Margins:** Shift promotional strategies from site-wide discounts to targeted bundles when "Discount Fatigue" is detected.
4. **Boost Loyalty:** Launch VIP tiers for repeat customers, leveraging the insight that Repeat Customers have a 2x higher AOV than New Customers.

---

## 🛠️ Tools & Technologies
* **Data Visualization:** Microsoft Power BI Desktop
* **Data Transformation:** Power Query (M)
* **Calculations:** DAX (Data Analysis Expressions)
* **Data Source:** Relational Database / CSV (Global Fashion Retail Dataset)

---

## 📬 Connect With Me
If you have any questions about this project, want to discuss data analytics, or are looking for collaboration opportunities, feel free to reach out!

* **Email:** kaushalkumawat27@gmail.com


---
*Built with ❤️ and DAX by Kaushal kumawat*
