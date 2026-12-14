# Superstore Sales Dashboard (Python + Power BI)
 
An interactive sales dashboard built in Power BI from the Superstore dataset. The raw file had three tables stacked in a single CSV, so I cleaned and split it with Python first, then modeled the clean data as a star schema in Power BI.
 
<img width="876" height="490" alt="super store dashboard" src="https://github.com/user-attachments/assets/298fef89-ead1-4400-8da0-f6c00074be3b" />

 
## Project Overview
 
| Item | Detail |
|---|---|
| Dataset | Superstore sales (orders from Jan 2015 to Dec 2018) |
| Cleaning | Python (pandas) in Google Colab |
| Modeling & visuals | Power BI Desktop (star schema, DAX) |
| Deliverables | `.pbix` file and a PDF report |
 
## The Data Problem
 
The source CSV contained **three tables appended into one file**, sharing the same columns:
 
| Table | Rows | Content |
|---|---|---|
| Orders | 9,994 | Order lines (the main data) |
| People | 4 | Regional manager for each region |
| Returns | 800 | Returned orders (296 distinct orders) |
 
Loaded as-is, the People and Returns rows became junk rows with empty values in most columns.
 
### How I fixed it (Python)
 
1. Read the file with all columns as text, so nothing is changed by guessing types.
2. Kept only the Orders rows (rows with a numeric `Row ID` and a `Customer ID`).
3. Extracted the People and Returns tables separately and removed duplicate returned orders.
4. Converted `Order Date` and `Ship Date` to dates (`%m/%d/%Y`), and `Sales`, `Profit`, `Discount` and `Quantity` to numbers.
5. Checked the result: **9,994 rows, 5,009 distinct orders, total sales $2,297,200.86, total profit $286,397.02**.
6. Exported the clean orders to `data/superstore_clean.csv` and used that file in Power BI.
 
 
## Data Model <img width="912" height="494" alt="super store model" src="https://github.com/user-attachments/assets/55e715a0-0aa4-46aa-b8c6-24937a0df176" />

 
| Table | Type | Main columns |
|---|---|---|
| `Fact_Orders` | Fact | Order ID, Order Date, Customer ID, Product ID, Region, State, City, Sales, Quantity, Discount, Profit |
| `Dim_Customers` | Dimension | Customer ID, Customer Name, Segment |
| `Dim_Product` | Dimension | Product ID, Product Name, Category, Sub-Category |
| `Dim_Date` | Dimension | Date, Year, Quarter, Month, Month Number, Year-Month |
 
All relationships are one-to-many, with a single filter direction from each dimension to the fact table.
 
![Data model]<img width="912" height="494" alt="super store model" src="https://github.com/user-attachments/assets/1d4d2571-c29e-49b2-a3b3-ebd6dc2d83cc" />

 
**Design notes**
 
- `Region` is kept in the fact table, not in `Dim_Customers`, because most customers place orders in more than one region.
- Some Product IDs have more than one product name in the raw data, so `Dim_Product` is deduplicated on `Product ID`.
- `Dim_Date` is created with DAX from the first and last order years and marked as a date table.
 
## DAX Measures
 
```DAX
Total Sales = SUM(Fact_Orders[Sales])
Total Profit = SUM(Fact_Orders[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
Total Orders = DISTINCTCOUNT(Fact_Orders[Order ID])
 
YoY Sales Growth % =
VAR PrevYear = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Dim_Date[Date]))
RETURN DIVIDE([Total Sales] - PrevYear, PrevYear)
```
 
## Dashboard Features
 
- **KPI cards:** Total Sales, Total Profit, Total Orders, Profit Margin %
- **Line chart:** monthly sales trend (2015 to 2018)
- **Treemap:** sales by Category and Sub-Category
- **Bar chart:** profit by Sub-Category, with loss-making items in red
- **Slicers:** Year range and Region, which filter every visual
 
## Key Insights
 
- **Sales grew strongly after 2016:** $484K (2015), $471K (2016, -2.8%), $609K (2017, +29.5%) and $733K (2018, +20.4%).
- **Clear seasonality:** sales peak in September, November and December, and are lowest in January and February.
- **Three sub-categories lose money:** Tables (about -$17.7K), Bookcases (about -$3.5K) and Supplies (about -$1.2K), even though they bring in sizeable sales.
- **Heavy discounts hurt profit:** order lines with discounts above 40% lost about $99.6K in total, and most loss-making lines had discounts above 20%.
 
## Repository Structure
 
```
├── data/           raw and cleaned CSV files
├── python/         Python analysis (Google Colab notebook)
├── powerbi/        Power BI dashboard (.pbix)
├── reports/        PDF export of the dashboard
└── images/         screenshots
```
 

## Tools
 
Python (pandas) · Google Colab · Power BI · DAX · Power Query
 
## About Me
 
**Areej Al Maqadma** · Data Analyst
[LinkedIn](https://www.linkedin.com/in/areej-al-maqadma-881847377/) · [Tableau Public](https://public.tableau.com/app/profile/areej.al.maqadma/vizzes)) 
 
## Data Source
 
Superstore is a public sample dataset commonly used for learning data analysis and visualization.
 
