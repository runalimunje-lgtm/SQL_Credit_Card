# SQL_Credit_Card
Included are nine advanced SQL queries that utilize window functions, CTEs, and subqueries.
1- write a query to print top 5 cities with highest spends and their percentage contribution of total credit card spends 

With Citywise_spend AS (
select city, sum(amount) as spend
from CreditCard
group by city ),
Total_CC as (
  Select SUM(amount) as Total_CC_Spend 
  from CreditCard) 

select city, spend, Total_CC_Spend,ROUND((spend*100.00 /Total_CC_Spend),2) As per_cc
from Citywise_spend,Total_CC
order by spend desc LIMIT 5 
