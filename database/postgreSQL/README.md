# PostgreSQL Complete Learning Guide

Welcome to **PostgreSQL Learning!**

Ye repository PostgreSQL ko Basic se Advanced level tak seekhne ke liye banayi gayi hai. Is mein database fundamentals, relational database concepts, SQL queries, tables, relationships, constraints, joins, indexing, transactions, views, stored procedures, functions, triggers, query optimization, replication, backup, security aur Node.js integration jaise important topics cover kiye jayenge.

Har topic ki separate Markdown (`.md`) file hogi, jisme detailed explanations, syntax, SQL code examples, practical use cases aur industry-level best practices explain ki jayengi.

---

# 1. What is PostgreSQL?

**PostgreSQL** ek powerful, open-source, object-relational database management system (ORDBMS) hai jo data ko relational tables mein store aur manage karta hai.

PostgreSQL ko commonly **Postgres** bhi kaha jata hai.

Ye SQL (Structured Query Language) use karta hai database ke andar data create, read, update aur delete karne ke liye.

PostgreSQL ACID properties, relational database design, advanced indexing, transactions, JSON support aur complex queries provide karta hai.

### Why Use PostgreSQL?

- Open-source and free.
- Relational database management.
- ACID transaction support.
- Strong data consistency.
- Foreign key relationships.
- Advanced indexing.
- Complex SQL queries.
- JSON and JSONB support.
- Stored procedures and functions.
- Triggers and views.
- Replication and high availability.
- Advanced query optimization.
- Extensions support.
- Node.js, Java, Python aur Go ke sath integration.
- Large-scale applications ke liye suitable.

### PostgreSQL Use Cases

- E-commerce applications.
- Banking and financial systems.
- SaaS applications.
- Enterprise applications.
- Inventory management systems.
- User authentication systems.
- Content Management Systems.
- Real-time applications.
- Analytics and reporting systems.
- Healthcare management systems.
- Payment processing systems.
- Multi-tenant applications.

---

# 2. PostgreSQL Learning Structure

Is repository mein PostgreSQL ke tamam topics separate files mein organize kiye gaye hain.

```text
PostgreSQL-Learning/
│
├── README.md
│
├── PostgreSQL-Fundamentals.md
├── PostgreSQL-Installation.md
├── PostgreSQL-Architecture.md
├── PostgreSQL-Database-Structure.md
├── PostgreSQL-Schemas.md
├── PostgreSQL-Tables.md
├── PostgreSQL-Data-Types.md
│
├── PostgreSQL-SQL-Basics.md
├── PostgreSQL-DDL-Commands.md
├── PostgreSQL-DML-Commands.md
├── PostgreSQL-DQL-Commands.md
├── PostgreSQL-DCL-Commands.md
├── PostgreSQL-TCL-Commands.md
│
├── PostgreSQL-CRUD-Operations.md
├── PostgreSQL-Insert-Operations.md
├── PostgreSQL-Read-Operations.md
├── PostgreSQL-Update-Operations.md
├── PostgreSQL-Delete-Operations.md
│
├── PostgreSQL-Constraints.md
├── PostgreSQL-Primary-Foreign-Keys.md
├── PostgreSQL-Relationships.md
├── PostgreSQL-Database-Normalization.md
├── PostgreSQL-ER-Diagrams.md
│
├── PostgreSQL-Operators.md
├── PostgreSQL-Comparison-Operators.md
├── PostgreSQL-Logical-Operators.md
├── PostgreSQL-String-Functions.md
├── PostgreSQL-Numeric-Functions.md
├── PostgreSQL-Date-Time-Functions.md
├── PostgreSQL-Aggregate-Functions.md
├── PostgreSQL-Conditional-Expressions.md
│
├── PostgreSQL-Joins.md
├── PostgreSQL-Subqueries.md
├── PostgreSQL-CTE.md
├── PostgreSQL-Set-Operations.md
├── PostgreSQL-Grouping-Sorting.md
├── PostgreSQL-Pagination.md
│
├── PostgreSQL-Indexing.md
├── PostgreSQL-Index-Types.md
├── PostgreSQL-Query-Optimization.md
├── PostgreSQL-EXPLAIN-ANALYZE.md
│
├── PostgreSQL-Views.md
├── PostgreSQL-Materialized-Views.md
├── PostgreSQL-Functions.md
├── PostgreSQL-Stored-Procedures.md
├── PostgreSQL-Triggers.md
├── PostgreSQL-Sequences.md
│
├── PostgreSQL-Transactions.md
├── PostgreSQL-ACID-Properties.md
├── PostgreSQL-Concurrency-Control.md
├── PostgreSQL-Locking.md
├── PostgreSQL-Isolation-Levels.md
│
├── PostgreSQL-JSON-JSONB.md
├── PostgreSQL-Arrays.md
├── PostgreSQL-Enums.md
├── PostgreSQL-Full-Text-Search.md
├── PostgreSQL-Extensions.md
│
├── PostgreSQL-Backup-Restore.md
├── PostgreSQL-Replication.md
├── PostgreSQL-High-Availability.md
├── PostgreSQL-Partitioning.md
├── PostgreSQL-Performance.md
├── PostgreSQL-Security.md
├── PostgreSQL-Users-Roles-Permissions.md
├── PostgreSQL-Migrations.md
│
├── PostgreSQL-NodeJS-Integration.md
├── PostgreSQL-Prisma.md
├── PostgreSQL-Sequelize.md
├── PostgreSQL-Drizzle-ORM.md
├── PostgreSQL-PG-Driver.md
├── PostgreSQL-Docker.md
├── PostgreSQL-Cloud-Hosting.md
│
└── PostgreSQL-Projects.md
```

