# Retail Sales Analysis and Business Insights

## Project Overview

This project focuses on analyzing retail sales data using Microsoft Power BI and Excel. The main objective is to transform raw sales data into meaningful business insights through data cleaning, data analysis, and interactive dashboard visualization.

The dashboard helps understand sales performance, profitability, product performance, regional sales, and customer segments.

## Project Objectives

- Analyze overall sales and profit performance.
- Understand sales across different regions.
- Compare sales across product categories.
- Analyze customer segments.
- Identify product sales performance.
- Understand monthly sales trends.
- Build an interactive and professional Power BI dashboard.

## Tools and Technologies

- Microsoft Excel – Data cleaning and preparation.
- Microsoft Power BI Desktop – Data visualization and dashboard development.
- DAX – Creating calculated measures.
- GitHub – Project documentation and portfolio presentation.

## Dataset Information

The project uses a retail sales dataset containing 500 records.

### Main Columns

- Order ID
- Order Date
- Customer Name
- Region
- Category
- Product
- Segment
- City
- Quantity
- Unit Price
- Discount
- Sales
- Profit

## Data Cleaning

The dataset was prepared before importing it into Power BI.

- Checked missing values.
- Checked duplicate records.
- Standardized column names.
- Converted date and numeric columns to appropriate data types.
- Prepared the cleaned dataset for analysis.

## Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

| KPI | Value |
|---|---:|
| Total Sales | ₹240,588.32 |
| Total Profit | ₹60,962.68 |
| Total Orders | 500 |
| Total Quantity | 2,210 |
| Profit Margin | 25.34% |

## DAX Measures

### Total Sales
```dax
Total Sales = SUM('Cleaned Sales Data'[Sales])
```

### Total Profit
```dax
Total Profit = SUM('Cleaned Sales Data'[Profit])
```

### Total Orders
```dax
Total Orders = DISTINCTCOUNT('Cleaned Sales Data'[Order ID])
```

### Total Quantity
```dax
Total Quantity = SUM('Cleaned Sales Data'[Quantity])
```

### Profit Margin
```dax
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
```

## Dashboard Visualizations

The Power BI dashboard includes:

1. KPI Cards – Total Sales, Total Profit, Total Orders, Total Quantity, and Profit Margin.
2. Sales by Category – Compares sales across product categories.
3. Sales by Region – Shows regional sales performance.
4. Sales by Customer Segment – Displays sales distribution by customer segment.
5. Sales by Product – Compares product sales.
6. Monthly Sales Trend – Displays sales trends over time.
7. Interactive Slicers – Allows filtering by region and customer segment.

## Business Insights

The dashboard is designed to help answer questions such as:

- Which product category generates the highest sales?
- Which region performs best?
- Which customer segment contributes the most sales?
- Which products generate the highest revenue?
- How do sales change over time?
- What is the overall profit margin?

## Project Outcome

This project demonstrates practical skills in data cleaning, data analysis, DAX calculations, data visualization, and business intelligence dashboard development.

## Author

Created as a practical Data Analytics portfolio project.

**Project:** Retail Sales Analysis and Business Insights  
**Tools:** Excel | Power BI | DAX | GitHub
