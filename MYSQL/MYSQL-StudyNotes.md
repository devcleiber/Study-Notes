<div align="center">

<h1>SQL (MySQL 8.x)</h1>

<p><strong>Relational modeling, data manipulation, queries, administration and optimization.</strong></p>

<img src="https://img.shields.io/badge/MySQL%208.x-18181f?style=for-the-badge&logo=mysql&logoColor=60a5fa" alt="MySQL 8.x"/>
<img src="https://img.shields.io/badge/SQL-1e40af?style=for-the-badge" alt="SQL"/>

<p><a href="../README.md">Repository home</a></p>

</div>

<br/>

<h2 align="center">Contents</h2>

<p align="center">
<a href="#stage-1-modeling">Stage 1: Modeling</a> · <a href="#stage-2-data-manipulation">Stage 2: Data manipulation</a><br/>
<a href="#stage-3-queries">Stage 3: Queries</a> · <a href="#stage-4-administration-and-optimization">Stage 4: Administration and optimization</a><br/>
<a href="#reference">Reference</a>
</p>

<br/>

## Stage 1: Modeling

Modeling means planning how data will be organized **before** inserting it. Good modeling avoids duplicated and inconsistent data.

### Database

A **database** is a container that keeps the tables of one application. A store system would have one database holding customers, products and orders. MySQL is the software (DBMS) that manages it, and SQL is the language you use to talk to MySQL.

```sql
CREATE DATABASE store;   -- creates a database named "store"
```

#### Choosing the database

A server can hold many databases, so you must say which one the next commands apply to.

```sql
USE store;               -- next commands run inside "store"
```

#### Avoiding the "already exists" error

Creating a database twice raises an error. `IF NOT EXISTS` skips the creation instead, which is useful in scripts you run more than once.

```sql
CREATE DATABASE IF NOT EXISTS store;
```

### Table

A **table** stores one subject (customers, for example). Each **column** is one piece of information and each **row** is one record. Every column needs a name and a data type.

```sql
CREATE TABLE customers (   -- table name
  id   INT,                -- column "id" holds whole numbers
  name VARCHAR(100)        -- column "name" holds up to 100 characters
);                         -- ";" ends the statement
```

### Data types

The type defines what a column accepts. The right type protects the data, saves space and allows calculations.

| Type               | What it stores                           | Example value           | When to use               |
| ------------------ | ---------------------------------------- | ----------------------- | ------------------------- |
| `TINYINT`          | very small whole number                  | `5`                     | flags, small ranges       |
| `INT`              | whole number                             | `1500`                  | IDs, ages, quantities     |
| `BIGINT`           | huge whole number                        | `9000000000`            | when `INT` is not enough  |
| `DECIMAL(p,s)`     | exact decimal (`p` digits, `s` decimals) | `89.90`                 | money                     |
| `FLOAT` / `DOUBLE` | approximate decimal                      | `3.14159`               | measurements, never money |
| `CHAR(n)`          | fixed-length text                        | `'GO'`                  | codes of equal size       |
| `VARCHAR(n)`       | variable text up to `n`                  | `'Ana'`                 | names, emails             |
| `TEXT`             | long text                                | a description           | large content             |
| `DATE`             | date                                     | `'2007-05-20'`          | birthdays                 |
| `TIME`             | time                                     | `'14:30:00'`            | schedules                 |
| `DATETIME`         | date and time                            | `'2026-12-23 14:30:00'` | events                    |
| `TIMESTAMP`        | date and time, time zone aware           | `'2026-12-23 14:30:00'` | creation and update logs  |
| `BOOLEAN`          | stored as `TINYINT(1)`                   | `TRUE` (1), `FALSE` (0) | yes or no                 |
| `ENUM`             | one value from a list                    | `'S'`                   | fixed options             |
| `SET`              | several values from a list               | `'a,b'`                 | multiple options          |

`NULL` means "no value". It is different from `0`, from empty text `''` and from `FALSE`.

### Constraints