---

# 3. PostgreSQL Fundamentals

Is section mein PostgreSQL ki basic understanding develop ki jayegi.

| File | Description |
|---|---|
| [PostgreSQL-Fundamentals.md](./PostgreSQL-Fundamentals.md) | PostgreSQL kya hai, RDBMS kya hai aur PostgreSQL vs MySQL vs MongoDB |
| [PostgreSQL-Installation.md](./PostgreSQL-Installation.md) | Linux, Windows aur macOS par PostgreSQL installation |
| [PostgreSQL-Architecture.md](./PostgreSQL-Architecture.md) | PostgreSQL architecture, processes, memory aur storage |
| [PostgreSQL-Database-Structure.md](./PostgreSQL-Database-Structure.md) | Database, schema, table, row aur column |
| [PostgreSQL-Schemas.md](./PostgreSQL-Schemas.md) | Schemas create aur manage karna |
| [PostgreSQL-Tables.md](./PostgreSQL-Tables.md) | Tables create, modify aur manage karna |
| [PostgreSQL-Data-Types.md](./PostgreSQL-Data-Types.md) | Integer, Numeric, Text, Boolean, Date, JSONB aur UUID |

### PostgreSQL Database Structure

PostgreSQL mein data hierarchical structure mein organize hota hai.

```text
PostgreSQL Server
│
├── Database: company_db
│   │
│   ├── Schema: public
│   │   │
│   │   ├── Table: users
│   │   ├── Table: employees
│   │   ├── Table: departments
│   │   └── Table: salaries
│   │
│   └── Schema: admin
│       │
│       ├── Table: logs
│       └── Table: settings
│
└── Database: ecommerce_db
    │
    └── Schema: public
        │
        ├── Table: products
        ├── Table: orders
        └── Table: customers
```

### Example: Create Database

```sql
CREATE DATABASE company_db;
```

### Example: Connect to Database

```sql
\c company_db
```

### Example: Create Schema

```sql
CREATE SCHEMA company;
```

### Example: Create Table

