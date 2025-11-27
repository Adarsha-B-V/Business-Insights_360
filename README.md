# Business Insights 360 – Power BI Analytics Dashboard

Business Insights 360 is an end-to-end **Power BI** solution that provides a 360° view of business performance across **Finance, Sales, Marketing, Supply Chain and Executive** layers.  

It consolidates P&L, customer, product and operational metrics into a single interactive report designed for **data-driven, executive decision-making**.

---

## 🔗 Live Report

> **View the interactive dashboard:**  
> [Business Insights 360 – Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiZGZiYjQ5ZGEtMDhjZi00OWMyLTg2NWQtOWY2OGM1ODhiMTFkIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9&pageName=b1dbc120d476602b1d4d)

> **Static version (optional):**  
> [PDF Report](https://github.com/Adarsha-B-V/Business-Insights_360/blob/main/BI-360_report.pdf))

---

## 📊 Project Overview

This project transforms raw transaction data into visually rich dashboards that help stakeholders:

- Track **Net Sales, Gross Margin %, Net Profit %, Forecast Accuracy**
- Compare performance **vs Last Year (LY)** or **vs Target**
- Drill down by **Year, Quarter, Region/Country, Store and Category**
- Identify **top customers, key products and operational risks**

The report is organised into the following views:

### 1. Home View
- Clean landing page with the title **“Business Insights 360”**.
- Cards explaining each view:
  - **Finance View** – P&L and profitability analysis  
  - **Sales View** – Customer performance & unit economics  
  - **Marketing View** – Product & region performance  
  - **Supply Chain View** – Forecast accuracy, error and risk  
  - **Executive View** – Consolidated KPI view
- Shows **last refresh date** and **data period**.  
- Note: *All values are in Dollars & Millions.*

### 2. Finance View
- KPI cards for **Net Sales, GM% and Net Profit %** vs benchmark/last year.
- **Net Sales performance over time**.
- Full **Profit & Loss Statement**:
  - Gross Sales, Net Invoice Sales, Net Sales  
  - COGS, Gross Margin, Gross Margin %  
  - Operational Expense, Net Profit, Net Profit %
- Tables for **top/bottom regions, segments and customers** by Net Sales and % change.

### 3. Sales View
- **Performance Matrix** plotting customers by **Net Sales vs GM%**.
- **Customer Performance** table (NS $, GM $, GM%).
- **Product Performance** by segment (Notebook, Peripherals, Desktop, Accessories, Storage, Networking, etc.).
- **Unit Economics** visuals linking Net Sales, invoice deductions, COGS and Gross Margin.

### 4. Marketing View
- **Product Performance Matrix** (Net Sales vs GM%) to spot profitable vs underperforming SKUs.
- **Product Performance** table (NS $, GM $, GM%, NP $, NP%).
- **Region / Market performance** (NS $, GM $, GM%, NP% by region).
- **Unit Economics** visuals for cost structure and profitability impact.

### 5. Supply Chain View
- KPIs for **Forecast Accuracy, Net Error and ABS Error**.
- **Accuracy / Net Error trend** over time.
- **Key Matrices by Customer**:
  - Forecast Accuracy %, Accuracy % vs LY, Net Error %, Risk flag (OOS / EI).
- **Key Matrices by Product Segment**:
  - Forecast Accuracy %, Net Error %, risk classification.

### 6. Executive View
- High-level dashboard combining insights from all dimensions:
  - **Net Sales, GM%, Net Profit %, Forecast Accuracy** KPI cards.
  - **Key Insights by Sub-Zone** (NS $, GM%, NP%, Market Share, Net Error, Risk).
  - **Top 5 Customers by Revenue** and **Top 5 Products by Revenue**.
  - **Revenue by Division** and **Revenue by Channel** (Retailer, Direct, Distributor).
  - **PC Market Share Trend – AtliQ vs Competitors**.
  - **Yearly trend** of Revenue, GM%, NP% and Market Share %.

---

## 🔍 Key Insights

1. **Strong topline growth**  
   Net Sales are around **3.74 bn** (values in dollars & millions) with a **huge uplift vs benchmark (BM ≈ 823.85M, +353%+)**, showing very strong revenue performance.

2. **Healthy margins but profitability issue**  
   **GM% is ~38.1%**, slightly above benchmark, indicating good pricing and product mix, but **Net Profit % is negative**, meaning operating expenses, COGS and post-invoice deductions are eroding the bottom line.

3. **Revenue concentrated in a few regions**  
   Sub-zones like **NA, ROA and India** contribute the majority of Net Sales and show strong GM%, while **LATAM, SE and ANZ** lag in either revenue or profitability, highlighting clear regional improvement opportunities.

4. **Dependence on key customers and products**  
   A small set of customers (e.g., **Amazon, AtliQ Exclusive, AtliQ e-Store, Flipkart**) and core product segments (especially **Notebooks, Peripherals and Desktops**) drive a large share of revenue and margin, creating both strategic leverage and concentration risk.

5. **Supply chain inefficiencies impacting risk**  
   Overall **Forecast Accuracy is ~73%**, with several customers and product segments showing high **Net Error** and being flagged as **OOS (Out of Stock) or EI (Excess Inventory)**, pointing to demand planning and inventory optimisation gaps.

6. **Channel and division dependence**  
   One business division contributes **over 60% of revenue**, and **Retailer channel alone accounts for ~71.5% of sales**, indicating strong scale through partners but also high dependence on limited divisions and channels.

---

## 🧰 Tech Stack

- **Tool:** Microsoft Power BI  
- **Data Preparation:** Power Query (data cleaning, transformation, calculated columns)  
- **Data Modelling:**
  - Fact tables for **Sales / Finance / Supply Chain**
  - Dimension tables for **Date, Customer, Product, Region, Segment, Channel**, etc.
- **Techniques:**
  - DAX measures for KPIs (Net Sales, GM%, NP%, Forecast Accuracy, LY vs Target)
  - Bookmarks & navigation buttons
  - Slicers and drill-downs for interactivity
  - Consistent layout and theming for executive reporting

---

<img width="1373" height="735" alt="Screenshot 2025-11-27 211111" src="https://github.com/user-attachments/assets/a2df5456-842e-47e6-bcbf-169730a617ca" />

