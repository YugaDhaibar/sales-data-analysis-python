# Sales Data Analysis Using Python

## Project Overview

Sales Data Analysis is a Python-based data analytics project that analyzes an electronic sales dataset to identify sales trends, product performance, customer purchasing patterns, and business insights.

The project uses Python, Pandas, NumPy, and Matplotlib for data cleaning, analysis, and visualization.

## Objectives

- Analyze monthly sales trends.
- Identify top-selling products.
- Calculate product-wise revenue.
- Analyze payment methods and shipping types.
- Examine completed and cancelled orders.
- Generate meaningful business insights using visualizations.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Dataset Information

- Dataset: Electronic Sales September 2023 – September 2024
- Total Records: 20,000
- Total Columns: 16
- Missing values handled.
- Duplicate records checked.

## Data Cleaning

- Handled missing Gender values using Mode.
- Replaced missing Add-ons Purchased values with No Add-on.
- Checked duplicate records.
- Converted Purchase Date into datetime format.
- Standardized payment method names.

## Analysis Performed

1. Monthly Sales Analysis
2. Top-Selling Products Analysis
3. Product-wise Revenue Analysis
4. Payment Method Analysis
5. Shipping Type Analysis
6. Order Status Analysis
7. Completed Orders Analysis
8. Completed Product Revenue Analysis
9. Completed Product Quantity Analysis

## Key Business Insights

- Total Orders: 20,000
- Completed Orders: 13,432
- Cancelled Orders: 6,568
- Order Completion Rate: 67.16%
- Order Cancellation Rate: 32.84%
- Completed Revenue: ₹42,629,615.57
- Average Completed Order Value: ₹3,173.74

### Product Insights

- Smartphone generated the highest completed revenue.
- Smartphone had the highest completed sales quantity.
- Smartwatch ranked second in completed revenue.
- Headphones generated the lowest completed revenue.

### Other Insights

- January 2024 recorded the highest completed monthly revenue.
- Credit Card was the most frequently used payment method.
- Standard Shipping was the most frequently used shipping method.
- Order cancellations represent an area for business improvement.

## Project Structure

```text
Sales Data Analysis/
│
├── dataset/
│   └── Electronic_sales_Sep2023-Sep2024.csv
│
├── notebooks/
│   └── Sales_Data_Analysis.ipynb
│
├── charts/
│   ├── monthly_sales.png
│   ├── monthly_completed_sales.png
│   ├── top_selling_products.png
│   ├── completed_product_revenue.png
│   ├── completed_product_quantity.png
│   ├── payment_method_analysis.png
│   ├── shipping_analysis.png
│   └── order_status_analysis.png
│
└── README.md
```

## Conclusion

This project demonstrates practical data analysis skills using Python. It transforms raw electronic sales data into meaningful business insights through data cleaning, aggregation, analysis, and visualization.

The findings can help businesses understand product performance, customer purchasing behavior, and sales trends.
