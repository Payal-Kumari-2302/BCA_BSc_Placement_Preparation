# 💻 SQL – Complete Viva & Technical Interview Preparation

**Target:** BCA Students & Freshers  
**Target Companies:** TCS | Wipro | Infosys | Accenture | Cognizant | Deloitte | Capgemini  
**Database:** MySQL

### Priority Levels
- ⭐⭐⭐ Priority 1 – Must Prepare / Frequently Asked
- ⭐⭐ Priority 2 – Important
- ⭐ Priority 3 – Additional Knowledge

---

# 1. SQL Basics

### ⭐⭐⭐ 1. What is SQL?

**Definition:** SQL (Structured Query Language) is used to store, retrieve and manipulate data in relational databases.

**Example:**
```sql
SELECT * FROM STUDENT;
```


### ⭐⭐ Features of SQL

1. Easy to learn and use.
2. Supports data retrieval and manipulation.
3. Supports multiple users.
4. Provides data security.
5. Supports large databases.
6. Supports data filtering and sorting.
7. Supports database transactions.

### ⭐⭐ Advantages of SQL

1. Easy to understand.
2. Retrieves data quickly.
3. Manages large amounts of data.
4. Reduces manual data handling.
5. Supports multiple database operations.

### ⭐⭐ Disadvantages of SQL

1. Different databases may use different SQL syntax.
2. Complex queries can be difficult to write.
3. Database performance may decrease with poorly written queries.
4. SQL databases require proper security and access management.


### ⭐⭐ 2. Who developed SQL?

SQL was developed by Donald D. Chamberlin and Raymond F. Boyce at IBM in the 1970s.

### ⭐⭐ 3. What is the history of SQL?

SQL was originally developed at IBM in the 1970s. It was initially called SEQUEL (Structured English Query Language). Later, it was renamed SQL and became an international standard in 1986.


### ⭐⭐⭐ 2. What is the difference between SQL and MySQL?

SQL and MySQL are related, but they are not the same.

| SQL | MySQL |
|---|---|
| SQL is a query language. | MySQL is a Relational Database Management System (RDBMS). |
| It is used to communicate with relational databases. | It is used to store, manage and retrieve data. |
| SQL is a standard language. | MySQL is database software that uses SQL. |
| SQL itself is not database software. | MySQL is software used to manage databases. |

**Example:** `SELECT * FROM STUDENT;` is an SQL query that can be executed in MySQL.

### ⭐⭐ 2. Who developed SQL?

SQL was developed by Donald D. Chamberlin and Raymond F. Boyce at IBM in the 1970s.

### ⭐⭐ 3. What is the history of SQL?

SQL was originally developed at IBM in the 1970s. It was initially called SEQUEL (Structured English Query Language). Later, it was renamed SQL and became an international standard in 1986.

### ⭐⭐⭐ 4. What are the different types of SQL commands?

SQL commands are divided into five main categories.

| Type | Full Form | Purpose |
|---|---|---|
| DDL | Data Definition Language | Defines database structure. |
| DML | Data Manipulation Language | Modifies data. |
| DQL | Data Query Language | Retrieves data. |
| DCL | Data Control Language | Controls permissions. |
| TCL | Transaction Control Language | Manages transactions. |

### ⭐⭐⭐ 5. What is DDL?

DDL (Data Definition Language) is used to create or modify database structures.

**Commands:** CREATE, ALTER, DROP, TRUNCATE.

### ⭐⭐⭐ 6. What is DML?

DML (Data Manipulation Language) is used to insert, update and delete records.

**Commands:** INSERT, UPDATE, DELETE.

### ⭐⭐⭐ 7. What is DQL?

DQL (Data Query Language) is used to retrieve data from a database.

**Command:** SELECT.

### ⭐⭐ 8. What is DCL?

DCL (Data Control Language) is used to control database access permissions.

**Commands:** GRANT, REVOKE.

