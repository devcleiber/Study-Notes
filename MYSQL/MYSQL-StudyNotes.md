# SQL (MySQL)

Quick-reference notes. Examples use a `store` database.

**Contents:** [Basics](#basics) · [Database and tables](#database-and-tables) · [Constraints](#constraints) · [Changing tables](#changing-and-removing-tables) · [CRUD](#crud) · [Queries](#queries) · [Aggregation](#aggregation-and-grouping) · [Joins](#joins) · [Subqueries](#subqueries) · [Advanced](#advanced) · [DCL and TCL](#permissions-and-transactions)

## Basics

- **Database:** organized structure to store and manage data.
- **Table:** set of **columns** (kind of data) and **rows** (records). A **cell** is where they meet.
- **SQL:** Structured Query Language.
- **DBMS:** software that manages databases (integrity, access, transactions, concurrency, recovery). **MySQL** is a DBMS.

| Group              | Purpose      | Commands                           |
| ------------------ | ------------ | ---------------------------------- |
| DDL (Definition)   | structure    | `CREATE` `ALTER` `DROP` `TRUNCATE` |
| DML (Manipulation) | change data  | `INSERT` `UPDATE` `DELETE`         |
| DQL (Query)        | read data    | `SELECT`                           |
| DCL (Control)      | permissions  | `GRANT` `REVOKE`                   |
| TCL (Transaction)  | transactions | `COMMIT` `ROLLBACK` `SAVEPOINT`    |

The limits between groups vary between references.

## Data types

| Kind          | Types                                                                   |
| ------------- | ----------------------------------------------------------------------- |
| Integer       | `TINYINT` `SMALLINT` `MEDIUMINT` `INT` `BIGINT`                         |
| Decimal       | `DECIMAL` (exact, use for money), `FLOAT` `DOUBLE` `REAL` (approximate) |
| Logical       | `BIT`, `BOOLEAN` (stored as `TINYINT`)                                  |
| Character     | `CHAR` (fixed), `VARCHAR` (variable)                                    |
| Text          | `TINYTEXT` `TEXT` `MEDIUMTEXT` `LONGTEXT`                               |
| Collection    | `ENUM` (one value), `SET` (several values)                              |
| Date and time | `DATE` `TIME` `DATETIME` `TIMESTAMP` `YEAR`                             |

## Database and tables

```sql
CREATE DATABASE store;
USE store;

CREATE TABLE customers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE,
  phone VARCHAR(20),
  status VARCHAR(20) DEFAULT 'Active',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  category VARCHAR(50),
  price DECIMAL(10,2),
  stock INT DEFAULT 0
);

CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  customer_id INT NOT NULL,
  total DECIMAL(10,2),
  FOREIGN KEY (customer_id) REFERENCES customers(id)
);

CREATE TABLE order_items (
  order_id INT,
  product_id INT,
  quantity INT NOT NULL,
  PRIMARY KEY (order_id, product_id),
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
);
```

Inspect the structure:

```sql
SHOW TABLES;
DESCRIBE customers;
SHOW COLUMNS FROM customers;
SHOW CREATE TABLE customers;
```

## Constraints

| Constraint       | Rule                                                                    |
| ---------------- | ----------------------------------------------------------------------- |
| `PRIMARY KEY`    | identifies each row; unique, not null, one per table (can be composite) |
| `FOREIGN KEY`    | must reference an existing key in the related table                     |
| `NOT NULL`       | value required                                                          |
| `UNIQUE`         | no repeated values; several per table; MySQL allows multiple `NULL`s    |
| `DEFAULT`        | used when no value is given                                             |
| `AUTO_INCREMENT` | MySQL feature that generates numbers; gaps can happen                   |

`NULL` (no value) is different from `0`, `''` and `FALSE`.

## Changing and removing tables

```sql
ALTER TABLE customers ADD city VARCHAR(50);
ALTER TABLE customers MODIFY city VARCHAR(80);
ALTER TABLE customers RENAME COLUMN city TO town;
ALTER TABLE customers DROP COLUMN town; -- its data is lost
```

| Command                   | Effect                                                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `DELETE FROM t WHERE ...` | removes selected rows                                                                                                    |
| `TRUNCATE TABLE t`        | removes all rows, keeps structure, implicit commit, resets `AUTO_INCREMENT`; fails if a foreign key references the table |
| `DROP TABLE t`            | removes rows and structure                                                                                               |

## CRUD

Create, Read, Update, Delete.

```sql
INSERT INTO customers (name, email)
VALUES ('Ana', 'ana@email.com'), ('Carlos', 'carlos@email.com');

SELECT * FROM customers;
SELECT name, email FROM customers;

UPDATE customers SET name = 'Carlos Silva', phone = '99999-0000' WHERE id = 2;

DELETE FROM customers WHERE id = 2;
```

⚠️ Without `WHERE`, `UPDATE` and `DELETE` affect **every row**.

## Queries

### WHERE

| Operator                | Meaning                                          |
| ----------------------- | ------------------------------------------------ |
| `=` `<>`                | equal, different                                 |
| `>` `<` `>=` `<=`       | comparisons                                      |
| `AND` `OR` `NOT`        | combine conditions (use parentheses when mixing) |
| `IN`                    | matches a list                                   |
| `BETWEEN`               | range, includes both ends                        |
| `LIKE`                  | pattern: `%` any sequence, `_` one character     |
| `IS NULL` `IS NOT NULL` | check missing values (never `= NULL`)            |

```sql
SELECT * FROM products
WHERE (category = 'Games' OR category = 'Books') AND price < 500;

SELECT * FROM products WHERE category IN ('Games', 'Books');
SELECT * FROM products WHERE price BETWEEN 100 AND 500;
SELECT * FROM customers WHERE name LIKE 'An%';
SELECT * FROM customers WHERE phone IS NULL;
```

### ORDER BY, LIMIT, DISTINCT, AS

`ASC` is the default.

```sql
SELECT name, price FROM products ORDER BY category ASC, price DESC;
SELECT name, price AS unit_price FROM products ORDER BY price DESC LIMIT 5;
SELECT DISTINCT category FROM products;
```

### CASE and UNION

```sql
SELECT name,
  CASE WHEN stock = 0 THEN 'Out'
       WHEN stock < 10 THEN 'Low'
       ELSE 'OK'
  END AS stock_level
FROM products;

SELECT name FROM customers
UNION            -- removes duplicates; UNION ALL keeps them
SELECT name FROM products;
```

## Aggregation and grouping

| Function        | Returns         |
| --------------- | --------------- |
| `COUNT(*)`      | number of rows  |
| `COUNT(column)` | non-null values |
| `SUM` `AVG`     | total, average  |
| `MIN` `MAX`     | lowest, highest |

```sql
SELECT category, COUNT(*) AS quantity, SUM(stock) AS total_stock, AVG(price)
FROM products
WHERE price >= 50
GROUP BY category
HAVING COUNT(*) >= 3
ORDER BY quantity DESC;
```

`WHERE` filters rows **before** grouping; `HAVING` filters groups **after**.

## Joins

| Join         | Result                               |
| ------------ | ------------------------------------ |
| `INNER JOIN` | only matching rows                   |
| `LEFT JOIN`  | all left rows, `NULL` when no match  |
| `RIGHT JOIN` | all right rows, `NULL` when no match |
| `CROSS JOIN` | every combination                    |

```sql
SELECT c.name, o.id, o.total
FROM customers c
INNER JOIN orders o ON o.customer_id = c.id;

SELECT c.name, o.id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id;

SELECT c.name, o.id
FROM customers c
RIGHT JOIN orders o ON o.customer_id = c.id;

-- more than two tables
SELECT o.id, p.name, i.quantity
FROM orders o
INNER JOIN order_items i ON i.order_id = o.id
INNER JOIN products p ON p.id = i.product_id;
```

## Subqueries

A query inside another. Use it to compare with a calculated value or filter by another table.

```sql
SELECT name, price FROM products
WHERE price > (SELECT AVG(price) FROM products);

SELECT name FROM customers
WHERE id IN (SELECT customer_id FROM orders);

SELECT name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```

## Advanced

### Index, view, CTE

An index speeds up searches but costs space and slower writes. A view is a saved query. A CTE is a named temporary result.

```sql
CREATE INDEX idx_products_category ON products(category);
DROP INDEX idx_products_category ON products;

CREATE VIEW low_stock AS
SELECT name, stock FROM products WHERE stock < 10;

WITH customer_totals AS (
  SELECT customer_id, SUM(total) AS spent FROM orders GROUP BY customer_id
)
SELECT * FROM customer_totals WHERE spent > 500;
```

### Window functions

Calculate across rows without grouping them.

```sql
SELECT name, category, price,
  ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS position,
  RANK() OVER (ORDER BY price DESC) AS price_rank
FROM products;
```

### Procedure and trigger

```sql
DELIMITER //
CREATE PROCEDURE products_by_category(IN p_category VARCHAR(50))
BEGIN
  SELECT * FROM products WHERE category = p_category;
END //

CREATE TRIGGER decrease_stock AFTER INSERT ON order_items
FOR EACH ROW
BEGIN
  UPDATE products SET stock = stock - NEW.quantity WHERE id = NEW.product_id;
END //
DELIMITER ;

CALL products_by_category('Games');
```

## Permissions and transactions

```sql
CREATE USER 'reader'@'localhost' IDENTIFIED BY 'change_this_password';
GRANT SELECT ON store.* TO 'reader'@'localhost';
REVOKE SELECT ON store.* FROM 'reader'@'localhost';

START TRANSACTION;
UPDATE products SET stock = stock - 1 WHERE id = 1;
SAVEPOINT first_step;
UPDATE products SET stock = stock - 1 WHERE id = 2;
ROLLBACK TO first_step; -- undoes only the second update
COMMIT;
```

`ROLLBACK` alone undoes the whole transaction. DDL commands cause an implicit commit in MySQL.
