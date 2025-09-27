**## SWIGGY'S SALES EXCEL + POWERBI PROJECT**



A Comprehensive analysis of Swiggy's sales performance, customer satisfaction, and inventory distribution to identify key insights and opportunities for optimization using various KPIs and visualizations in Power BI.





**## FOLDER CONTAINS:**



1. Excel Sheet
2. Power BI Dashboard
3. Icons
4. Background design





**## DASHBOARD REQUIREMENTS:**



KPI:      Total Sales

&nbsp;         Average Sales

&nbsp;         No. Of Items

&nbsp;         Average Rating



CHARTS:   Total Sales By Fat Content

&nbsp;         Total Sales By Item Type

&nbsp;         Fat Content By Outlet For Total Sales

&nbsp;         Total Sales By Outlet Establishment

&nbsp;         Percentage Of Sales By Outlet Size

&nbsp;         Sales By Outlet Location

&nbsp;         All Metrics By Outlet Type





**## DAX FORMULAS:**



1. Total\_Sales = SUM('Grocery Data'\[Sales])
2. Average\_Sales = AVERAGE('Grocery Data'\[Sales])
3. No. of Items = COUNTROWS('Grocery Data')
4. Average Rating = AVERAGE('Grocery Data'\[Rating])
5. Count Of Outlet Size = COUNT('Grocery Data'\[Outlet Size])
6. Metrics = {

&nbsp;            ("Total\_Sales", NAMEOF('Grocery Data'\[Total\_Sales]), 0),

&nbsp;            ("Average\_Sales", NAMEOF('Grocery Data'\[Average\_Sales]), 1),

&nbsp;            ("No. of Items", NAMEOF('Grocery Data'\[No. of Items]), 2),

&nbsp;            ("Average Rating", NAMEOF('Grocery Data'\[Average Rating]), 3)

&nbsp;            }







