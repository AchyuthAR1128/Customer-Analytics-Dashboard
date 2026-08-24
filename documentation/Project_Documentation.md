# Customer Analytics Dashboard — Project Documentation

## 1. Project Overview
The Customer Analytics Dashboard is an interactive Power BI project designed to analyze customer purchasing behavior, conversion performance, product performance, revenue, and sales patterns.

The dashboard follows the customer journey:

**Viewed → Added to Cart → Purchased**

It focuses on three questions:
1. How is the business performing overall?
2. Where are customers dropping out of the purchase funnel?
3. Which products, devices, and locations are performing better?

## 2. Project Objectives
- Analyze revenue and order performance.
- Calculate Average Order Value (AOV).
- Measure customer conversion through the purchase funnel.
- Compare customer behavior across devices.
- Analyze product revenue, views, purchases, conversion, and AOV.
- Compare revenue performance across locations.
- Provide interactive filtering using date, product, category, device, and location.

## 3. Tools and Technologies
- **Power BI Desktop** — dashboard development and visualization
- **DAX** — analytical measures
- **Power BI Data Model** — relationships and filtering
- **Events data** — detailed customer activity

## 4. Data Model

### events
The detailed event-level table used as the main analytical source.

Important fields:
- event_id
- event_type
- timestamp
- Event Date
- session_id
- user_id
- product
- category
- device
- location
- amount
- quantity

### product_summary
Product-level information:
- product
- category
- views
- purchases
- revenue
- units_sold
- average_order_value

### device_summary
Device-level information:
- device
- sessions
- orders
- purchasing_sessions
- revenue

### location_summary
Location-level information:
- location
- sessions
- orders
- purchasing_sessions
- revenue

### daily_summary
Daily information:
- date
- sessions
- orders
- revenue
- units_sold
- users

### session_summary
Session-level information:
- session_id
- device
- location
- session_start
- session_end
- viewed
- added_to_cart
- purchased
- revenue
- units_purchased

### FunnelStages
Supporting table defining funnel stages and their order:
1. Viewed
2. Added to Cart
3. Purchased

## 5. Analytical Approach
The `events` table is used as the main source for interactive event-based KPIs and revenue analysis.

**Customer Events → Filters → DAX Measures → Visualizations → Analysis**

The event table contains product, device, location, date, session, and event information, allowing the dashboard to respond dynamically to slicers and date selections.

## 6. Important DAX Measures

### Events Total Revenue
```DAX
Events Total Revenue =
CALCULATE(
    SUM(events[amount]),
    events[event_type] = "purchase"
)
```

### Events Total Orders
```DAX
Events Total Orders =
CALCULATE(
    DISTINCTCOUNT(events[session_id]),
    events[event_type] = "purchase"
)
```

### Events AOV
```DAX
Events AOV =
DIVIDE(
    [Events Total Revenue],
    [Events Total Orders],
    0
)
```

### Event Date
```DAX
Event Date =
DATEVALUE(events[timestamp])
```

### Product AOV
```DAX
Product AOV =
DIVIDE(
    SUM(product_summary[revenue]),
    SUM(product_summary[purchases])
)
```

## 7. Dashboard Pages

### Page 1 — Executive Overview
Provides:
- Total Revenue
- Total Orders
- Average Order Value
- Overall Conversion
- Daily Revenue Trend
- Location Revenue Performance
- Product Revenue Performance
- Device Revenue Performance
- Date slicer

**Purpose:** Understand overall business performance.

### Page 2 — Customer Funnel
Filters:
- Device
- Product
- Location

Funnel:
**Viewed → Added to Cart → Purchased**

KPIs:
- View to Cart %
- Cart to Purchase %
- Funnel Conversion %

Comparisons:
- Conversion by Device
- Conversion by Product
- Conversion by Location

**Purpose:** Understand customer journey and conversion.

### Page 3 — Product Analysis
Filters:
- Product
- Category

KPIs:
- Product Revenue
- Product Views
- Product Purchases
- Product Conversion Rate

Visuals:
- Product Revenue Performance
- Product Conversion Rate
- Average Order Value by Product
- Product Purchase Performance
- Product Views vs Purchases
- Product Performance table

**Purpose:** Understand product-level performance.

## 8. Interactive Features
- Date filtering on Executive Overview
- Device, product, and location filtering on Customer Funnel
- Product and category filtering on Product Analysis
- Cross-filtering between relevant visuals

## 9. Validation
The dashboard was tested to confirm:
- KPI cards respond to date selection.
- Revenue charts respond to date selection.
- Product, device, and location analyses respond to filters.
- Customer Funnel responds to device, product, and location selections.
- Funnel stages remain logically ordered: **Viewed ≥ Added to Cart ≥ Purchased**.
- AOV uses total revenue divided by orders/purchases rather than an unweighted average of product-level AOVs.

## 10. Project Outcome
The final three-page Power BI solution covers:
- Revenue performance
- Order performance
- Customer conversion
- Funnel drop-off
- Product performance
- Device performance
- Location performance
- Interactive filtering

## 11. Project Structure
```text
Customer-Analytics-Dashboard/
├── PowerBI/
│   └── Customer_Analytics_Dashboard.pbix
├── screenshots/
│   ├── executive-overview.png
│   ├── customer-funnel.png
│   └── product-analysis.png
├── documentation/
│   └── Project_Documentation.md
└── README.md
```

## 12. Resume-Ready Description
**Customer Analytics Dashboard | Power BI, DAX**

- Developed an interactive three-page Power BI dashboard to analyze revenue, orders, customer conversion, product performance, device behavior, and location-level performance.
- Built DAX measures for revenue, orders, AOV, funnel conversion, and product metrics, with interactive filtering across date, product, category, device, and location.
- Designed customer funnel analysis from **Viewed → Added to Cart → Purchased** to evaluate conversion performance and customer drop-off.

## 13. Interview Summary
> I developed a Customer Analytics Dashboard in Power BI to understand business performance and customer purchasing behavior. I used an event-level table as the main analytical source and created DAX measures for revenue, orders, AOV, and funnel conversion. The dashboard has three pages: Executive Overview, Customer Funnel, and Product Analysis. Users can filter the analysis by date, product, category, device, and location to understand customer behavior and product performance.
