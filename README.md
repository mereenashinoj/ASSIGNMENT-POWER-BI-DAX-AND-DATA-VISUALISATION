# ASSIGNMENT-POWER-BI-DAX-AND-DATA-VISUALISATION
Data cleaned in PowerQuery
In List of order details replace Kashmir with Srinagar
create calculated column Category type = Order details category &"-"& order details sub category
Average amount = average (Order details Amount)
Sales Category = IF('Order Details'[Amount] >'Order Details'[Average amount]," Above average","Below Average")
OrderCount = DISTINCTCOUNT('Order Details'[Order ID] )
YTD Sale = TOTALYTD([Total Sale],'List of Orders '[Order Date])
Profit Marjin = DIVIDE(SUM('Order Details'[Profit])/SUM('Order Details'[Amount]),0)
Max Profit Marjin = MAXX('Order Details','Order Details'[Profit Marjin])
Average Profit in Delhi = Calculate(Average('Order Details'[Profit] ),'List of Orders '[City] = "Delhi") 
