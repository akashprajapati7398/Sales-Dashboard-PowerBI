# E-commerce Data Analysis using SQL + Python

Objective:
Analyze sales trends and top-selling products.

Sample SQL:
SELECT Product, SUM(Sales)
FROM ecommerce_data
GROUP BY Product
ORDER BY SUM(Sales) DESC;

Interview explanation:
I used SQL for querying and Python for analysis and visualization.
