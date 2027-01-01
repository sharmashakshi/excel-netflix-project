# Excel Netflix Project: Streaming Subscriber Churn Analysis

Why do people cancel a streaming subscription? I used 10,000 subscriber records to find out which customers leave most, using only spreadsheet tools.

![Dashboard](dashboard.png)

## Dataset

- Source: "Predictive Analytics for Customer Churn" on Kaggle (public dataset by Safrin S)
- The full file has 243,787 rows and 21 columns. This project uses the first 10,000 rows.
- Columns include account age, monthly charges, subscription plan, payment method, weekly viewing hours, support tickets per month and a churn flag (1 = left, 0 = stayed).

## What I did

1. **Cleaning**: checked for duplicate rows, blank cells and extra spaces (Remove duplicates, Trim whitespace, COUNTBLANK). The data was already clean: 0 duplicates, 0 blanks.
2. **Helper columns**: rounded monthly charges with ROUND, and grouped weekly watch hours into 4 bands with IFS.
3. **Pivot tables**: churn rate by subscription plan and by watch-hour group.
4. **Customer lookup**: a small tab that pulls a customer's plan, charge, watch group and churn status from their ID using XLOOKUP.
5. **Dashboard**: 5 KPI cards and churn split 5 ways (watch hours, account age, plan, payment method, support tickets) using COUNTIFS and SUMIFS, with a chart for each split.

## Key numbers

| Metric | Value |
|---|---|
| Total subscribers | 10,000 |
| Subscribers who left | 1,766 |
| Churn rate | 17.7% |
| Monthly charges lost from churned users | 23,692.25 |
| Average monthly charge | 12.48 |

## What I found

- **Watch time**: people watching under 10 hours a week left at 26.1%, vs 11.1% at 30+ hours.
- **Account age**: 29.6% of first-year subscribers left, vs 10.7% of those with 5+ years.
- **Support tickets**: churn goes from 13.4% (0 to 2 tickets a month) to 21.4% (6 to 9).
- **Plan and payment method** matter less: about 3 to 4 points between the highest and lowest group.

## Files

- `excel_netflix_project.xlsx`: the full workbook (data, pivots, lookup tab, dashboard)
- `dashboard.png`: screenshot of the dashboard

## Tools

Google Sheets / Excel: ROUND, IFS, COUNTBLANK, pivot tables, XLOOKUP, COUNTIFS, SUMIFS, charts

## Next

Redoing this analysis in SQL, then Power BI and Python.
