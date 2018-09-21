with orderdate As(
SELECT order_num, customer_num, MIN(date_shipped) as order_date
FROM `sandbox-211511.LIDD_Dataset.Transactions`
GROUP BY order_num, customer_num)

, diff_days AS(
SELECT customer_num,order_num, DATE_DIFF(Lag(order_date,1) OVER(partition by customer_num ORDER BY order_date DESC), order_date,day) AS days FROM orderdate)


SELECT customer_num,order_num,days FROM diff_days