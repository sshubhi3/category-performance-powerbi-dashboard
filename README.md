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

**KPI Cards** — Total Revenue, Total Profit, Total Orders, and Profit Margin % are shown at the top so the most important numbers are visible immediately.

**Category Analysis** — A breakdown of how each category (Technology, Furniture, Office Supplies, Apparel) contributes to overall revenue and profit. Helped me spot that some categories have high sales but surprisingly thin margins.

**Region-wise Sales** — Compared performance across North, South, East, and West regions. Useful for understanding where the business is strong and where there might be room to grow.

**Monthly Trend** — A line chart showing sales across all 12 months with drill-down by quarter. You can clearly see which months spike and which ones dip.

**Interactive Slicers** — Filters for Region, Category, and Order Date. All visuals update together when you apply a filter, which makes exploration much faster.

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

---

## How to run it

1. Download the `.pbix` file
2. Open it in Power BI Desktop
3. If the data doesn't load, go to Transform Data → Data Source Settings and update the path to the CSV file
4. Use the slicers on the left to filter by region, category, or date

---

## Files

```
├── CategoryPerformance.pbix    # Power BI dashboard
├── retail_sales_data.csv       # Dataset used
└── README.md
```

---

## About me

I'm a fresher currently building my skills in data analytics and business intelligence. This project helped me get hands-on experience with Power BI, DAX, and thinking about data from a business perspective rather than just a technical one.

Feel free to connect or share feedback — always looking to improve.

**GitHub:** [sshubhi3](https://github.com/sshubhi3)