Constraints are rules that stop invalid data from being saved, no matter which application is writing it.

#### NOT NULL

The column must receive a value. Note that empty text `''` still counts as a value.

```sql
name VARCHAR(100) NOT NULL       -- a name is required
```

#### UNIQUE

No two rows can have the same value. MySQL still accepts several `NULL`s.

```sql
email VARCHAR(150) UNIQUE        -- no repeated emails
```

#### DEFAULT

The value used when the insert does not provide one.

```sql
status VARCHAR(20) DEFAULT 'PENDING'
```

#### CHECK

The value must satisfy a condition. MySQL enforces it from version 8.0.16.

```sql
age INT CHECK (age >= 0)         -- negative ages are rejected
```

#### AUTO_INCREMENT

MySQL generates the next number by itself, usually for IDs. It must be a key, and gaps can appear in the sequence.

```sql
id INT AUTO_INCREMENT PRIMARY KEY    -- 1, 2, 3...
```

### Primary key (PK)

The column that **identifies each row**. It cannot repeat and cannot be `NULL`, and each table has only one primary key.

```sql
CREATE TABLE products (
  id INT PRIMARY KEY             -- each product has its own id
);
```

#### Composite primary key

A key made of two or more columns. The **combination** cannot repeat.

```sql
CREATE TABLE enrollments (
  student_id INT,
  course_id  INT,
  PRIMARY KEY (student_id, course_id)   -- a student joins a course once
);
```

### Foreign key (FK)

A column that **points to a row in another table**. It stops you from referencing something that does not exist. The target column must be a `PRIMARY KEY` or `UNIQUE`, with a compatible type.

```sql
CREATE TABLE departments (
  id INT PRIMARY KEY
);

CREATE TABLE employees (
  id            INT PRIMARY KEY,
  department_id INT,
  FOREIGN KEY (department_id)          -- column in this table
    REFERENCES departments(id)         -- column it points to
);
```

#### ON DELETE and ON UPDATE

They define what happens to the child rows when the parent row is deleted or its key changes.

- `RESTRICT` (or `NO ACTION` in InnoDB): blocks the operation.
- `CASCADE`: repeats the operation on the child rows. One delete can remove many rows.
- `SET NULL`: empties the FK. The column must accept `NULL`.

```sql
FOREIGN KEY (department_id) REFERENCES departments(id)
  ON DELETE SET NULL       -- employee stays, without a department
  ON UPDATE CASCADE        -- new department id is copied here
```

### Relationships

A relationship describes how rows of one table connect to rows of another.

#### One to one (1:1)

One row matches at most one row. Example: a user has one profile. Use a FK that is also `UNIQUE`.

```sql
user_id INT UNIQUE,                  -- UNIQUE: only one profile per user
FOREIGN KEY (user_id) REFERENCES users(id)
```

#### One to many (1:N)

The most common. One customer places many orders, and each order has one customer. The FK goes on the **many** side.

```sql
-- inside the "orders" table
customer_id INT,
FOREIGN KEY (customer_id) REFERENCES customers(id)
```

#### Many to many (N:N)

An order has many products, and a product appears in many orders. One column cannot hold that, so you create a **junction table** in the middle.

```sql
CREATE TABLE order_items (
  order_id   INT,
  product_id INT,
  PRIMARY KEY (order_id, product_id),
  FOREIGN KEY (order_id)   REFERENCES orders(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
);
```

### Conceptual, logical and physical models

Three steps, from idea to code:

- **Conceptual:** what exists in the business. "A customer places orders."
- **Logical:** tables, keys and relationships. "customers 1:N orders."
- **Physical:** the real implementation in MySQL, with `CREATE TABLE`, types and indexes.

### Normalization (first look)

Organizing tables so the same information is not repeated. If the customer's email is written in every order, changing it means updating many rows, and missing one creates two versions of the truth. Keep each subject in its own table and connect them with keys. (1NF, 2NF and 3NF are covered in Stage 4.)

### Changing structures

