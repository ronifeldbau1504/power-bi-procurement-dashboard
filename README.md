# Procurement Dashboard — Power BI

An end-to-end Power BI dashboard analyzing supplier performance and procurement spend, built as an independent portfolio project.

![Procurement Dashboard](dashboard.jpg)

## What it shows

- **KPI cards:** total spend (₪7.30M), number of orders (600), on-time delivery rate (52.83%), and average delay (1.18 days).
- **Spend by supplier** (bar chart) and **monthly spend trend** (line chart).
- **Supplier performance table:** orders, late-order percentage, average delay days, and total spend per supplier, with conditional formatting on late percentage.
- **Interactive slicers** for category and buyer.

## Key insights

1. **Zeta Logistics** is the least reliable supplier: 84.7% of its orders arrive late, with an average delay of 5.4 days, far above all other suppliers.
2. Spend is concentrated with **Gamma Electronics** (about ₪1.53M, 21% of total spend), which is also the most reliable supplier, with only 29.1% late orders.
3. Monthly spend peaked in **July 2026** at over ₪1M, roughly double the typical month, suggesting seasonal demand or a one-time large purchase.

**Recommendation:** renegotiate service levels with Zeta Logistics or qualify an alternative logistics supplier, while protecting the strategic relationship with Gamma Electronics.

## How it was built

- **Power Query:** data-type validation, blank-row removal, and a calculated `is_late` flag derived from `delay_days`.
- **Data model:** a dedicated Calendar date table (`CALENDARAUTO` with year/month columns) related to the orders table on `order_date` (one-to-many).
- **DAX measures:** `Total_Spend`, `Orders`, `Late_Orders`, `On_Time_%`, `Late_%`, `Avg_Delay_Days`, and `Avg_Order_Value`, composed from smaller base measures using `SUM`, `COUNT`, `CALCULATE`, `DIVIDE`, and `AVERAGE`.

## Data

`purchase_orders_practice.csv` contains 600 synthetic purchase orders (supplier, city, category, buyer, order/promised/actual delivery dates, quantity, price, total, on-time flag, delay days). The data is fictional and was generated for practice, modeled on real procurement processes in Priority ERP.

## Tools

Power BI Desktop (Power Query, DAX, data modeling), CSV.