### ⭐⭐ 9. What is TCL?

TCL (Transaction Control Language) is used to manage database transactions.

**Commands:** COMMIT, ROLLBACK, SAVEPOINT.

### ⭐⭐ Features of SQL

1. Easy to learn and use.
2. Supports data retrieval and manipulation.
3. Supports multiple users.
4. Provides data security.
5. Supports large databases.
6. Supports data filtering and sorting.
7. Supports database transactions.

### ⭐⭐ Advantages of SQL

1. Easy to understand.
2. Retrieves data quickly.
3. Manages large amounts of data.
4. Reduces manual data handling.
5. Supports multiple database operations.

### ⭐⭐ Disadvantages of SQL

1. Different databases may use different SQL syntax.
2. Complex queries can be difficult to write.
3. Database performance may decrease with poorly written queries.
4. SQL databases require proper security and access management.

---

# 2. SQL Commands

### ⭐⭐⭐ 10. What is CREATE?

CREATE is used to create a database or table.

**Example:**
```sql
CREATE TABLE STUDENT (
    ID INT,
    NAME VARCHAR(50)
);
```

### ⭐⭐⭐ 11. What is ALTER?

ALTER is used to modify the structure of an existing table.

**Example:**
```sql
ALTER TABLE STUDENT
ADD AGE INT;
```

### ⭐⭐ 12. What is DROP?

DROP is used to remove an entire database or table.

**Example:**
```sql
DROP TABLE STUDENT;
```

### ⭐⭐⭐ 13. What is TRUNCATE?

TRUNCATE removes all records from a table but keeps its structure.

**Example:**
```sql
TRUNCATE TABLE STUDENT;
```

### ⭐⭐⭐ 14. What is INSERT?

INSERT is used to add new records to a table.

**Example:**
```sql
INSERT INTO STUDENT
VALUES (1, 'Payal');
```

### ⭐⭐⭐ 15. What is UPDATE?

UPDATE is used to modify existing records.

**Example:**
```sql
UPDATE STUDENT
SET NAME = 'Priya'
WHERE ID = 1;
```

### ⭐⭐⭐ 16. What is DELETE?

DELETE is used to remove selected records from a table.

**Example:**
```sql
DELETE FROM STUDENT
WHERE ID = 1;
```

### ⭐⭐⭐ 17. What is SELECT?

SELECT is used to retrieve data from a table.

**Example:**
```sql
SELECT * FROM STUDENT;
```

### ⭐⭐ 18. What is COMMIT?

COMMIT permanently saves transaction changes.

**Example:**
```sql
COMMIT;
```

### ⭐⭐ 19. What is ROLLBACK?

ROLLBACK undoes uncommitted transaction changes.

**Example:**
```sql
ROLLBACK;
```

### ⭐⭐ 20. What is SAVEPOINT?

SAVEPOINT creates a point inside a transaction to which you can roll back.

**Example:**
```sql
SAVEPOINT SP1;
ROLLBACK TO SP1;
```

### ⭐⭐ 21. What is GRANT?

GRANT is used to give database privileges to users.

**Example:**
```sql
GRANT SELECT ON college.STUDENT
TO 'user1'@'localhost';
```

### ⭐⭐ 22. What is REVOKE?

REVOKE is used to remove previously granted database privileges.

**Example:**
```sql
REVOKE SELECT ON college.STUDENT
FROM 'user1'@'localhost';
```

### Difference between DELETE, DROP and TRUNCATE

| DELETE | DROP | TRUNCATE |
|---|---|---|
| Deletes rows. | Removes the entire table. | Removes all rows. |
| Supports WHERE. | No WHERE. | No WHERE. |
| Table remains. | Table is removed. | Table remains. |

---

# 3. SQL Clauses

### ⭐⭐⭐ 23. What is WHERE?