`ALTER TABLE` changes the **structure** of a table, not its records.

#### Add a column

```sql
ALTER TABLE products ADD COLUMN stock INT;
```

#### Modify a column

Changes the type or rules. Check that the existing data fits the new definition.

```sql
ALTER TABLE products MODIFY COLUMN stock INT NOT NULL;
```

#### Rename a column

```sql
ALTER TABLE products RENAME COLUMN stock TO quantity;
```

#### Remove a column

⚠️ The column **and its data** are lost.

```sql
ALTER TABLE products DROP COLUMN quantity;
```

### Removing tables and databases

`DROP` deletes the structure **and** the data. It is different from `DELETE`, which removes rows and keeps the table. Back up first.

```sql
DROP TABLE IF EXISTS order_items;      -- one table
DROP DATABASE IF EXISTS store;         -- everything inside it
```

### Inspecting

Commands to see what already exists.

```sql
SHOW DATABASES;          -- databases you can see
SHOW TABLES;             -- tables in the current database
DESCRIBE customers;      -- columns, types and keys
```

## Stage 2: Data manipulation

Now the structure exists, and we work with the **records** inside it. These four operations are called **CRUD**: Create (`INSERT`), Read (`SELECT`), Update (`UPDATE`), Delete (`DELETE`).

### INSERT

Adds new rows. You name the table, the columns and then the values **in the same order**.

```sql
INSERT INTO customers (name, email)     -- columns that receive data
VALUES ('Ana', 'ana@email.com');        -- one value per column
```

#### Several rows at once

Each pair of parentheses is one row. It is faster than one `INSERT` per row.

```sql
INSERT INTO customers (name)
VALUES ('Bruno'), ('Carla');            -- two new rows
```

#### Omitted columns

A column you leave out receives its `DEFAULT`, the next `AUTO_INCREMENT` number or `NULL`. If it is `NOT NULL` and has no default, the insert normally fails.

#### INSERT ... SELECT

Inserts the result of a query into another table. Column quantity and types must match.

```sql
INSERT INTO backup_names (name)         -- destination
SELECT name FROM customers;             -- source
```

### SELECT

Reads data. It never changes anything.

```sql
SELECT * FROM customers;                -- * means all columns
SELECT name, email FROM customers;      -- only these two
```

#### AS (alias)

A temporary name for a column in the result. The real column name does not change.

```sql
SELECT name AS customer_name FROM customers;
```

#### DISTINCT

Removes repeated results. It does not delete anything from the table.

```sql
SELECT DISTINCT city FROM customers;    -- each city appears once
```

#### LIMIT

Restricts how many rows are returned. Without `ORDER BY`, there is no guarantee of which rows come first.

```sql
SELECT * FROM products LIMIT 5;         -- at most 5 rows
```

### UPDATE

Changes rows that already exist. `SET` says what changes and `WHERE` says which rows.

⚠️ Without `WHERE`, **every row** is changed. Test the condition with a `SELECT` first.

```sql
UPDATE products
SET price = 99.90                       -- new value
WHERE id = 3;                           -- only this product
```

For several columns, separate them with commas:

```sql
UPDATE customers SET name = 'Ana Lima', city = 'Goiania' WHERE id = 1;
```

### DELETE

Removes rows. The table stays.

⚠️ Without `WHERE`, **all rows** are removed. A foreign key can block the deletion.

```sql
DELETE FROM customers WHERE id = 3;     -- removes one customer
```

#### DELETE, TRUNCATE and DROP

| Command    | What it does                                                      | Table remains? |
| ---------- | ----------------------------------------------------------------- | -------------- |
| `DELETE`   | removes the rows you choose                                       | yes            |
| `TRUNCATE` | empties the table, resets `AUTO_INCREMENT`, commits automatically | yes            |
| `DROP`     | removes the table and its data                                    | no             |

```sql
TRUNCATE TABLE backup_names;            -- empty, but still there
```

### NULL, empty and zero

