# Mownica Govindarajulu – Data Analytics Portfolio

Power BI projects I've built to practise analysing data and presenting insights. I'm a junior data analyst based in West London.

- [Project 1: Retail Sales Performance Dashboard](#project-1-retail-sales-performance-dashboard-power-bi)
- [Project 2: Sales Performance Dashboard](#project-2-sales-performance-dashboard-power-bi)

---

## Project 1: Retail Sales Performance Dashboard (Power BI)

![Retail Sales Performance Dashboard](images/retail_sales_dashboard.png)

### Overview

An executive dashboard for a UK retail business, built in Power BI from 1,000 orders. It gives a quick view of sales, profit and margin, and lets the user filter by month and product.

**Headline figures:** £1.88M total sales · £559.25K total profit · 29.81% profit margin · 1,000 orders · 100 customers · £623.35 average selling price

**Visuals:** monthly sales trend, top 5 products by profit, total sales by region, sales contribution by category (pie chart), Month and Product slicers, and a Key Insights panel.

### Questions answered

- How did sales change month by month, and which months were highest and lowest?
- Which products made the most profit?
- How were sales spread across regions?
- Which product categories contributed most to sales?

### Key findings

- **Monthly sales:** March was the highest month (£175,515) and October the lowest (£116,132). October sales were 33.83% (£59,383) lower than March.
- **October decline:** TV, Laptop and Sofa accounted for 81.85% of that drop.
- **Regions:** Bristol had the highest sales (£338.5K), followed by Birmingham (£323.4K), Glasgow (£321.4K), London (£306.1K) and Leeds (£300.7K). Manchester was lowest (£286.2K), about 15.5% below Bristol. All six regions were fairly close, so sales were evenly spread across the UK.
- **Categories:** Electronics generated about £1.13M, 60% of total sales. Furniture contributed 29.41% and Office 10.59%.
- **Top 5 products by profit:** Laptop (£65.2K), Printer (£59.2K), Keyboard (£57.8K), Sofa (£57.2K) and Desk (£53.4K).

### Data quality check

During a review of the dashboard, the "Total Sales by Region" chart was found to show figures that were far too small: the regions added up to about £170K instead of £1.88M. I checked the chart and found a leftover filter on that visual only (Product = TV), so it was showing TV sales alone. I cleared the filter and confirmed that the six regions now add up to the £1.88M total. The regional insight was then rewritten using the corrected figures.

### Possible actions (suggestions)

- Look into why sales fell in October, especially for TV, Laptop and Sofa, and consider promotions or stock planning before the same period next year.
- Since Electronics brings in about 60% of sales, keep a close eye on the availability and pricing of key electronic products.
- Because regional sales are evenly spread, national campaigns may work better than focusing on one region.

### Skills shown

Power BI · Power Query · DAX · data validation · KPI reporting · data visualisation · writing insights

---

## Project 2: Sales Performance Dashboard (Power BI)

![Sales Performance Dashboard](images/sales_performance_dashboard.png)

### Overview

A practice dashboard built in Power BI from a small dataset of 20 sales transactions. It compares sales across regions, products and salespeople, with Product and Region slicers to filter the view.

**Headline figures:** £91K total sales · £4.54K average sales per transaction · £6,400 highest single sale · 4 salespeople

### Questions answered

- Which region generated the most and least sales?
- Which product sold best?
- Which salesperson generated the most sales?
- How many transactions were low sales and how many were high sales?

### Key findings

- **Regions:** East was the top region (about £26K) and South the lowest (about £19K).
- **Products:** Laptop was the best-selling product at about £40K, followed by Mobile (about £25.5K) and Tablet (about £25K).
- **Salespeople:** David generated the highest sales (about £26K) and Mary the lowest (about £19K).
- **Sales category:** 12 transactions were classed as low sales and 8 as high sales.
- **Months:** January generated higher sales than February.

### Skills shown

Power BI · Power Query · KPI cards · slicers · bar charts · summarising insights

---

*Thank you for visiting my portfolio.*