WHERE filters records based on a specified condition.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE AGE > 18;
```

### ⭐⭐⭐ 24. What is ORDER BY?

ORDER BY sorts records in ascending or descending order.

**Example:**
```sql
SELECT * FROM STUDENT
ORDER BY MARKS DESC;
```

### ⭐⭐⭐ 25. What is GROUP BY?

GROUP BY groups rows having the same values.

**Example:**
```sql
SELECT DEPARTMENT, COUNT(*)
FROM EMPLOYEE
GROUP BY DEPARTMENT;
```

### ⭐⭐⭐ 26. What is HAVING?

HAVING filters grouped records based on a condition.

**Example:**
```sql
SELECT DEPARTMENT, COUNT(*)
FROM EMPLOYEE
GROUP BY DEPARTMENT
HAVING COUNT(*) > 2;
```

### ⭐⭐⭐ 27. What is DISTINCT?

DISTINCT removes duplicate values from query results.

**Example:**
```sql
SELECT DISTINCT CITY
FROM STUDENT;
```

### ⭐⭐ 28. What is LIMIT?

LIMIT restricts the number of records returned by a query.

**Example:**
```sql
SELECT * FROM STUDENT
LIMIT 5;
```

### ⭐⭐⭐ 29. What is the difference between WHERE and HAVING?

| WHERE | HAVING |
|---|---|
| Filters individual rows. | Filters grouped results. |
| Applied before GROUP BY. | Applied after GROUP BY. |
| Cannot directly use aggregate conditions. | Can use aggregate functions. |

### ⭐⭐⭐ 30. What is the difference between GROUP BY and ORDER BY?

- GROUP BY: Groups records with common values.
- ORDER BY: Sorts records.

**Example:**
```sql
SELECT DEPARTMENT, COUNT(*)
FROM EMPLOYEE
GROUP BY DEPARTMENT;

SELECT * FROM STUDENT
ORDER BY MARKS DESC;
```

---

# 4. SQL Operators

### ⭐⭐ 31. What are SQL Operators?

Operators are symbols or keywords used to perform operations on SQL data.

**Types:** Arithmetic, Comparison and Logical Operators.

### ⭐⭐ 32. What are Arithmetic Operators?

Arithmetic operators perform mathematical calculations.

**Operators:** +, -, *, /, %.

**Example:**
```sql
SELECT 10 + 5;
```

### ⭐⭐ 33. What are Comparison Operators?

Comparison operators compare two values.

**Operators:** =, !=, <>, >, <, >=, <=.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE MARKS >= 60;
```

### ⭐⭐ 34. What are Logical Operators?

Logical operators combine or reverse conditions.

**Operators:**
- AND – All conditions must be true.
- OR – At least one condition must be true.
- NOT – Reverses a condition.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE AGE > 18 AND MARKS > 60;
```

### ⭐⭐⭐ 35. What is BETWEEN?

BETWEEN checks whether a value lies within an inclusive range.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE MARKS BETWEEN 60 AND 90;
```

### ⭐⭐⭐ 36. What is IN?

IN checks whether a value matches any value in a given list.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE CITY IN ('Delhi', 'Ranchi');
```

### ⭐⭐⭐ 37. What is LIKE?

LIKE is used for pattern matching in SQL.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE NAME LIKE 'P%';
```

### ⭐⭐⭐ 38. What is IS NULL?

IS NULL checks for missing or NULL values.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE AGE IS NULL;
```

### ⭐⭐ 39. What are Wildcards?

Wildcards are used for pattern matching.

- % represents zero or more characters.
- _ represents exactly one character.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE NAME LIKE 'P%';
```

### ⭐⭐⭐ 40. What is the difference between IN and BETWEEN?

- IN checks values against a given list.
- BETWEEN checks values within an inclusive range.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE CITY IN ('Delhi', 'Ranchi');

