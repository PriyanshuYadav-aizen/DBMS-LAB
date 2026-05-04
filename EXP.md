### DBMS Lab – EXP.sql Documentation

This file documents the SQL statements in `EXP.sql`, describing the schema, sample data, and experiment query sets (EXP1–EXP6).  
Use it as the main reference for your DBMS lab report or viva.

---


  ```
### How to Run the Script

- **Environment**: MySQL or MariaDB (functions like `IFNULL`, `LENGTH`, `DATE_FORMAT`, `TIMESTAMPDIFF` are used).
- **Steps**:
  1. Open any MySQL client (CLI, Workbench, XAMPP shell, etc.).
  2. Make sure the server is running.
  3. Execute the script:

     ```sql
     SOURCE path/to/EXP.sql;
     ```

     Or copy-paste sections from `EXP.sql` in order (schema + inserts, then EXP1–EXP6).

---

### 1. Database and Schema Setup (Setup Only – No Questions)

- **Create the database**

  ```sql
  CREATE DATABASE 2cse20_0396;
  ```

- **Select the database**

  ```sql
  USE 2cse20_0396;
  ```

- **Create table `DEPARTMENT`**

  ```sql
  CREATE TABLE DEPARTMENT (
      DEPTNO INT PRIMARY KEY,
      DNAME VARCHAR(15) NOT NULL
  );
  ```

- **Create table `EMPLOYEE`**

  ```sql
  CREATE TABLE EMPLOYEE (
      EMPNO INT PRIMARY KEY,
      ENAME VARCHAR(20) NOT NULL,
      JOB VARCHAR(20),
      MGR INT,
      HIREDATE DATE,
      SAL DECIMAL(10,2),
      COMM DECIMAL(7,2),
      DEPTNO INT,
      FOREIGN KEY (DEPTNO) REFERENCES DEPARTMENT(DEPTNO)
  );
  ```

- **Insert records into `DEPARTMENT`**

  ```sql
  INSERT INTO DEPARTMENT VALUES
  (10,'RESEARCH'),
  (20,'ACCOUNTING'),
  (30,'SALES'),
  (40,'OPERATIONS');
  ```

- **Insert records into `EMPLOYEE`**

  ```sql
  INSERT INTO EMPLOYEE VALUES
  (7369,'SMITH','CLERK',7902,'1980-12-17',800,NULL,20),
  (7499,'ALLEN','SALESMAN',7698,'1981-02-20',1600,300,30),
  (7521,'WARD','SALESMAN',7698,'1981-02-22',1250,300,30),
  (7566,'JONES','MANAGER',7839,'1981-04-02',2975,NULL,20),
  (7654,'MARTIN','SALESMAN',7698,'1981-09-28',1250,1400,30),
  (7698,'BLAKE','MANAGER',7839,'1981-05-01',2850,NULL,30),
  (7782,'CLARK','MANAGER',7839,'1981-06-09',2450,NULL,20),
  (7788,'SCOTT','ANALYST',7566,'1982-12-09',3000,NULL,40),
  (7839,'KING','PRESIDENT',NULL,'1981-11-17',5000,NULL,20),
  (7844,'TURNER','SALESMAN',7698,'1981-09-08',1500,0,30),
  (7876,'ADAMS','CLERK',7788,'1983-01-12',1100,NULL,20),
  (7900,'JAMES','CLERK',7698,'1981-12-03',950,NULL,30),
  (7902,'FORD','ANALYST',7566,'1981-12-03',3000,NULL,20),
  (7934,'MILLER','CLERK',7782,'1982-01-23',1300,NULL,10);
  ```

- **Display all departments**

  ```sql
  SELECT * FROM DEPARTMENT;
  ```

- **Display all employeess**

  ```sql
  SELECT * FROM EMPLOYEE;
  ```

---

### 2. EXP1 – Basic DDL, DML, and Simple Queries

- **Q1. Create `Employee_master` from `EMPLOYEE`**

  ```sql
  CREATE TABLE Employee_master AS
  SELECT * FROM EMPLOYEE;
  ```

- **Q2. Display all records from `Employee_master`**

  ```sql
  SELECT * FROM Employee_master;
  ```

- **Q3. Delete all employees of department 10 from `Employee_master`**

  ```sql
  DELETE FROM Employee_master
  WHERE DEPTNO = 10;
  ```

- **Q4. Display `Employee_master` after deletion**

  ```sql
  SELECT * FROM Employee_master;
  ```

- **Q5. Increase salary by 10% for department 20 in `Employee_master`**

  ```sql
  UPDATE Employee_master
  SET SAL = SAL + (SAL * 0.10)
  WHERE DEPTNO = 20;
  ```

- **Q6. Display EMPNO, ENAME, SAL, DEPTNO for department 20 from `Employee_master`**

  ```sql
  SELECT EMPNO, ENAME, SAL, DEPTNO
  FROM Employee_master
  WHERE DEPTNO = 20;
  ```

- **Q7. Modify data type of `SAL` column in `Employee_master`**

  ```sql
  ALTER TABLE Employee_master
  MODIFY SAL DECIMAL(10,2);
  ```

- **Q8. Display all records from `Employee_master` after modification**

  ```sql
  SELECT * FROM Employee_master;
  ```

- **Q9. Drop the table `Employee_master`**

  ```sql
  DROP TABLE Employee_master;
  ```

---

### 3. EXP2 – Basic `SELECT` with Conditions

- **Q1. List distinct jobs from `EMPLOYEE`**

  ```sql
  SELECT DISTINCT JOB
  FROM EMPLOYEE;
  ```

- **Q2. List employees in department 30**

  ```sql
  SELECT *
  FROM EMPLOYEE
  WHERE DEPTNO = 30;
  ```

- **Q3. List distinct department numbers greater than 20**

  ```sql
  SELECT DISTINCT DEPTNO
  FROM EMPLOYEE
  WHERE DEPTNO > 20;
  ```

- **Q4. List employees in department 30 who are MANAGER or CLERK**

  ```sql
  SELECT *
  FROM EMPLOYEE
  WHERE DEPTNO = 30
  AND JOB IN ('MANAGER', 'CLERK');
  ```

- **Q5. List all clerks with EMPNO and DEPTNO**

  ```sql
  SELECT ENAME, EMPNO, DEPTNO
  FROM EMPLOYEE
  WHERE JOB = 'CLERK';
  ```

- **Q6. List managers not in department 30**

  ```sql
  SELECT *
  FROM EMPLOYEE
  WHERE JOB = 'MANAGER'
  AND DEPTNO <> 30;
  ```

- **Q7. List employees in department 10 whose job is not MANAGER or CLERK**

  ```sql
  SELECT *
  FROM EMPLOYEE
  WHERE DEPTNO = 10
  AND JOB NOT IN ('MANAGER', 'CLERK');
  ```

- **Q8. List employees whose salary is between 1200 and 1400**

  ```sql
  SELECT ENAME, JOB
  FROM EMPLOYEE
  WHERE SAL BETWEEN 1200 AND 1400;
  ```

- **Q9. List employees whose job is CLERK, ANALYST or SALESMAN**

  ```sql
  SELECT ENAME, DEPTNO
  FROM EMPLOYEE
  WHERE JOB IN ('CLERK', 'ANALYST', 'SALESMAN');
  ```

- **Q10. List employees whose name starts with 'M'**

  ```sql
  SELECT ENAME, DEPTNO
  FROM EMPLOYEE
  WHERE ENAME LIKE 'M%';
  ```

---

### 4. EXP3 – Ordering, Advanced `LIKE`, and Logical Operators

- **Q1. List employees of department 30 ordered by salary (descending)**

  ```sql
  SELECT ENAME, JOB, SAL
  FROM EMPLOYEE
  WHERE DEPTNO = 30
  ORDER BY SAL DESC;
  ```

- **Q2. List employees whose name starts with 'A', matches the pattern, and ends with 'N'**

  ```sql
  SELECT ENAME, JOB, DEPTNO
  FROM EMPLOYEE
  WHERE ENAME LIKE 'A%____%N';
  ```

- **Q3. List employees whose name starts with 'S'**

  ```sql
  SELECT *
  FROM EMPLOYEE
  WHERE ENAME LIKE 'S%';
  ```

- **Q4. List employees whose name contains 'S'**

  ```sql
  SELECT *
  FROM EMPLOYEE
  WHERE ENAME LIKE '%S%';
  ```

- **Q5. List employees whose name ends with 'S'**

  ```sql
  SELECT *
  FROM EMPLOYEE
  WHERE ENAME LIKE '%S';
  ```

- **Q6. List employees who are in department 10, 20, or 30 OR whose job is CLERK, SALESMAN, or ANALYST**

  ```sql
  SELECT ENAME, JOB, DEPTNO
  FROM EMPLOYEE
  WHERE DEPTNO IN (10,20,30)
  OR JOB IN ('CLERK', 'SALESMAN', 'ANALYST');
  ```

- **Q7. List employees having non-null commission**

  ```sql
  SELECT ENAME
  FROM EMPLOYEE
  WHERE COMM IS NOT NULL;
  ```

- **Q8. Find total salary (salary + commission) for each employee**

  ```sql
  SELECT EMPNO,
         SUM(SAL + IFNULL(COMM, 0)) AS TOTAL_SALARY
  FROM EMPLOYEE
  GROUP BY EMPNO;
  ```

- **Q9. Display department number and annual salary (SAL*12) for each employee**

  ```sql
  SELECT DEPTNO, SAL * 12 AS ANNUAL_SALARY
  FROM EMPLOYEE
  GROUP BY EMPNO;
  ```

- **Q10. List clerks whose salary is greater than 3000**

  ```sql
  SELECT ENAME
  FROM EMPLOYEE
  WHERE JOB IN ('CLERK') AND SAL > 3000;
  ```

- **Q11. List employees whose job is CLERK, SALESMAN, or ANALYST and salary is greater than 3000**

  ```sql
  SELECT ENAME
  FROM EMPLOYEE
  WHERE JOB IN ('CLERK', 'SALESMAN', 'ANALYST') AND SAL > 3000;
  ```

---

### 5. EXP4 – Date Conditions, String Functions, and Derived Columns

- **Q1. List employees hired before 30-06-1980 or after 31-12-1981**

  ```sql
  SELECT * FROM EMPLOYEE
  WHERE HIREDATE < '1980-06-30' OR HIREDATE > '1981-12-31';
  ```

- **Q2. List employees whose second letter of name is 'A'**

  ```sql
  SELECT ENAME FROM EMPLOYEE
  WHERE ENAME LIKE '_A%';
  ```

- **Q3. List employees whose name length is 5 characters**

  ```sql
  SELECT ENAME FROM EMPLOYEE
  WHERE LENGTH(ENAME) = 5;
  ```

- **Q4. List employees whose job is not CLERK, SALESMAN, or ANALYST**

  ```sql
  SELECT * FROM EMPLOYEE
  WHERE JOB NOT IN ('CLERK', 'SALESMAN', 'ANALYST');
  ```

- **Q5. Display EMPNO, ENAME and annual salary (SAL*12) ordered by salary descending**

  ```sql
  SELECT EMPNO, ENAME,
         SAL * 12 AS ANNUAL_SALARY
  FROM EMPLOYEE
  ORDER BY SAL DESC;
  ```

- **Q6. Display salary components (HRA, PF, DA) and total salary**

  ```sql
  SELECT ENAME, SAL,
         (SAL * 0.15) AS hra,
         (SAL * 0.05) AS pf,
         (SAL * 0.10) AS da,
         ((SAL + (SAL * 0.15) + (SAL * 0.10)) - (SAL * 0.05)) AS TOTALSALARY
  FROM EMPLOYEE
  ORDER BY TOTALSALARY DESC;
  ```

- **Q7. Update salary to 10% of its value where commission is NULL**

  ```sql
  UPDATE EMPLOYEE
  SET SAL = 0.1 * SAL
  WHERE COMM IS NULL;
  ```

- **Q8. List employees whose 120% of salary is greater than 3000**

  ```sql
  SELECT * FROM EMPLOYEE
  WHERE SAL * 1.2 > 3000;
  ```

- **Q9. List employees where length of salary value is at least 3 digits**

  ```sql
  SELECT * FROM EMPLOYEE
  WHERE LENGTH(SAL) >= 3;
  ```

---

### 6. EXP5 – Aggregate and String Functions

- **Q1. Count total number of employees**

  ```sql
  SELECT COUNT(*) FROM EMPLOYEE;
  ```

- **Q2. Display sum of salaries of all employees**

  ```sql
  SELECT SUM(SAL) FROM EMPLOYEE;
  ```

- **Q3. Display maximum salary**

  ```sql
  SELECT MAX(SAL) FROM EMPLOYEE;
  ```

- **Q4. Display minimum salary**

  ```sql
  SELECT MIN(SAL) FROM EMPLOYEE;
  ```

- **Q5. Display average salary**

  ```sql
  SELECT AVG(SAL) FROM EMPLOYEE;
  ```

- **Q6. Display maximum salary among clerks**

  ```sql
  SELECT MAX(SAL) FROM EMPLOYEE
  WHERE JOB = 'CLERK';
  ```

- **Q7. Display maximum salary in department 20**

  ```sql
  SELECT MAX(SAL) FROM EMPLOYEE
  WHERE DEPTNO = 20;
  ```

- **Q8. Display minimum salary among salesmen**

  ```sql
  SELECT MIN(SAL) FROM EMPLOYEE
  WHERE JOB = 'SALESMAN';
  ```

- **Q9. Display average salary of managers**

  ```sql
  SELECT AVG(SAL) FROM EMPLOYEE
  WHERE JOB = 'MANAGER';
  ```

- **Q10. Display total salary of analysts in department 40**

  ```sql
  SELECT SUM(SAL) FROM EMPLOYEE
  WHERE JOB = 'ANALYST' AND DEPTNO = 40;
  ```

- **Q11. Display employee names in uppercase**

  ```sql
  SELECT UPPER(ENAME) AS EMPLOYEE_NAME
  FROM EMPLOYEE;
  ```

- **Q12. Display employee names in lowercase**

  ```sql
  SELECT LOWER(ENAME) AS EMPLOYEE_NAME
  FROM EMPLOYEE;
  ```

- **Q13. Display employee names in proper case (first letter capital, rest small)**

  ```sql
  SELECT CONCAT(UPPER(LEFT(ENAME, 1)), LOWER(SUBSTRING(ENAME, 2)))
  FROM EMPLOYEE;
  ```

- **Q14. Display length of the string 'PRIYANSHU KUMAR YADAV'**

  ```sql
  SELECT LENGTH('PRIYANSHU KUMAR YADAV');
  ```

- **Q15. Display length of each employee name along with EMPNO and ENAME**

  ```sql
  SELECT LENGTH(ENAME), EMPNO, ENAME
  FROM EMPLOYEE;
  ```
### 7. EXP6 – `CASE` Expressions and Date/Time Functions

- **Q1. Display EMPNO, ENAME and department name using `CASE`**

  ```sql
  SELECT EMPNO, ENAME,
    CASE DEPTNO
      WHEN 10 THEN 'RESEARCH'
      WHEN 20 THEN 'ACCOUNTING'
      WHEN 30 THEN 'SALES'
      WHEN 40 THEN 'OPERATIONS'
    END AS DNAME
  FROM EMPLOYEE;
  ```

- **Q2. Find age in days using `DATEDIFF`**

  ```sql
  SELECT DATEDIFF(CURDATE(), '2006-08-18') AS Age_in_days;
  ```

- **Q3. Find age in months using `TIMESTAMPDIFF`**

  ```sql
  SELECT TIMESTAMPDIFF(MONTH, '2004-08-18', CURDATE()) AS Age_in_months;
  ```

- **Q4. Display current date in formatted form**

  ```sql
  SELECT DATE_FORMAT(CURDATE(), '%D %M %W %Y');
  ```

- **Q5. Display all employee records**

  ```sql
  SELECT * FROM EMPLOYEE;
  ```

- **Q6. Display joining details using `CONCAT` + `DATE_FORMAT`**

  ```sql
  SELECT ENAME,
    CONCAT(ENAME, ' has joined the company on ',
      DATE_FORMAT(HIREDATE, '%W %D %M')
    ) AS JOINING_DETAILS
  FROM EMPLOYEE;
  ```

- **Q7. Display the next Friday date**

  ```sql
  SELECT DATE_ADD(CURDATE(), INTERVAL 5 - WEEKDAY(CURDATE()) DAY);
  ```

- **Q8. Display current time**

  ```sql
  SELECT CURTIME();
  ```

- **Q9. Display the date 3 months before today**

  ```sql
  SELECT DATE_SUB(CURDATE(), INTERVAL 3 MONTH);
  ```

- **Q10. Display employees hired in December**

  ```sql
  SELECT EMPNO, ENAME FROM EMPLOYEE
  WHERE MONTH(HIREDATE) = 12;
  ```

- **Q11. Condition using year and salary parts**

  ```sql
  SELECT * FROM EMPLOYEE
  WHERE LEFT(YEAR(HIREDATE), 2) - RIGHT(SAL, 2) = 0;
  ```

- **Q12. Employees where \(10\%\) of salary equals hire year**

  ```sql
  SELECT EMPNO, ENAME, SAL, HIREDATE
  FROM EMPLOYEE
  WHERE (SAL * 0.10) = YEAR(HIREDATE);
  ```

- **Q13. Employees where hire month is less than 15**

  ```sql
  SELECT EMPNO, ENAME, HIREDATE
  FROM EMPLOYEE
  WHERE MONTH(HIREDATE) < 15;
  ```

- **Q14. Employees where hire day is less than 15**

  ```sql
  SELECT EMPNO, ENAME, HIREDATE
  FROM EMPLOYEE
  WHERE DAY(HIREDATE) < 15;
  ```

- **Q15. Employees where hire day equals department number**

  ```sql
  SELECT EMPNO, ENAME, HIREDATE, DEPTNO
  FROM EMPLOYEE
  WHERE DAY(HIREDATE) = DEPTNO;
  ```

---

### 8. EXP7 – Additional Date/Case/Aggregate Queries

- **Q1. Days remaining in the current year**

  ```sql
  SELECT DATEDIFF(MAKEDATE(YEAR(CURDATE()), 366), CURDATE()) AS Days_Remaining_In_Year;
  ```

- **Q2. Highest salary, lowest salary and their difference**

  ```sql
  SELECT
    MAX(SAL) AS Highest_Salary,
    MIN(SAL) AS Lowest_Salary,
    MAX(SAL) - MIN(SAL) AS Salary_Difference
  FROM EMPLOYEE;
  ```

- **Q3. Employees where commission is greater than 25% of salary**

  ```sql
  SELECT EMPNO, ENAME, SAL, COMM
  FROM EMPLOYEE
  WHERE COMM > (SAL * 0.25);
  ```

- **Q4. Display salary with a dollar sign**

  ```sql
  SELECT *,
    CONCAT('$', SAL) AS SALARY_IN_DOLLARS
  FROM EMPLOYEE;
  ```

- **Q5. Job-wise salary totals split by department (10/20/30/40)**

  ```sql
  SELECT
    JOB,
    SUM(CASE WHEN DEPTNO = 10 THEN SAL ELSE 0 END) AS SALARY_DEPT10,
    SUM(CASE WHEN DEPTNO = 20 THEN SAL ELSE 0 END) AS SALARY_DEPT20,
    SUM(CASE WHEN DEPTNO = 30 THEN SAL ELSE 0 END) AS SALARY_DEPT30,
    SUM(CASE WHEN DEPTNO = 40 THEN SAL ELSE 0 END) AS SALARY_DEPT40,
    SUM(SAL) AS TOTAL_SALARY
  FROM EMPLOYEE
  GROUP BY JOB;
  ```

- **Q6. Count employees hired year-wise (1980–1983)**

  ```sql
  SELECT
    COUNT(*) AS Total_Employees,
    SUM(CASE WHEN YEAR(HIREDATE) = 1980 THEN 1 ELSE 0 END) AS Hired_in_1980,
    SUM(CASE WHEN YEAR(HIREDATE) = 1981 THEN 1 ELSE 0 END) AS Hired_in_1981,
    SUM(CASE WHEN YEAR(HIREDATE) = 1982 THEN 1 ELSE 0 END) AS Hired_in_1982,
    SUM(CASE WHEN YEAR(HIREDATE) = 1983 THEN 1 ELSE 0 END) AS Hired_in_1983
  FROM EMPLOYEE;
  ```

- **Q7. Find the last Sunday of the current month**

  ```sql
  SELECT DATE_SUB(
    LAST_DAY(CURDATE()),
    INTERVAL (WEEKDAY(LAST_DAY(CURDATE())) + 1) % 7 DAY
  ) AS Last_Sunday_Of_Month;
  ```

- **Q8. Department-wise employee count**

  ```sql
  SELECT DEPTNO, COUNT(*) AS Total_Employees
  FROM EMPLOYEE
  GROUP BY DEPTNO;
  ```

- **Q9. Job-wise employee count**

  ```sql
  SELECT JOB, COUNT(*) AS Total_Employees
  FROM EMPLOYEE
  GROUP BY JOB;
  ```

- **Q10. Department-wise total salary**

  ```sql
  SELECT DEPTNO, SUM(SAL) AS Total_Salary
  FROM EMPLOYEE
  GROUP BY DEPTNO;
  ```

---

### 9. EXP8 – Joins, Salary Grade (`GRADE`) and Department Location

#### Setup for EXP8 (run before questions)

- **Create table `GRADE`**

  ```sql
  CREATE TABLE GRADE (
    GRADE INT PRIMARY KEY,
    LOSAL DECIMAL(10,2),
    HISAL DECIMAL(10,2)
  );
  ```

- **Insert salary grade ranges**

  ```sql
  INSERT INTO GRADE VALUES
  (1, 700, 1200),
  (2, 1201, 1400),
  (3, 1401, 2000),
  (4, 2001, 3000),
  (5, 3001, 9999);
  ```

- **Add `LOCATION` to `DEPARTMENT` and update locations**

  ```sql
  ALTER TABLE DEPARTMENT ADD LOCATION VARCHAR(30);

  UPDATE DEPARTMENT SET LOCATION = 'NEW YORK' WHERE DEPTNO = 10;
  UPDATE DEPARTMENT SET LOCATION = 'DALLAS' WHERE DEPTNO = 20;
  UPDATE DEPARTMENT SET LOCATION = 'CHICAGO' WHERE DEPTNO = 30;
  UPDATE DEPARTMENT SET LOCATION = 'BOSTON' WHERE DEPTNO = 40;
  ```

#### Queries

- **Q1. Display all employees with their department name**

  ```sql
  SELECT E.EMPNO, E.ENAME, E.JOB, E.SAL, D.DNAME AS DEPARTMENT_NAME
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO;
  ```

- **Q2. Employees whose manager is JONES (display manager name too)**

  ```sql
  SELECT E.EMPNO, E.ENAME, E.JOB, M.ENAME AS MANAGER_NAME
  FROM EMPLOYEE E
  JOIN EMPLOYEE M ON E.MGR = M.EMPNO
  WHERE M.ENAME = 'JONES';
  ```

- **Q3. Employee name, job, dept name, manager name and grade (department-wise order)**

  ```sql
  SELECT E.ENAME, E.JOB, D.DNAME AS DEPT_NAME, M.ENAME AS MANAGER_NAME, G.GRADE
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
  LEFT JOIN EMPLOYEE M ON E.MGR = M.EMPNO
  LEFT JOIN GRADE G ON E.SAL BETWEEN G.LOSAL AND G.HISAL
  ORDER BY D.DNAME;
  ```

- **Q4. Employee name, job, salary grade and dept name (excluding CLERK), sorted by salary**

  ```sql
  SELECT E.ENAME, E.JOB, G.GRADE, D.DNAME AS DEPT_NAME, E.SAL
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
  LEFT JOIN GRADE G ON E.SAL BETWEEN G.LOSAL AND G.HISAL
  WHERE E.JOB <> 'CLERK'
  ORDER BY E.SAL DESC;
  ```

- **Q5. Display employee name, job and manager (include employees without manager)**

  ```sql
  SELECT E.ENAME, E.JOB, COALESCE(M.ENAME, 'No Manager') AS MANAGER_NAME
  FROM EMPLOYEE E
  LEFT JOIN EMPLOYEE M ON E.MGR = M.EMPNO;
  ```

- **Q6. List details for employees earning 36000/year or not clerks**

  ```sql
  SELECT E.ENAME, E.JOB, (E.SAL*12) AS ANNUAL_SALARY, E.DEPTNO, D.DNAME, G.GRADE
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
  LEFT JOIN GRADE G ON E.SAL BETWEEN G.LOSAL AND G.HISAL
  WHERE (E.SAL*12) >= 36000 OR E.JOB <> 'CLERK';
  ```

- **Q7. List details for employees earning exactly 30000/year and not clerks**

  ```sql
  SELECT E.ENAME, E.JOB, (E.SAL*12) AS ANNUAL_SALARY, E.DEPTNO, D.DNAME, G.GRADE
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
  LEFT JOIN GRADE G ON E.SAL BETWEEN G.LOSAL AND G.HISAL
  WHERE (E.SAL*12) = 30000 AND E.JOB <> 'CLERK';
  ```

- **Q8. Employee and manager names/numbers (show 'No Manager' if missing)**

  ```sql
  SELECT E.ENAME AS EMPLOYEE_NAME, E.EMPNO AS EMPLOYEE_NO,
    COALESCE(M.ENAME, 'No Manager') AS MANAGER_NAME,
    COALESCE(M.EMPNO, 'No Manager') AS MANAGER_NO
  FROM EMPLOYEE E
  LEFT JOIN EMPLOYEE M ON E.MGR = M.EMPNO;
  ```

- **Q9. Department name, department number and sum of salary**

  ```sql
  SELECT D.DNAME, D.DEPTNO, SUM(E.SAL) AS TOTAL_SALARY
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
  GROUP BY D.DNAME, D.DEPTNO;
  ```

- **Q10. Employee number, name and department location**

  ```sql
  SELECT E.EMPNO, E.ENAME, D.LOCATION
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO;
  ```

- **Q11. Employee name and department name**

  ```sql
  SELECT E.ENAME, D.DNAME AS DEPARTMENT_NAME
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO;
  ```

---

### 10. EXP9 – Subqueries (Scalar/In-List)

- **Q1. Display the name of the employee who earns the highest salary**

  ```sql
  SELECT EMPNO, ENAME
  FROM EMPLOYEE
  WHERE SAL = (SELECT MAX(SAL) FROM EMPLOYEE);
  ```

- **Q2. Employee number and name of employee working as clerk and earning highest salary among clerks**

  ```sql
  SELECT EMPNO, ENAME, JOB, SAL
  FROM EMPLOYEE
  WHERE JOB = 'CLERK'
    AND SAL = (SELECT MAX(SAL) FROM EMPLOYEE WHERE JOB = 'CLERK');
  ```

- **Q3. Names of the salesman who earns a salary more than the highest salary of clerk**

  ```sql
  SELECT ENAME, JOB
  FROM EMPLOYEE
  WHERE JOB = 'SALESMAN'
    AND SAL > (SELECT MAX(SAL) FROM EMPLOYEE WHERE JOB = 'CLERK');
  ```

- **Q4. Names of clerks who earn salary more than that of JAMES or less than that of SCOTT**

  ```sql
  SELECT ENAME, JOB, SAL
  FROM EMPLOYEE
  WHERE JOB = 'CLERK'
    AND SAL > (SELECT SAL FROM EMPLOYEE WHERE ENAME = 'JAMES')
    AND SAL < (SELECT SAL FROM EMPLOYEE WHERE ENAME = 'SCOTT');
  ```

- **Q5. Names of employees who earn a salary more than that of JAMES or greater than that of SCOTT**

  ```sql
  SELECT ENAME, JOB, SAL
  FROM EMPLOYEE
  WHERE SAL > (SELECT SAL FROM EMPLOYEE WHERE ENAME = 'JAMES')
     OR SAL > (SELECT SAL FROM EMPLOYEE WHERE ENAME = 'SCOTT');
  ```

- **Q6. Names of the employees who earn highest salary in their respective departments**

  ```sql
  SELECT DEPTNO, EMPNO, ENAME, SAL
  FROM EMPLOYEE
  WHERE (DEPTNO, SAL) IN (
    SELECT DEPTNO, MAX(SAL)
    FROM EMPLOYEE
    GROUP BY DEPTNO
  );
  ```

- **Q7. Names of employees who earn highest salaries in their respective job groups**

  ```sql
  SELECT JOB, EMPNO, ENAME, SAL
  FROM EMPLOYEE
  WHERE (JOB, SAL) IN (
    SELECT JOB, MAX(SAL)
    FROM EMPLOYEE
    GROUP BY JOB
  );
  ```

- **Q8. Employee names who are working in accounting dept**

  ```sql
  SELECT EMPNO, ENAME, DEPTNO
  FROM EMPLOYEE
  WHERE DEPTNO = (
    SELECT DEPTNO
    FROM DEPARTMENT
    WHERE DNAME = 'ACCOUNTING'
  );
  ```

- **Q9. Employee names who are working in Mumbai (after location update)**

  ```sql
  SELECT EMPNO, ENAME
  FROM EMPLOYEE
  WHERE DEPTNO = (
    SELECT DEPTNO
    FROM DEPARTMENT
    WHERE LOCATION = 'MUMBAI'
  );
  ```

- **Q10. Job groups having total salary greater than the total salary for managers**

  ```sql
  SELECT JOB, SUM(SAL) AS TOTAL_SALARY
  FROM EMPLOYEE
  GROUP BY JOB
  HAVING SUM(SAL) > (
    SELECT SUM(SAL)
    FROM EMPLOYEE
    WHERE JOB = 'MANAGER'
  );
  ```

---

### 12. EXP10 – Subqueries (`ANY`/`ALL`) and Advanced Join Conditions

- **Q1. Employees of dept 10 with salary greater than ANY employee of other departments**

  ```sql
  SELECT ENAME
  FROM EMPLOYEE
  WHERE DEPTNO = 10
    AND SAL > ANY (
      SELECT SAL FROM EMPLOYEE WHERE DEPTNO <> 10
    );
  ```

- **Q2. Employees of dept 10 with salary greater than ALL employees of other departments**

  ```sql
  SELECT ENAME
  FROM EMPLOYEE
  WHERE DEPTNO = 10
    AND SAL > ALL (
      SELECT SAL FROM EMPLOYEE WHERE DEPTNO <> 10
    );
  ```

- **Q3. Employees in SALES department with grade 3**

  ```sql
  SELECT E.ENAME, E.JOB, E.SAL, E.DEPTNO
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
  JOIN GRADE G ON E.SAL BETWEEN G.LOSAL AND G.HISAL
  WHERE D.DNAME = 'SALES' AND G.GRADE = 3;
  ```

- **Q4. Display who are not managers and who are managers**

  ```sql
  -- Those who are not managers:
  SELECT E.EMPNO, E.ENAME
  FROM EMPLOYEE E
  WHERE E.EMPNO NOT IN (SELECT DISTINCT MGR FROM EMPLOYEE WHERE MGR IS NOT NULL);

  -- Those who are managers:
  SELECT DISTINCT E.EMPNO, E.ENAME
  FROM EMPLOYEE E
  WHERE E.EMPNO IN (SELECT DISTINCT MGR FROM EMPLOYEE WHERE MGR IS NOT NULL);
  ```

- **Q5. Employees whose manager name is JONES**

  ```sql
  SELECT E.EMPNO, E.ENAME, E.MGR, M.ENAME AS MANAGER_NAME
  FROM EMPLOYEE E
  JOIN EMPLOYEE M ON E.MGR = M.EMPNO
  WHERE M.ENAME = 'JONES';
  ```

- **Q6. Employees working in SALES department**

  ```sql
  SELECT E.ENAME
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
  WHERE D.DNAME = 'SALES';
  ```

- **Q7. Employee name, deptname, salary and comm where salary is 2000–5000 and location is CHICAGO**

  ```sql
  SELECT E.ENAME, D.DNAME, E.SAL, E.COMM
  FROM EMPLOYEE E
  JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
  WHERE E.SAL BETWEEN 2000 AND 5000
    AND D.LOCATION = 'CHICAGO';
  ```

- **Q8. Employees whose salary is greater than their manager's salary**

  ```sql
  SELECT E.EMPNO, E.ENAME, E.SAL, M.ENAME AS MANAGER_NAME, M.SAL AS MANAGER_SAL
  FROM EMPLOYEE E
  JOIN EMPLOYEE M ON E.MGR = M.EMPNO
  WHERE E.SAL > M.SAL;
  ```

- **Q9. Employees working in the same department as their manager**

  ```sql
  SELECT E.EMPNO, E.ENAME, E.DEPTNO, M.ENAME AS MANAGER_NAME, M.DEPTNO AS MANAGER_DEPTNO
  FROM EMPLOYEE E
  JOIN EMPLOYEE M ON E.MGR = M.EMPNO
  WHERE E.DEPTNO = M.DEPTNO;
  ```

- **Q10. Grade and employee name for dept 10 or 30, grade not 4, hired before 31-Dec-1982**

  ```sql
  SELECT G.GRADE, E.ENAME
  FROM EMPLOYEE E
  JOIN GRADE G ON E.SAL BETWEEN G.LOSAL AND G.HISAL
  WHERE (E.DEPTNO = 10 OR E.DEPTNO = 30)
    AND G.GRADE <> 4
    AND E.HIREDATE < DATE '1982-12-31';
  ```

---

### 13. EXP11 – Delete and Complex Subqueries

#### Setup for EXP11 (run before questions)

- **Update Department Locations**

  ```sql
  UPDATE DEPARTMENT
  SET LOCATION = CASE
    WHEN DEPTNO = 10 THEN 'DELHI'
    WHEN DEPTNO = 20 THEN 'BANGALORE'
    WHEN DEPTNO = 30 THEN 'MUMBAI'
    ELSE 'PUNE'
  END;
  ```

#### Queries

- **Q1. Delete those employees who joined before 31-DEC-82 and whose dept location is NEW YORK or CHICAGO**

  ```sql
  DELETE FROM EMPLOYEE
  WHERE HIREDATE < '1982-12-31'
    AND DEPTNO IN (
      SELECT DEPTNO
      FROM DEPARTMENT
      WHERE LOCATION IN ('NEW YORK', 'CHICAGO')
    );
  ```

- **Q2. Display employee name, job, deptname, location for all managers**

  ```sql
  SELECT ENAME,
         JOB,
         (SELECT DNAME FROM DEPARTMENT D WHERE D.DEPTNO = E.DEPTNO) AS DNAME,
         (SELECT LOCATION FROM DEPARTMENT D WHERE D.DEPTNO = E.DEPTNO) AS LOCATION
  FROM EMPLOYEE E
  WHERE JOB = 'MANAGER';
  ```

- **Q3. Display name and salary of FORD if his salary is equal to high salary of his grade**

  ```sql
  SELECT ENAME, SAL
  FROM EMPLOYEE
  WHERE ENAME = 'FORD'
    AND SAL = (
      SELECT HISAL
      FROM GRADE
      WHERE (
        SELECT SAL
        FROM EMPLOYEE
        WHERE ENAME = 'FORD'
      ) BETWEEN LOSAL AND HISAL
    );
  ```

- **Q4. Find out the top 5 earners of company**

  ```sql
  SELECT EMPNO, ENAME, SAL
  FROM EMPLOYEE
  ORDER BY SAL DESC
  LIMIT 5;
  ```

- **Q5. Display the name of those employees who are getting highest salary**

  ```sql
  SELECT ENAME
  FROM EMPLOYEE
  WHERE SAL = (SELECT MAX(SAL) FROM EMPLOYEE);
  ```

- **Q6. Display those employees whose salary is equal to average of maximum and minimum**

  ```sql
  SELECT EMPNO, ENAME, SAL
  FROM EMPLOYEE
  WHERE SAL = (
    SELECT (MAX(SAL) + MIN(SAL)) / 2
    FROM EMPLOYEE
  );
  ```

- **Q7. Display dname where at least 3 are working**

  ```sql
  SELECT DNAME
  FROM DEPARTMENT
  WHERE DEPTNO IN (
    SELECT DEPTNO
    FROM EMPLOYEE
    GROUP BY DEPTNO
    HAVING COUNT(*) >= 3
  );
  ```

- **Q8. Display names of managers whose salary is more than average salary of company**

  ```sql
  SELECT ENAME
  FROM EMPLOYEE
  WHERE JOB = 'MANAGER'
    AND SAL > (SELECT AVG(SAL) FROM EMPLOYEE);
  ```

- **Q9. Display managers name whose salary is more than average salary of his employees**

  ```sql
  SELECT M.ENAME
  FROM EMPLOYEE M
  WHERE M.JOB = 'MANAGER'
    AND M.EMPNO IN (SELECT DISTINCT MGR FROM EMPLOYEE WHERE MGR IS NOT NULL)
    AND M.SAL > (
      SELECT AVG(E.SAL)
      FROM EMPLOYEE E
      WHERE E.MGR = M.EMPNO
    );
  ```

- **Q10. Display employee name, sal, comm and net pay for those employees whose net pay >= any other employee salary**

  ```sql
  SELECT ENAME,
         SAL,
         COMM,
         (SAL + IFNULL(COMM, 0)) AS NET_PAY
  FROM EMPLOYEE E
  WHERE (SAL + IFNULL(COMM, 0)) >= ANY (
    SELECT SAL 
    FROM EMPLOYEE
    WHERE EMPNO <> E.EMPNO
  );
  ```

---

### 14. EXP12 – Advanced Subqueries and Complex Conditions

- **Q1. Display those employees whose salary is less than his manager but more than salary of any other managers**

  ```sql
  SELECT E.EMPNO, E.ENAME, E.SAL
  FROM EMPLOYEE E
  WHERE E.SAL < (
      SELECT M.SAL
      FROM EMPLOYEE M
      WHERE M.EMPNO = E.MGR
    )
    AND E.SAL > ANY (
      SELECT SAL
      FROM EMPLOYEE
      WHERE JOB = 'MANAGER'
        AND EMPNO <> E.MGR
    );
  ```

- **Q2. Find out the number of employees whose salary is greater than their manager salary**

  ```sql
  SELECT COUNT(*) AS EMP_COUNT
  FROM EMPLOYEE E
  WHERE E.SAL > (
    SELECT M.SAL
    FROM EMPLOYEE M
    WHERE M.EMPNO = E.MGR
  );
  ```

- **Q3. Display those managers who are not working under president but they are working under any other manager**

  ```sql
  SELECT *
  FROM EMPLOYEE
  WHERE EMPNO IN (
      SELECT DISTINCT MGR
      FROM EMPLOYEE
      WHERE MGR IS NOT NULL
    )
    AND MGR IS NOT NULL
    AND MGR <> (
      SELECT EMPNO
      FROM EMPLOYEE
      WHERE JOB = 'PRESIDENT'
    );
  ```

- **Q4. Delete those department where no employee working**

  ```sql
  DELETE FROM DEPARTMENT
  WHERE DEPTNO NOT IN (
    SELECT DISTINCT DEPTNO
    FROM EMPLOYEE
    WHERE DEPTNO IS NOT NULL
  );
  ```

- **Q5. Delete those records from emp table whose deptno not available in dept table**

  ```sql
  DELETE FROM EMPLOYEE
  WHERE DEPTNO NOT IN (
    SELECT DEPTNO
    FROM DEPARTMENT
  );
  ```

- **Q6. Display those earners whose salary is out of the grade available in sal grade table**

  ```sql
  SELECT E.EMPNO, E.ENAME, E.SAL
  FROM EMPLOYEE E
  WHERE NOT EXISTS (
    SELECT 1
    FROM GRADE G
    WHERE E.SAL BETWEEN G.LOSAL AND G.HISAL
  );
  ```

- **Q7. Display employee name, sal, comm and whose net pay is greater than any other in the company**

  ```sql
  SELECT ENAME,
         SAL,
         COMM,
         (SAL + IFNULL(COMM, 0)) AS NET_PAY
  FROM EMPLOYEE
  WHERE (SAL + IFNULL(COMM, 0)) = (
    SELECT MAX(SAL + IFNULL(COMM, 0))
    FROM EMPLOYEE
  );
  ```

- **Q8. Display those employees who are working in sales or research**

  ```sql
  SELECT EMPNO, ENAME, DEPTNO
  FROM EMPLOYEE
  WHERE DEPTNO IN (
    SELECT DEPTNO
    FROM DEPARTMENT
    WHERE DNAME IN ('SALES', 'RESEARCH')
  );
  ```

- **Q9. Display the grade of JONES**

  ```sql
  SELECT GRADE
  FROM GRADE
  WHERE (
    SELECT SAL
    FROM EMPLOYEE
    WHERE ENAME = 'JONES'
  ) BETWEEN LOSAL AND HISAL;
  ```

- **Q10. Display the department name whose no of characters will be equal to total no of employees in any other department**

  ```sql
  SELECT D1.DNAME
  FROM DEPARTMENT D1
  WHERE LENGTH(D1.DNAME) = ANY (
    SELECT COUNT(*)
    FROM EMPLOYEE E
    WHERE E.DEPTNO <> D1.DEPTNO
    GROUP BY E.DEPTNO
  );
---

