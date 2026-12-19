# Amazon India Sales Dashboard

**Student:** Prince Kumar | **Tool used:** Microsoft Excel

## 1. Project overview
I built this Excel dashboard for Manoj to share with his manager, Ravi. Since Ravi does not come from a technical background, the goal was to put the important business numbers on one clean sheet so he can quickly check sales, profit, orders, returns, payments, fulfillment, and state performance without going through raw data.

## 2. Dataset
The dataset has 10,000 orders from January 2024 to August 2026 (full 2024, full 2025, and the first 8 months of 2026).

The project brief covered four main areas:
- Overall sales, profit, orders, units, AOV, profit margin, and monthly trend
- Category-wise sales, profit, units sold, and Top 10 products by sales
- Order status counts, return and cancellation rates, and category-wise losses
- Payment method, fulfillment method, and state-wise performance

## 3. Data preparation
- Checks done: I checked the dataset for blank cells, duplicate Order_ID values, and made sure dates and money columns were stored in the right format. The original file is kept untouched inside `data/Amazon_Sales_Data_India.xlsx`, and all calculations are inside the `dashboard/` file.
- Fields created: I grouped `Order_Date` into Year and Month for the trend chart, and calculated summary KPIs (Average Order Value, Profit Margin %, Return Rate %, and Cancellation Rate %) on the `Analysis` sheet. I also used PivotTables and Linked Pictures beside the pie, doughnut, and state charts so Ravi can read exact profit and order counts without crowding the charts.
- Cancelled and returned orders: I kept all 10,000 orders in the PivotTables so order counts, Return Rate %, and Cancellation Rate % reflect the complete order list rather than hiding lost orders.

## 4. KPI definitions
- Total Sales = `SUM(Total_Sales_INR)` = ₹15.58 Cr (exact: ₹15,57,89,893.89, shown as ₹15,57,89,894 on the card)
- Total Profit = `SUM(Profit_INR)` = ₹3.32 Cr (exact: ₹3,31,67,008.49, shown as ₹3,31,67,008 on the card)
- Total Orders = `COUNT(Order_ID)` = 10,000
- Total Units Sold = `SUM(Quantity)` = 24,926
- Average Order Value (AOV) = `Total Sales / Total Orders` = ₹15,579
- Profit Margin % = `(Total Profit / Total Sales) * 100` = 21.29% (shown as 21% on the card)
- Return Rate % = `(Returned Orders / Total Orders) * 100` = 485 / 10,000 = 4.85%
- Cancellation Rate % = `(Cancelled Orders / Total Orders) * 100` = 500 / 10,000 = 5.00%

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Sales stayed flat from 2024 to 2025, then picked up in 2026: Total sales moved from ₹5.70 Cr in 2024 (about ₹47.51L/month) to ₹5.74 Cr in 2025 (about ₹47.86L/month, up 0.73%). In Jan to Aug 2026, sales already reached ₹4.14 Cr, which is ₹51.69L per month on average.
2. Electronics & Mobiles brings in most of the revenue: This single category makes ₹12.36 Cr in sales (79.3%) and ₹2.63 Cr in profit (79.3%) from 7,579 units. The Top 5 products (Laptop Backpack ₹26.53M, Power Bank 20000mAh ₹25.55M, 5G Smartphone ₹24.33M, Wireless Earbuds ₹23.85M, and Smartwatch ₹23.31M) alone make up ₹12.36 Cr (79.3%) of sales, and the Top 10 products cover ₹14.15 Cr (90.9%). If even one of these products goes out of stock, monthly sales would drop noticeably.
3. Nearly 1 out of 10 orders does not convert: Out of 10,000 orders, 8,147 (81.47%) were delivered and 868 (8.68%) were shipped, while 985 orders (9.85%) were lost (500 cancelled at 5.00% and 485 returned at 4.85%). By count, Electronics & Mobiles (300 lost orders) and Apparel & Fashion (258) lose the most. By rate, Beauty & Personal Care is the highest at 10.61% (159 out of 1,499 orders), followed by Apparel & Fashion at 10.00%.
4. UPI dominates payments and Seller Flex has a slightly better margin than FBA: UPI brings ₹78.52M in sales (50.4%) and ₹16.65M in profit, way ahead of Credit/Debit Card (₹31.07M, 19.9%) and COD (₹23.10M, 14.8%). On fulfillment, Amazon (FBA) handles the largest share at ₹107.53M sales (69.0%) and ₹22.88M profit (21.3% margin). Seller Flex has the highest margin at 21.9% (₹31.20M sales, ₹6.82M profit), while Merchant (FBM) sits lowest at 20.3% (₹17.06M sales, ₹3.47M profit).
5. Three states bring almost half the business: Maharashtra (₹29.55M, 1,840 orders), Karnataka (₹24.42M, 1,515 orders), and Delhi (₹22.36M, 1,444 orders) together give ₹76.33M (49.0%) of total sales and 4,799 orders (48.0%). On the lower end, Rajasthan (₹6.62M, 456 orders) and Kerala (₹6.61M, 483 orders) combined make up just ₹13.23M (8.5%).

## 7. Recommendations
1. Look into returns and cancellations in the top problem categories: Review product listings, size/spec details, and packaging for Electronics & Mobiles (300 lost orders), Apparel & Fashion (258), and Beauty & Personal Care (10.61% loss rate). Even a small drop in the 9.85% overall loss rate would save meaningful revenue and handling cost.
2. Keep Top 5 products well stocked while growing secondary categories: Since 5 items generate 79.3% of sales, stockouts there are a big risk. At the same time, pushing Home & Kitchen (₹1.80 Cr sales, 21.35% margin) and Apparel & Fashion (6,452 units sold) can help balance revenue across more categories.
3. Review FBM orders and test growth in mid-tier states: Moving suitable Merchant (FBM) products (20.3% margin) toward Seller Flex (21.9%) or FBA (21.3%) could improve margins. On marketing, keep UPI checkout smooth since half of customers pay through it, and try targeted offers in growing states like Uttar Pradesh (₹14.14M), Telangana (₹13.96M), and West Bengal (₹10.86M), as well as lower-share Rajasthan and Kerala.

## 8. How to use the dashboard
- Open `dashboard/Amazon Sales Data India project no.1.xlsx` in Microsoft Excel and go to the `Dashboard` sheet (or open `screenshots/dashboard.pdf` if you do not have Excel).
- Use the four slicers on the left (`Ship_State`, `Year`, `Category`, and `Order_Status`) to filter the KPI cards, charts, and summary tables together.
- Click the funnel (Clear Filter) icon at the top-right corner of a slicer to reset back to all 10,000 orders.

## 9. Limitations
- The dataset stops at August 2026, so full-year 2026 numbers and the Q4 festive season are not included yet.
- There are no return/cancellation reason columns, customer IDs (to track repeat buyers), or shipping/marketing cost details in the file.
