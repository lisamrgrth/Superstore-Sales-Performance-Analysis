# 📊 Superstore Sales Performance Analysis

> **Tools:** Microsoft Excel (Power Query · Pivot Table · IF Formula · VLOOKUP) · Power BI                    
> **Domain:** Retail Sales Analytics · Business Intelligence                                                   
> **Period:** 2015–2018 · 9,800+ Transactions

---

## 🖼️ Dashboard Preview

![Superstore Sales Performance Dashboard](assets/dashboard_preview.png)

---

## 📌 Project Overview

This project analyzes four years of global retail transaction data from a fictional Superstore to uncover sales performance patterns across product categories, geographic regions, and customer segments — resulting in an interactive Power BI dashboard designed for executive-level decision making.

---

## ❓ Problem Statement

Superstore lacked centralized visibility into sales performance across product categories, regions, and customer segments, making it difficult to identify which areas drive the most revenue and where strategic focus is needed.

---

## 🎯 Objectives

- Analyze monthly and yearly revenue trends over a 4-year period
- Identify top-performing categories, sub-categories, and states
- Compare sales contribution across customer segments
- Classify orders by transaction value (High / Medium / Low) using business rules
- Build an interactive executive dashboard for data-driven decision making

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **KPI Cards** | Total Revenue ($2.26M), Total Orders (4.922K), Avg. Order Value ($230.77) — high-level metrics for instant business health check |
| **Monthly Revenue Trend** | Line chart showing month-over-month sales fluctuation across 4 years, revealing a consistent upward trajectory and seasonal peaks |
| **Revenue by Category & Order Priority** | Clustered bar chart comparing sales across Technology, Furniture, and Office Supplies, broken down by order value classification (High / Medium / Low) |
| **Top 8 Sub-Categories by Revenue** | Horizontal bar chart ranking the highest-contributing product sub-categories |
| **Revenue by Shipping Mode** | Bar chart comparing sales volume across Standard Class, Second Class, First Class, and Same Day |
| **Revenue by State** | Bar chart identifying top-performing US states by revenue contribution |
| **Interactive Slicers** | Filter the entire dashboard by Segment (tile), Year, and Region (dropdown) with one click |

---

## 💡 Business Insights

**1. Technology Leads Revenue Across All Years** - The highest-revenue category at up to $0.6M, driven by High Value orders. Office Supplies shows more evenly distributed order values, indicating higher frequency at lower transaction sizes.

**2. California and New York Dominate Geographic Revenue** - California ($0.45M) and New York ($0.31M) lead all states by a wide margin. Illinois and Michigan (both $0.08M) represent the clearest untapped growth opportunities.

**3. Phones and Chairs Are the Top Sub-Categories** - Phones ($0.33M) and Chairs ($0.32M) rank first and second in revenue, consistently classified as High Value orders across all segments.

**4. Standard Class Dominates Shipping** - Standard Class accounts for $1.3M in revenue, far ahead of other shipping modes. Same Day ($0.1M) is the least utilized, suggesting low customer awareness or uncompetitive pricing.

**5. Consumer Segment Leads in Volume, Corporate in Value** - Consumer generates the most transactions, but Corporate orders carry higher average values, making it a strong target for B2B upselling.

**6. Revenue Grows Consistently Year Over Year** - Monthly revenue trends upward from Jan 2015 to Dec 2018, with recurring peaks in Q3 and Q4 each year.

---

## 🛠️ Tools & Skills

| Tool | Usage |
|---|---|
| **Power Query** | Import CSV, date format transformation, extract Year & Month columns from Order Date |
| **Microsoft Excel** | Pivot Table (sales by Category / Region / Segment / Ship Mode), IF Formula (order classification: High / Medium / Low Value), VLOOKUP (cross-sheet enrichment), Calculated Field (% sales contribution) |
| **Power BI** | KPI Cards, Line Chart, Clustered Bar Chart, Horizontal Bar Chart, Tile & Dropdown Slicers, Power Query Editor |

---

## 📂 Dataset

- **Source:** [Kaggle — Superstore Sales Dataset](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting)
- **Rows:** 9,800+ transactions
- **Period:** January 2015 – December 2018
- **Key Columns:** Order Date, Ship Date, Ship Mode, Segment, Region, State, Category, Sub-Category, Sales

---

## 🔄 Workflow

```
1. Data Cleaning        → Check duplicates, nulls, standardize text values
2. Power Query          → Import CSV, transform dates, extract Year & Month
3. Exploratory Analysis → Pivot Tables by Category, Region, Segment, Ship Mode
4. Formula Layer        → IF classification, VLOOKUP enrichment, Calculated Fields
5. Power BI Dashboard   → KPI Cards, charts, slicers, Power Query Editor
6. Business Insights    → Key findings and Business recommendations
```

---
## ✅ Business Recommendations

1. **Prioritize Phones and Chairs** in stock and promotional planning because these are consistently the top two revenue-generating sub-categories at $0.33M and $0.32M respectively.


2. **Expand focus to underperforming states** such as Illinois and Michigan because both show untapped potential compared to dominant markets like California and New York.


3. **Reassess Same Day Shipping** which has the lowest utilization at $0.1M. Please review pricing and promotional visibility to drive adoption.


4. **Increase Corporate Segment engagement** because higher average order values make it a strong target for B2B upselling strategies.


5. **Leverage Q3 to Q4 seasonality** for inventory preparation and targeted promotional campaigns based on consistent yearly peaks.

---

## 👩‍💻 Author

**Lisa Margaretha Esron Tobing**

[LinkedIn](https://linkedin.com/in/lisamrgrth) · [GitHub](https://github.com/lisamrgrth)