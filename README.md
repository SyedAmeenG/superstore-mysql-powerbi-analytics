# Superstore Retail Sales & Profitability Analytics (MySQL + Power BI)

An end-to-end business intelligence project integrating a relational **MySQL** database (`superstore_analytics`) with an interactive **Power BI** executive dashboard to analyze multi-year retail revenue, regional performance, customer segments, and discount-driven profit erosion across **9,994 orders (2014–2017)**.

---

## Dashboard Preview

![Superstore Executive Dashboard](PowerBI/dashboard_preview.png)

---

## Repository Structure

```text
├── MySQL/
│   └── superstore_analytics.sql       # Database schema and superstore_sales table export
├── PowerBI/
│   ├── Superstore_Analytics.pbix      # Interactive Power BI report file
│   └── dashboard_preview.png          # High-resolution dashboard screenshot
├── .gitignore
└── README.md
```

---

## Tech Stack & Data Pipeline

1. **Database Layer (MySQL):**
   * Created the `superstore_analytics` schema and loaded the retail transaction dataset into the `superstore_sales` table (21 attributes covering order dates, shipping modes, customer segments, geography, product hierarchy, sales, quantity, discount, and profit).
2. **ETL & Data Modeling (Power Query & DAX):**
   * Connected Power BI Desktop directly to the local MySQL instance via **MySQL Connector/NET** (`Import` mode).
   * Resolved US locale date parsing (`MM/DD/YYYY`) for `Order Date` and `Ship Date` via Power Query locale transformation.
   * Built custom DAX measures for margin evaluation and profitable vs. loss-making revenue segmentation.
3. **Visualization Layer (Power BI):**
   * Designed a single-page executive overview with interactive **Year** and **Customer Segment** slicers, top-line KPI cards, shipping funnel, category stacked comparison, regional breakdown, state-level profitability, multi-year monthly trend, and discount-vs-margin scatter diagnostics.

---

## Core DAX Measures

```dax
Profit Margin % = 
DIVIDE(SUM(superstore_sales[Profit]), SUM(superstore_sales[Sales]), 0)

Profitable Sales = 
CALCULATE(SUM(superstore_sales[Sales]), superstore_sales[Profit] > 0)

Loss-Making Sales = 
CALCULATE(SUM(superstore_sales[Sales]), superstore_sales[Profit] <= 0)
```

---

## Key Analytical Findings

* **Overall Financial Performance:** Generated **$2.30M** in gross sales and **$286.40K** in net profit (**12.47%** profit margin) across **5,009** unique orders, with **78.4%** (**$1.80M**) originating from profitable transactions.
* **Category Margin Divergence:** **Technology** ($836.2K sales, **17.40%** margin) and **Office Supplies** ($719.0K sales, **17.04%** margin) drive net earnings, whereas **Furniture** ($742.0K sales) yields only **$18.45K** profit (**2.49%** margin) due to heavy discounting on **Tables** (-$17.7K loss) and **Bookcases** (-$3.5K loss).
* **Discount Threshold Impact:** Transactions with discounts at or below **20%** remain consistently profitable, whereas orders discounted above **20%** turn net negative across sub-categories.
* **Regional & Segment Split:** **West** ($725.5K sales, **14.94%** margin) and **East** ($678.8K sales, **13.48%** margin) lead regional profitability, while the **Consumer** segment accounts for **50.56%** of total revenue.

---

## How to Reproduce

1. Import `MySQL/superstore_analytics.sql` into your local MySQL server (`mysql -u root -p < MySQL/superstore_analytics.sql`).
2. Open `PowerBI/Superstore_Analytics.pbix` in **Power BI Desktop**.
3. Go to **Transform data → Data source settings**, update the MySQL server credentials if needed, and click **Refresh**."# superstore-mysql-powerbi-analytics" 
