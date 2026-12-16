# 🛒 E-Commerce Sales Dashboard (Power BI)

A 3-page interactive Power BI dashboard for analysing an e-commerce business. It covers revenue, profit margin, products, customers, returns, cancellations and shipping performance across regions, channels and payment methods.

> File: `E-commerce_Dashboard_power_BI.pbix`

---

## 📌 Project Overview

The report is built for business and management teams. It helps answer questions like:

- How much net revenue are we earning, and how is it trending month by month?
- Which categories, sub-categories, brands and products perform best?
- What is the gross margin and how much discount are we giving?
- Which channels, zones, cities and payment methods drive revenue?
- Where do we lose revenue through returns and cancellations?
- How fast are orders shipped, and who are our most valuable customer segments?

## 📊 Dashboard Pages

### 1️⃣ Executive Overview
High-level business health at a glance.

- **KPI cards:** Net Revenue, Gross Margin %, Avg Order Value, Return Rate %, Delivered Orders
- **Charts:**
  - Net Revenue by Month (line)
  - Net Revenue by Zone (column)
  - Net Revenue by Category (bar)
  - Net Revenue by Channel (donut)
  - Net Revenue by Payment Method (bar)

### 2️⃣ Products & Margin
Product and profitability analysis.

- **KPI cards:** Net Revenue, Gross Profit, Gross Margin %, Avg Discount %, Units Sold
- **Charts:**
  - Net Revenue by Brand (bar)
  - Top 10 Products by Net Revenue (bar)
  - Gross Margin % by Category (column)
  - Category and Sub-Category Performance (matrix: Net Revenue, Units Sold, Gross Margin %, Return Rate %)

### 3️⃣ Customers & Operations
Customer value and operational efficiency.

- **KPI cards:** Active Customers, Revenue per Customer, Return Rate %, Cancellation Rate %, Avg Shipping Days (Delivered)
- **Charts:**
  - Net Revenue by Customer Segment (donut)
  - Net Revenue by City (bar)
  - Return Rate % by Category (column)
  - Cancellation Rate % by Payment Method (column)
  - Avg Shipping Days by Zone (column)

### 🎛️ Slicers & Navigation
Every page has slicers for **Year, Category, Channel and Zone** (the Products page and Executive page filter by the same fields), plus navigation buttons to move between pages.

## 🗂️ Data Model

Star schema with two fact tables and dimension tables:

```
dim_date     ─┐
dim_product  ─┤
dim_customer ─┼──►  fact_order_items  ◄──  fact_orders
dim_region   ─┘
```

| Table | Type | Key fields used in the report |
|---|---|---|
| fact_order_items | Fact | Net Revenue, Gross Profit, Units Sold, discounts, shipping days, returns |
| fact_orders | Fact | channel, payment_method |
| dim_product | Dimension | product_name, brand, category, sub_category |
| dim_customer | Dimension | customer_segment |
| dim_region | Dimension | zone, city |
| dim_date | Dimension | year, month_name |

## 🧮 Measures Used

| Measure | Purpose |
|---|---|
| Net Revenue | Revenue after discounts |
| Gross Profit | Revenue minus product cost |
| Gross Margin % | Gross Profit ÷ Net Revenue |
| Avg Discount % | Average discount given |
| Avg Order Value | Revenue per order |
| Units Sold | Total quantity sold |
| Delivered Orders | Count of delivered orders |
| Return Rate % | Share of returned items |
| Cancellation Rate % | Share of cancelled orders |
| Avg Shipping Days | Average delivery time (delivered orders only) |
| Active Customers | Distinct customers who ordered |
| Revenue per Customer | Net Revenue ÷ Active Customers |
| Top 10 Product Revenue | Ranking measure for the top products chart |

## 🎨 Design

- Clean, consistent layout at 1280 × 720 on all pages
- Dark navy (`#1B2A3A`) chart titles
- Page navigation buttons for an app-like experience

## 🛠️ Tools Used

- Power BI Desktop
- DAX
- Data modelling (star schema)

## ▶️ How to Use

1. Download or clone this repository.
2. Open `E-commerce_Dashboard_power_BI.pbix` in **Power BI Desktop** (free from Microsoft).
3. Use the slicers (Year, Category, Channel, Zone) and the navigation buttons to explore.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
```