```sql
CREATE TABLE company.users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    age INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

# 4. SQL Fundamentals and Commands

SQL ka matlab **Structured Query Language** hai.

SQL ki madad se hum relational databases ke andar data aur database structure manage karte hain.

PostgreSQL SQL ke sath apni additional capabilities bhi provide karta hai.

### SQL Command Categories

SQL commands ko commonly different categories mein divide kiya jata hai.

| Category | Full Form | Purpose |
|---|---|---|
| DDL | Data Definition Language | Database structure define karna |
| DML | Data Manipulation Language | Data insert, update aur delete karna |
| DQL | Data Query Language | Database se data retrieve karna |
| DCL | Data Control Language | Permissions aur access control |
| TCL | Transaction Control Language | Transactions manage karna |

### Important DDL Commands

- CREATE
- ALTER
- DROP
- TRUNCATE

### Important DML Commands

- INSERT
- UPDATE
- DELETE

### Important DQL Commands

- SELECT

### Important DCL Commands

- GRANT
- REVOKE

### Important TCL Commands

- BEGIN
- COMMIT
- ROLLBACK
- SAVEPOINT

| File | Description |
|---|---|
| [PostgreSQL-SQL-Basics.md](./PostgreSQL-SQL-Basics.md) | SQL fundamentals aur syntax |
| [PostgreSQL-DDL-Commands.md](./PostgreSQL-DDL-Commands.md) | CREATE, ALTER, DROP aur TRUNCATE |
| [PostgreSQL-DML-Commands.md](./PostgreSQL-DML-Commands.md) | INSERT, UPDATE aur DELETE |
| [PostgreSQL-DQL-Commands.md](./PostgreSQL-DQL-Commands.md) | SELECT aur data retrieval |
| [PostgreSQL-DCL-Commands.md](./PostgreSQL-DCL-Commands.md) | GRANT aur REVOKE |
| [PostgreSQL-TCL-Commands.md](./PostgreSQL-TCL-Commands.md) | BEGIN, COMMIT, ROLLBACK aur SAVEPOINT |

---

# 5. PostgreSQL CRUD Operations

CRUD ka matlab hai:

- Create
- Read
- Update
- Delete

Ye database ki fundamental operations hain.

| File | Description |
|---|---|
| [PostgreSQL-CRUD-Operations.md](./PostgreSQL-CRUD-Operations.md) | CRUD ka complete overview |
| [PostgreSQL-Insert-Operations.md](./PostgreSQL-Insert-Operations.md) | INSERT INTO, multiple records aur RETURNING |
| [PostgreSQL-Read-Operations.md](./PostgreSQL-Read-Operations.md) | SELECT, WHERE aur DISTINCT |
| [PostgreSQL-Update-Operations.md](./PostgreSQL-Update-Operations.md) | UPDATE, SET aur conditional updates |
| [PostgreSQL-Delete-Operations.md](./PostgreSQL-Delete-Operations.md) | DELETE, TRUNCATE aur DROP |

### Example Database Table

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    age INTEGER,
    role VARCHAR(50) DEFAULT 'user'
);
```

### Example: Create Record

```sql
INSERT INTO users (name, email, age, role)
VALUES (
    'Hassan',
    'hassan@example.com',
    24,
    'developer'
);
```

### Example: Read Records

```sql
SELECT * FROM users;
```

### Example: Read Specific Columns

```sql
SELECT name, email
FROM users;
```

### Example: Update Record

```sql
UPDATE users
SET age = 25
WHERE email = 'hassan@example.com';
```

### Example: Delete Record

```sql
DELETE FROM users
WHERE id = 1;
```

### Important: RETURNING Clause

PostgreSQL ki ek useful feature `RETURNING` hai jo INSERT, UPDATE aur DELETE ke baad affected records return kar sakti hai.

```sql
INSERT INTO users (name, email, age)
VALUES ('Ali', 'ali@example.com', 22)
RETURNING *;
```

---

# 6. PostgreSQL Constraints

Constraints database mein data integrity aur correctness maintain karne ke liye use hoti hain.

Ye ensure karti hain ke tables mein invalid ya duplicate data insert na ho.

| File | Description |
|---|---|
| [PostgreSQL-Constraints.md](./PostgreSQL-Constraints.md) | All database constraints |
| [PostgreSQL-Primary-Foreign-Keys.md](./PostgreSQL-Primary-Foreign-Keys.md) | Primary keys aur foreign keys |

### Important Constraints

1. PRIMARY KEY
2. FOREIGN KEY
3. UNIQUE
4. NOT NULL
5. CHECK
6. DEFAULT
7. EXCLUSION

### Example

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    name VARCHAR(100) NOT NULL,

    email VARCHAR(150) UNIQUE NOT NULL,

    age INTEGER CHECK (age >= 18),

    salary NUMERIC(12, 2) DEFAULT 0,

    status BOOLEAN DEFAULT TRUE
);
```

### Foreign Key Example

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    name VARCHAR(100) NOT NULL,

    department_id BIGINT,

    FOREIGN KEY (department_id)
    REFERENCES departments(id)
);
```

Foreign key ensure karti hai ke employee ka department existing department record se related ho.

---

# 7. PostgreSQL Relationships and Database Design

Relational databases mein different tables ke darmiyan relationships establish ki jati hain.

Relationships data ko properly organize karne aur duplication reduce karne mein help karti hain.

| File | Description |
|---|---|
| [PostgreSQL-Relationships.md](./PostgreSQL-Relationships.md) | One-to-One, One-to-Many aur Many-to-Many |
| [PostgreSQL-Database-Normalization.md](./PostgreSQL-Database-Normalization.md) | 1NF, 2NF, 3NF aur BCNF |
| [PostgreSQL-ER-Diagrams.md](./PostgreSQL-ER-Diagrams.md) | Entity Relationship Diagrams |

### Relationship Types

**1. One-to-One**

Ek record ka relationship doosri table ke sirf ek record ke sath hota hai.

Example:

- User
- User Profile

**2. One-to-Many**

Ek record ke multiple related records ho sakte hain.

Example:

