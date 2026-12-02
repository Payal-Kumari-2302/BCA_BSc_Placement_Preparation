# 💻 SQL Interview Questions & Answers

**Target Companies:** TCS | Wipro | Infosys | Accenture | Cognizant | Deloitte | Capgemini

**Level:** Beginner to Intermediate  
**Database:** SQL  
**Target:** BCA Students & Freshers

⭐ Priority 1 – Must Prepare
⭐⭐ Priority 2 – Important

This README covers important SQL interview questions with short definitions, simple explanations and practical examples.

---

# PART 1 – SQL Fundamentals

### ⭐ 1. What is SQL?
**Definition:** SQL (Structured Query Language) is used to store, retrieve and manipulate data in relational databases.

**Example:**
```sql
SELECT * FROM STUDENT;
```

### ⭐ 2. What is the difference between SQL and MySQL?

| SQL | MySQL |
|---|---|
| SQL is a query language. | MySQL is a relational database management system. |
| Used to communicate with databases. | Used to store and manage data. |

### ⭐ 3. What are the different types of SQL commands?

**Definition:** SQL commands are divided into five main categories.

| Type | Purpose | Commands |
|---|---|---|
| DDL | Defines database structure | CREATE, ALTER, DROP, TRUNCATE |
| DML | Modifies data | INSERT, UPDATE, DELETE |
| DQL | Retrieves data | SELECT |
| DCL | Controls permissions | GRANT, REVOKE |
| TCL | Manages transactions | COMMIT, ROLLBACK, SAVEPOINT |

### ⭐ 4. What is a Table, Row and Column?

- **Table:** Collection of related data.
- **Row:** A single record.
- **Column:** A specific attribute of data.

**Example:** STUDENT table contains student records with ID, NAME and AGE columns.

### ⭐ 5. What is NULL in SQL?
**Definition:** NULL represents a missing or unknown value in a database.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE AGE IS NULL;
```

### ⭐⭐ 6. Difference between CHAR and VARCHAR?

| CHAR | VARCHAR |
|---|---|
| Fixed-length string. | Variable-length string. |
| Uses fixed storage length. | Uses storage based on actual data length, plus overhead. |

---

# PART 2 – SQL Commands

### ⭐ 7. Difference between DELETE, DROP and TRUNCATE?

| DELETE | DROP | TRUNCATE |
|---|---|---|
| Deletes rows. | Removes the entire table. | Removes all rows. |
| Supports WHERE. | No WHERE. | No WHERE. |
| Table remains. | Table is removed. | Table remains. |

### ⭐ 8. Difference between INSERT and UPDATE?

- **INSERT:** Adds new records.
- **UPDATE:** Modifies existing records.

**Example:**
```sql
INSERT INTO STUDENT VALUES(1, 'Payal');

UPDATE STUDENT
SET NAME = 'Priya'
WHERE ID = 1;
```

### ⭐ 9. Difference between WHERE and HAVING?

| WHERE | HAVING |
|---|---|
| Filters individual rows. | Filters grouped results. |
| Applied before GROUP BY. | Applied after GROUP BY. |
| Cannot directly use aggregate conditions. | Can use aggregate functions. |

### ⭐ 10. Difference between ORDER BY and GROUP BY?

- **ORDER BY:** Sorts records.
- **GROUP BY:** Groups records with common values.

**Example:**
```sql
SELECT * FROM STUDENT
ORDER BY MARKS DESC;

