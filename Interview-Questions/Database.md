# 1. Define Database Schema?
>> `Database Schema is the structure or blueprint that defines how data is organized in a database. It defines table, field in each table, and relationships between fields and tables.`

# 2. Primary Key and Foreign Key.
>>Primary Key :`Primary Key is a column that uniquely identifies each row in a table. It must contain unique values and cannot be NULL.`
>>Foreign Key :`Foreign Key is a column that creates a relationship between two tables. It refers to the Primary Key in another table to establish a link between the data in both tables.`

# 3.  How to Ensure Data Integrity in a Relational Database?
[1. Use Primary Key : `Ensures each record is unique and identifiable.`
[2. Use Foreign Key : `Maintains referential integrity between related tables.`
[3. Use Unique Constraints : `Prevents duplicate values in specified columns.`
[4. Use Check Constraints : `Ensures that values in a column meet a specific condition (Age > 0)`
[5. Use Not Null Constraints : `Ensures that a column cannot have NULL values.`
[6. Use Transactions : `Ensures that a series of operations are completed successfully or none at all.`
[7. Regular Backups : `Protects data by creating copies that can be restored in case of data loss.`

# 4. What is DataWarehouse?
>> `A Data Warehouse is a centralized repository that stores large volumes of structured data that collected from multiple sources. It is designed for query and analysis not for not for day-to-day transactions.`

# 5. Explain OLTP and OLAP Databases.
>> OLTP (Online Transaction Processing) :`OLTP is a type of database system designed to handle large numbers of short, real-time transactions such as insert, update, and delete operations.`
>> OLAP (Online Analytical Processing) :`OLAP is a database system designed for analytical queries, analysis, reporting, and decision-making.`

# 6. What is Normalization?
>> `Process of organizing data to minimize redundancy and improve data integrity. It involves dividing a database into smaller tables and defining relationships between them`


# 7. What is a Database Transaction?
>> `A transaction is a sequence(collection) of one or more SQL operations treated as a single unit of work, ensuring data integrity and consistency. Transactions follow the ACID properties: Atomicity, Consistency, Isolation, and Durability.`


# 8. How to Optimize Database Queries for Performance?⭐
[1. Indexing : ` Create indexes on columns that are frequently used in WHERE, JOIN, and ORDER BY clauses to speed up data retrieval.`
[2. Query Optimization : `Write efficient SQL queries by avoiding unnecessary columns in SELECT statement, use WHERE clauses effectively, and use appropriate JOINs.`
[3. Limit the Result Set : `Use LIMIT and OFFSET clauses to restrict the number of rows returned by a query.`
    `(Restricting the number of rows returned by a query so that the database does not send unnecessary huge amounts of data. Instead of loading 100,000 rows, you load only what you need — like 10, 20, or 50 rows.)`
[4. Database Normalization : `Organize data to reduce redundancy and improve query performance.`
[5. Caching : `Store frequently accessed data in memory to reduce database load and improve response times.`
[6. Sharding : `Distribute data across multiple database servers to balance load and improve performance.`


# 9. What is Stored Procedure?
>> `A Stored Procedure is a predefined, reusable block of SQL code that can be executed whenever needed.`
```sql
CREATE PROCEDURE GetAllUsers()
SELECT * FROM users;
```
\\
```sql
CALL GetAllUsers();
```

# 10. How to Handle Concurrent Data Access and Prevent Deadlocks?⭐
[1. Use Proper Isolation Levels : `Choose appropriate isolation levels (e.g., Read Committed, Serializable) based on application requirements to balance concurrency and consistency.`
`(Isolation levels control how safely and consistently data is read during concurrent transactions.)`
`(They decide what a transaction is allowed to read when other transactions are happening at the same time)`

[2. Lock-Based Concurrency Control : `Use row-level locking instead of table-level locking to minimize contention between transactions.(Locking is a method used by databases to control how multiple users read or write the same data at the same time.)`
    (S-lock,X-lock

[3. Timestamp-Based Concurrency Control: `Each transaction is assigned a timestamp, and the DBMS ensures that transactions are executed in timestamp order.`

[4. Optimistic Concurrency Control : ` Transactions execute without locks assuming conflicts are rare, and validated at commit time to ensure no conflicts occurred. If conflicts are detected, the transaction is rolled back.`
[5. Multiversion Concurrency Control (MVCC): `Maintains multiple versions of data. This allows readers and writers to access the database simultaneously without blocking each other,ensuring consistency and isolation.`
    (Creates a new version of the data item instead of overwriting it.
    (Readers access the latest committed version at the start of the transaction.

[6. Deadlock Detection and Resolution : `Implement mechanisms to detect deadlocks and automatically roll back one of the transactions to resolve the deadlock.`
[7. Keep Transactions Short : `Minimize the duration of transactions to reduce the likelihood of conflicts and deadlocks.`


# 11. Types of Database Partitioning ⭐
[1. Horizontal Partitioning : `Splitting rows into multiple tables or servers based on a rule.`
```js
Partition 1 → Users with country = 'India'
Partition 2 → Users with country = 'USA'
```
[2. Vertical Partitioning : `Divides a table into multiple tables based on columns.`
[3. Range Partitioning : `Divide rows based on a range of values. (e.g.,  monthly partition).`
[4. List Partitioning : `Partitions based on predefined list of values(enum) in a specific column (e.g., country codes).`
```js
Partition A → Dept = "CSE"
Partition B → Dept = "ECE"
Partition C → Dept = "ME"
```
[5. Hash Partitioning : `Rows are distributed based on a hash function.`

# 12. What Are Window Functions?
>> `perform calculations on a set of rows related to the current row without grouping the data.`
( RANK(), DENSE_RANK(), ROW_NUMBER(), SUM(), AVG(), COUNT(), MIN(), MAX() are some common window functions.


# 13. How to Design a Database Schema for a Highly Scalable Web Application?⭐
[1. Normalization and Denormalization : `Start with normalization to reduce redundancy, then denormalize selectively for performance.`
[2. Indexing : `Create indexes on frequently queried columns to speed up data retrieval.`
[3. Partitioning and Sharding : `Distribute data across multiple tables or databases to balance load and improve performance.`
[4. Caching : `Implement caching strategies to reduce database load and improve response times.`
[5. Use NoSQL Databases : `Consider using NoSQL databases for unstructured or semi-structured data that requires high scalability.`
[6. Optimize Queries : `Write efficient SQL queries and use query optimization techniques to improve performance.`
[7. Read & Write Seperation : `Use master-slave replication to separate read and write operations, with writes going to the master and reads going to replicated slaves.`

# 14. Types of Caching ?
>> 
[1. In-Memory Caching : `Stores frequently accessed data in RAM for fast retrieval. (e.g., Redis, Memcached)`
[2. Distributed Caching : `Caches data across multiple servers(nodes) insted of single machine to improve scalability and fault tolerance. (e.g., Amazon ElastiCache), so if one server goes down, other nodes still serve cache.`

[3. Application-Level Caching : `Implemented within the application code to cache specific data or results of expensive operations.`
[4. Database Caching : `Databases automatically cache query results or frequently accessed data. (e.g., query caching in MySQL)`
[5. Content Delivery Network (CDN) Caching : `Caches static content (images, videos, etc.) on edge servers closer to users to reduce latency. (e.g., Cloudflare, Akamai)`

# 15. Process of Implementing Database Security and Encryption.
>>
[1. Authentication and Authorization
[2. Encryption in Transit : `Use TLS/SSL (Transport Layer Security, Secure Sockets Layer) to encrypt all communication between clients and the server. This protects data from interception(reading) or tampering during transmission.`
(Use HTTPS for web applications to ensure secure data transmission.)
```js
import express from "express";
import https from "https";
import fs from "fs";

const app = express();

const key = fs.readFileSync("key.pem");
const cert = fs.readFileSync("cert.pem");

https.createServer({ key, cert }, app).listen(443, () => {
  console.log("HTTPS server running on port 443");
});
```
[3. Encryption at Rest : `Encrypt sensitive data stored in the database using strong encryption algorithms (e.g., AES-256). This ensures that even if the database is compromised, the data remains protected.`
(This is called Application-Level Encryption, where data is encrypted before being stored in the database and decrypted when retrieved.)
<!-- ----------------------------------- encrypt.js ------------------------------------- -->
``` js
import crypto from 'crypto';

const algorithm = "aes-256-cbc";
const secretKey = crypto.randomBytes(32);
const iv = crypto.randomBytes(16);

export function encrypt(text) {
  const cipher = crypto.createCipheriv(algorithm, secretKey, iv);
  let encrypted = cipher.update(text, "utf8", "hex");
  encrypted += cipher.final("hex");
  return `${iv.toString("hex")}:${encrypted}`;
}

export function decrypt(text) {
  const [ivHex, encrypted] = text.split(":");
  const decipher = crypto.createDecipheriv(
    algorithm,
    secretKey,
    Buffer.from(ivHex, "hex")
  );
  let decrypted = decipher.update(encrypted, "hex", "utf8");
  decrypted += decipher.final("utf8");
  return decrypted;
}

```

<!-- ----------------------------------- Save user to db ------------------------------------- -->
``` js
import { encrypt } from "./encrypt.js";
import prisma from "../db.js";

export async function createUser(req, res) {
  const { name, email, phone } = req.body;

  const encryptedEmail = encrypt(email);
  const encryptedPhone = encrypt(phone);

  const user = await prisma.user.create({
    data: {
      name,
      email: encryptedEmail,
      phone: encryptedPhone
    }
  });

  res.json({
    ...user,
    email: "Encrypted",
    phone: "Encrypted"
  });
}
```
<!-- ----------------------------------- Read user details ------------------------------------- -->
``` js
import { decrypt } from "./encrypt.js";

export async function getUser(req, res) {
  const user = await prisma.user.findUnique({
    where: { id: req.params.id }
  });

  res.json({
    ...user,
    email: decrypt(user.email),
    phone: decrypt(user.phone)
  });
}
```


[4. Regular Auditing and Monitoring : `Implement logging and monitoring to track database access and changes. Regularly review logs for suspicious activities.`
<!--(Audit means tracking, recording, and reviewing actions performed in a system.) -->
[5. Use of Firewalls and Network Security : `Restrict database access to trusted IP addresses and use firewalls to protect against unauthorized access.`


# 16. Data Replication? Importance in a Distributed Database System.
>> `Data replication means creating and maintaining multiple copies of the same data across different servers to ensure consistency and availability across distributed systems.`
[1. High Availability : `Ensures that data is accessible even if one server fails.`
[2. Load Balancing : `Distributes read requests across multiple servers to improve performance.`
[3. Disaster Recovery : `Provides backup copies of data in case of data loss or corruption.`
[4. Reduce Latency : `Reduces latency by serving data from the nearest replica to the user (use CDN).`

# 17. How to Design a Scalable and High-Performance Database?
[1. Choose the Right Database Type : `Select a database system (relational or NoSQL) based on application requirements and data structure.`
[2. Normalization and Denormalization : `Start with normalization to reduce redundancy, then denormalize selectively for performance.`
[3. Database Sharding : `Distribute data across multiple database servers to balance load and improve performance.`
[4. Indexing : `Create indexes on frequently queried columns to speed up data retrieval.`
[5. Caching : `Implement caching strategies to reduce database load and improve response times.`
[6. Optimize Queries : `Write efficient SQL queries and use query optimization techniques to improve performance.`
[7. Read & Write Separation : `Use master-slave replication to separate read and write operations, with writes going to the master and reads going to replicated slaves.`

# 18. How to Diagnose and Resolve Slow Database Queries?
[1. Use EXPLAIN Plan : `EXPLAIN helps to understand how the database executes a query, including which indexes are used, join methods, and the order of operations.`
[2. Check Index Usage : `Ensure that appropriate indexes are being used for the query.`
[3. Optimize SQL Queries : `Rewrite queries to be more efficient, avoid unnecessary joins, and select only required columns.`
[4. Monitor Database Performance : `Use monitoring tools(like pgAdmin) to track database performance metrics and identify slow queries.`
[5. Analyze Server Resources : `Check CPU, memory, and disk usage to ensure the database server has sufficient resources.`
[7. Use Proper Pagination : `Implement pagination to limit the number of rows returned by queries, reducing load on the database.`
[8. Check for N+1 Query Problem : `N+1 happens when you run many small queries inside a loop.`

```sql
const users = await db.users.findAll();                         SELECT users.id, users.name, orders.amount
for (let user of users) {                                       FROM users          
  user.orders = await db.orders.find({ userId: user.id });      LEFT JOIN orders ON users.id = orders.user_id;
}
-- If 100 users → 101 queries                                    1 query instead of 101

```
# 19. What is CAP Theorem in Distributed Databases?
>> `CAP Theorem states that in a distributed data store, it is impossible to simultaneously provide all three of the following guarantees: Consistency, Availability, and Partition Tolerance.`
[1. Consistency : `All nodes see the same data at the same time.`
[2. Availability : `Every request gets a response (success or failure), even if some nodes fail.`
[3. Partition Tolerance : `The system continues to function even if network partitions or communication failures occur between nodes.`


# 20. How to Ensure Data Consistency Across Multiple Distributed Databases?
[1. ACID Property
[2. Data Replication 
[3. Monitor and audit 
[4. Master-Slave Architecture 
[5. Regular Backups and Recovery

# 21. When to Use SQL vs NoSQL
>> `Use SQL when:`
[1. Structured Data : `Data is highly structured and relationships between entities are well-defined.`
[2. Complex Queries & joins needed : `Need for complex queries, joins, and transactions.`
[3. ACID Compliance : `Strong consistency and integrity of data is required.`
[4. Vertical Scalability : `Scaling up by adding more resources to a single server is sufficient.`

>> `Use NoSQL when:`
[1. Unstructured or Semi-Structured Data : `Data is unstructured or semi-structured (e.g., JSON, XML).`
[2. High Scalability : `Need for horizontal scalability to handle large volumes of data and high traffic loads.`
[3. Flexible Schema : `Schema may evolve frequently, requiring flexibility in data modeling.`
[4. High Throughput and Low Latency : `Applications require fast read and write operations with low latency.`]