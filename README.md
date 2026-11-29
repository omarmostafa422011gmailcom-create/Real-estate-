# Real-estate-
Power BI dashboard analyzing about 56K Nashville real estate sales (2013-2016). Data cleaned in Excel, with added profit and loss columns (sale price vs. assessed value). Visuals show sales, profit and losses by year, sales by month, a profit gauge and a bathroom filter. 2015 was the top year, and losses dropped every year.
Real Estate Sales Dashboard

This project is a Power BI dashboard built on a real estate sales dataset from the Nashville, Tennessee area. I cleaned and prepared the data in Excel first, then loaded it into Power BI to see how sales, profit and losses changed over time.

The Data

The cleaned file has around 56,000 property sales, mostly from 2013 to 2016. Each row includes the sale price, sale date, land use, tax district, acreage, land and building value, year built, bedrooms and bathrooms.

While cleaning, I split the sale date into separate year, month and day columns and fixed the inconsistent values in the SoldAsVacant column (some rows said "Y" and "N" instead of "Yes" and "No"). I also added a BuildingAge column.

I created three extra columns to measure performance:

DiffrentAtSales: sale price minus the property's total assessed value
profit: the positive differences
losses: the negative differences
The Dashboard

The dashboard is a single page with these visuals:

Summary cards showing total sales, total profit and total losses
Line chart of profit by year
Line chart of losses by year
Donut chart showing each year's share of total sales
Column chart of sales by month
Gauge comparing total profit against a target value
Slicer to filter everything by number of full bathrooms
What I Found
Total sales come to about 18.5 billion, with about 13 billion in profit and 593 million in losses.
2015 was the strongest year, with the highest sales and profit.
Losses went down every year, from about 224 million in 2013 to about 33 million in 2016.
January is the busiest month for sales and February is the slowest.
Only two records fall in 2019, so that year doesn't say much.
Tools Used
Microsoft Excel (data cleaning)
Power BI Desktop (dashboard)
Files
FINALANALISYS.xlsx: the cleaned dataset
DASHBOARD.pbix: the Power BI report
<img width="864" height="377" alt="{20896A7D-FD82-4530-8BA2-A8F2FD5B4A73}" src="https://github.com/user-attachments/assets/9badc73c-3932-4573-b91e-be3d4e2d4f1a" />