SELECT * FROM STUDENT
WHERE MARKS BETWEEN 60 AND 90;
```

---

# 5. SQL Functions

### ⭐⭐⭐ 41. What are SQL Functions?

SQL Functions perform operations on data and return results.

### ⭐⭐⭐ 42. What are Aggregate Functions?

Aggregate functions perform calculations on multiple rows and return a single result per group.

**Functions:** COUNT(), SUM(), AVG(), MIN(), MAX().

### ⭐⭐⭐ 43. Explain COUNT().

COUNT() counts rows or non-NULL values.

**Example:**
```sql
SELECT COUNT(*) FROM STUDENT;
```

### ⭐⭐⭐ 44. Explain SUM().

SUM() calculates the total of numeric values.

**Example:**
```sql
SELECT SUM(SALARY)
FROM EMPLOYEE;
```

### ⭐⭐⭐ 45. Explain AVG().

AVG() calculates the average of numeric values.

**Example:**
```sql
SELECT AVG(SALARY)
FROM EMPLOYEE;
```

### ⭐⭐⭐ 46. Explain MIN().

MIN() returns the smallest value.

**Example:**
```sql
SELECT MIN(SALARY)
FROM EMPLOYEE;
```

### ⭐⭐⭐ 47. Explain MAX().

MAX() returns the largest value.

**Example:**
```sql
SELECT MAX(SALARY)
FROM EMPLOYEE;
```

### ⭐⭐ 48. What are String Functions in SQL?

String functions are used to manipulate text values.

| Function | Purpose |
|---|---|
| UPPER() | Converts text to uppercase. |
| LOWER() | Converts text to lowercase. |
| LENGTH() | Returns string length in bytes in MySQL. |
| CONCAT() | Combines strings. |
| SUBSTRING() | Extracts part of a string. |
| TRIM() | Removes leading and trailing spaces. |

### ⭐⭐ 49. Explain UPPER() and LOWER().

- UPPER() converts text to uppercase.
- LOWER() converts text to lowercase.

**Example:**
```sql
SELECT UPPER('payal');
SELECT LOWER('PAYAL');
```

### ⭐⭐ 50. Explain LENGTH().

LENGTH() returns the length of a string in bytes in MySQL.

**Example:**
```sql
SELECT LENGTH('Payal');
```

### ⭐⭐ 51. Explain CONCAT().

CONCAT() combines two or more strings.

**Example:**
```sql
SELECT CONCAT('Payal', ' Kumari');
```

### ⭐⭐ 52. Explain SUBSTRING().

SUBSTRING() extracts a part of a string.

**Example:**
```sql
SELECT SUBSTRING('PAYAL', 1, 3);
```

**Output:** PAY

### ⭐⭐ 53. What are Date Functions?

Date functions are used to work with date and time values.

| Function | Purpose |
|---|---|
| CURDATE() | Returns current date. |
| NOW() | Returns current date and time. |
| YEAR() | Extracts year. |
| MONTH() | Extracts month. |
| DAY() | Extracts day. |
| DATEDIFF() | Calculates difference between dates. |

### ⭐⭐⭐ 54. What is the difference between COUNT(*) and COUNT(column)?

- COUNT(*): Counts all rows.
- COUNT(column): Counts only non-NULL values.

---

# 6. SQL Joins

### ⭐⭐⭐ 55. What is a JOIN in SQL?

JOIN combines records from two or more tables using related columns.

### ⭐⭐⭐ 56. What are the types of JOINs?

1. INNER JOIN
2. LEFT JOIN
3. RIGHT JOIN
4. FULL OUTER JOIN
5. CROSS JOIN
6. SELF JOIN

### ⭐⭐⭐ 57. What is INNER JOIN?

INNER JOIN returns only matching records from both tables.

**Example:**
```sql
SELECT E.NAME, D.DEPT_NAME
FROM EMPLOYEE E
INNER JOIN DEPARTMENT D
ON E.DEPT_ID = D.DEPT_ID;
```

### ⭐⭐⭐ 58. What is LEFT JOIN?

LEFT JOIN returns all records from the left table and matching records from the right table.

**Example:**
```sql
SELECT E.NAME, D.DEPT_NAME
FROM EMPLOYEE E
LEFT JOIN DEPARTMENT D
ON E.DEPT_ID = D.DEPT_ID;
```

### ⭐⭐ 59. What is RIGHT JOIN?

RIGHT JOIN returns all records from the right table and matching records from the left table.

**Example:**
```sql
SELECT E.NAME, D.DEPT_NAME
FROM EMPLOYEE E
RIGHT JOIN DEPARTMENT D
ON E.DEPT_ID = D.DEPT_ID;
```

### ⭐⭐ 60. What is FULL OUTER JOIN?

FULL OUTER JOIN returns matching and non-matching records from both tables.

**Note:** MySQL does not directly support FULL OUTER JOIN. It can be simulated using LEFT JOIN, RIGHT JOIN and UNION.

### ⭐⭐ 61. What is CROSS JOIN?

CROSS JOIN returns the Cartesian product of two tables.

**Example:**
```sql
SELECT *
FROM STUDENT
CROSS JOIN COURSE;
```

### ⭐⭐ 62. What is SELF JOIN?

SELF JOIN joins a table with itself.

**Example:**
```sql
SELECT E.NAME AS EMPLOYEE,
       M.NAME AS MANAGER
