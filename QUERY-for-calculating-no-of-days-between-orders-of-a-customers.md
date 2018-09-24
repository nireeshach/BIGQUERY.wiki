```WITH customer_orders AS 
(
  SELECT
    customer_no, 
    order_date,
    LEAD(order_date, 1, CURRENT_DATE()) OVER (PARTITION BY customer_no ORDER BY order_date) AS next_order_date,
    DATE_DIFF(LEAD(order_date, 1, CURRENT_DATE()) OVER (PARTITION BY customer_no ORDER BY order_date), order_date, DAY) AS next_order_days    
  FROM (
    SELECT
      customer_num as customer_no,
      order_num as order_no,
      MIN(date_shipped) AS order_date
    FROM
      LIDD_Dataset.Transactions
    WHERE id <= 50000
    GROUP BY customer_num, order_num
  )
  GROUP BY customer_no, order_date
)

SELECT
  customer_orders.customer_no,
  MIN(next_order_days) AS min_order_days,
  MAX(next_order_days) AS max_order_days,
  ROUND(AVG(next_order_days), 0) AS avg_order_days,
  MIN(med_order_days) AS med_order_days
FROM customer_orders
  LEFT JOIN 
  (
    SELECT DISTINCT
      customer_no,
      PERCENTILE_DISC(next_order_days, 0.5) OVER(PARTITION BY customer_no) AS med_order_days
    FROM customer_orders
  ) AS cst_med ON customer_orders.customer_no = cst_med.customer_no
GROUP BY customer_no
ORDER BY customer_no



with diff_days AS(
SELECT customer_num,order_date, DATE_DIFF(Lag(order_date,1,CURRENT_DATE()) OVER(PARTITION BY customer_num ORDER BY order_date DESC), order_date,day) AS diff_order_days FROM (SELECT order_num, customer_num, MIN(date_shipped) as order_date
FROM `sandbox-211511.LIDD_Dataset.Transactions`
GROUP BY order_num, customer_num) GROUP BY customer_num, order_date)


SELECT diff_days.customer_num,MAX(diff_order_days) AS max_order_days,MIN(diff_order_days) AS min_order_days, ROUND(AVG(diff_order_days),0) AS avg_order_days ,   MIN(med_order_days) AS med_order_days FROM diff_days LEFT JOIN (
    SELECT DISTINCT
      customer_num,
      PERCENTILE_DISC(diff_order_days, 0.5) OVER(PARTITION BY customer_num) AS med_order_days
    FROM DIFF_DAYS
  ) AS cst_med ON diff_days.customer_num = cst_med.customer_num
GROUP BY customer_num
ORDER BY customer_num