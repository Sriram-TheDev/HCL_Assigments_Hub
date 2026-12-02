# Question 43: LEFT JOIN, COUNT and SUM

SELECT c.customer_name,
       COUNT(o.order_id) AS order_count,
       COALESCE(ROUND(SUM(o.amount), 2), 0.00) AS total_spending
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;