FROM EMPLOYEE E
JOIN EMPLOYEE M
ON E.MANAGER_ID = M.ID;
```

### ⭐⭐⭐ 63. What is the difference between INNER JOIN and LEFT JOIN?

| INNER JOIN | LEFT JOIN |
|---|---|
| Returns matching records only. | Returns all left-table records. |
| Excludes unmatched records. | Includes unmatched left records. |

---

# 7. Subqueries and Set Operations

### ⭐⭐⭐ 64. What is a Subquery?

A Subquery is a query written inside another SQL query.

**Example:**
```sql
SELECT *
FROM EMPLOYEE
WHERE SALARY > (
    SELECT AVG(SALARY)
    FROM EMPLOYEE
);
```

### ⭐⭐ 65. What are the types of Subqueries?

1. Single-row Subquery
2. Multiple-row Subquery
3. Multiple-column Subquery
4. Correlated Subquery

### ⭐⭐ 66. What is a Nested Subquery?

A Nested Subquery is a query written inside another query.

### ⭐⭐ 67. What is a Correlated Subquery?

A Correlated Subquery depends on the outer query and is logically evaluated for its rows.

### ⭐⭐⭐ 68. What is UNION?

UNION combines results of two SELECT statements and removes duplicate rows.

**Example:**
```sql
SELECT CITY FROM STUDENT
UNION
SELECT CITY FROM EMPLOYEE;
```

### ⭐⭐⭐ 69. What is UNION ALL?

UNION ALL combines results of two SELECT statements without removing duplicates.

**Example:**
```sql
SELECT CITY FROM STUDENT
UNION ALL
SELECT CITY FROM EMPLOYEE;
```

### ⭐⭐⭐ 70. What is the difference between UNION and UNION ALL?

| UNION | UNION ALL |
|---|---|
| Combines query results. | Combines query results. |
| Removes duplicate rows. | Retains duplicate rows. |
| Usually requires extra processing. | Usually requires less processing. |

### ⭐⭐ 71. What is EXISTS?

EXISTS checks whether a subquery returns any row.

**Example:**
```sql
SELECT * FROM DEPARTMENT D
WHERE EXISTS (
    SELECT 1 FROM EMPLOYEE E
    WHERE E.DEPT_ID = D.DEPT_ID
);
```

### ⭐⭐ 72. What is ANY?

ANY compares a value with any value returned by a subquery.

**Example:**
```sql
SELECT * FROM EMPLOYEE
WHERE SALARY > ANY (
    SELECT SALARY FROM EMPLOYEE
    WHERE DEPARTMENT = 'HR'
);
```

### ⭐⭐ 73. What is ALL?

ALL compares a value with every value returned by a subquery.

**Example:**
```sql
SELECT * FROM EMPLOYEE
WHERE SALARY > ALL (
    SELECT SALARY FROM EMPLOYEE
    WHERE DEPARTMENT = 'HR'
);
```

---

# 8. Other SQL Concepts

### ⭐⭐ 74. What is a View?

A View is a virtual table based on the result of an SQL query.

**Example:**
```sql
CREATE VIEW IT_EMPLOYEES AS
SELECT *
FROM EMPLOYEE
WHERE DEPARTMENT = 'IT';
```

### ⭐⭐ 75. What is an Index?

An Index is a database object that helps retrieve records faster.

**Example:**
```sql
CREATE INDEX IDX_NAME
ON EMPLOYEE(NAME);
```

### ⭐⭐ 76. What is a Stored Procedure?

A Stored Procedure is a group of SQL statements stored in a database and executed when called.

**Example:**
```sql
DELIMITER //

