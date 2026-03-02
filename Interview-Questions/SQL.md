# 1. Example of Ralational & Non-Relational Database
>> `MySQL, PostgreSQL, SQLite, Oracle`
>> `MongoDB, Cassandra, Redis, Firebase, DynamoDB`

# 2. What is Schema in Database?
>>`A schema is the structure or blueprint of a database. It describes how data is organized, what tables exist, what fields they contain, and how they relate to each other.`

# 3. Create Database, Use, Drop and Show Database
```sql
CREATE DATABASE CompanyDB;  [OR]  CREATE DATABASE IF NOT EXISTS CompanyDB;
USE CompanyDB;
DROP DATABASE CompanyDB;    [OR]  DROP DATABASE IF EXISTS CompanyDB;
SHOW DATABASES; -- Lists all databases on the server
```
# 3a. DROP,Show Table
```sql
DROP TABLE Employees;    [OR]  DROP TABLE IF EXISTS Employees;
SHOW TABLES; -- Lists all tables in the current database
```

# 4. Create Table with Constraints
```sql
CREATE TABLE Employees (                            |    Create Employees Table (
    EmployeeID INT AUTO_INCREMENT PRIMARY KEY,      |         column_name1 data_type constraints,
    FirstName VARCHAR(50) NOT NULL,                 |         column_name2 data_type constraints,
    LastName VARCHAR(50) NOT NULL,                  |         column_name3 data_type constraints,
    Email VARCHAR(100) UNIQUE,                      |
    Age INT CHECK (Age >= 18),                      |     
    HireDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP    |    );
    CustomerID INT,

    FOREIGN KEY (CustomerID) REFERENCES Customers(id),  -- foreign key constraint (id-> Primary key of Customers table, CustomerID-> Foreign key in Employees table, Customers table should exist before Employees table)
    ON UPDATE CASCADE,                                 -- cascade update
    ON DELETE CASCADE,   [OR]  ON DELETE SET NULL                           -- on delete cascade

    UNIQUE (FirstName, LastName)               -- this makes the combination unique, means both first name and last name together should be unique
    CONSTRAINT chk_age CHECK (Age >= 18 AND City="Delhi")          -- named constraint (it helps in identifying constraints easily)
);
```

# 4a. Insert into Table
```sql
-- Single Row Insert
INSERT INTO Employees (EmployeeID, FirstName, LastName, Email)      [OR]       INSERT INTO Employees 
VALUES (1, 'John', 'Doe', 'john.doe@example.com');                             VALUES (1, 'John', 'Doe', 'john.doe@example.com',DEFAULT);

INSERT INTO Employees (EmployeeID, FirstName, LastName, Email) -- Multiple Row Insert
VALUES 
(2, 'Jane', 'Smith', 'jane.smith@example.com'),
(3, 'Rock', 'Witch', 'rock.witch@example.com'),
(4, 'Gama', 'Socks', 'gama.socks@example.com');
```

