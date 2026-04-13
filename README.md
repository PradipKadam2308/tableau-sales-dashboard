# tableau-sales-dashboard
This is a high-impact dashboard that would look great on a GitHub portfolio. To make it professional, you need to explain not just *what* people are seeing, but *how* you built it and the insights it provides.

Here is a detailed **README.md** template you can copy and adapt.

-----

# Sales Performance Dashboard (2021 vs. 2022)

## 📊 Project Overview

This interactive Sales Dashboard provides a comprehensive analysis of retail performance, comparing Current Year (CY) 2022 against Prior Year (PY) 2021. It is designed to help stakeholders identify growth trends, regional disparities, and segment-specific performance to drive data-informed decision-making.

### 🚀 Key Features

  * **KPI Tracking:** Real-time visibility into Total Sales (**$733K**), Total Profit (**$93,439**), and Quantity (**12,476**).
  * **Year-over-Year (YoY) Analysis:** Dynamic trend lines showing performance fluctuations across months.
  * **Geospatial Insights:** A "Sales and Profit Distribution by State" map highlighting top-performing regions.
  * **Segment Deep-Dive:** Monthly sales breakdowns for Consumer, Corporate, and Home Office segments.
  * **Manager Performance:** Leaderboard tracking sales by Regional Managers (e.g., Sadie Pawthorne leading the West region).

-----

## 🛠️ Tech Stack

  * **Business Intelligence Tool:** Power BI / Tableau (Select one)
  * **Data Source:** [Mention source, e.g., Sample Superstore Dataset / SQL Database]
  * **Data Modeling:** Star Schema with Fact and Dimension tables.
  * **Languages:** DAX (for calculated measures) or SQL (for data cleaning).

-----

## 📈 Executive Summary of Insights

Based on the dashboard analysis:

1.  **Growth:** Sales saw a significant increase of **20.36%** YoY, with Quantity sold increasing by **26.83%**.
2.  **Regional Dominance:** The **West Region** (managed by Sadie Pawthorne) is the highest contributor with **$250,128** in total sales.
3.  **Profitability:** While sales grew by 20%, profit grew by a slightly lower **14.24%**, suggesting increased operational costs or lower margins in high-volume periods.
4.  **Seasonality:** A massive spike in sales is visible across all segments during the **November-December** holiday period.

-----

## 🔍 Visualizations Explained

### 1\. KPI Header

Displays core metrics with a percentage indicator showing growth compared to the previous year.

### 2\. Geographic Distribution Map

Uses bubble sizes to represent sales volume across US states.

  * **California (CA)** and **New York (NY)** appear as primary revenue hubs.
  * Includes a secondary "States Above/Below Average" dot plot to quickly identify underperforming territories.

### 3\. Monthly Sales by Segment

Area charts broken down by customer type:

  * **Consumer:** Largest segment, peaking at **$50.23K** in November.
  * **Corporate:** Steady growth with a peak of **$44.64K**.
  * **Home Office:** Smaller but consistent contributor.

### 4\. Regional Manager Performance

A ranked bar chart showing total sales by region and the specific manager responsible for that territory.

-----

## 📂 How to Use

1.  **Filters:** Use the "Select Measure" dropdown (top right) to toggle between Sales, Profit, and Quantity.
2.  **Interactivity:** Click on a specific Manager or State to cross-filter the entire dashboard and see localized trends.
3.  **Trends:** Hover over the line charts to see specific monthly delta values between 2021 and 2022.

-----

![Screenshot 2026-04-13 202527](https://github.com/user-attachments/assets/ac875161-ee4e-439b-b75c-ab4c90accabf)

