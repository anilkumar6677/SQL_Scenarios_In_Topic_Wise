# SQL_Scenarios_In_Topic_Wise



🟢 LEVEL 1: SQL BASICS (Beginner)

1. SELECT & WHERE
2. 
Input Table: employees
```
+--------+--------+--------+--------+
| emp_id | name   | dept   | salary |
+--------+--------+--------+--------+
| 1      | Amit   | IT     | 70000  |
| 2      | Riya   | HR     | 90000  |
| 3      | Karan  | IT     | 65000  |
+--------+--------+--------+--------+
```

Scenario

Select employees from IT department
```
SELECT *
FROM employees
WHERE dept = 'IT';
```
2. DISTINCT

Scenario

Find unique departments
```
SELECT DISTINCT dept
FROM employees;
```
3. ORDER BY & LIMIT

Scenario

Find top 2 highest-paid employees
```
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 2;
```
🟡 LEVEL 2: AGGREGATIONS & GROUPING

4. GROUP BY

Scenario

Find total salary per department
```
SELECT dept, SUM(salary) AS total_salary
FROM employees
GROUP BY dept;
```
5. HAVING

Scenario

Departments with total salary > 100000
```
SELECT dept, SUM(salary) AS total_salary
FROM employees
GROUP BY dept
HAVING SUM(salary) > 100000;
```
6. COUNT vs COUNT(*)

Scenario

Count employees per department
```
SELECT dept, COUNT(*) AS emp_count
FROM employees
GROUP BY dept;
```
🟠 LEVEL 3: JOINS (VERY IMPORTANT)

7. INNER JOIN
   
Tables
```
employees(emp_id, name, dept_id)
departments(dept_id, dept_name)
```
SELECT e.emp_id, e.name, d.dept_name
FROM employees e
JOIN departments d
ON e.dept_id = d.dept_id;
```
8. LEFT JOIN (Most used in DE)

Scenario

Get all employees even if department is missing
```
SELECT e.emp_id, e.name, d.dept_name
FROM employees e
LEFT JOIN departments d
ON e.dept_id = d.dept_id;
```
9. FIND NON-MATCHING RECORDS

Scenario

Employees without department
```
SELECT e.*
FROM employees e
LEFT JOIN departments d
ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;
```
🔵 LEVEL 4: SUBQUERIES & CTEs

10. SUBQUERY

Scenario

Employees earning more than average salary
```
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```
11. CTE
```
CTE (WITH clause)
WITH avg_salary AS (
    SELECT AVG(salary) AS avg_sal
    FROM employees
)
SELECT *
FROM employees
WHERE salary > (SELECT avg_sal FROM avg_salary);
```
🟣 LEVEL 5: WINDOW FUNCTIONS (CRITICAL)

12. ROW_NUMBER

Scenario

Assign row number per department
```
SELECT *,
ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn
FROM employees;
```
13. RANK vs DENSE_RANK
```
SELECT *,
RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk,
DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS drnk
FROM employees;
```
14. TOP N PER GROUP

Scenario

Highest-paid employee per department
```
SELECT *
FROM (
    SELECT *,
    ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn
    FROM employees
) t
WHERE rn = 1;
```
🔴 LEVEL 6: DATA CLEANING & TRANSFORMATIONS

15. REMOVE DUPLICATES
```
SELECT DISTINCT *
FROM employees;
```
16. HANDLE NULLS
```
SELECT emp_id,
COALESCE(manager_id, -1) AS manager_id
FROM employees;
```
17. CASE WHEN
```
SELECT emp_id, salary,
CASE
    WHEN salary >= 80000 THEN 'High'
    ELSE 'Medium'
END AS salary_grade
FROM employees;
```
🔥 LEVEL 7: ADVANCED DATA ENGINEERING SCENARIOS

18. SCD TYPE 1
```
MERGE INTO dim_customer t
USING src_customer s
ON t.cust_id = s.cust_id
WHEN MATCHED THEN
UPDATE SET t.city = s.city;
```
19. SCD TYPE 2
```
-- expire old record
UPDATE dim_customer
SET end_dt = current_date - 1,
    is_active = 'N'
WHERE cust_id = 101
AND is_active = 'Y';

-- insert new record
INSERT INTO dim_customer
VALUES (101, 'Ravi', 'Bangalore', current_date, '9999-12-31', 'Y');
```
20. CDC (INSERT / UPDATE / DELETE)
```
SELECT *
FROM source
WHERE last_updated > '2024-01-01';
```
🚀 LEVEL 8: PERFORMANCE & REAL-WORLD SQL

21. EXISTS vs IN
```
SELECT *
FROM orders o
WHERE EXISTS (
    SELECT 1
    FROM customers c
    WHERE c.cust_id = o.cust_id
);
```
22. DELETE DUPLICATES USING WINDOW
```
DELETE FROM employees
WHERE emp_id IN (
    SELECT emp_id
    FROM (
        SELECT emp_id,
        ROW_NUMBER() OVER (PARTITION BY emp_id ORDER BY emp_id) AS rn
        FROM employees
    ) t
    WHERE rn > 1
);

```
