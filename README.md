# 📊 Amazon Sales Dashboard

An interactive Power BI dashboard that analyses Amazon sales performance, product performance, returns, and city-wise sales distribution, turning raw sales data into clear business insights.

## Project Objective

To transform Amazon sales data into meaningful insights through interactive visualisations and support better data-driven business decisions.

## Dashboard Pages

| Page | What it shows |
|------|---------------|
| **Overview** | Total sales and seller KPI cards, Sales by City, Sales by State, monthly Sales Units trend, and filters for order status, product, and sale option |
| **Product** | Product-level analysis with product name slicers |
| **Product View** | Sales, Sales Units, Return Quantity, and Number of Reviews KPI cards, a monthly Sales Units trend, and filters for date and product |

Navigation buttons let users move between the three pages.

## Data Model

- **Amazon:** order data (ship city, status, date, sales units, sales price, return quantity)
- **Sheet1:** product data (product name, sales price, number of reviews, seller ID)
- **Sale_Option:** a selector table that switches the measure shown in the charts

## Tools Used

- **SQL:** data cleaning and preparation
- **Power BI:** data modelling and visualisation
- **DAX:** calculated measures such as Sales, Sales Unit, and Return Quantity
- **Power Query:** data transformation

## Key Features

- KPI cards for sales, sales units, returns, and customer reviews
- City-wise and state-wise sales analysis
- Monthly sales units trend using an area chart
- Interactive slicers for order status, date, product, and sale option
- Multi-page report with navigation buttons

## Business Questions Answered

- Which cities and states generate the most sales?
- Which products perform best, and how are they reviewed?
- How do sales units change from month to month?
- How many products are returned?
- How do sales vary by order status and sale option?

## Skills Demonstrated

- Data Cleaning and Transformation
- Data Modelling
- DAX Measures and KPI Analysis
- Dashboard Development
- Data Visualisation
- Business Intelligence

## How to Open

1. Download `Amazon.pbix` from this repository.
2. Open it in **Power BI Desktop** (free from Microsoft).

## Author

**Mohammed Thameem TD** | Data Analyst
📧 mohammedthameemtd@gmail.com
📍 Kasaragod, Kerala, India

**Areas of Interest:** Data Analytics | Business Intelligence | Power BI | SQL
