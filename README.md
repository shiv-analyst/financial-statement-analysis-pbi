# Financial Statement Analysis Dashboard (Power BI)

An interactive Power BI dashboard comparing financial performance across 5 companies, built on a financial statement dataset spanning monthly data for 2023.

![Company Comparison Overview](screenshots/company_comparison_overview.jpg)

## Overview

This project analyzes and visualizes core financial statement metrics — Revenue, Net Profit, Operating Expenses, COGS, Interest Expense, and Tax — across 5 companies, with the goal of comparing profitability and cost efficiency rather than just top-line size.

**Companies covered:** FinEdge, XYZ Corp, GrowWell, ABC Ltd, Alpha Inc
**Time range:** Monthly data, Jan 2023 – Nov 2023
**Total revenue across all companies:** ₹85,90,14,730.90

## Key Visuals

- **Revenue & Net Profit by Company** — bar and combo charts comparing absolute performance
- **Profit Margin by Company** — overall blended margin of 19.35%, plus a regional split (East/North/South/West) of margin by company
- **Operating Expenses & COGS % by Company** — cost-efficiency comparison (Operating Expenses as % of Revenue ranges ~84.6%–85.8% across companies; COGS % ranges ~55%–57%)
- **Net Profit, Interest Expense & Tax by Company** — a fuller profitability waterfall view beyond just the top line
- **Revenue & Net Profit decomposition tree** — drill-down from total revenue into per-company contribution
- **Monthly trend lines** — Revenue and Net Profit by month, for all 5 companies, Jan–Nov 2023

![Expense and Margin Breakdown](screenshots/expense_margin_breakdown.jpg)

![Monthly Trend](screenshots/monthly_trend.jpg)

## Key Insights

- **XYZ Corp** generates the highest revenue (₹20.1 Cr) of the five companies, with FinEdge and GrowWell close behind
- Operating expense ratios are tightly clustered (~84.6%–85.8% of revenue) across all 5 companies — none stands out as a clear cost outlier
- Overall blended profit margin across the portfolio is **19.35%**
- Monthly revenue and profit show no single company consistently leading every month — rankings shift month to month, which the trend view makes visible at a glance

## Tools Used

- Power BI Desktop (Data Model, DAX measures, decomposition tree, combo/ribbon charts)

## Files

- `Financial_Statement_Analysis.pbix` — the Power BI source file
- `Financial_Statement_Analysis_Report.pdf` — exported report pages (for quick viewing without opening Power BI)

## What I'd Add Next

- Balance sheet ratios (current ratio, debt-to-equity) if the dataset is extended beyond P&L items
- Year-over-year comparison once more than one year of data is available
- A written 1-page recommendation memo summarizing which company looks strongest on a risk-adjusted basis