They are three different things, and `NULL` needs its own operator.

```sql
SELECT * FROM customers WHERE email IS NULL;   -- no value
SELECT * FROM customers WHERE email = '';      -- empty text
SELECT * FROM products  WHERE stock = 0;       -- number zero
```

### Safety habits

- Check the current database with `SELECT DATABASE();`.
- Run a `SELECT` with the same condition before `UPDATE` or `DELETE`.
- Use the primary key to target one row.
- Back up before mass changes and check how many rows were affected.
- In applications, use prepared statements. Never glue user input into SQL.

## Stage 3: Queries

Queries turn stored data into information.

### Query structure

Clauses must be written in this order. Not all are required.

```sql
SELECT ...      -- which columns
FROM ...        -- which table
WHERE ...       -- which rows
GROUP BY ...    -- how to group
HAVING ...      -- which groups
ORDER BY ...    -- in what order
LIMIT ...;      -- how many
```

MySQL reasons roughly as `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`.

### WHERE

Keeps only the rows that satisfy a condition.

```sql
SELECT * FROM products WHERE price > 100;      -- expensive products
```

#### Comparison operators

| Operator     | Meaning                         |
| ------------ | ------------------------------- |
| `=`          | equal                           |
| `<>` or `!=` | different                       |
| `>` `<`      | greater, less                   |
| `>=` `<=`    | greater or equal, less or equal |

#### AND, OR, NOT

`AND` needs every condition true, `OR` needs at least one, `NOT` inverts. When mixing them, use parentheses.

```sql
SELECT * FROM products
WHERE (category = 'Games' OR category = 'Books')   -- either category
  AND price < 100;                                 -- and cheap
```

#### IN

Checks whether the value is in a list. Shorter than many `OR`s.

```sql
SELECT * FROM products WHERE category IN ('Games', 'Books');
```

#### BETWEEN

Range that **includes both ends**.

```sql
SELECT * FROM products WHERE price BETWEEN 20 AND 100;
```

#### LIKE

Searches for a text pattern. `%` is any sequence (even empty) and `_` is exactly one character. Case sensitivity depends on the collation.

```sql
SELECT * FROM customers WHERE name LIKE 'C%';   -- starts with C
SELECT * FROM customers WHERE name LIKE '_a%';  -- second letter is a
```

#### IS NULL and IS NOT NULL

`= NULL` never works, because `NULL` is not a value to compare.

```sql
SELECT * FROM customers WHERE email IS NOT NULL;  -- has an email
```

### ORDER BY

Sorts the result. `ASC` (ascending) is the default and `DESC` is descending. With two columns, the second breaks ties of the first.

```sql
SELECT * FROM products
ORDER BY category ASC, price DESC;   -- by category, expensive first
```

### Aggregate functions

They take many rows and return one summary value. Except for `COUNT(*)`, they ignore `NULL`.

| Function        | Result                    |
| --------------- | ------------------------- |
| `COUNT(*)`      | number of rows            |
| `COUNT(column)` | number of non-null values |
| `SUM`           | total                     |
| `AVG`           | average                   |
| `MIN` / `MAX`   | lowest / highest          |

```sql
SELECT COUNT(*) AS total, AVG(price) AS average FROM products;
```

### GROUP BY

Joins rows with the same value into one group, so the function is calculated **per group**. Two columns create one group per combination.

```sql
SELECT category, COUNT(*) AS quantity    -- count inside each category
FROM products
GROUP BY category;
```

With `ONLY_FULL_GROUP_BY` (default), each selected column must be grouped, aggregated or determined by the grouped columns.

### HAVING

Filters **groups**. `WHERE` filters rows before grouping; `HAVING` filters after.

```sql
SELECT category, COUNT(*) AS quantity
FROM products
GROUP BY category
HAVING COUNT(*) >= 3;                    -- only big categories
```

### JOIN

Combines rows from related tables. `ON` says how they match, usually FK with PK. A table can have a short alias (`customers AS c`).