SELECT DEPARTMENT, COUNT(*)
FROM EMPLOYEE
GROUP BY DEPARTMENT;
```

### ⭐⭐ 11. Difference between DISTINCT and UNIQUE?

- **DISTINCT:** Removes duplicate values from query results.
- **UNIQUE:** A constraint that prevents duplicate values.

**Example:**
```sql
SELECT DISTINCT CITY FROM STUDENT;
```

### ⭐⭐ 12. Difference between COMMIT and ROLLBACK?

- **COMMIT:** Saves transaction changes.
- **ROLLBACK:** Undoes uncommitted transaction changes.

### ⭐⭐ 13. Difference between ALTER and UPDATE?

- **ALTER:** Changes table structure.
- **UPDATE:** Changes existing records.

---

# PART 3 – SQL Operators and Functions

### ⭐ 14. Difference between IN and BETWEEN?

- **IN:** Checks values against a given list.
- **BETWEEN:** Checks values within an inclusive range.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE CITY IN ('Delhi', 'Ranchi');

SELECT * FROM STUDENT
WHERE MARKS BETWEEN 60 AND 90;
```

### ⭐ 15. What is the LIKE Operator?

**Definition:** LIKE is used for pattern matching in SQL.

- `%` represents zero or more characters.
- `_` represents exactly one character.

**Example:**
```sql
SELECT * FROM STUDENT
WHERE NAME LIKE 'P%';
```

### ⭐ 16. Difference between AND, OR and NOT?

- **AND:** All conditions must be true.
- **OR:** At least one condition must be true.
- **NOT:** Reverses a condition.

### ⭐ 17. What are Aggregate Functions?

**Definition:** Aggregate functions perform calculations on multiple rows and return a single result per group.

**Functions:** COUNT(), SUM(), AVG(), MIN(), MAX().

### ⭐ 18. Explain COUNT(), SUM(), AVG(), MIN() and MAX().

| Function | Purpose |
|---|---|
| COUNT() | Counts rows or non-NULL values. |
| SUM() | Calculates total. |
| AVG() | Calculates average. |
| MIN() | Returns minimum value. |
| MAX() | Returns maximum value. |

### ⭐ 19. Difference between COUNT(*) and COUNT(column_name)?

- **COUNT(*):** Counts all rows.
- **COUNT(column):** Counts only non-NULL values.

### ⭐⭐ 20. What are String Functions in SQL?

**Definition:** String functions are used to manipulate text values.

| Function | Purpose |
|---|---|
| UPPER() | Converts text to uppercase. |
| LOWER() | Converts text to lowercase. |
| LENGTH() | Returns string length in bytes in MySQL. |
| CONCAT() | Combines strings. |
| SUBSTRING() | Extracts part of a string. |
| TRIM() | Removes leading and trailing spaces. |

### ⭐⭐ 21. What are Date Functions in SQL?

**Definition:** Date functions are used to work with date and time values.

| Function | Purpose |
|---|---|
| CURDATE() | Returns current date. |
| NOW() | Returns current date and time. |
| YEAR() | Extracts year. |
| MONTH() | Extracts month. |
| DAY() | Extracts day. |
| DATEDIFF() | Calculates difference between dates. |

### ⭐⭐ 22. How do you handle NULL values using IFNULL() and COALESCE()?

- **IFNULL():** Returns an alternative value if the expression is NULL.
- **COALESCE():** Returns the first non-NULL value from a list.

**Example:**
```sql
SELECT IFNULL(SALARY, 0)
FROM EMPLOYEE;

SELECT COALESCE(PHONE, EMAIL, 'Not Available')
FROM STUDENT;
```

---

# PART 4 – SQL Joins

### ⭐ 23. What is a JOIN in SQL?

**Definition:** JOIN combines records from two or more tables using related columns.

### ⭐ 24. What is INNER JOIN?

**Definition:** Returns only matching records from both tables.

**Example:**
```sql
SELECT E.NAME, D.DEPT_NAME
FROM EMPLOYEE E
INNER JOIN DEPARTMENT D
ON E.DEPT_ID = D.DEPT_ID;
```

### ⭐ 25. What is LEFT JOIN?

**Definition:** Returns all records from the left table and matching records from the right table.

### ⭐ 26. What is RIGHT JOIN?

**Definition:** Returns all records from the right table and matching records from the left table.