# 5. SQL Data Types
>>                                                                       Used Data Types in SQL:
[1. Numeric Data Types:          `INT, FLOAT, DOUBLE, DECIMAL`          INT, FLOAT, DOUBLE, DECIMAL(n,m)
[2. String Data Types:           `CHAR, VARCHAR, TEXT`                  CHAR(n), VARCHAR(n), TEXT
[3. Date and Time Data Types:    `DATE, DATETIME, TIMESTAMP`            DATE, DATETIME, TIMESTAMP
[4. Boolean Data Type:           `BOOLEAN`                              BOOLEAN
[5. Binary Data Types:           `BLOB, BINARY`                         BLOB, BINARY(n)  

# 6. Signed vs Unsigned Integer
>> `Signed integers can represent both positive and negative values`  (0 )
>> `Unsigned integers can only represent non-negative values (zero and positive values).`
```sql
CREATE TABLE Users (
    UserID INT UNSIGNED PRIMARY KEY,
    Age INT UNSIGNED,
    WalletBalance INT SIGNED
);
```
# 7. Types of SQL Commands
>> DDL (Data Definition Language): `CREATE, ALTER, DROP, TRUNCATE`
>> DML (Data Manipulation Language): `INSERT, UPDATE, DELETE `
>> DQL (Data Query Language): `SELECT`
>> DCL (Data Control Language): `GRANT, REVOKE` (permissions to users)
>> TCL (Transaction Control Language): `COMMIT, ROLLBACK, SAVEPOINT`

# 8. Difference between Primary Key, Foreign Key and Unique Key
>>
| Feature                 | Primary Key  | Unique Key             | Foreign Key             |
| ----------------------- | ------------ | ---------------------- | ----------------------- |
| Uniqueness              | Yes          | Yes                    | No (duplicates allowed) |
| NULL allowed            | ❌ No        | ✅ Yes                | ✅ Yes                  |
| Purpose                 | Identify row | Avoid duplicate values | Link tables             |
| No. per table           | 1            | Many                   | Many                    |
| Points to another table | No           | No                     | Yes                     |

# 9. Types of Constraints?
>> `Constraints are rules applied on data columns to ensure data integrity and consistency within a database table.`
| Constraint      | Description                                      |
| --------------- | ------------------------------------------------ |
| PRIMARY KEY     | Uniquely identifies each record in a table       |
| FOREIGN KEY     | Ensures referential integrity between tables     |
| UNIQUE          | Ensures all values in a column are unique        |
| NOT NULL        | Ensures a column cannot have NULL values         |
| CHECK           | Ensures values in a column meet a specific condition |
| DEFAULT         | Sets a default value for a column if none is provided |

# 10. Different Select Statements
```sql
-- Select all columns from a table
SELECT * FROM Employees;    
-- Select specific columns from a table
SELECT FirstName, LastName, Email FROM Employees;
-- Select with DISTINCT keyword
SELECT DISTINCT Department FROM Employees;
-- Select with WHERE clause
SELECT * FROM Employees WHERE Age >=  30;
-- Select with ORDER BY clause
SELECT * FROM Employees ORDER BY LastName ASC;
-- Select with GROUP BY clause
SELECT Department, COUNT(*) AS EmployeeCount FROM Employees GROUP BY Department;
-- Select with JOIN clause
SELECT Employees.FirstName, Employees.LastName, Departments.DepartmentName
FROM Employees
JOIN Departments ON Employees.DepartmentID = Departments.DepartmentID;
```

# 11. Clauses in SQL
>>`SQL clauses are keywords used in a query to tell the database what to do. (like filtering, sorting, grouping, etc.)`
| Clause       | Purpose                                                 |
| ------------ | ----------------------                                  |
| **SELECT**   | Choose which columns you want to display.               |
| **FROM**     | Choose the table to get data from.                      |
| **WHERE**    | Filter rows based on a condition.                       |
| **GROUP BY** | Group rows that have the same value.                    |
| **HAVING**   | Filter groups (used after GROUP BY).                    |
| **ORDER BY** | Sort the result (ascending or descending).              |
| **LIMIT**    | Restrict how many rows you get.                         |
| **JOIN**     | Combine data from two or more tables                    |
| **OFFSET**   | Skip a number of rows before starting to return rows.   |

<!-- ------------------------------------------------------------------------------------------------------------ -->
<!-- ------------------------------------------------------------------------------------------------------------ -->

# 12. Operators in SQL
>>`SQL operators are special symbols or keywords used to perform operations on data in SQL queries.`
| Operator Type        | Operators                                      | Description                                         |
| -------------------- | ---------------------------------------------- | --------------------------------------------------- |
| Arithmetic Operators | `+, -, *, /, %`                                | Perform mathematical calculations.                  |
| Comparison Operators | `=, !=, <, >, <=, >=`                          | Compare values to filter or evaluate conditions.    |
| Logical Operators    | `AND, OR, NOT, IN, BETWEEN, ALL, LIKE, ANY`    | Combine multiple conditions in WHERE clauses.       |
| Bitwise Operators    | `&,|, ^, ~, <<, >>`                            | Perform bit-level operations on integer values.     |
<!-- EXAMPLE -->
```sql
SELECT * FROM Student WHERE marks+10 >100;  --(arithmetic operator +)
SELECT * FROM Student WHERE marks BETWEEN 50 AND 80;  --(marks is between 50 and 80)
SELECT * FROM Student WHERE marks NOT IN(12,82); ---(marks is not 12 and 82)
SELECT * FROM Student WHERE name IN ('Rishi','Rashu'); ---(name is either Rishi or Rashu)
SELECT * FROM Student WHERE name LIKE 'R%'; --(name starts with R)

---AND
SELECT * FROM Student WHERE marks>100 AND city="Delhi";
---OR
SELECT * FROM Student WHERE marks>100 OR city="Delhi";
---NOT
SELECT * FROM Student WHERE NOT city="Delhi";
--BETWEEN
SELECT * FROM Student WHERE marks BETWEEN 50 AND 80;
--IN
SELECT * FROM Student WHERE marks IN (12,82,45);
-- NOT IN
SELECT * FROM Student WHERE marks NOT IN(12,82);
-- LIKE
SELECT * FROM Student WHERE name LIKE 'R%'; --(name starts with R)
-- LIMIT --(first 5 records)
SELECT * FROM Student LIMIT 5;       [OR]     SELECT * FROM Student WHERE marks > 30 LIMIT 3; 
-- ORDER BY --(sorting)
SELECT name,marks FROM Student ORDER BY marks ASC; ---(ascending order)
SELECT name,marks FROM Student ORDER BY marks DESC LIMIT 3; ---(top 3 marks)

```

# 13. Aggregate Functions in SQL
>>`Aggregate functions perform calculations on multiple rows of a table and return a single value.`
| Function     | Description                                       | Example Usage                                  |
| ------------ | ------------------------------------------------  | ---------------------------------------------  |
| COUNT()      | Counts the number of rows.                        | `SELECT COUNT(*) FROM Employees;`              | 
| SUM()        | Calculates the total sum of a numeric column.     | `SELECT SUM (Salary) FROM Employees;`          |
| AVG()        | Calculates the average value of a numeric column. | `SELECT AVG (Salary) FROM Employees;`          |
| MIN()        | Finds the minimum value in a column.              | `SELECT MIN (Salary) FROM Employees;`          |
| MAX()        | Finds the maximum value in a column.              | `SELECT MAX (Salary) FROM Employees;`          |

```sql
SELECT COUNT(city),city FROM Student GROUP BY city; --(count of students in each city)
SELECT AVG(marks) ,city FROM Student GROUP BY city; --(average marks of students in each city)
```

# 14. Define Having Clause with Example. Difference between WHERE and HAVING Clause
>> `HAVING clause is used to filter groups of rows after the GROUP BY clause has been applied`
[`The HAVING clause is used to filter records after an aggregation (like SUM, COUNT, AVG) has been performed in a GROUP BY query.`

>> `WHERE clause is used to filter individual rows before any grouping takes place.`


# 15. General SQL Query Writing Order & Execution Order
>> `General SQL Query Writing Order:`     |   `SQL Query Execution Order:`
```sql                                    |
SELECT column(s)                          |      FROM table_name
FROM table_name                           |      WHERE condition  
WHERE condition                           |      GROUP BY column(s)  --GROUP BY  column1,column2, 
GROUP BY column(s)                        |      HAVING aggregate_condition
HAVING aggregate_condition                |      SELECT column(s)    --SELECT column1,column2, 
ORDER BY column(s);                       |      ORDER BY column(s);  --ORDER BY  column1,column2, 
```

# 16. Table Related QUERIES
[1. Update Table: `Used to update existing records in a table.`
```sql
UPDATE table_name                                   |          Update Students        |    Update Students
SET column1 = value1, column2 = value2, ...         |          SET Marks = 95         |    SET Grade = "O"
WHERE condition;                                    |          WHERE Roll_No = 101;   |    WHERE Marks < 40;
```
[2. Delete from Table: `Used to delete existing records from a table.`
```sql
DELETE FROM table_name                             |       Delete from Students
WHERE condition;                                   |       WHERE Marks < 40;
```
[3. Truncate Table: `Used to delete all records from a table, but keeps the table structure intact.`
```sql
TRUNCATE TABLE table_name;
```
[4. Alter Table: `Used to modify the structure of an existing table.`
```sql
ALTER TABLE table_name
ADD column_name datatype;               -- Add a new column
ALTER TABLE table_name
DROP COLUMN column_name;                -- Remove a column
ALTER TABLE table_name
MODIFY COLUMN column_name datatype;     -- Change a column's data type
```
[5. Add Column to Table: `Used to add a new column to an existing table.`
```sql
ALTER TABLE table_name
ADD column_name datatype constraints;
```
[6. Drop Column from Table: `Used to remove a column from an existing table.`
```sql
ALTER TABLE table_name
DROP COLUMN column_name;
```
[7. Rename Table: `Used to change the name of an existing table.`
```sql
ALTER TABLE old_table_name
RENAME TO new_table_name;
--[OR]
RENAME TABLE old_table_name TO new_table_name;

```
[8. Rename Column: `Used to change the name of an existing column in a table.`
```sql
ALTER TABLE table_name
RENAME COLUMN old_column_name TO new_column_name;
```
[9. Change Column Data Type: `Used to changes the column name and/or the data type.`
```sql
ALTER TABLE table_name
CHANGE column_name new_datatype constraints; -- to change column name and datatype ( both are required)
``` 
[10. Modify data type or Constraints of Column: `Used to modify the data type/constraints of an existing column in a table.`
```sql
ALTER TABLE table_name
MODIFY COLUMN column_name new_datatype new_constraints;
```

# 17. Difference between Change and Modify in SQL
>> `CHANGE is used to rename a column and change its data type/constraints simultaneously` 
>> `MODIFY is used only to change the data type/constraints of an existing column without renaming it.`
```sql

# 18. Cascade Delete and Update in SQL
>> `Cascading in SQL is a feature used in foreign key constraints that automatically applies changes from a parent table to the related rows in a child table.`
| Action          | Description                                                                                     |
| --------------- | ----------------------------------------------------------------------------------------------- |
| Cascade Delete  | When a record in the parent table is deleted, all related records in the child table are also deleted automatically. |
| Cascade Update  | When a record in the parent table is updated, all related records in the child table are also updated automatically. |
```sql
CREATE TABLE Parent (
    id INT PRIMARY KEY,
    Name VARCHAR(50)
);
CREATE TABLE Child (
    ChildID INT PRIMARY KEY,
    ParentID INT,
    Name VARCHAR(50),
    FOREIGN KEY (ParentID) REFERENCES Parent(id)
    ON DELETE CASCADE
    ON UPDATE CASCADE
);
```
(Example :) `If a record in the Parent table with id=1 is deleted, all records in the Child table with ParentID=1 will also be deleted automatically.`
(Example :) `If the id of a record in the Parent table is updated from 1 to 2, all records in the Child table with ParentID=1 will have their ParentID updated to 2 automatically.`

# 18. SQL Joins
>> `SQL Joins are used to combine rows from two or more tables based on a related column between them.`

[1. INNER JOIN : `Returns records that have matching values in both tables.`
```sql
SELECT Column(s)                                       SELECT *
From tableA                                            FROM A 
INNER JOIN tableB                                      INNER JOIN B 
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id;
```
[2. LEFT JOIN : `Returns all records from the left table and matched records from the right table.` 
```sql
SELECT Column(s)                                       SELECT *
From tableA                                            FROM A 
LEFT JOIN tableB                                       LEFT JOIN B 
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id;
```
[3. RIGHT JOIN : `Returns all records from the right table and matched records from the left table.` 
```sql
SELECT Column(s)                                       SELECT *
From tableA                                            FROM A
RIGHT JOIN tableB                                      RIGHT JOIN B
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id;
```
[4. FULL JOIN : `Returns all records when there is a match in either table.` 
```sql
SELECT Column(s)                                       SELECT *
From tableA                                            FROM A
LEFT JOIN tableB                                       LEFT JOIN B
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id;

UNION

SELECT Column(s)                                       SELECT *
From tableA                                            FROM A
RIGHT JOIN tableB                                      RIGHT JOIN B
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id;
```

[5. RIGHT EXCLUSIVE JOIN : `Returns records from the right table that do not have matching records in the left table.` 
```sql
SELECT Column(s)                                       SELECT *
From tableA                                            FROM A
RIGHT JOIN tableB                                      RIGHT JOIN B
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id
WHERE tableA.col_name IS NULL;                         WHERE A.id IS NULL;
```

[6. LEFT EXCLUSIVE JOIN : `Returns records from the left table that do not have matching records in the right table.` 
```sql
SELECT Column(s)                                       SELECT *
From tableA                                            FROM A
LEFT JOIN tableB                                       LEFT JOIN B
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id
WHERE tableB.col_name IS NULL;                         WHERE B.a_id IS NULL;
```
[7. FULL EXCLUSIVE JOIN : `Returns records that do not have matching records in either table.` 
```sql
SELECT Column(s)                                       SELECT *
From tableA                                            FROM A
LEFT JOIN tableB                                       LEFT JOIN B
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id
WHERE tableB.col_name IS NULL;                         WHERE B.a_id IS NULL;

UNION

SELECT Column(s)                                       SELECT *
From tableA                                            FROM A
RIGHT JOIN tableB                                      RIGHT JOIN B
ON tableA.col_name = tableB.col_name                   ON A.id = B.a_id
WHERE tableA.col_name IS NULL;                         WHERE A.id IS NULL;
```
[8. SELF JOIN : `A self join is a regular join, but the table is joined with itself.` 
```sql
SELECT A.Column1, B.Column2                            SELECT A.EmployeeID, B.EmployeeName
FROM Employees AS A                                   FROM Employees AS A
JOIN Employees AS B                                   JOIN Employees AS B
ON A.ManagerID = B.EmployeeID;                        ON A.ManagerID = B.EmployeeID;
```


# 19. Union
>> `UNION is used to combine the result of two or more SELECT statements into a single result set.`
[TO USE IT
• every select should have same no. of column
• column should have same data type
• column in every select should be in same order
[1. UNION : `UNION is used to combine the results of two SELECT queries and remove duplicate rows from the final output.`
```sql
SELECT Column(s) FROM TableA                  SELECT Name, City FROM Students_A
UNION                                         UNION
SELECT Column(s) FROM TableB                  SELECT Name, City FROM Students_B;
```
[2. UNION ALL : `UNION ALL combines results of two SELECT queries, but it keeps all rows, including duplicates.`
```sql
SELECT Column(s) FROM TableA                  SELECT Name, City FROM Students_A
UNION ALL                                     UNION ALL
SELECT Column(s) FROM TableB                  SELECT Name, City FROM Students_B;
```

# 20. SQL Subqueries
>> `A subquery is a query nested inside another query. It is used to retrieve data that will be used in the main query as a condition to filter data.`
```sql
SELECT Column(s)                              SELECT *
FROM table_name                               FROM Employees
WHERE column_name operator                    WHERE Salary > (
(subquery);                                   SELECT AVG(Salary)FROM Employees
.                                             );   
```
[1. `Example of Subquery in WHERE Clause`
```sql
SELECT * FROM Employees
WHERE DepartmentID IN (
    SELECT DepartmentID FROM Departments
    WHERE Location = 'New York'
);
```
[2. `Example of Subquery in SELECT Clause`
```sql
SELECT EmployeeName,
       (SELECT DepartmentName FROM Departments WHERE Departments.DepartmentID = Employees.DepartmentID) AS DeptName
FROM Employees;
```
[3. `Example of Subquery in FROM Clause`
```sql
SELECT DeptSummary.DepartmentID, DeptSummary.AvgSalary
FROM (
    SELECT DepartmentID, AVG(Salary) AS AvgSalary
    FROM Employees
    GROUP BY DepartmentID
) AS DeptSummary;
```

# 21. Where we can't use Alias in SQL ? 
>> `Aliases are not allowed in WHERE because WHERE is evaluated before SELECT. MySQL does allow aliases in GROUP BY and HAVING even though they also run before SELECT — but this is MySQL’s extension, not standard SQL`

## SQL Execution Order
| Step  | Clause        | What it does                             |
| ----- | ------------- | ---------------------------------------- |
| **1** | **FROM**      | Choose the main table                    |
| **2** | **JOIN / ON** | Join other tables + apply join condition |
| **3** | **WHERE**     | Filter rows (before grouping)            |
| **4** | **GROUP BY**  | Group rows                               |
| **5** | **HAVING**    | Filter groups                            |
| **6** | **SELECT**    | Select columns (aliases created here)    |
| **7** | **ORDER BY**  | Sort result                              |
| **8** | **LIMIT**     | Return top N rows                        |


# 22. Views in SQL
>> `A view is a virtual table that is based on the result set of a SQL query. It does not store data itself but provides a way to look at data from one or more tables.`
`We create view once and can use it multiple times in queries.`
[ Benefits of Using Views:
1. Views allow you to show only specific columns to users. For example, hide salary, password, or personal details.
2. “Views simplify complex SQL by storing reusable queries as virtual tables.”
3. You write the query once, use it everywhere.
4. “Views maintain consistent business logic across applications. As Everyone using same calculation, same filters, same rules.”
5. If your logic changes (e.g., pass marks from 40 → 35), you update the view once instead of changing 10 different queries.
```sql
CREATE VIEW ViewName AS                                 
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```
[ `TO Delete view`
```sql
DROP VIEW view_name
```

# 23. Limit

# 24. RANK & DENSE_RANK
>> `RANK() is a window function that assigns a rank to each row based on a specified order.`
✅ Same values get the same rank
✅ But it skips the next rank number (this is important)
```sql
SELECT
    column1,
    column2,
    RANK() OVER (ORDER BY column_name DESC) AS rnk
FROM table_name;
```
\\Note;
You CANNOT directly use rnk in WHERE:,
To filter based on rank we need a subquery or CTE because window functions are processed after WHERE.
```sql
SELECT *
FROM (
    SELECT name, salary,
           RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employee
) t
WHERE rnk = 1;
```


# 25. Correlated queries

# 26. Stored Procedures

# 27. Triggers

# 28. Window Functions

# 29. Transactions

# 30. Indexes and Their Types

# 31. Pattern Matching in SQL
>> `Pattern matching in SQL is used to search for specific patterns within string data using the LIKE operator and wildcard characters.`
[1. `%` Wildcard: `Represents zero or more characters.`
```sql
SELECT * FROM Employees
WHERE Name LIKE 'A%'; -- Names starting with 'A'
```
[2. `_` Wildcard: `Represents a single character.`
```sql
SELECT * FROM Employees
WHERE Name LIKE 'A_ice'; -- Matches 'Alice', 'A1ice', etc.
```
[3. `[]` Wildcard: `Matches any single character within the brackets.`
```sql
SELECT * FROM Employees
WHERE Name LIKE 'A[aeiou]ice'; -- Matches 'Aaice', 'Aeice', 'Aiice', etc.
```