# 🌸 Ferns & Petals (FNP) — Sales Analysis Dashboard

![FNP Sales Analysis Dashboard](Dashboard.png)

## Executive Summary

Ferns and Petals (FNP) is a gifting company that fulfills orders for occasions such as Diwali, Raksha Bandhan, Holi, Valentine's Day, Birthdays, and Anniversaries. This project analyzes a dataset of **1,000 orders** to uncover trends in revenue, customer spending, delivery performance, and product/city-level demand — with the goal of helping FNP sharpen its sales strategy and improve customer satisfaction.

An interactive **Microsoft Excel dashboard** was built to answer 10 core business questions spanning revenue, delivery efficiency, seasonality, product performance, and geographic demand.

### Key Metrics at a Glance

| Metric | Value |
|---|---|
| **Total Revenue** | ₹35,20,984.00 |
| **Total Orders** | 1,000 |
| **Average Order Delivery Time** | 5.53 days |
| **Average Customer Spend** | ₹3,520.98 |

### Key Insights

- **Revenue by Occasion:** Anniversary and Raksha Bandhan generate the highest revenue among all occasions, followed closely by Holi, with Birthday, Valentine's Day and Diwali trailing behind — suggesting gifting behavior skews toward relationship-based occasions over festivals.
- **Revenue by Category:** Colors (likely festival/Holi-related products) and Soft Toys / Sweets are the top-performing categories by revenue, while Mugs and Plants contribute comparatively less.
- **Monthly Sales Trend:** Sales show sharp seasonal spikes — most notably in February (Valentine's season) and August (Raksha Bandhan season) — with steep drops in the months between, highlighting FNP's strong dependence on occasion-driven demand rather than steady year-round sales.
- **Order Time (Hourly):** Order volume fluctuates throughout the day without one dominant peak, though activity trends slightly higher in the evening hours — useful for planning staffing and customer support windows.
- **Top 5 Products:** Four products each generate over ₹1,00,000 in revenue — "Magnam Set" (₹1,21,905), "Quia Gift" (₹1,14,476), "Dolores Gift" and "Harum Pack" — with "Deserunt Box" just below, indicating strong demand for premium/bundled gift sets.
- **Top Cities by Orders:** Order volume is fairly distributed across cities like Imphal, Dhanbad, Kavali and Haridwar rather than concentrated in one metro, pointing to strong Tier-2/Tier-3 city demand for FNP.
- **Delivery Performance:** With an average delivery time of 5.53 days, there is room to investigate whether higher order quantities or specific cities are driving up delivery time, and whether faster fulfillment could improve customer satisfaction and repeat purchases.

### Business Recommendations

1. **Double down on relationship-driven occasions** (Anniversary, Raksha Bandhan) with targeted marketing and expanded product lines, since these outperform festival-based occasions in revenue.
2. **Smooth out seasonality** by introducing mid-year promotions or bundled offers during low-demand months to reduce dependency on Feb/Aug spikes.
3. **Invest in top-performing products** (Magnam Set, Quia Gift–style bundles) by expanding similar premium gift sets across other occasions.
4. **Strengthen logistics in high-order-volume, non-metro cities** to keep delivery times competitive as demand grows outside major metros.
5. **Investigate the order quantity–delivery time relationship** further to identify fulfillment bottlenecks and set realistic delivery SLAs.

---

## Dashboard Preview

The dashboard includes the following visuals:
- Revenue by Occasion
- Revenue by Category
- Revenue by Hour (Order Time)
- Revenue by Month (2023 seasonality trend)
- Top 5 Products by Revenue
- Top 10 Cities by Orders
- Interactive filters (slicers and timelines): Order Date, Delivery Date, Occasion

## Business Questions Answered

1. What is the total revenue generated?
2. What is the average order delivery time?
3. How do sales fluctuate month-to-month across 2023?
4. Which products generate the most revenue?
5. What is the average customer spend?
6. How do the top 5 products perform over time?
7. Which 10 cities place the most orders?
8. Does order quantity impact delivery time?
9. How does revenue compare across occasions?
10. Which products are most popular for which occasions?

## Dataset

| File | Description | Size |
|---|---|---|
| `Datasets/orders.csv` | Order ID, customer, product, quantity, order and delivery dates and times, location, occasion | 1,000 rows, 10 columns |
| `Datasets/products.csv` | Product name, category, price (INR), occasion | 70 rows, 6 columns |
| `Datasets/customers.csv` | Customer ID, name, city, contact details | 100 rows, 7 columns |

The three tables were joined on `Customer_ID` and `Product_ID`. The problem statement is provided in `Ferns and Petals Sales Analysis.pdf`.

## Tools Used

- **Microsoft Excel:** PivotTables and PivotCharts for the analysis and visuals
- **Slicers and Timelines:** interactive filters for Order Date, Delivery Date and Occasion
- **Power Query Editor:** data loading, cleaning and combining the three tables

## Files in This Repository

- `Dashboard_fnp.xlsx` — Excel workbook with the PivotTables, PivotCharts, slicers, timelines and the interactive dashboard
- `Dashboard.png` — Screenshot of the interactive sales dashboard
- `Datasets/` — Source data (`orders.csv`, `products.csv`, `customers.csv`)
- `Ferns and Petals Sales Analysis.pdf` — Problem statement
- `README.md` — Project overview and executive summary (this file)

## Author

*Ankitha K*