### ⭐⭐ 27. What is FULL OUTER JOIN?

**Definition:** Returns matching and non-matching records from both tables.

**Note:** MySQL does not directly support FULL OUTER JOIN. It can be simulated using LEFT JOIN, RIGHT JOIN and UNION.

### ⭐⭐ 28. What is SELF JOIN?

**Definition:** SELF JOIN joins a table with itself.

**Example:**
```sql
SELECT E.NAME AS EMPLOYEE,
       M.NAME AS MANAGER
FROM EMPLOYEE E
JOIN EMPLOYEE M
ON E.MANAGER_ID = M.ID;
```

### ⭐ 29. Difference between INNER JOIN and LEFT JOIN?

| INNER JOIN | LEFT JOIN |
|---|---|
| Returns matching records only. | Returns all left-table records. |
| Excludes unmatched records. | Includes unmatched left records. |

### ⭐⭐ 30. Difference between LEFT JOIN and RIGHT JOIN?

| LEFT JOIN | RIGHT JOIN |
|---|---|
| Returns all left-table records. | Returns all right-table records. |
| Unmatched right values become NULL. | Unmatched left values become NULL. |

---

# PART 5 – Subqueries and Grouping

### ⭐ 31. What is a Subquery?

**Definition:** A Subquery is a query written inside another SQL query.

**Example:**
```sql
SELECT *
FROM EMPLOYEE
WHERE SALARY > (
    SELECT AVG(SALARY)
    FROM EMPLOYEE
);
```

### ⭐⭐ 32. Difference between JOIN and Subquery?

| JOIN | Subquery |
|---|---|
| Combines data from multiple tables. | Uses a query inside another query. |
| Retrieves related columns. | Useful for filtering and calculations. |

### ⭐⭐ 33. What is a Correlated Subquery?

**Definition:** A Correlated Subquery depends on the outer query and is logically evaluated for its rows.

### ⭐ 34. Difference between WHERE and HAVING with GROUP BY?

- **WHERE:** Filters rows before grouping.
- **HAVING:** Filters groups after grouping.

### ⭐ 35. Difference between UNION and UNION ALL?

| UNION | UNION ALL |
|---|---|
| Combines query results. | Combines query results. |
| Removes duplicate rows. | Retains duplicate rows. |
| Usually requires extra processing. | Usually requires less processing. |

### ⭐⭐ 36. Difference between IN and EXISTS?

| IN | EXISTS |
|---|---|
| Checks whether a value matches a list or subquery result. | Checks whether a subquery returns any row. |
| Value comparison. | Existence check. |

---

# PART 6 – Practical SQL Queries

Assume the following EMPLOYEE table:

| ID | NAME | SALARY | DEPARTMENT |
|---|---|---:|---|
| 1 | Rahul | 30000 | IT |
| 2 | Payal | 40000 | HR |
| 3 | Aman | 50000 | IT |
| 4 | Priya | 60000 | HR |
| 5 | Ravi | 40000 | IT |

### ⭐ 37. Find the Second-Highest Salary.

```sql
SELECT MAX(SALARY)
FROM EMPLOYEE
WHERE SALARY < (
    SELECT MAX(SALARY)
    FROM EMPLOYEE
);
```

### ⭐ 38. Find the Highest Salary in Each Department.

```sql
SELECT DEPARTMENT, MAX(SALARY)
FROM EMPLOYEE
GROUP BY DEPARTMENT;
```

### ⭐ 39. Find Duplicate Records in a Table.

```sql
SELECT NAME, COUNT(*)
FROM EMPLOYEE
GROUP BY NAME
HAVING COUNT(*) > 1;
```

### ⭐⭐ 40. Find Employees Whose Salary Is NULL.

```sql
SELECT *
FROM EMPLOYEE
WHERE SALARY IS NULL;
```

### ⭐ 41. Display the Top 5 Highest-Paid Employees.

