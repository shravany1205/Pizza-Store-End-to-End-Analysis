# Pizza-Store-End-to-End-

Project Overview
Raw CSV data cleaned in SQL and transformed into an interactive Power BI dashboard. Pizza sales patterns analyzed for business optimization.

🔍 Key Business Insights
Sales by Category:Classic 26.91%

Weekdays Trends:friday is highest salesa day

Monthly trends:july is highest sales month

Size Distribution:Large size pizza 38.1% sales

Hourly Sales Trends:12o'clock highest sales price

🛠️ Tech Stack & Process
Raw data --> SQL ETL --> Power Bi Dashboard --> Actionable Insights

Dashboard Features
6 KPI Cards:Total Revenue,Average Order Value,Total Pizzas Sold,Total Orders,Weekend %,Peak Hour Revenue
Interactive Charts:Sales by Category,Hourly Sales Trends, Monthly Trends, Weekdays Trends,Size Distribution

Business Recommendations
1.Staffing:Double team during 12-2 Pm Peak Hours

2.Inventory:Prioritize Classic + Supreme

3.Pricing: Promote large Pizza(38% revenue share)

4.Marketing:Launch weekend combo deals

Operation:Use 10-11PM fro cleaning/ Maintenance

Key DAX Measures Implemented
Total Revenue = SUM('Data Model - Pizza Sales'[total_price])

Total Orders = DISTINCTCOUNT('Data Model - Pizza Sales'[order_id])

AOV = DIVIDE([Total Revenue], [Total Orders])

Peak Hour Revenue = 
MAXX(
    SUMMARIZE('PizzaSales_Clean', 'Data Model - Pizza Sales'[HourOfDay], "Rev", SUM('Data Model - Pizza Sales'[total_price])),
    [Rev]
)

Weekend Sales % = 
DIVIDE(
    CALCULATE(SUM('Data Model - Pizza Sales'[total_price]), 'Data Model - Pizza Sales'[DayOfWeek] IN {"Saturday", "Sunday"}),
    SUM('Data Model - Pizza Sales'[total_price])
) * 100

Total Pizzas_Sold = SUM('Data Model - Pizza Sales'[quantity])


Project Timeline:_

Data Import+SQL Cleaning(2 hour)

Power Bi Data Modeling + Dax Measures (3 hours)

Dashboard Design+Visual Polish  (2 hours)

Dashboard Overview

![Recording 2026-03-08 200739](https://github.com/user-attachments/assets/a548980a-dfe1-45fd-953b-fdc9e3fc90c1)







