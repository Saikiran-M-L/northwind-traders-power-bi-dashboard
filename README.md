# Northwind Traders Business Intelligence Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Visualization-F2C811?logo=powerbi&logoColor=000)
![Data Model](https://img.shields.io/badge/Data%20Model-Star%20Schema-2F75B5)
![DAX](https://img.shields.io/badge/Analytics-DAX-4472C4)
![Status](https://img.shields.io/badge/Project-Completed-success)

A Power BI sales and operations analytics solution developed for **Northwind Traders**, a specialty food and beverage distributor. The dashboard converts transactional data into actionable insights across executive revenue performance, customer behavior, employee contribution, freight costs, and delivery execution.

The analysis covers **830 orders**, **2,155 order line items**, **91 B2B customers**, **77 products**, **9 employees**, and operations across **21 countries**.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Objectives](#business-objectives)
- [Dashboard Preview](#dashboard-preview)
- [Key Performance Indicators](#key-performance-indicators)
- [Data Model](#data-model)
- [Dashboard Pages](#dashboard-pages)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [Tools and Techniques](#tools-and-techniques)
- [Suggested Repository Structure](#suggested-repository-structure)
- [How to Use the Project](#how-to-use-the-project)

---

## Project Overview

The project provides two interconnected analytical views:

1. **Executive revenue performance** - tracks revenue, orders, customers, discounts, product categories, price bands, monthly trends, and top accounts.
2. **People, delivery, and execution** - evaluates employee sales contribution, organizational hierarchy, freight costs, carrier reliability, shipping delays, and geographic distribution.

The dashboard is designed to support data-driven decision-making by helping stakeholders:

- Identify the main revenue drivers.
- Monitor sales growth and seasonality.
- Evaluate customer and product concentration.
- Compare employee and team performance.
- Analyze logistics costs and carrier reliability.
- Detect pricing, discount, and fulfillment improvement opportunities.

---

## Business Objectives

- Build a consolidated view of sales and operational performance.
- Monitor business-critical KPIs using reusable DAX measures.
- Identify high-value customers, products, and categories.
- Evaluate month-over-month and year-over-year revenue trends.
- Analyze historical transaction prices against current catalog prices.
- Measure employee contribution across the sales hierarchy.
- Assess freight expenditure, delivery timeliness, and pending orders.
- Provide interactive drill-down and filtering for management analysis.

---

## Dashboard Preview

Add exported dashboard screenshots to an `assets` folder and retain the following paths, or update them to match your repository.

### Executive Overview

![Executive Overview](assets/executive-overview.png)

### People, Delivery and Execution

![People, Delivery and Execution](assets/people-delivery-execution.png)

---

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Revenue | **$1.27M** |
| Total Orders | **830** |
| Active Customers | **89** |
| Average Order Value | **$1.53K** |
| Total Discounts Given | **$88.67K** |
| On-Time Delivery Rate | **98.02%** |
| Average Shipping Delay | **8.5 days** |
| Total Freight Cost | **$64.94K** |
| Freight as a Percentage of Revenue | **5.13%** |
| Total Employees | **9** |
| Unshipped Orders | **21** |
| Year-over-Year Growth | **158.6%** |

---

## Data Model

The solution uses a **star-schema-oriented analytical model** optimized for Power BI reporting.

### Fact Tables

| Table | Description | Records |
|---|---|---:|
| `Orders` | Order-level information, customer, employee, shipping, freight, and delivery dates | 830 |
| `OrderDetails` | Transaction-level product, quantity, historical price, and discount information | 2,155 |

### Dimension Tables

| Dimension | Description |
|---|---|
| `Customer` | 91 B2B customers across 69 cities |
| `Employee` | 9-person sales organization with a parent-child reporting hierarchy |
| `Product` | 77 products across 8 product categories |
| `Category` | Product taxonomy and category classification |
| `Shipper` | 3 logistics and delivery partners |
| `DimDate` | Custom calendar table supporting time-intelligence calculations |

### Measures Table

A dedicated measures table centralizes DAX calculations for revenue, orders, customers, discounts, freight, delivery performance, and time-based comparisons. This improves measure reuse, model organization, and metric consistency across dashboard pages.

### Important Modeling Finding

The model contains a dual-price structure:

- `OrderDetails[unitPrice]` represents the historical transaction price at the time of sale.
- `Product[unitPrice]` represents the current catalog price.

Approximately **30.5% of order line items were sold at legacy prices** before a systematic catalog price increase in mid-2014. Comparing historical and current pricing revealed a potential revenue improvement opportunity.

---

## Dashboard Pages

### 1. Executive Overview

The Executive Overview acts as a strategic command center for leadership.

#### KPI Cards

- Total Revenue
- Total Orders
- Active Customers
- Total Discounts Given
- Average Order Value
- Year-over-Year growth
- Month-over-Month trend

#### Visualizations

- **Monthly Revenue and MoM Trend:** Combines revenue bars with a month-over-month percentage line to identify seasonality and growth inflection points over 22 months.
- **Revenue by Product Category:** Shows the contribution of eight product categories, led by Beverages and Dairy Products.
- **Revenue by Price Band:** Highlights Premium products as the largest segment, contributing **$548.92K**, or **43.4%** of total revenue.
- **Top 10 Customers:** Ranks accounts by revenue, with QUICK-Stop and Ernst Handel among the leading customers.
- **Interactive Slicers:** Supports filtering by Year, Quarter, and a dynamic Top-N selection.

### 2. People, Delivery and Execution

This page focuses on operational execution and the teams responsible for business performance.

#### KPI Cards

- On-Time Delivery Rate
- Total Freight Cost
- Freight as a Percentage of Revenue
- Total Employees

#### Visualizations

- **Shipping Delay Distribution:** Groups orders into 0-5, 6-10, 11-15, and 16+ day delay bands and identifies 21 unshipped orders.
- **Freight Cost by Carrier:** Compares shipping expenditure across United Package, Federal Shipping, and Speedy Express.
- **Delivery Status by Carrier:** Compares on-time and late deliveries to reveal differences in carrier reliability.
- **Geographic Order Distribution:** Maps order activity across North America, Europe, and South America.
- **Decomposition Tree:** Enables drill-down from executive leadership to managers, sales representatives, customer regions, and product categories.
- **Contextual Slicers:** Supports analysis by Year, Month, and Region.

---

## Key Insights

### Revenue Concentration

The top customers contribute a significant share of revenue. QUICK-Stop alone generated approximately **$50K**, creating potential exposure to customer concentration risk.

### Pricing Opportunity

Current catalog prices are approximately **30% higher** than historical transaction prices. The analysis estimates an unrealized revenue opportunity of approximately **$380K** if eligible legacy pricing arrangements are migrated to current rates.

### Employee Performance Gap

Sales contribution varies substantially across employees. Margaret Peacock generated approximately **$232.9K**, compared with **$77.3K** for Anne Dodsworth, representing a performance difference of roughly three times.

### Team Performance

The decomposition tree indicates that Laura Callahan's team generated approximately **$627K**, compared with approximately **$275K** for Steven Buchanan's team.

### Carrier Performance

United Package accounts for the highest freight cost at approximately **$28K**, followed by Federal Shipping at **$21K** and Speedy Express at **$16K**. United Package also shows a comparatively higher share of late deliveries.

### Discount Exposure

Total discounts reached **$88.67K**, equivalent to approximately **7% of gross revenue**. The Standard price band has the highest discount rate.

### Pending Orders

A total of **21 orders**, approximately **2.5% of all orders**, remain unshipped and may represent revenue risk and potential customer satisfaction issues.

---

## Business Recommendations

1. **Reduce customer concentration risk** by expanding the B2B customer base while strengthening long-term agreements with strategic accounts.
2. **Review legacy pricing arrangements** and migrate eligible customers to current catalog prices through structured renegotiation.
3. **Replicate top-performer practices** by analyzing successful customer, region, and category combinations and applying them through targeted sales coaching.
4. **Optimize carrier allocation** by reviewing service-level agreements and shifting appropriate shipment volume toward more reliable logistics partners.
5. **Introduce discount approval controls** for discounts above 15% to protect revenue and margin.
6. **Establish a weekly pending-order review** to resolve unshipped orders and reduce fulfillment risk.

---

## Tools and Techniques

- **Power BI Desktop** for dashboard development and interactive reporting.
- **DAX** for reusable measures, KPIs, percentage calculations, and time intelligence.
- **Star schema modeling** for efficient analytical queries and relationship management.
- **Calendar dimension** for Year, Quarter, Month, YoY, and MoM analysis.
- **Parent-child hierarchy analysis** for employee and management drill-down.
- **Decomposition Tree** for root-cause and contribution analysis.
- **Interactive slicers** for dynamic filtering and Top-N exploration.
- **Geospatial visualization** for country and regional sales analysis.

---

## Suggested Repository Structure

```text
northwind-traders-power-bi-dashboard/
|
|-- README.md
|-- Northwind_Traders_Dashboard.pbix
|-- data/
|   |-- raw/
|   `-- processed/
|-- assets/
|   |-- executive-overview.png
|   |-- people-delivery-execution.png
|   `-- data-model.png
|-- documentation/
|   `-- Northwind_Traders_Project_Report.pdf
`-- dax/
    `-- measures.md
```

> The structure above is a recommended GitHub layout. Rename files and folders to match the actual project repository.

---

## How to Use the Project

1. Clone or download the repository.
2. Open `Northwind_Traders_Dashboard.pbix` in Power BI Desktop.
3. Update the data-source path if the model cannot locate the dataset.
4. Select **Refresh** to reload the data.
5. Use the Year, Quarter, Month, Region, and Top-N slicers to explore performance.
6. Use the decomposition tree to drill down from management level to employee, customer region, and product category.

---

## Project Outcome

This project demonstrates how a well-structured Power BI model can integrate sales, customer, employee, product, pricing, and logistics data into a unified decision-support solution. It enables stakeholders to move from high-level performance monitoring to detailed diagnostic analysis and translates analytical findings into practical commercial and operational recommendations.

---

## Author

**Sai Kiran**  
Power BI | Data Analytics | Business Intelligence
