# Supply Chain Performance Dashboard (Power BI)

An interactive Power BI dashboard analyzing about 180,000 order records to find what's causing late deliveries and changes in sales.

![Dashboard](dashboard/dashboard.png)

## Business Problem

A global retailer ships orders across 5 markets and 23 regions. Leadership wants to know:
- How often orders arrive late, and why?
- Is the problem tied to shipping method, location, or both?
- How are sales and profit trending, and which product categories drive profit?

## Key Findings

| # | Finding |
|---|---|
| 1 | **54.8% of orders arrive late.** |
| 2 | **First Class is late 95.3% of the time.** The premium option is the least reliable, while Standard Class is late only 38.1% of the time. |
| 3 | **Region barely matters.** The 10 worst regions range only from 55.3% to 57.6% late, so the issue is company-wide scheduling, not geography. |
| 4 | **In late 2017, orders rose ~20% while revenue fell ~70%.** Average order value dropped from about $600 to $155. |
| 5 | **Fishing is the top-profit category** ($756K), 53% ahead of #2 (Cleats). |

Full write-up with recommendations: [Findings Memo](report/Findings_Memo.pdf)

## Recommendations

1. Reset delivery promises and processes for First and Second Class shipping.
2. Fix late deliveries centrally rather than region by region.
3. Investigate the late-2017 drop in average order value (product mix, pricing, data completeness).
4. Prioritize inventory and delivery reliability for top-profit categories.

## Dashboard Features

- **KPI cards:** Total Orders, Total Sales, Total Profit, Late Delivery %
- **Late delivery rate** by shipping mode and by region (Top 10)
- **Monthly Sales vs. Orders** dual-axis trend
- **Top 10 categories** by profit
- **Interactive filters** for Market and Customer Segment

## Data

- **Source:** [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle)
- **Size:** 180,519 order line items, 53 columns, 2015 to early 2018
- The raw CSV isn't included in this repo because of its size. Download it from Kaggle to reproduce.

## Data Preparation (Power Query)

1. Imported the CSV with Western European (1252) encoding to fix special characters
2. Removed 11 columns with private or unused data (customer names, emails, passwords, street addresses, zip codes, coordinates, product images and descriptions)
3. Renamed columns for clarity (for example, `Days for shipping (real)` → `Days Actual`)
4. Converted order and ship dates to Date/Time using the US locale
5. Added a calculated column, `Days Late` = Days Actual − Days Scheduled
6. Checked data quality with column profiling (no errors or empty values in key fields)

## DAX Measures

```DAX
Total Orders    = DISTINCTCOUNT(Orders[Order Id])
Total Sales     = SUM(Orders[Sales])
Total Profit    = SUM(Orders[Order Profit Per Order])
Late Delivery % = DIVIDE(
                    CALCULATE([Total Orders], Orders[Delivery Status] = "Late delivery"),
                    [Total Orders])
```

## Tools

Power BI Desktop · Power Query · DAX

## Files

```
├── README.md
├── Supply Chain Dashboard.pbix
├── dashboard/
│   └── dashboard.png
└── report/
    └── Findings_Memo.pdf
```

## Author

**Asma Ilyas** · B.S. Business Information Technology (Operations & Supply Chain Management), Virginia Tech
