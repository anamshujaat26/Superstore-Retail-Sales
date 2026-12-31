# Superstore-Retail-Sales
Superstore retail sales analysis (2015–2018) using Excel and Power BI: data cleaning, exploratory analysis, an interactive dashboard, and 8 business insights with recommendations.
# Superstore Retail Sales Analysis

Exploratory data analysis and dashboard of Superstore retail sales (2015–2018), covering customer purchase volume, monthly seasonality, category revenue and discount sensitivity.

![Dashboard](https://github.com/anamshujaat26/Superstore-Retail-Sales/blob/5ef6f7e63259a63bc3d3ad6c3171aa25d8850f10/Superstore_sales_Dashboard.png)

## Tools
- **Excel:** data cleaning, summary analysis, business findings
- **Power BI:** interactive dashboard

## Dataset
Superstore Sales data: 9,994 raw order lines (9,993 after removing one duplicate in the notebook). The CSV also contains People and Returns tables below the orders, which are excluded from the sales analysis. Returned orders are still included in totals.

## Key metrics

| Revenue | Profit | Margin | Orders | Customers | Avg order value |
|---|---|---|---|---|---|
| $2.30M | $286.4K | 12.47% | 5,009 | 793 | $458.6 |

## Dashboard features
- KPI cards, with date, region and category filters
- Revenue by category and customer segment
- Monthly revenue and profit trend
- Revenue and profit by region
- Discount vs profit scatter plot
- Top 10 products by revenue

## Insights and recommendations

| Insight | Recommendation |
|---|---|
| Profit margin is 12.47% | Track margin alongside revenue |
| Sep, Nov and Dec bring about 43% of revenue | Prepare stock before September |
| Technology leads with $836K revenue and $145K profit | Prioritise it in stock and marketing |
| Furniture has only about a 2% margin | Review pricing, discounts and costs |
| Discount levels of 30% or more all show losses | Require approval above 20% |
| West margin is 15%, Central 8% | Review Central's discounts and product mix |
| Consumer brings 50.6% of revenue; Home Office has a higher margin | Retain Consumer, test Home Office campaigns |
| Canon imageCLASS 2200 earns $62K, over twice the next product | Keep it stocked and grow other products |

## Repository structure
```
├── data/superstore_sales.csv
├── notebooks/Superstore_EDA.ipynb
├── excel/superstore_analysis.xlsx
├── powerbi/Task_1.pbix
├── images/dashboard.png
└── README.md
```

## How to use
1. Clone or download this repository.
2. Open the `.xlsx` file in Excel and the `.pbix` file in Power BI Desktop.
3. For the notebook, copy `superstore_sales.csv` into the `notebooks` folder, then run all cells.

## Author
**Anam Shujaat**, Data Analyst