```sql
SELECT *
FROM EMPLOYEE
ORDER BY SALARY DESC
LIMIT 5;
```

### ⭐ 42. Find Employees Earning More Than Average Salary.

```sql
SELECT *
FROM EMPLOYEE
WHERE SALARY > (
    SELECT AVG(SALARY)
    FROM EMPLOYEE
);
```

### ⭐⭐ 43. Find the Nth Highest Salary.

```sql
SELECT DISTINCT SALARY
FROM EMPLOYEE
ORDER BY SALARY DESC
LIMIT 1 OFFSET 2;
```

*This example finds the third-highest distinct salary.*

---

# PART 7 – Advanced SQL Concepts

### ⭐⭐ 44. What is an Index in SQL?

**Definition:** An Index is a database object that helps retrieve records faster.

**Example:**
```sql
CREATE INDEX idx_name
ON EMPLOYEE(NAME);
```

### ⭐⭐ 45. What is a View in SQL?

**Definition:** A View is a virtual table based on the result of an SQL query.

**Example:**
```sql
CREATE VIEW IT_EMPLOYEES AS
SELECT *
FROM EMPLOYEE
WHERE DEPARTMENT = 'IT';
```

### ⭐⭐ 46. Difference between View and Table?

| View | Table |
|---|---|
| Virtual table based on a query. | Stores actual records. |
| Usually does not store result data itself. | Stores data physically. |

### ⭐⭐ 47. What is a Stored Procedure?

**Definition:** A Stored Procedure is a group of SQL statements stored in a database and executed when called.

### ⭐⭐ 48. Difference between Stored Procedure and Function?

| Stored Procedure | Function |
|---|---|
| Performs a set of operations. | Computes and returns a value. |
| Called using CALL in MySQL. | Can be used in SQL expressions when permitted. |

### ⭐⭐ 49. What is a Trigger in SQL?

**Definition:** A Trigger is a stored program that automatically executes when a specified database event occurs.

**Example:** Automatically recording changes when an employee's salary is updated.

### ⭐⭐ 50. What are RANK(), DENSE_RANK() and ROW_NUMBER()?

**Definition:** These are window functions used to assign rankings or sequential numbers to rows.

| Function | Purpose |
|---|---|
| RANK() | Assigns the same rank to ties and skips subsequent ranks. |
| DENSE_RANK() | Assigns the same rank to ties without skipping ranks. |
| ROW_NUMBER() | Assigns a unique sequential number to each row. |

**Example:**
```sql
SELECT NAME, SALARY,
RANK() OVER (ORDER BY SALARY DESC) AS RANK_NO
FROM EMPLOYEE;
```

---

# 🎯 Final SQL Interview Preparation Strategy

| Priority | Topics | Preparation |
|---|---|---|
| ⭐ Priority 1 | SQL Fundamentals, Commands, WHERE, HAVING, Functions | Prepare thoroughly. |
| ⭐ Priority 1 | JOINs, Subqueries, GROUP BY, UNION | Understand with examples. |
| ⭐ Priority 1 | Second-Highest Salary, Aggregate Queries, Filtering | Practise independently. |
| ⭐⭐ Priority 2 | String Functions, Date Functions, NULL Handling | Understand important functions. |
| ⭐⭐ Priority 2 | Index, View, Stored Procedure, Trigger | Learn definitions and examples. |
| ⭐⭐ Priority 2 | Window Functions, Correlated Subqueries | Practise basic queries. |

## Important Practice

- Practise queries in MySQL Workbench.
- Understand the difference between SQL commands.
- Write JOIN queries independently.
- Practise aggregate functions and subqueries.
- Solve second-highest and Nth-highest salary questions.
- Understand each query instead of memorizing it.

**Target Companies:** TCS | Wipro | Infosys | Accenture | Cognizant | Deloitte | Capgemini

**Goal:** Understand SQL concepts, explain them confidently and write queries independently.
