
Write an SQL query to find the total revenue generated for each product category, but only for orders
placed by customers residing in 'Mumbai','Bengaluru' , or 'Delhi'


Select p.category, SUM(o.quantity*o.unit_price) as total_revenue from products p
join OrdersItems o on o.product_id = p.product_id 
join Orders os on os.order_id = o.order_id
join Customers c on c.customer_id = o.customer_id 
where c.city in ['Mumbai','Delhi','Bengaluru'] 
group by  p.category order by total_revenue desc;


select D.DEPARTMENT_NAME, count(DISTINCT S.EMP_ID) AS TOTAL_EMPLOYEES, SUM(S.BASE_SALARY+coalesce(S.BONUS,0)) AS TOTAL_SALARY ,
COUNT(DISTINCT P.PROJECT_ID) AS TOTAL_PROJECT FROM DEMPARMENT AS D
JOIN EMPLOYEES E ON E.DEPT_ID = D.DEPT_ID 
JOIN SALARIES S ON S.EMP_ID = E.EMP_ID
JOIN EMPLOYEE_PROJECT P ON  P.EMP_ID = S.EMP_ID
GROUP BY D.DEPARTMENT_NAME
HAVING COUNT(DISTINCT S.EMP_ID)>2
ORDER BY TOTAL_SALARY DESC;