- One Department
- Multiple Employees

**3. Many-to-Many**

Multiple records doosri table ke multiple records ke sath related ho sakte hain.

Example:

- Students
- Courses

Is relationship ke liye junction table use hoti hai.

### Many-to-Many Example

```sql
CREATE TABLE students (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE courses (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(150) NOT NULL
);

CREATE TABLE student_courses (
    student_id BIGINT REFERENCES students(id),
    course_id BIGINT REFERENCES courses(id),

    PRIMARY KEY (student_id, course_id)
);
```

---

# 8. PostgreSQL Operators and Functions

Operators aur functions ki madad se database queries mein calculations, filtering aur data manipulation perform ki jati hai.

| File | Description |
|---|---|
| [PostgreSQL-Operators.md](./PostgreSQL-Operators.md) | SQL operators ka overview |
| [PostgreSQL-Comparison-Operators.md](./PostgreSQL-Comparison-Operators.md) | =, !=, <>, >, <, >=, <= |
| [PostgreSQL-Logical-Operators.md](./PostgreSQL-Logical-Operators.md) | AND, OR, NOT |
| [PostgreSQL-String-Functions.md](./PostgreSQL-String-Functions.md) | CONCAT, LENGTH, LOWER, UPPER, TRIM |
| [PostgreSQL-Numeric-Functions.md](./PostgreSQL-Numeric-Functions.md) | ROUND, CEIL, FLOOR, ABS |
| [PostgreSQL-Date-Time-Functions.md](./PostgreSQL-Date-Time-Functions.md) | NOW, CURRENT_DATE, EXTRACT, AGE |
| [PostgreSQL-Aggregate-Functions.md](./PostgreSQL-Aggregate-Functions.md) | COUNT, SUM, AVG, MIN, MAX |
| [PostgreSQL-Conditional-Expressions.md](./PostgreSQL-Conditional-Expressions.md) | CASE, COALESCE, NULLIF |

### Example: Comparison Operators

```sql
SELECT *
FROM employees
WHERE salary >= 50000;
```

Ye query un employees ko return karegi jinki salary 50000 ya us se zyada hai.

### Example: Logical Operators

```sql
SELECT *
FROM employees
WHERE department_id = 1
AND salary > 50000;
```

### Example: Aggregate Functions

```sql
SELECT
    COUNT(*) AS total_employees,
    AVG(salary) AS average_salary,
    MAX(salary) AS highest_salary,
    MIN(salary) AS lowest_salary
FROM employees;
```

### Example: CASE Expression

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 50000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_level
FROM employees;
```

---

# 9. PostgreSQL Joins

JOIN ka use multiple tables se related data retrieve karne ke liye hota hai.

Relational databases mein JOIN bohat important concept hai.

| File | Description |
|---|---|
| [PostgreSQL-Joins.md](./PostgreSQL-Joins.md) | All SQL JOIN types aur practical examples |

### Important JOIN Types

1. INNER JOIN
2. LEFT JOIN
3. RIGHT JOIN
4. FULL OUTER JOIN
5. CROSS JOIN
6. SELF JOIN
7. NATURAL JOIN

### Example: INNER JOIN

```sql
SELECT
    employees.name,
    departments.name AS department
FROM employees
INNER JOIN departments
ON employees.department_id = departments.id;
```

INNER JOIN sirf matching records return karta hai.

### Example: LEFT JOIN

```sql
SELECT
    employees.name,
    departments.name AS department
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.id;
```

LEFT JOIN left table ke tamam records return karta hai, chahe right table mein matching record available ho ya na ho.

---

# 10. Subqueries, CTE and Set Operations

Complex queries ko organize aur execute karne ke liye subqueries, CTEs aur set operations use kiye jate hain.

| File | Description |
|---|---|
| [PostgreSQL-Subqueries.md](./PostgreSQL-Subqueries.md) | Nested queries aur correlated subqueries |
| [PostgreSQL-CTE.md](./PostgreSQL-CTE.md) | WITH clause aur Common Table Expressions |
| [PostgreSQL-Set-Operations.md](./PostgreSQL-Set-Operations.md) | UNION, UNION ALL, INTERSECT, EXCEPT |
| [PostgreSQL-Grouping-Sorting.md](./PostgreSQL-Grouping-Sorting.md) | GROUP BY, HAVING aur ORDER BY |
| [PostgreSQL-Pagination.md](./PostgreSQL-Pagination.md) | LIMIT, OFFSET aur pagination |

### Example: Subquery

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

Ye query un employees ko return karegi jinki salary average salary se zyada hai.

### Example: CTE

CTE ka full form **Common Table Expression** hai.

CTE complex queries ko readable aur manageable banata hai.

```sql
WITH high_salary_employees AS (
    SELECT *
    FROM employees
    WHERE salary > 50000
)