#### INNER JOIN

Only rows that match on **both** sides.

```sql
SELECT c.name, o.id
FROM customers AS c
INNER JOIN orders AS o ON o.customer_id = c.id;   -- customers with orders
```

#### LEFT JOIN

All rows from the left table. Without a match, the right side is `NULL`.

```sql
SELECT c.name, o.id
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id;    -- includes customers without orders
```

#### RIGHT JOIN

The mirror of `LEFT JOIN`: keeps all rows from the right table. It can usually be rewritten as a `LEFT JOIN`, which is easier to read.

```sql
SELECT c.name, o.id
FROM orders AS o
RIGHT JOIN customers AS c ON o.customer_id = c.id;
```

#### CROSS JOIN

Every row with every row: 3 x 4 = 12. No `ON`.

```sql
SELECT s.name, c.name FROM sizes AS s CROSS JOIN colors AS c;
```

#### More than two tables

Add one `JOIN` per table, each with its own `ON`.

```sql
SELECT o.id, p.name
FROM orders AS o
JOIN order_items AS i ON i.order_id = o.id      -- order to items
JOIN products AS p    ON p.id = i.product_id;   -- item to product
```

#### Common join errors

- Forgetting `ON` or comparing the wrong columns.
- Not saying the table of a repeated column name.
- Filtering the right table in `WHERE` after a `LEFT JOIN`, which removes unmatched rows.
- Forgetting that in 1:N a row repeats for each match.

### Subqueries

A query inside another. The inner one gives a value, a list or a temporary table to the outer one.

#### Single value

```sql
SELECT name FROM products
WHERE price > (SELECT AVG(price) FROM products);   -- above average
```

#### With IN (list)

```sql
SELECT name FROM customers
WHERE id IN (SELECT customer_id FROM orders);      -- who has ordered
```

#### With EXISTS and correlation

`EXISTS` only checks whether at least one row is found. This subquery is **correlated** because it uses `c.id` from the outer query.

```sql
SELECT c.name FROM customers AS c
WHERE EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.id);
```

#### In FROM

The result acts as a table and needs an alias.

```sql
SELECT t.category
FROM (SELECT category, AVG(price) AS avg_price
      FROM products GROUP BY category) AS t
WHERE t.avg_price > 50;
```

Subquery or join? There is no universal winner. Choose the clearest and check the plan.

### Useful functions

| Function                | What it does                          |
| ----------------------- | ------------------------------------- |
| `COALESCE(a, b)`        | first value that is not `NULL`        |
| `IFNULL(a, b)`          | `b` when `a` is `NULL` (MySQL)        |
| `ROUND(n, d)`           | rounds to `d` decimals                |
| `UPPER` / `LOWER`       | changes letter case                   |
| `CONCAT(a, b)`          | joins texts (`NULL` if any is `NULL`) |
| `CURDATE()` / `NOW()`   | today / date and time                 |
| `YEAR` / `MONTH`        | part of a date                        |
| `DATEDIFF(a, b)`        | days between dates                    |
| `DATE_ADD` / `DATE_SUB` | adds or subtracts an interval         |

```sql
SELECT COALESCE(email, 'No email') FROM customers;
SELECT DATE_ADD(CURDATE(), INTERVAL 7 DAY);        -- one week from today
```

## Stage 4: Administration and optimization

Keeping the database reliable, safe, recoverable and fast.

### Indexes

An index is like the index of a book: it helps MySQL find rows without reading the whole table. It speeds up searches, joins and sorting, but uses space and slows `INSERT`, `UPDATE` and `DELETE`.

```sql
CREATE INDEX idx_email ON customers (email);   -- speeds up searches by email
SHOW INDEX FROM customers;                     -- list indexes
DROP INDEX idx_email ON customers;             -- remove
```

**Composite index:** more than one column, and the order matters.

```sql
CREATE INDEX idx_customer_date ON orders (customer_id, order_date);
```

**Unique index:** also blocks repeated values.

