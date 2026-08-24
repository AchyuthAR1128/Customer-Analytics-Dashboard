# Customer Analytics Dashboard

An interactive Power BI dashboard for analyzing customer behavior, purchase conversion, revenue, and product performance.

## Dashboard Pages

### 1. Executive Overview
- Total Revenue
- Total Orders
- Average Order Value
- Overall Conversion
- Daily Revenue Trend
- Revenue by Product
- Revenue by Device
- Revenue by Location

### 2. Customer Funnel
**Viewed → Added to Cart → Purchased**

- View to Cart %
- Cart to Purchase %
- Overall Funnel Conversion %
- Conversion by Device
- Conversion by Product
- Conversion by Location

### 3. Product Analysis
- Product Revenue
- Product Views
- Product Purchases
- Product Conversion Rate
- Product AOV
- Product Revenue Performance
- Product Purchase Performance
- Product Views vs Purchases
- Product Performance table

## Tools
- Power BI Desktop
- DAX
- Power BI Data Modeling

## Main Analytical Table
The `events` table contains event-level customer activity including product, device, location, event type, timestamp, session, and transaction information.

## Main Measures
- Events Total Revenue
- Events Total Orders
- Events AOV
- Funnel Conversion %
- View to Cart %
- Cart to Purchase %
- Product AOV

## Project Structure
```text
Customer-Analytics-Dashboard/
├── PowerBI/
├── screenshots/
├── documentation/
└── README.md
```
