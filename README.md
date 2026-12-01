# 📊 Amazon India Sales Dashboard | Excel Data Analytics Project

## 1. Project Overview

This project analyzes Amazon India sales data using Microsoft Excel to help business stakeholders understand sales performance, profitability, product demand, order status, payment preferences, fulfillment operations, and geographic performance.

Four dashboards were developed to present key business metrics and support data-driven decisions.

**Tool Used:** Microsoft Excel  
**Dataset:** 10,000 Orders  
**Analysis Period:** January 2024 – August 2026

## 2. Dataset Description

The dataset contains 10,000 order records and 13 original columns, including:

- Order ID and Order Date
- Category and Product
- Quantity and Unit Price
- Discount Percentage
- Total Sales and Profit
- Payment Method
- Fulfillment Method
- Order Status
- Shipping State

The original dataset is stored in the `data/` folder. The completed Excel workbook is available in `dashboard/`.

## 3. Data Cleaning and Preparation

The dataset was validated in Excel before dashboard development.

**Validation performed:**
- Checked for duplicate Order IDs — 0 duplicates found.
- Checked for missing values — 0 blank cells found.
- Verified Quantity and Unit Price values.
- Validated Discount Percentage values.
- Checked Sales calculations and Profit values.
- Verified Order Dates and their range.
- Standardized categorical fields.
- Used PivotTables and formulas to prepare dashboard summaries.

The original dataset was preserved separately from the analysis workbook.

**Treatment of returned and cancelled orders:** These orders were retained in the analysis and reported separately through order-status metrics and Sales at Risk. Their recorded sales values were not automatically treated as confirmed realized revenue losses.

## 4. Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Sales | ₹15.58 Crore |
| Total Profit | ₹3.32 Crore |
| Total Orders | 10,000 |
| Total Units Sold | 24,926 |
| Profit Margin | 21.29% |
| Average Order Value | ₹15,578.99 |
| Return Rate | 4.85% |
| Cancellation Rate | 5.00% |
| Sales at Risk | ₹1.56 Crore |

### KPI Definitions

**Total Sales:** Sum of the Total Sales column.

**Total Profit:** Sum of the Profit column.

**Total Orders:** Count of unique Order IDs.

**Total Units Sold:** Sum of Quantity.

**Profit Margin (%):** (Total Profit / Total Sales) × 100.

**Average Order Value:** Total Sales / Total Orders.

**Return Rate (%):** (Returned Orders / Total Orders) × 100.

**Cancellation Rate (%):** (Cancelled Orders / Total Orders) × 100.

**Sales at Risk:** Sum of recorded Sales for Returned and Cancelled orders.

## 5. Dashboard Preview

### Dashboard 1 — Overall Sales & Profit Performance

![Overall Sales Dashboard](screenshots/Overall%20Sales%20%26%20Profit.PNG)

Displays overall Sales, Profit, Orders, Units Sold, Profit Margin, and monthly performance trends.

### Dashboard 2 — Category & Product Performance

![Category Dashboard](screenshots/Category%20Dashboard.PNG)

Analyzes category-level Sales, Profit, Units Sold, and Top 10 Products by Sales.

### Dashboard 3 — Order Status & Sales at Risk

![Order Status Dashboard](screenshots/Order%20Status%20Dashboard.PNG)

Shows Delivered, Shipped, Returned and Cancelled orders, including Return Rate, Cancellation Rate and Sales at Risk.

### Dashboard 4 — Payment, Fulfillment & Geographic Performance

![Payment and Fulfillment Dashboard](screenshots/Fulfillment%20Dashboard.PNG)

![Geography Dashboard](screenshots/Geography%20Dashboard.PNG)

Analyzes payment methods, fulfillment channels, and state-wise Sales, Profit and Order Count.

**Dashboard PDF:** [View All Four Dashboards](screenshots/Dashboards.pdf)

## 6. Key Business Findings

1. **Overall Profitability:** The dataset recorded ₹15.58 crore in Sales and ₹3.32 crore in Profit, with a Profit Margin of 21.29%.

2. **Product Sales Concentration:** The Top 10 Products generated approximately 90.85% of total Sales, indicating substantial dependence on a limited product group.

3. **Returns and Cancellations:** A total of 985 orders were Returned or Cancelled, representing 9.85% of orders and approximately ₹1.56 crore in recorded Sales at Risk.

4. **Payment and Fulfillment Preferences:** UPI accounted for 49.72% of orders, while Amazon FBA handled 70.54% of total orders.

5. **Geographic Performance:** Maharashtra recorded the highest Sales, Profit and Order Count, with 1,840 orders.

## 7. Business Recommendations

1. **Improve Product and Inventory Planning:** Monitor high-performing products closely, maintain their availability, and review lower-performing products to reduce sales concentration risk.

2. **Reduce Returns and Cancellations:** Investigate return reasons, cancellation patterns, product descriptions and fulfillment issues to identify opportunities for operational improvement.

3. **Optimize Payments, Fulfillment and Regional Operations:** Maintain a reliable UPI payment experience, evaluate fulfillment-channel efficiency, and use state-wise performance to guide inventory allocation and regional growth planning.

## 8. How to Use the Dashboard

1. Download the Excel workbook from the `dashboard/` folder.
2. Open it in Microsoft Excel.
3. Navigate between the four dashboard worksheets.
4. Review KPI cards and charts for each business area.
5. Use any available filters or slicers to explore the data.
6. Refer to the PivotTables and calculation worksheets to verify metrics.

The `screenshots/` folder contains dashboard images and a PDF for quick viewing without Excel.

## 9. Limitations

- The analysis is based on the supplied dataset and its recorded values.
- Sales at Risk does not necessarily represent confirmed financial loss.
- The dashboards do not establish the causes of returns or cancellations.
- The analysis does not include external market conditions, customer feedback or competitor information.
- Findings and recommendations have not been tested through implemented business changes.

## 10. Conclusion

The Amazon India Sales Dashboard project demonstrates the use of Microsoft Excel for data validation, KPI calculation, PivotTable analysis, data visualization and business reporting.

The four dashboards provide an integrated view of financial performance, product concentration, order-related risks, payment preferences, fulfillment distribution and geographic performance.
