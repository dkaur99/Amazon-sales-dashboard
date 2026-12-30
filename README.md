# Amazon India Sales Dashboard
**Student:** Diljeet Kaur | **Tool Used:** Microsoft Excel

## 1. Project Overview
This project involves creating an interactive Amazon India Sales dashboard as part of my Data Analyst Internship at SapphireIQ. The dashboard helps management analyse sales, profitability, product performance, order status, and operational trends to identify areas of strong performance and opportunities for improvement.

## 2. Dataset
The Amazon India Sales dataset was provided by SapphireIQ as part of my internship project.
- **Total Records:** 10,000 entries
- **Total Columns:** 13
- **Date Range:** 2024–2026
- **Columns:** Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, and Ship_State. The dataset contains information about customer orders, product categories, quantities, pricing, discounts, sales, profits, payment methods, fulfillment methods, order statuses, and shipping states.

## 3. Data Preparation
- **Fields used:** Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, and Ship_State.
- **Calculated metrics:** Used Excel functions and Pivot Tables to calculate and summarise key business metrics.
- **Order status analysis:** Analysed delivered, shipped, returned, and cancelled orders separately to understand order distribution and identify areas requiring attention.

## 4. KPI Definitions
- **Total Sales:** Sum of all values in Total_Sales_INR.
- **Total Profit:** Sum of all values in Profit_INR.
- **Total Orders:** Count of unique Order_ID values.
- **Total Units Sold:** Sum of Quantity.
- **Average Order Value (AOV):** Total Sales ÷ Total Orders.
- **Profit Margin %:** (Total Profit ÷ Total Sales) × 100.
- **Delivered Orders:** Count of orders with the status Delivered.
- **Shipped Orders:** Count of orders with the status Shipped.
- **Returned Orders:** Count of orders with the status Returned.
- **Cancelled Orders:** Count of orders with the status Cancelled.
- **Return Rate %:** (Returned Orders ÷ Total Orders) × 100.
- **Cancellation Rate %:** (Cancelled Orders ÷ Total Orders) × 100.

## 5. Dashboard Preview
<img width="1082" height="865" alt="Screenshot 2026-12-30 235917" src="https://github.com/user-attachments/assets/23ae46a8-f38d-46d9-b3a2-79249711e630" />

[Amazon Sales Dashboard pdf.pdf](https://github.com/user-attachments/files/37024319/Amazon.Sales.Dashboard.pdf.pdf)


## 6. Key Findings
1. **July recorded the highest sales and profit**, followed by a noticeable decline in performance from September onwards.
2. **Electronics & Mobiles** was the leading category in sales, profit, and units sold, contributing the most to overall business performance.
3. Electronics & Mobiles recorded the highest number of returns, while **Apparel & Fashion** had the highest number of cancellations.
4. **Maharashtra** was the top-performing state in terms of sales and profit, making it an important market for the business.
5. **UPI** generated the highest sales and profit among payment methods, while **Amazon FBA** contributed the most among fulfillment methods.

## 7. Recommendations
1. Analyse the reasons for declining sales after July and introduce suitable offers or promotions to improve performance during slower months.
2. Focus on maintaining the strong performance of Electronics & Mobiles while exploring opportunities to increase sales in other categories through targeted promotions.
3. Investigate the reasons behind higher returns and cancellations to identify potential issues and improve customer satisfaction.
4. Strengthen business operations in Maharashtra and explore opportunities to increase sales and profitability in other states.

## 8. How to Use the Dashboard
The dashboard includes four interactive slicers that allow users to filter the visualisations:
- **Category:** Filter performance by product category.
- **Order Status:** View different order statuses, including delivered, shipped, returned, and cancelled orders.
- **Payment Method:** Compare performance across payment methods.
- **Ship State:** Explore sales and profit performance across different states.
These slicers allow users to interact with the dashboard and explore different aspects of the business.

## 9. Files
- **Excel Workbook:** 
[Amazon Sales Data India.xlsx](https://github.com/user-attachments/files/37024389/Amazon.Sales.Data.India.xlsx)