SELECT *
FROM high_salary_employees;
```

### Example: UNION

```sql
SELECT email FROM customers

UNION

SELECT email FROM employees;
```

UNION dono queries ke results combine karta hai aur duplicate records remove karta hai.

---

# 11. PostgreSQL Indexing

Indexing database queries ko efficiently execute karne mein help karti hai.

Index database table ke records ko efficiently locate karne ke liye data structure provide karta hai.

Proper indexing se large databases mein data retrieval performance improve ho sakti hai.

| File | Description |
|---|---|
| [PostgreSQL-Indexing.md](./PostgreSQL-Indexing.md) | Indexing kya hai aur kaise work karti hai |
| [PostgreSQL-Index-Types.md](./PostgreSQL-Index-Types.md) | PostgreSQL ke different index types |

### Important Index Types

- B-Tree Index
- Hash Index
- GIN Index
- GiST Index
- SP-GiST Index
- BRIN Index

### Example: Create Index

```sql
CREATE INDEX idx_users_email
ON users(email);
```

### Example: Unique Index

```sql
CREATE UNIQUE INDEX idx_users_unique_email
ON users(email);
```

### Example: Composite Index

```sql
CREATE INDEX idx_users_name_age
ON users(name, age);
```

### Important Concepts

- Index scanning.
- Sequential scanning.
- Composite indexes.
- Partial indexes.
- Covering indexes.
- Index selectivity.
- Index maintenance.
- Index performance trade-offs.

**Important:** Har column par index create karna best practice nahi hai. Indexes read performance improve kar sakte hain, lekin INSERT, UPDATE aur DELETE operations par additional overhead bhi create karte hain.

---

# 12. PostgreSQL Views and Database Programming

PostgreSQL views aur database programming features provide karta hai jo complex operations ko reusable aur manageable banate hain.

| File | Description |
|---|---|
| [PostgreSQL-Views.md](./PostgreSQL-Views.md) | Views create aur manage karna |
| [PostgreSQL-Materialized-Views.md](./PostgreSQL-Materialized-Views.md) | Materialized views aur refresh |
| [PostgreSQL-Functions.md](./PostgreSQL-Functions.md) | User-defined functions |
| [PostgreSQL-Stored-Procedures.md](./PostgreSQL-Stored-Procedures.md) | Stored procedures aur CALL |
| [PostgreSQL-Triggers.md](./PostgreSQL-Triggers.md) | Database triggers aur automatic execution |
| [PostgreSQL-Sequences.md](./PostgreSQL-Sequences.md) | Sequence objects aur generated IDs |

### Example: Create View

```sql
CREATE VIEW employee_details AS
SELECT
    employees.id,
    employees.name,
    departments.name AS department
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.id;
```

### Example: Use View

```sql
SELECT *
FROM employee_details;
```

### Example: Create Function

```sql
CREATE OR REPLACE FUNCTION get_total_employees()
RETURNS BIGINT
LANGUAGE SQL
AS $$
    SELECT COUNT(*)
    FROM employees;
$$;
```

### Execute Function

```sql
SELECT get_total_employees();
```

### Example: Create Trigger

```sql
CREATE OR REPLACE FUNCTION update_modified_at()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$;

CREATE TRIGGER users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION update_modified_at();
```

---

# 13. PostgreSQL Transactions and ACID

Transactions database operations ko reliable aur consistent banati hain.

Transaction multiple database operations ko ek logical unit ke taur par execute karti hai.

| File | Description |
|---|---|
| [PostgreSQL-Transactions.md](./PostgreSQL-Transactions.md) | Transactions aur transaction commands |
| [PostgreSQL-ACID-Properties.md](./PostgreSQL-ACID-Properties.md) | Atomicity, Consistency, Isolation, Durability |
| [PostgreSQL-Concurrency-Control.md](./PostgreSQL-Concurrency-Control.md) | Concurrent database operations aur MVCC |
| [PostgreSQL-Locking.md](./PostgreSQL-Locking.md) | Row locks, table locks aur advisory locks |
| [PostgreSQL-Isolation-Levels.md](./PostgreSQL-Isolation-Levels.md) | Read Committed, Repeatable Read, Serializable |

### ACID Properties

**1. Atomicity**

Transaction ke tamam operations successfully execute honge ya koi bhi operation commit nahi hoga.

**2. Consistency**

Transaction database ko valid state mein maintain karti hai.

**3. Isolation**

Concurrent transactions ek doosre ke operations se controlled tareeqe se isolated rehti hain.

**4. Durability**

Committed transaction ka data system failure ke baad bhi durable rehna chahiye.

### Example: Transaction

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

Agar transaction ke darmiyan error aaye to:

```sql
ROLLBACK;
```

Ye transaction ke uncommitted changes cancel kar dega.

---

# 14. Advanced PostgreSQL Data Types and Features

PostgreSQL relational data ke sath advanced data types aur additional database capabilities bhi provide karta hai.

| File | Description |
|---|---|
| [PostgreSQL-JSON-JSONB.md](./PostgreSQL-JSON-JSONB.md) | JSON aur JSONB data types |
| [PostgreSQL-Arrays.md](./PostgreSQL-Arrays.md) | Array data types aur array operations |
| [PostgreSQL-Enums.md](./PostgreSQL-Enums.md) | Custom ENUM types |
| [PostgreSQL-Full-Text-Search.md](./PostgreSQL-Full-Text-Search.md) | Full-text search aur text indexing |
| [PostgreSQL-Extensions.md](./PostgreSQL-Extensions.md) | PostgreSQL extensions aur additional features |

### Example: JSONB

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    attributes JSONB
);
```