```sql
CREATE UNIQUE INDEX uk_email ON customers (email);
```

An index may not help on tiny tables, on columns with few distinct values, when a function is applied to the column or when the query skips the first column of a composite index.

### Views

A saved query with a name, used like a virtual table. It simplifies reports and can expose only some columns. It does not replace permissions.

```sql
CREATE VIEW vw_contacts AS
SELECT name, email FROM customers;     -- the saved query

SELECT * FROM vw_contacts;             -- use it like a table
DROP VIEW IF EXISTS vw_contacts;
```

`CREATE OR REPLACE VIEW` changes it. Views with aggregation, `GROUP BY`, `DISTINCT` or `UNION` are usually not updatable.

### Stored procedures

A block of SQL saved on the server and run with `CALL`. `DELIMITER` changes the end marker so the inner `;` does not close the definition.

```sql
DELIMITER //
CREATE PROCEDURE find_product(IN p_id INT)    -- p_id is received
BEGIN
  SELECT name, price FROM products WHERE id = p_id;
END //
DELIMITER ;

CALL find_product(1);
```

#### Parameters

`IN` receives a value, `OUT` returns one, `INOUT` does both.

```sql
DELIMITER //
CREATE PROCEDURE count_products(OUT p_total INT)
BEGIN
  SELECT COUNT(*) INTO p_total FROM products;  -- stores the result
END //
DELIMITER ;

CALL count_products(@total);
SELECT @total;                                 -- reads the session variable
```

#### Flow control

Inside routines you can use `IF`, `CASE`, `WHILE`, `LOOP` and `REPEAT`. Local variables are declared with `DECLARE` at the start of the block.

```sql
DELIMITER //
CREATE PROCEDURE check_number(IN p_n INT)
BEGIN
  IF p_n > 0 THEN
    SELECT 'Positive';
  ELSE
    SELECT 'Zero or negative';
  END IF;
END //
DELIMITER ;
```

### Stored functions

A routine that **returns one value** and can be used inside a `SELECT`. `DETERMINISTIC` declares that the same input always gives the same output.

```sql
DELIMITER //
CREATE FUNCTION double_of(p_n INT)
RETURNS INT              -- type of the answer
DETERMINISTIC
BEGIN
  RETURN p_n * 2;
END //
DELIMITER ;

SELECT double_of(5);     -- 10
```

**Procedure or function?** A procedure runs a process and is called with `CALL`. A function calculates a value and is used in expressions.

### Triggers

Code that runs **automatically** `BEFORE` or `AFTER` an `INSERT`, `UPDATE` or `DELETE`. `OLD` holds the previous values and `NEW` the new ones. `INSERT` has only `NEW`; `DELETE` only `OLD`.

```sql
CREATE TABLE price_log (old_price DECIMAL(10,2), new_price DECIMAL(10,2));

CREATE TRIGGER trg_price
AFTER UPDATE ON products
FOR EACH ROW                                  -- once per changed row
  INSERT INTO price_log VALUES (OLD.price, NEW.price);
```

Triggers can hide effects. Document and test them, keep them short and prefer constraints when those are enough.

### Transactions

