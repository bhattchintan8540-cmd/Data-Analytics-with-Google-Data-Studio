# Superstore Sales Analysis

Sales and profitability analysis for a US-based retail superstore, examining what drives revenue and profit across regions, categories, segments, and shipping modes. The objective is to surface actionable insights for sales strategy and operations.

**9,994 order lines · 5,009 orders · Jan 2014 – Dec 2017 · 4 regions · 49 states · 793 customers**

| Metric | Value |
|---|---|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Profit Margin | ~12.5% |
| Total Products | 1,862 |
| Customer Segments | Consumer, Corporate, Home Office |
| Categories | Furniture, Office Supplies, Technology |

---

## Dashboard
Sales performance dashboard: revenue, profit, segments, and regions

- **Sales by Region** — Bar chart comparing East, West, Central, and South region performance
- **Profit by Category** — Breakdown of Furniture, Office Supplies, and Technology profitability
- **Sales & Profit Trend** — Year-over-year line chart from 2014 to 2017
- **Segment Distribution** — Pie chart of Consumer, Corporate, and Home Office share
- **Top Sub-Categories** — Ranked bar chart of best and worst performing sub-categories
- **Shipping Mode Analysis** — Comparison of Standard, Second, First Class, and Same Day delivery

---

## Objectives
- Identify which regions, categories, and segments drive the most sales and profit.
- Find sub-categories and products that are high-revenue but low or negative in profit.
- Understand how discounting affects profitability across different product lines.
- Analyse shipping mode preferences by customer segment.
- Provide a year-over-year view of sales and profit growth from 2014 to 2017.

---

## Key Insights
- **Technology leads in profit.** Despite lower order volume, Technology generates the highest profit margin among the three categories. Furniture, in contrast, has several sub-categories with consistent losses.
- **Tables and Bookcases are loss-making.** Heavy discounting on Furniture sub-categories, particularly Tables, results in negative profit on many orders.
- **Consumer segment dominates.** Consumer orders make up the largest share of total orders, followed by Corporate and Home Office.
- **West and East are the strongest regions.** The Central and South regions lag behind in both sales volume and profit.
- **Discounts hurt margins significantly.** Orders with discounts above 20% frequently result in negative profit, particularly in Furniture and Office Supplies.
- **Standard Class is the preferred shipping mode.** It accounts for the majority of orders across all segments, while Same Day shipping is used least frequently.
- **Sales grew year-on-year.** Revenue increased steadily from 2014 to 2017, with the strongest growth observed in Technology.

---

## Process
- Source dataset: Superstore Sales dataset with 9,994 rows and 21 columns.
- Fields include Order ID, Order Date, Ship Date, Ship Mode, Customer Segment, Region, Category, Sub-Category, Product Name, Sales, Quantity, Discount, and Profit.
- Date range spans January 2014 to December 2017 across 49 US states.
- Data was cleaned and loaded into Google Data Studio (Looker Studio) for interactive visualisation.
- Calculated fields were created for Profit Margin, Sales Growth, and Discount Bands.
- Filters were applied for Region, Segment, Category, and Year for interactive exploration.

---

## Tools
- **Google Data Studio (Looker Studio)** for interactive dashboard and visualisation
- **Microsoft Excel** for initial data inspection and cleaning
- **Google Sheets** as the data connector to Google Data Studio

---

## Repository Map

| Path | What it is |
|---|---|
| `Dataset/Data_Source.xlsx` | Raw Superstore dataset, 9,994 rows and 21 columns |
| `Working File/` | Google Data Studio working files and report links |
| `Dashboard/` | Screenshots of the published dashboard |
| `Readme/README.md` | Project overview and documentation |

---

## Parameters

| Choice | Value |
|---|---|
| Date range | January 2014 – December 2017 |
| Regions | East, West, Central, South |
| Customer segments | Consumer, Corporate, Home Office |
| Categories | Furniture, Office Supplies, Technology |
| Profit margin threshold | Orders with discount > 20% flagged as low-margin |
| Shipping modes | Standard Class, Second Class, First Class, Same Day |