### Insert JSONB Data

```sql
INSERT INTO products (name, attributes)
VALUES (
    'Laptop',
    '{
        "brand": "Dell",
        "ram": "16GB",
        "storage": "512GB SSD"
    }'::JSONB
);
```

### Query JSONB Data

```sql
SELECT *
FROM products
WHERE attributes->>'brand' = 'Dell';
```

### JSONB Index

```sql
CREATE INDEX idx_products_attributes
ON products
USING GIN (attributes);
```

---

# 15. Advanced PostgreSQL and Production Concepts

Is section mein production-level database management, scaling, performance aur security cover ki jayegi.

| File | Description |
|---|---|
| [PostgreSQL-Backup-Restore.md](./PostgreSQL-Backup-Restore.md) | pg_dump, pg_restore aur backup strategies |
| [PostgreSQL-Replication.md](./PostgreSQL-Replication.md) | Streaming replication aur logical replication |
| [PostgreSQL-High-Availability.md](./PostgreSQL-High-Availability.md) | Failover aur high availability |
| [PostgreSQL-Partitioning.md](./PostgreSQL-Partitioning.md) | Range, List aur Hash partitioning |
| [PostgreSQL-Performance.md](./PostgreSQL-Performance.md) | Database performance optimization |
| [PostgreSQL-Security.md](./PostgreSQL-Security.md) | Database security aur protection |
| [PostgreSQL-Users-Roles-Permissions.md](./PostgreSQL-Users-Roles-Permissions.md) | Users, roles aur privileges |
| [PostgreSQL-Migrations.md](./PostgreSQL-Migrations.md) | Database schema migrations |

### Important Production Concepts

**1. Backup and Restore**

Database ka backup create karna aur zaroorat par restore karna.

Important tools:

- pg_dump
- pg_restore
- pg_basebackup
- WAL Archiving

**2. Replication**

Primary database se doosre PostgreSQL servers par data replicate karna.

Important concepts:

- Primary Server
- Standby Server
- Streaming Replication
- Logical Replication
- WAL (Write-Ahead Logging)

**3. Partitioning**

Large tables ko smaller logical partitions mein divide karna.

Types:

- Range Partitioning
- List Partitioning
- Hash Partitioning

**4. Performance Optimization**

- Query optimization.
- Index optimization.
- Connection pooling.
- VACUUM.
- ANALYZE.
- EXPLAIN ANALYZE.
- Memory configuration.
- Slow query analysis.

**5. Security**

- Authentication.
- Authorization.
- Role-based access control.
- SSL/TLS connections.
- Password security.
- Row-Level Security (RLS).
- Network restrictions.
- Least privilege principle.

---

# 16. PostgreSQL Tools and Backend Integration

PostgreSQL ko backend applications ke sath integrate karna bhi seekhenge.

| File | Description |
|---|---|
| [PostgreSQL-NodeJS-Integration.md](./PostgreSQL-NodeJS-Integration.md) | Node.js ke sath PostgreSQL integration |
| [PostgreSQL-Prisma.md](./PostgreSQL-Prisma.md) | Prisma ORM, schema aur migrations |
| [PostgreSQL-Sequelize.md](./PostgreSQL-Sequelize.md) | Sequelize ORM aur models |
| [PostgreSQL-Drizzle-ORM.md](./PostgreSQL-Drizzle-ORM.md) | Drizzle ORM aur type-safe queries |
| [PostgreSQL-PG-Driver.md](./PostgreSQL-PG-Driver.md) | Node.js pg package aur connection pooling |
| [PostgreSQL-Docker.md](./PostgreSQL-Docker.md) | Docker containers mein PostgreSQL |
| [PostgreSQL-Cloud-Hosting.md](./PostgreSQL-Cloud-Hosting.md) | Managed PostgreSQL aur cloud deployment |

