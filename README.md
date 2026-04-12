# Category Performance Analysis Dashboard — Power BI

A Power BI dashboard I built to analyze retail sales data by category, region, and time period. This was part of my learning journey into business intelligence and data visualization.

---

## What this project is about

I took a retail sales CSV dataset and built an interactive dashboard to answer questions like:
- Which product categories are generating the most revenue and profit?
- How are different regions performing compared to each other?
- Are there any seasonal trends in monthly sales?

The goal was to go beyond just making charts — I wanted the dashboard to actually help someone make a decision.

---

## Dashboard Overview

**KPI Cards** — Total Revenue, Total Profit, and Total Orders are shown at the top so the most important numbers are visible immediately.

**Category Analysis** — A breakdown of how each category (Technology, Furniture, Office Supplies) contributes to overall revenue and profit. Helped me spot that some categories have high sales but surprisingly thin margins.

**Sub-Category Drill-down** — Detailed view of performance by sub-category (Storage, Binders, Appliances, Paper, etc.), enabling granular analysis beyond top-level category groupings.

**Region-wise Sales** — Compared performance across West, East, Central, and South regions. Useful for understanding where the business is strong and where there might be room to grow.

**Monthly Trend** — A line chart showing sales across all order dates with drill-down capability. You can clearly see which periods spike and which ones dip.

**Interactive Slicers** — Filters for Category, Region, and Order Date. All visuals update together when you apply a filter, which makes exploration much faster.

---

## Key Business Insights

These are the actual findings I drew from exploring the dashboard:

**1. West region leads in sales volume**
The West region recorded the highest sum of sales, followed closely by East. South trailed significantly, suggesting potential for targeted growth campaigns or redistribution of sales effort in that region.

**2. Storage and Binders drive Office Supplies revenue**
Within Office Supplies, Storage and Binders are the top sub-categories by revenue, while smaller items like Fasteners and Labels contribute minimally. Inventory and marketing focus should prioritize these high-performing sub-categories.

**3. Sales spikes are irregular, not seasonal**
The order-date trend line shows sharp but inconsistent spikes, with most periods hovering near baseline. This suggests sales are driven by bulk orders or promotions rather than steady daily volume — a pattern worth investigating for demand planning.

**4. Granular filtering exposes thin-margin transactions**
With slicers applied to specific segments, total orders can drop to single digits with very low profit values. This highlights how granular filtering reveals thin-margin, low-volume transactions that can skew averages if not segmented properly.

**5. Category-level profit tracking is essential**
The gap between total sales and profit varies heavily by category. Technology typically carries higher margins than Furniture, making category-level profit monitoring critical for accurate business performance assessment.

---

## Tools Used

- Power BI Desktop
- Power Query — for cleaning and shaping the data
- DAX — for calculated measures like profit margin and order count
- CSV dataset — retail sales transactions

---

## A few things I learned

- Data cleaning took longer than I expected. There were formatting issues in the date column that broke the time intelligence functions until I fixed them in Power Query.
- Choosing the right visual for each question matters. I initially used a table for the regional breakdown but switching to a bar chart made the difference much more obvious.
- Cross-filtering between visuals is one of Power BI's most useful features — once I set it up properly, the whole dashboard felt much more interactive and alive.
- Filtering to a single category reveals edge cases (very small orders, outlier margins) that are invisible in the aggregate view — important for realistic business analysis.

---


## Files

```
├── CategoryPerformance.pbix    # Power BI dashboard
├── retail_sales_data.csv       # Dataset used
└── README.md
```

---

## About me

I'm  building my skills in data analytics and business intelligence. This project helped me get hands-on experience with Power BI, DAX, and thinking about data from a business perspective rather than just a technical one.

Feel free to connect or share feedback — always looking to improve.

**GitHub:** [sshubhi3](https://github.com/sshubhi3)
