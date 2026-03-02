# 1. What is DBMS?
>>` DBMS is used to manage and organize databases. It provides an interface to interact with the data stored in a database.`
>>`The DBMS is responsible for storing, retrieving, and updating data, ensuring data integrity, security, and managing concurrency.`

# 2. What are advantages of DBMS?
>>`Some advantages of DBMS are:`
[   `Data Integrity`: Ensures accuracy and consistency of data.
(ensures that the data stored in the database is correct, valid, and trustworthy at all times.)
[   `Data Security`: Provides access controls to protect sensitive data.
[   `Data Redundancy Control`: Minimizes duplicate data storage.
[   `Data Sharing`: Allows multiple users to access data concurrently.
[   `Backup and Recovery`: Facilitates data backup and recovery in case of failures.
[   `Improved Data Access`: Provides efficient querying and data retrieval mechanisms.

# 3. Difference between DBMS and RDBMS?
>> DBMS: ` DBMS is a software used to store and manage data, but it does not support relationships between data. (XML databases.)`
>> RDBMS: ` Stores data in a structured format, using tables (relations), and supports relationships using primary and foreign keys.`

# 4. Types of DBMS?
>>`There are four main types of DBMS:`
[   `Hierarchical DBMS`: Organizes data in a tree-like structure (parent–child relationship, 1 parent- multiple children).
[   `Network DBMS`: Uses a graph structure to represent relationships(many-to-many relationship, 1 child can have multiple parents).
[   `Relational DBMS (RDBMS)`: Stores data in tables with rows and columns.
[   `Object-oriented DBMS`: Stores data as objects, similar to object-oriented programming.

# 5. What is relation in DBMS?
>> `Relation is a table that stores data in rows(tuples) and columns(attributes).`
[Columns represent the properties of the entity, while
[Rows represent single records. Each row contains values for each attribute

# 6. Define different key?
>>Primary Key: `A primary key is used to identify record uniquely in a database table.`

>>Foreign Key: `A foreign key is an attribute in one table that refers to the primary key in another table, establishing a relationship between the two tables.`

>>Super Key: `Any set of attributes that uniquely identifies a record, and it may contain extra unnecessary attributes.`
(Example: {RollNo}, {RollNo, Name}, {RollNo, Email} → all are super keys.)

>>Candidate Key: `All possible keys that can be the primary key, it is a minimal super key(no extra attributes).` 
>> `A candidate key is any attribute or set of attributes that can uniquely identify a record. All candidate keys are unique, but only one becomes the primary key.`

(Example: If {RollNo}, {Email} alone can uniquely identify a record,) then it is a candidate key.

>>Composite Key: `A composite key is a combination of two or more attributes that together uniquely identify a record in a table.`
\\ (((All composite keys are super keys, but not all super keys are composite keys.(super key may contain extra unnecessary attributes)

(Example: (order_id + product_id) uniquely identifies each row.)

# 7. What is Normalization? Explain different normal forms.
>> `The process of organizing data in a way that reduces redundancy and dependency.`
>> `It involves dividing large tables into smaller related tables and defining relationships between them to ensure data integrity.`
>>`Different normal forms are:` 

[   `1NF (First Normal Form)`: Ensures that each column contains atomic values and each record (row) is unique.
[   `2NF (Second Normal Form)`: Table must be in 1NF and each column should be directly related to the primary key.
\\(eliminates partial dependency)
Partial Dependency: When a non-key attribute is dependent on only part of a primary key (eg:(order_id + product_id as PK.
[   `3NF (Third Normal Form)`: Table must be in 2NF and all non-key attributes should be independent of each other.
\\(Eliminates transitive dependency)
Transitive Dependency: When a non-key attribute depends on another non-key attribute.
[   `BCNF (Boyce-Codd Normal Form)`: A table is in BCNF if it is already in 3NF, and for every functional dependency (X → Y),👉 X must be a candidate key.

# 8. What is denormalization?
>>`Denormalization is the process of combining tables into single table to reduce the number of joins and improve query performance.`

# 9. Transaction? What is ACID property in DBMS?
>>`A transaction is a sequence of one or more SQL operations treated as a single unit of work.`
\\
[  `Atomicity`: A transaction must be completed fully or not at all. If any part fails, the whole transaction is rolled back.
[  `Consistency`: The database must remain in a valid state before and after the transaction.
[  `Isolation`:  Ensures concurrent transactions do not interfere with each other.
> Each transaction should be executed independently without being affected by others running at the same time.
(Eg: Two users withdraw from the same account simultaneously, isolation ensures transactions are executed sequentially internally → no conflicts
[  `Durability`: Once a transaction is committed, the results must be saved permanently, even after system crash.


# 10. What is indexing in DBMS?
>>`An index is a data structure (special ways of organizing data) technique that speed up data retrieval from a database.`
```sql
CREATE INDEX idx_employee_email ON Employees(email);
```
[`Primary index`: Automatically created on the primary key column(s) of a table.
[`Secondary index`: Created on non-primary key columns to improve query performance. The column values may not be unique.
[`Clustered index`: Stores the data rows in sorted order in the table based on the indexed column.(only one clustered index per table)
[`Non-clustered index`: Creates a separate structure to store the index and contains pointers to the rows, while the data rows remain in their original order in db.(can have multiple non-clustered indexes per table)
[`Composite index`: Index created on two or more columns together.(Index on (Name, Age) in Student table.
[`Unique index`: It ensures all values in the indexed column are unique. (Email column in Table


# 11. What is a view in DBMS ? Why we use it?
>> `View is a virtual table that is created when a query is executed on one or more tables.It does not store data physically but ——— it just displays data stored in one or more real tables`
[  `Avoid Rewriting Queries`: Once a view is created, multiple users can use it directly without writing the same query repeatedly.
[  `Security`: Restricts access to specific columns or rows of a table.
[  `Data Integrity`: Ensures consistent data representation across multiple queries.
[  `Simplification`: Simplifies complex queries by encapsulating them in a view.

# 12. What are constraints in DBMS?
>> `Constraints are rules applied to databases that maintain data integrity and accuracy`
>  `It limits the type of data that can be inserted into a table to ensure data integrity and consistency.`
[Common types of constraints include:  `PRIMARY KEY, FOREIGN KEY, UNIQUE, DEFAULT, NOT NULL, CHECK.`

# 13. What is difference between DELETE, TRUNCATE and DROP commands?
>>`DELETE`:Removes rows from a table based on a condition. It can be rolled back if wrapped in a transaction.
>>`TRUNCATE`: Removes all entries from a table without logging individual row deletions. It may or may not be, depending on DBMS.
(Eg: PostgreSQL: can rollback (TRUNCATE is DML  \\  Oracle : can't rollback (TRUNCATE is DDL command
>>`DROP`: Deletes the entire table structure along with all its data. It cannot be rolled back.

# 14. What is an entity-relationship diagram (ERD)? Also Relational Schema?
>> `Visual representation of entities, attributes and their relationships in a database system.`
>> `It helps in designing and modeling the database.`
[  `Entities`: A real-world Objects or things within the system (e.g., Student, Course).
[  `Attributes`: Properties or details of an entity (e.g., Student Name, Course Duration).
[  `Relationships`: How entities are connected or related to each other (e.g., Student enrolls in Course).

>> `Relational schema: It is blueprint of relational database,it is a logical schema that defines the realtionships between tables,columns,relationships and constraints.`

# 15. What is a join in SQL? Name and explain different types of joins.
>> `Join is used to combine rows from two or more tables based on a related column between them.`
[1.  `INNER JOIN`: Returns records that have matching values in both tables.
[2.  `LEFT JOIN (or LEFT OUTER JOIN)`: Returns all records from the left table and matched records from the right table. Unmatched records will have NULLs.
[3.  `RIGHT JOIN (or RIGHT OUTER JOIN)`: Returns all records from the right table and matched records from the left table. Unmatched records will have NULLs.
[4.  `FULL JOIN (or FULL OUTER JOIN)`: Returns all rows from both tables. If the rows match, they are combined. Otherwise shows NULL for the missing values from either side.
[5.  `CROSS JOIN`: Returns the Cartesian product of both tables, combining each row from the first table with every row from the second table.
[6.  `SELF JOIN`: A table is joined with itself to compare rows within the same table.

# 16. What are aggregate functions in SQL?
>>`Aggregate functions perform calculations on multiple rows of a table and return a single result.`
[   `COUNT()`: Returns the number of rows.
[   `SUM()`: Returns the total sum of a numeric column.
[   `AVG()`: Returns the average value of a numeric column.
[   `MIN()`: Returns the minimum value in a column.
[   `MAX()`: Returns the maximum value in a column.

# 17. What is a transaction in DBMS?
>>`A transaction is a sequence(collection) of one or more SQL operations treated as a single unit of work.`
>>`A transaction must be completed fully or not at all to maintain data integrity.`

# 18. What is a trigger in DBMS?
>> `A trigger is a database object that is automatically executed or fired when certain events occur in a database such as INSERT, UPDATE, or DELETE.(Trigger can be run before or after the event.)`
(Eg: `Whenever salary of an employee is updated, trigger can automatically log the change in a Salary_Log table.`

# 19. What is Deadlock in DBMS ? Preventions
>> `When two or more transactions are blocked because each waiting for the other to release resources.`
>> `Preventions: `
[1. `Resource Ordering`: Always acquire resources in a predefined order.
[2. `Timeout`: If a transaction waits too long for a resource, it is rolled back automatically.
[3. `Avoid Hold and Wait`: A transaction must request all resources at once, not one by one.
[4. `Preemption`: A transaction releases all the resources it currently holds if it cannot obtain the additional resource it needs.

# 20. What is COMMIT and ROLLBACK ?
>> COMMIT: `Saves all changes made during the transaction to the database permanently.`
>> ROLLBACK: `Reverses all changes made during the transaction, restoring the database to its previous state.`

# 21. Difference between a superkey and a candidate key?
>> Superkey: `A Super Key is set of one or more attributes (columns) that can uniquely identify a row in a table, and it may contain extra unnecessary attributes.`
(Example: {RollNo}, {RollNo, Name}, {RollNo, Email} → all are super keys.
>> Candidate Key: `A candidate key is a minimal super key with no extra attributes — the smallest possible unique set.`
[`A Candidate Key is the smallest possible combination of attributes(columns) that can uniquely identify a row.`
(Example: If {RollNo}, {Email} alone can uniquely identify a record, then it is a candidate key.


# 22. How does DBMS handle concurrency control?
>> Concurrency control:`Mechanism that ensures multiple transactions can execute simultaneously without interfering with each other, while maintaining data consistency, isolation, and correctness.`
>>`DBMS uses various techniques to manage concurrent access to the database, ensuring data integrity and consistency.`
>>`When multiple users try to access the database at the same time without interfering with each other’s operations and while maintaining data consistency.`
[ `Lock-Based Concurrency Control`: It prevents other transactions from accessing or modifying a data item at the same time.
    ( Shared Lock (S-Lock): `Transaction can read data but not write`
    ( Exclusive Lock (X-Lock): `Transaction can read and write data`
    ( 2-Phase Locking (2PL): `Ensures that all locking operations are completed before any unlocking operations begin.`
[ `Timestamp-Based Concurrency Control`: Each transaction is assigned a timestamp, and the DBMS ensures that transactions are executed in timestamp order.
    (Older transactions get priority over newer ones.
[ `Optimistic Concurrency Control`: Transactions execute without locks assuming conflicts are rare, and validated at commit time to ensure no conflicts occurred. If conflicts are detected, the transaction is rolled back.
[ `Multiversion Concurrency Control (MVCC)`: Maintains multiple versions of data. This allows readers and writers to access the database simultaneously without blocking each other,ensuring consistency and isolation.
    (Creates a new version of the data item instead of overwriting it.
    (Readers access the latest committed version at the start of the transaction.


# 23. What is sharding in DBMS?
>> `Sharding is a database partitioning technique where a large database is divided into smaller, faster, and more manageable pieces called shards. Each shard is stored on a separate server and can be accessed independently.`
[  `Horizontal Sharding`: Divides rows of a table across multiple shards.
[  `Vertical Sharding`: Divides columns of a table into different shards.
( Eg: MongoDB, Cassandra support sharding for scalability and performance.

# 24. What difference between SQL and NoSQL databases? Also give 3 examples of each.
>> SQL Databases: `Relational databases that use structured query language (SQL) for defining and manipulating data. They have a fixed schema and are suitable for complex queries and transactions.`
[Examples: `MySQL, PostgreSQL, Oracle Database.`
>> NoSQL Databases: `Non-relational databases that store data in various formats such as document, key-value, graph, or column-family. They have a flexible schema and are designed for scalability and handling large volumes of unstructured data.`
[Examples: `MongoDB, Cassandra, Redis.`

# 25. What is Apache and Hadoop?
>> Apache: `Apache is an open-source web server software that is widely used to serve web content over the internet. It is known for its flexibility, performance, and support for various modules and extensions.`
>> Hadoop: `Hadoop is a open-source framework used to store and process very large amounts of data across many computers working together. It can easily grow from one machine to thousands..`

# 26.Functional Dependency (FD)
>>`A Functional Dependency means is a relationship between two sets of attributes, that one attribute uniquely determines another attribute in a table.`
