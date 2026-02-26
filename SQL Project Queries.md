# SQL Project Queries



###### Query 1 - Preview Data 

SELECT \* FROM SALES LIMIT 10;



###### Query 2 - Total Revenue 

SELECT SUM(field18) AS Total\_Revenue

FROM Sales;



###### Query 3 - Sales by State

SELECT field11, SUM(field18) AS State\_Sales

FROM Sales

GROUP BY field11

PRDER BY State\_Sales DESC;



###### Query 4 - Sales by Product

SELECT field17, SUM(field18) AS Product\_Sales

FROM Sales

GROUP BY field17

PRDER BY Product\_Sales DESC;



###### Query 5 - Top 5 Sales Record

SELECT \*

FROM Sales

ORDER BY field18 DESC

LIMIT 5;



###### Query 6 - Revenue by Region

SELECT field13, SUM(field18) AS Region

FROM Sales

GROUP BY field13

ORDER BY Region DESC;



###### Query 7 - Revenue by Category

SELECT field15, SUM(field18) AS Revenue

FROM Sales

GROUP BY field15

ORDER BY Revenue DESC;



###### Query 8 - TOP 5 Customers by Spending

SELECT field7, SUM(field18) AS Spending

FROM Sales

GROUP BY field7

ORDER BY Spending DESC

LIMIT 5;



###### Query 9 - Average Order Value

SELECT AVG(field18) AS avg\_order\_value

FROM Sales;



###### Query 10 - Monthly Sales Trend

SELECT strftime )'%y-%'=m', field3) AS month, SUM(field18) AS monthly\_sales

FROM Sales

GROUP BY month

ORDER BY month



###### Query 11 - Subquery (customers above average spend)

SELECT field7, SUM(field18) AS spending

FROM Sales

GROUP BY field7

HAVING spending >

(

SELECT AVG(field18)

FROM Sales

);



###### Query 12 - High-Value Orders Filter

SELECT \*

FROM Sales

WHERE field10 > 500;



