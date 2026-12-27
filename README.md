# Blinkit Sales Dashboard (Power BI)

A one-page Power BI report on Blinkit grocery sales: what sells, which outlets sell it, and how items are rated.

![Blinkit dashboard](screenshots/dashboard.png)

## Key metrics

| Metric | Value |
|---|---|
| Total sales | $1.20M |
| Average sales | $141 |
| Number of items (rows) | 8,523 |
| Average rating | 3.92 |

## Key insights
- **Low Fat items bring in about 65% of sales** ($776K vs $425K for Regular). Average sales are similar, so the gap comes from the number of items.
- **Tier 3 outlets lead** with $472K, followed by Tier 2 ($393K) and Tier 1 ($336K).
- **Supermarket Type1 contributes about 66% of sales** ($788K).
- **Fruits and Vegetables ($178K) and Snack Foods ($175K)** are the top item types.
- **Medium outlets sell the most** ($508K), then Small ($445K) and High ($249K).
- **Outlets established in 2018 show the highest sales** ($205K). Two outlets opened that year, against one in each other year shown.

## Features
- Slicers for outlet location type, item type and outlet size
- A field parameter that switches the charts between total sales, average sales, average rating and number of items
- Fat content, item type, outlet size, location and establishment year visuals
- A matrix comparing outlet types

## DAX measures
```dax
Total Sales = SUM('BlinkIT Grocery Data'[Sales])
avg sales   = AVERAGE('BlinkIT Grocery Data'[Sales])
no of items = COUNTROWS('BlinkIT Grocery Data')
avg rating  = AVERAGE('BlinkIT Grocery Data'[Rating])
```

## Data preparation (Power Query)
1. Loaded the `BlinkIT Grocery Data` Excel sheet, promoted headers and set data types
2. Standardised item fat content: `LF` and `low fat` to `Low Fat`, `reg` to `Regular`

## How to open
Open `dashboard/blinkit_dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/). The source Excel file is not included in this repository, so refreshing the data needs your own copy.
