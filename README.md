# Sales-Growth-Analysis-End-to-End-Data-Analytics-Project
An end-to-end data analytics project that takes raw, messy sales data through cleaning (Python)-> storage (SQL) -> visualization (Power BI), resulting in an interactive Monthly Sales Growth dashboard.


What I Did (Step-by-Step)

1. Data Extraction

Loaded raw sales data (sales_raw_500.xlsx) — 520 records across 7 columns (Order_ID, Order_Date, Customer, Region, Product, Sales, Cost) using Pandas.

2. Data Cleaning (Python / Pandas)

Removed duplicate records (20 duplicate rows identified and dropped).
Converted Order_Date to proper datetime format and coerced invalid/malformed entries to null.
Dropped rows with missing/unparseable dates (18 rows) to ensure date-based analysis is reliable.
Engineered new columns for deeper analysis:
Profit = Sales − Cost
Year — extracted from Order_Date
Month — extracted from Order_Date
Exported the cleaned dataset to sales_cleaned.csv (482 rows, 10 columns) — ready for downstream use.

3. Database Integration (Python + SQLAlchemy + MySQL)

Connected to a MySQL database using SQLAlchemy's create_engine.
Loaded the cleaned dataset into a sales_data table in MySQL, replacing any existing table on re-run (if_exists='replace').
This step demonstrates a Python → SQL data pipeline, going beyond flat-file analysis into database-backed reporting.

4. Dashboard Development (Power BI)

Connected Power BI to the cleaned sales data.
Built an interactive Monthly Sales Growth Report featuring:
A trend line chart to visualize sales/profit growth over time
KPI card(s) for at-a-glance summary metrics
Slicers to filter by dimensions such as Region and Product
Designed the report to allow quick, interactive exploration of sales performance by month, region, and product category.

5. Insights Enabled

Month-over-month sales and profit trends
Regional performance comparison (North / South / East / West)
Product-level performance (Mobile, Laptop, Monitor, Printer, Tablet)
Profit margin visibility per order, enabled by the derived Profit column
Regional performance comparison (North / South / East / West)
Product-level performance (Mobile, Laptop, Monitor, Printer, Tablet)
Profit margin visibility per order, enabled by the derived Profit column