Group operations so that all of them happen or none does. Classic case: a money transfer must debit one account **and** credit the other.

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- debit
UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- credit
COMMIT;                                                    -- confirm both
```

`ROLLBACK` cancels what was not committed yet.

#### SAVEPOINT

A point you can return to without undoing the whole transaction.

```sql
START TRANSACTION;
UPDATE products SET price = 90 WHERE id = 1;
SAVEPOINT step1;
UPDATE products SET price = 120 WHERE id = 2;
ROLLBACK TO SAVEPOINT step1;   -- undoes only the second update
COMMIT;
```

#### ACID

| Property    | Meaning                                             |
| ----------- | --------------------------------------------------- |
| Atomicity   | all or nothing                                      |
| Consistency | the rules stay valid                                |
| Isolation   | concurrent transactions do not interfere improperly |
| Durability  | committed data persists                             |

`autocommit` is usually on: each statement is confirmed by itself. Rollback needs a transactional engine such as InnoDB, and many DDL commands commit automatically.

### Normalization

Organizes tables to reduce repetition and these **anomalies**:

- **Insert:** you cannot record a fact without inventing another.
- **Update:** the same fact must change in many places.
- **Delete:** removing a row loses other information.

#### First normal form (1NF)

One value per cell, no lists. Instead of `phones = '1111, 2222'`, create a phones table.

```sql
CREATE TABLE phones (customer_id INT, phone VARCHAR(20));  -- one phone per row
```

#### Second normal form (2NF)

1NF, and each non-key column depends on the **whole** key. With the key `(order_id, product_id)`, `quantity` belongs there, but the product name depends only on `product_id`, so it stays in `products`.

#### Third normal form (3NF)

2NF, and no column depends on another non-key column. If `state` depends on the city, move city and state to a `cities` table.

```sql
CREATE TABLE cities (id INT PRIMARY KEY, name VARCHAR(100), state CHAR(2));
```

#### Denormalization

Controlled repetition to speed up reads. Do it only after measuring, with a plan to keep the data consistent.

### Performance

`EXPLAIN` shows how MySQL plans to run a query: tables, indexes and estimated rows. It is not a stopwatch.

```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 1;
```

A function on a column can stop the index from being used. Prefer a range:

```sql
-- instead of WHERE YEAR(order_date) = 2026
SELECT * FROM orders
WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01';
```

Good practices: select only needed columns, index frequent searches, avoid queries inside application loops, check join keys and measure before and after.

### Security

**Least privilege:** each user gets only what is needed. Never put real passwords in a repository.

```sql
CREATE USER 'app'@'localhost' IDENTIFIED BY 'use-a-strong-password';  -- local access only
GRANT SELECT, INSERT ON store.* TO 'app'@'localhost';                 -- give
SHOW GRANTS FOR 'app'@'localhost';                                    -- check
REVOKE INSERT ON store.* FROM 'app'@'localhost';                      -- take back
```

### Backup and restore

A backup recovers data after mistakes or failures. Run these in the **system terminal**, not in the SQL editor.

```bash
mysqldump -u user -p store > backup.sql   # export structure and data
mysql -u user -p store < backup.sql       # restore into an existing database
```

MySQL Workbench also exports and imports. Keep copies in another place, protect them, decide how often and how long to keep them, and **test the restore**.

## Reference

### Common mistakes

| Mistake                             | How to avoid                      |
| ----------------------------------- | --------------------------------- |
| `UPDATE` / `DELETE` without `WHERE` | `SELECT` with the condition first |
| `= NULL`                            | use `IS NULL`                     |
| No primary key                      | define it while modeling          |
| Repeated data                       | review normalization              |
| Wrong join condition                | match the right PK and FK         |
| Indexing everything                 | measure with `EXPLAIN`            |
| Untested backup                     | test the restore                  |

### Extras

Not in the original guide.

**CASE:** a condition inside a query.

```sql
SELECT name, CASE WHEN stock = 0 THEN 'Out' ELSE 'In stock' END AS level
FROM products;
```

**UNION:** stacks two results and removes duplicates (`UNION ALL` keeps them).

```sql
SELECT name FROM customers UNION SELECT name FROM products;
```

**CTE:** a named temporary result.

```sql
WITH cheap AS (SELECT name FROM products WHERE price < 50)
SELECT * FROM cheap;
```

**Window function:** calculates across rows without grouping them.

```sql
SELECT name, ROW_NUMBER() OVER (ORDER BY price DESC) AS position
FROM products;
```

### Study roadmap

1. Model and create the tables, referenced ones first.
2. Practice CRUD on test data.
3. Filters and sorting, then grouping, joins and subqueries.
4. Indexes, views, routines, triggers and transactions.
5. Normalization, `EXPLAIN`, permissions and backup.

Official documentation: https://dev.mysql.com/doc/
