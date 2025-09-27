## SWIGGY'S SALES EXCEL + POWERBI PROJECT

A Comprehensive analysis of Swiggy's sales performance, customer satisfaction, and inventory distribution to identify key insights and opportunities for optimization using various KPIs and visualizations in Power BI.


## FOLDER CONTAINS:

1.	Excel Sheet
2.	Power BI Dashboard
3.	Icons
4.	Background design


## DASHBOARD REQUIREMENTS:

KPI:      Total Sales
          Average Sales
          No. Of Items
          Average Rating

CHARTS:   Total Sales By Fat Content
          Total Sales By Item Type
          Fat Content By Outlet For Total Sales
          Total Sales By Outlet Establishment
          Percentage Of Sales By Outlet Size
          Sales By Outlet Location
          All Metrics By Outlet Type


## DAX FORMULAS:

1.	Total_Sales = SUM('Grocery Data'[Sales])
2.	Average_Sales = AVERAGE('Grocery Data'[Sales])
3.	No. of Items = COUNTROWS('Grocery Data')
4.	Average Rating = AVERAGE('Grocery Data'[Rating])
5.	Count Of Outlet Size = COUNT('Grocery Data'[Outlet Size])
6.	Metrics = {
             ("Total_Sales", NAMEOF('Grocery Data'[Total_Sales]), 0),
             ("Average_Sales", NAMEOF('Grocery Data'[Average_Sales]), 1),
             ("No. of Items", NAMEOF('Grocery Data'[No. of Items]), 2),
             ("Average Rating", NAMEOF('Grocery Data'[Average Rating]), 3)
             }
