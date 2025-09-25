Superstore Sales Dashboard (Power BI)

This repository contains an interactive Power BI dashboard built using the Sample Superstore dataset.  
The dashboard helps business stakeholders analyze sales, profit, and trends through KPIs, slicers, and time-series visuals.

 Features
- KPI Cards ? Total Sales, Profit, Quantity, Profit Margin  
- Time-Series Analysis with interactive filters (Year, Quarter, Month)  
- Category & Segment performance insights  
- Dynamic tooltips for detailed drill-downs  

 Tools Used
- Power BI  
- Sample Superstore Dataset (Kaggle / Tableau)  

 Outcome
A professional, interactive dashboard for business decision-making and hands-on learning of Power BI data modeling & visualization.
    Visualizations Created
1.   KPI Cards   – Total Sales, Total Profit, Profit Margin (%)  
2.   Line Chart   – Sales trend over months/years  
3.   Slicer  – filter sales/profit by specific time periods (year, month, quarter).  
4.   Filled Map   – Profit by State/Region, color-coded for positive/negative performance  

    Key Metrics & DAX Formulas
```DAX
Total Profit Superstore = SUM(Superstore[Profit])
Total Quantity Superstore = SUM(Superstore[Quantity])
Total Sales Superstore = SUM(Superstore[Sales])
Profit Margin Superstore = DIVIDE([Total Profit Superstore], [Total Sales Superstore], 0)


