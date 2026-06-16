# Sales Analysis Dashboard

A monthly sales performance workbook covering FY2024–2025 across five regions and five product categories. Built in Excel using live formulas (SUMIFS/COUNTIFS), pivot-style summary tables, and charts so the numbers update automatically if the raw data changes.

## What's inside

**Dashboard** – Executive summary with headline KPIs (total revenue, total profit, average margin, total orders), year-over-year growth, top 5 products, a revenue trend chart, and a written breakdown of the Q2 2025 sales dip.

**Raw Data** – 9,520 individual order line items (Order ID, date, region, sales rep, category, product, quantity, price, discount, revenue, cost, profit), formatted as an Excel Table for easy filtering/sorting.

**Monthly Summary** – Revenue, cost, profit, margin, and month-over-month growth for every month, plus revenue and profit/cost trend charts.

**Region Performance** – Revenue, cost, profit, and margin by region, with a dedicated Q1-2025-vs-Q2-2025 comparison table to isolate which region drove the dip.

**Product Performance** – Revenue and profit by category, plus a top-10 products leaderboard by revenue.

## Key finding: Q2 2025 dip

Revenue dropped from ~$33K in March 2025 to a low of ~$14K in April 2025 (about a 58% month-over-month fall) before partially recovering by Q3. Digging into the Region and Product sheets points to three contributing factors:

1. The South region's revenue fell far more sharply than any other region between Q1 and Q2 2025 — a localized issue rather than a market-wide slowdown.
2. Electronics and Furniture, the two highest-priced categories, accounted for most of the lost revenue, so even a modest unit drop hit the topline hard.
3. Average discount rates rose in Q2 2025, but order volume kept falling anyway — meaning the dip was more likely a supply/availability problem than a pricing problem.

The recommendation in the Dashboard sheet is to investigate South region operations (stock levels, delivery, sales rep turnover) for April–June 2025 before relying on further discounts.

## How to use it

- All summary numbers are formulas, not typed-in values — change anything in **Raw Data** and the rest of the workbook recalculates.
- Use the filter arrows on the Raw Data table to slice by region, category, or rep.
- Charts are native Excel charts; right-click any of them to change chart type or update the data range if you add new rows.

## Notes on the data

This workbook uses realistic synthetic sales data generated for practice purposes — useful for portfolio work, learning pivot tables/SUMIFS, or as a template to drop in your own company's order data (just match the column layout in Raw Data).