CREATE PROCEDURE GetStudents()
BEGIN
    SELECT * FROM STUDENT;
END //

DELIMITER ;

CALL GetStudents();
```

### ⭐⭐ 77. What is a Trigger?

A Trigger is a stored program that automatically executes when a specified database event occurs.

**Example:** Automatically recording changes when an employee's salary is updated.

### ⭐ 78. What is a Cursor?

A Cursor is used to process query results one row at a time in stored programs.

### ⭐⭐ 79. What is a CASE Statement?

CASE applies conditional logic in SQL.

**Example:**
```sql
SELECT NAME,
CASE
    WHEN MARKS >= 40 THEN 'Pass'
    ELSE 'Fail'
END AS RESULT
FROM STUDENT;
```

### ⭐⭐ 80. What is COALESCE()?

COALESCE() returns the first non-NULL value from a list.

**Example:**
```sql
SELECT COALESCE(PHONE, EMAIL, 'Not Available')
FROM STUDENT;
```

### ⭐ 81. What is NULLIF()?

NULLIF() returns NULL if two expressions are equal; otherwise, it returns the first expression.

**Example:**
```sql
SELECT NULLIF(10, 10);
```

**Output:** NULL

### ⭐⭐ 82. What is the difference between CHAR and VARCHAR?

| CHAR | VARCHAR |
|---|---|
| Fixed-length string. | Variable-length string. |
| Uses fixed storage length. | Uses storage based on actual data length, plus overhead. |

### ⭐⭐ 83. What is AUTO_INCREMENT?

AUTO_INCREMENT automatically generates sequential numeric values for a column in MySQL.

**Example:**
```sql
CREATE TABLE STUDENT (
    ID INT AUTO_INCREMENT PRIMARY KEY,
    NAME VARCHAR(50)
);
```

### ⭐⭐ 84. What is an Alias?

An Alias gives a temporary name to a column or table.

**Example:**
```sql
SELECT NAME AS STUDENT_NAME
FROM STUDENT;
```

### ⭐⭐ 85. What is a Temporary Table?

A Temporary Table stores temporary data and is automatically removed when the database session ends.

**Example:**
```sql
CREATE TEMPORARY TABLE TEMP_STUDENT (
    ID INT,
    NAME VARCHAR(50)
);
```

---

# 9. Practical SQL Viva

Assume the following EMPLOYEE table:

| ID | NAME | SALARY | DEPARTMENT |
|---|---|---:|---|
| 1 | Rahul | 30000 | IT |
| 2 | Payal | 40000 | HR |
| 3 | Aman | 50000 | IT |
| 4 | Priya | 60000 | HR |
| 5 | Ravi | 40000 | IT |

### ⭐⭐⭐ 86. How do you create a database?

```sql
CREATE DATABASE COLLEGE;
```

### ⭐⭐⭐ 87. How do you select a database?

```sql
USE COLLEGE;
```

### ⭐⭐⭐ 88. How do you create a table?

```sql
CREATE TABLE STUDENT (
    ID INT,
    NAME VARCHAR(50),
    AGE INT
);
```

### ⭐⭐⭐ 89. How do you insert multiple records?

```sql
INSERT INTO STUDENT VALUES
(1, 'Payal', 21),
(2, 'Rahul', 22);
```

### ⭐⭐⭐ 90. How do you retrieve all records?

```sql
SELECT * FROM STUDENT;
```

### ⭐⭐⭐ 91. How do you retrieve specific columns?

```sql
SELECT NAME, AGE
FROM STUDENT;
```

### ⭐⭐⭐ 92. How do you update records?

```sql
UPDATE STUDENT
SET AGE = 22
WHERE ID = 1;
```

### ⭐⭐⭐ 93. How do you delete records?

```sql
DELETE FROM STUDENT
WHERE ID = 1;
```

### ⭐⭐⭐ 94. How do you add a new column?

```sql
ALTER TABLE STUDENT
ADD EMAIL VARCHAR(100);
```

### ⭐⭐ 95. How do you modify a column?

```sql
ALTER TABLE STUDENT
MODIFY NAME VARCHAR(100);
```

### ⭐⭐ 96. How do you rename a table?

```sql
RENAME TABLE STUDENT TO STUDENT_DETAILS;
```

### ⭐⭐⭐ 97. How do you find duplicate records?

```sql
SELECT NAME, COUNT(*)
FROM EMPLOYEE
GROUP BY NAME
HAVING COUNT(*) > 1;
```

### ⭐⭐⭐ 98. How do you find the second-highest salary?

```sql
SELECT MAX(SALARY)
FROM EMPLOYEE
WHERE SALARY < (
    SELECT MAX(SALARY)
    FROM EMPLOYEE
);
```

### ⭐⭐⭐ 99. How do you find the highest salary?

```sql
SELECT MAX(SALARY)
FROM EMPLOYEE;
```

### ⭐⭐⭐ 100. How do you find department-wise total salary?

```sql
SELECT DEPARTMENT, SUM(SALARY)
FROM EMPLOYEE
GROUP BY DEPARTMENT;
```

---

# 🎯 Final SQL Interview Preparation Strategy

| Priority | Topics | Preparation |
|---|---|---|
| ⭐⭐⭐ Priority 1 | SQL Fundamentals, Commands, WHERE, HAVING, Functions | Prepare thoroughly. |
| ⭐⭐⭐ Priority 1 | JOINs, Subqueries, GROUP BY, UNION | Understand with examples. |
| ⭐⭐⭐ Priority 1 | Second-Highest Salary, Aggregate Queries, Filtering | Practise independently. |
| ⭐⭐ Priority 2 | String Functions, Date Functions, NULL Handling | Understand important functions. |
| ⭐⭐ Priority 2 | Index, View, Stored Procedure, Trigger | Learn definitions and examples. |
| ⭐⭐ Priority 2 | Operators, Set Operations, Other SQL Concepts | Understand with examples. |

## Important Practical Practice

1. Practise CREATE, INSERT, UPDATE and DELETE.
2. Understand SELECT with WHERE conditions.
3. Practise ORDER BY, GROUP BY and HAVING.
4. Practise Aggregate Functions.
5. Write INNER JOIN and LEFT JOIN queries.
6. Practise Subqueries.
7. Solve Second-Highest Salary questions.
8. Find Duplicate Records.
9. Calculate Department-wise Salary.
10. Practise queries independently in MySQL Workbench.

**Target Companies:** TCS | Wipro | Infosys | Accenture | Cognizant | Deloitte | Capgemini

**Goal:** Understand SQL concepts, explain them confidently and write SQL queries independently.