### PostgreSQL Node.js Integration

Node.js mein PostgreSQL integrate karne ke multiple approaches hain.

**1. PostgreSQL Native Driver (pg)**

- Direct SQL queries.
- Connection pooling.
- Parameterized queries.
- Transactions.
- Database-level control.

**2. Prisma ORM**

- Schema-based database modeling.
- Type-safe queries.
- Database migrations.
- Relations.
- Prisma Client.

**3. Sequelize ORM**

- Model-based database interaction.
- Associations.
- Migrations.
- Built-in validations.

**4. Drizzle ORM**

- TypeScript-first ORM.
- SQL-like query builder.
- Type-safe database operations.
- Lightweight approach.

### Example: Node.js with PostgreSQL

Install package:

```bash
npm install pg dotenv
```

Create connection:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
    host: "localhost",
    port: 5432,
    database: "company_db",
    user: "postgres",
    password: process.env.DB_PASSWORD
});

module.exports = pool;
```

Execute query:

```javascript
const pool = require("./database");

async function getUsers() {
    const result = await pool.query(
        "SELECT * FROM users"
    );

    return result.rows;
}
```

**Important:** User input ko directly SQL query strings mein concatenate nahi karna chahiye. SQL injection se bachne ke liye parameterized queries use karein.

```javascript
const result = await pool.query(
    "SELECT * FROM users WHERE email = $1",
    ["hassan@example.com"]
);
```

---

# 17. Practical PostgreSQL Projects

PostgreSQL ki understanding improve karne ke liye practical projects develop karein.

[PostgreSQL-Projects.md](./PostgreSQL-Projects.md) mein projects ko difficulty levels ke hisaab se organize kiya jayega.

### Beginner Projects

1. Student Management Database
2. User Management System
3. Contact Management Database
4. Employee Management System
5. Library Management Database
6. Notes Management Database

### Intermediate Projects

1. Blog Database
2. E-commerce Database
3. Task Management System
4. Inventory Management System
5. Hospital Management Database
6. Job Portal Database
7. Restaurant POS Database

### Advanced Projects

1. Multi-Tenant SaaS Database
2. Banking Transaction System
3. Real-Time Chat Database
4. Large-Scale E-commerce Database
5. Financial Reporting System
6. Analytics Dashboard Database
7. Enterprise Inventory Management System

### Production-Level Projects

1. High-Availability PostgreSQL Setup
2. Database Replication Architecture
3. Multi-Tenant Database Architecture
4. Large-Scale Database Optimization
5. PostgreSQL Backup and Recovery System
6. Docker-Based PostgreSQL Infrastructure

---

# 18. Recommended Learning Roadmap

PostgreSQL ko following sequence mein learn karna recommended hai.

### Phase 1: Fundamentals

- PostgreSQL Fundamentals
- Installation
- Architecture
- Database Structure
- Schemas
- Tables
- Data Types

### Phase 2: SQL Fundamentals

- SQL Basics
- DDL Commands
- DML Commands
- DQL Commands
- DCL Commands
- TCL Commands

### Phase 3: CRUD Operations

- Insert Operations
- Read Operations
- Update Operations
- Delete Operations
- RETURNING Clause

### Phase 4: Database Design

- Constraints
- Primary Keys
- Foreign Keys
- Relationships
- Normalization
- ER Diagrams

### Phase 5: Queries and Functions

- Operators
- String Functions
- Numeric Functions
- Date-Time Functions
- Aggregate Functions
- Conditional Expressions
- Joins
- Subqueries
- CTE
- Set Operations
- Grouping and Sorting
- Pagination

### Phase 6: Intermediate Concepts

- Indexing
- Index Types
- Views
- Materialized Views
- Functions
- Stored Procedures
- Triggers
- Sequences
- JSON and JSONB
- Arrays
- Full-Text Search

### Phase 7: Advanced Concepts

- Transactions
- ACID Properties
- MVCC
- Concurrency Control
- Locking
- Isolation Levels
- Query Optimization
- EXPLAIN ANALYZE
- Partitioning
- Extensions

### Phase 8: Production Database Management

- Backup and Restore
- Replication
- High Availability
- Performance Optimization
- Security
- Users and Roles
- Database Migrations

### Phase 9: Backend Integration

- Node.js PostgreSQL Integration
- pg Driver
- Prisma ORM
- Sequelize ORM
- Drizzle ORM
- Docker
- Cloud Hosting

### Phase 10: Practical Projects

- CRUD Application
- Authentication System
- Blog Backend
- E-commerce Backend
- Inventory Management System
- Production-Level Database Architecture

---

# 19. Technologies and Tools

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational Database Management System |
| SQL | Database Query Language |
| PL/pgSQL | PostgreSQL Procedural Language |
| pgAdmin | PostgreSQL GUI Management |
| psql | PostgreSQL Command-Line Tool |
| DBeaver | Database Management Tool |
| pg_dump | Database Backup |
| pg_restore | Database Restore |
| pg_basebackup | Physical Database Backup |
| pg_stat_statements | Query Performance Monitoring |
| Node.js | Backend Runtime |
| pg | PostgreSQL Node.js Driver |
| Prisma | Database ORM |
| Sequelize | Object Relational Mapper |
| Drizzle ORM | TypeScript ORM |
| Docker | Containerization |
| Redis | Caching |
| PgBouncer | Connection Pooling |

---

# 20. Prerequisites

PostgreSQL start karne se pehle following concepts ki basic understanding honi chahiye:

- Programming Fundamentals.
- Basic Database Concepts.
- Tables, Rows and Columns.
- Primary Keys and Foreign Keys.
- Basic SQL.
- Data Types.
- Basic Normalization.
- Basic Backend Development.
- HTTP Fundamentals.

JavaScript aur Node.js ka experience backend integration ke liye helpful hai, lekin PostgreSQL seekhne ke liye mandatory nahi hai.

---

# 21. Learning Guidelines

1. Har topic ko sequence mein study karein.
2. PostgreSQL ko apne local system par install karein.
3. psql terminal commands ki practice karein.
4. pgAdmin ya DBeaver use karke databases explore karein.
5. Har SQL command khud execute karein.
6. CRUD operations practice karein.
7. Multiple tables create karke relationships establish karein.
8. Different JOIN types practice karein.
9. Complex queries aur CTE develop karein.
10. Indexes create karke query performance compare karein.
11. Transactions aur rollback scenarios practice karein.
12. Functions, procedures aur triggers implement karein.
13. Database backup aur restore practice karein.
14. Node.js ke sath PostgreSQL integrate karein.
15. Docker mein PostgreSQL deploy karein.
16. Har learning phase ke baad practical project banayein.

---

# 22. Learning Goals

Is complete roadmap ko finish karne ke baad aap:

- PostgreSQL architecture samajh sakenge.
- Relational database design kar sakenge.
- Databases, schemas aur tables manage kar sakenge.
- SQL queries efficiently write kar sakenge.
- CRUD operations perform kar sakenge.
- Constraints aur relationships implement kar sakenge.
- Complex JOINs aur subqueries develop kar sakenge.
- CTE aur aggregation queries likh sakenge.
- Database indexes create aur optimize kar sakenge.
- Views aur materialized views implement kar sakenge.
- Functions, procedures aur triggers develop kar sakenge.
- ACID transactions implement kar sakenge.
- MVCC aur concurrency control samajh sakenge.
- JSONB aur advanced data types use kar sakenge.
- Query execution plans analyze kar sakenge.
- Database backup aur recovery perform kar sakenge.
- Replication aur partitioning understand kar sakenge.
- Database security aur permissions manage kar sakenge.
- Node.js applications mein PostgreSQL integrate kar sakenge.
- Prisma, Sequelize aur Drizzle ORM use kar sakenge.
- Production-level database architecture design kar sakenge.

---

# 23. Official Documentation and Learning Resources

PostgreSQL seekhne ke liye official documentation aur learning resources use karein.

- PostgreSQL Documentation
- PostgreSQL Tutorial
- PostgreSQL SQL Commands
- PostgreSQL Data Types
- PostgreSQL Administration
- PostgreSQL Node.js Driver
- Prisma Documentation
- Drizzle ORM Documentation

---

# 24. Final Learning Strategy

PostgreSQL ko sirf SQL commands yaad karke nahi seekhna chahiye. Database design, data relationships, query execution aur performance optimization ko practically understand karna zaroori hai.

Recommended approach:

**Learn → Practice → Design → Query → Optimize → Integrate → Deploy**

Pehle SQL fundamentals strong karein, phir relational database design aur advanced PostgreSQL concepts ki taraf move karein.

**Happy Learning!**

Master SQL → Understand Databases → Build Applications → Optimize Queries → Deploy Production Systems