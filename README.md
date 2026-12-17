# Swiggy-Sales-Analysis-Dashboard
# Swiggy Sales Analysis Dashboard (Excel)

## Project Overview

This project is an interactive Excel dashboard built to explore Swiggy sales data. I created it to understand sales performance across different months, days, food types, states, and cities, and to present the findings in one place.

The dashboard brings together key performance indicators, charts, and filters so that the data can be explored without going through the raw records one by one.

## Dashboard Preview

![Swiggy Sales Analysis Dashboard](https://github.com/Malhar1714/Swiggy-Sales-Analysis/blob/main/images/dashboard.webp)

## Project Objectives

- Analyse overall sales and order performance.
- Track monthly, daily, and weekly sales trends.
- Compare sales for Veg and Non-Veg food.
- Explore state-wise sales performance.
- Identify the top-performing cities by sales.
- Present the results in a clear and interactive dashboard.

## Tools and Excel Features Used

- Microsoft Excel
- PivotTables and PivotCharts
- Excel formulas and calculated KPIs
- Slicers and interactive filters
- Charts and dashboard formatting

## Dataset Overview

The workbook contains 197,430 records and fields related to food orders, restaurants, locations, food categories, prices, and customer ratings.

Some of the fields used in the analysis include:

| Field | Description |
|---|---|
| State | State associated with the order |
| City | City associated with the order |
| Order Date | Date of the order |
| Day | Day of the week |
| Quarter | Quarter of the year |
| Week | Week number |
| Restaurant Name | Restaurant name |
| Location | Restaurant location or area |
| Category | Food category |
| Dish Name | Name of the dish |
| Food Type | Veg or Non-Veg |
| Price (INR) | Price in Indian rupees |
| Rating | Customer rating |
| Rating Count | Number of ratings |

## Dashboard KPIs

The dashboard displays the following high-level metrics:

| KPI | Value |
|---|---:|
| Total Sales | ₹53.01M |
| Average Rating | 4.34 |
| Average Order Value | ₹268.51 |
| Ratings Count | 5.59M |
| Total Orders | 197.43K |

## Analysis and Visualisations

The dashboard includes the following views:

- **Monthly Sales Trend:** Shows how sales change from January to August.
- **Daily Sales Trend:** Compares sales across the days of the week.
- **Weekly Sales Trend:** Displays sales by week.
- **Sales by Food Type:** Compares Veg and Non-Veg sales.
- **Sales by State:** Shows the geographical distribution of sales across states.
- **Top 5 Cities by Sales:** Highlights the five cities with the highest sales.
- **Quarter-wise Summary:** Compares sales, ratings, and order counts by quarter.

## Key Observations

A few observations visible in the dashboard:

- Total sales are approximately **₹53.01 million**.
- The average rating is **4.34**.
- The average order value is **₹268.51**.
- The dashboard records approximately **197.43K total orders**.
- Veg sales account for a larger share than Non-Veg sales in the food-type chart.
- Saturday is the strongest day in the daily sales chart.
- Bengaluru leads the displayed top-five cities by sales.

These observations are based on the figures shown in the dashboard. The slicers can be used to explore the data further.

## Repository Structure

```text
Swiggy-Sales-Analysis/
│
├── images/
│   └── dashboard.webp
├── swiggy_sales_analysis.xlsx
└── README.md
```

- `swiggy_sales_analysis.xlsx` – Excel workbook containing the data, analysis, and dashboard.
- `images/dashboard.webp` – Screenshot of the completed dashboard.
- `README.md` – Project documentation.

## How to Use

1. Download or clone this repository.
2. Open `swiggy_sales_analysis.xlsx` in the desktop version of Microsoft Excel.
3. Open the **Dashboard** sheet to view the report.
4. Use the available slicers and filters to explore different parts of the data.
5. Check the **Analysis** and **Data** sheets for supporting details.

## What I Learned

Working on this project gave me practical experience in analysing a large dataset in Excel, creating PivotTables and charts, calculating useful KPIs, and building an interactive dashboard. It also helped me practise presenting data in a way that makes the main trends and comparisons easier to understand.

---

**Project:** Swiggy Sales Analysis Dashboard  
**Tool:** Microsoft Excel  
**Focus:** Data Analysis | Data Visualisation | Dashboard
