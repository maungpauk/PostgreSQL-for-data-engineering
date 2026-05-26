<h1 align="center">
    <i>Basic SQL Commands</i>
</h1>
<p align="center">
  <img width="10%" src="https://www.postgresql.org/media/img/about/press/elephant.png" alt="Path to Data Engineering: Notes from the Field">
</p>

<h3 align="center">
    <i>____by Maung Pauk</i>
</h3>

In the previous section [**Getting Started - PostgreSQL**](/01_PostgreSQL-CLI/01-getting-started.md), I created my own database "**de_db**" and a schema "**mp_schema**".

## Acess the databases
I have two ways to access the databse:
* Access default user and database in **WSL** Linux;

  ```bash
  psql -d postgres
  ```

  The output is like this:
  
    `postgres=#`

* Access my own database in **WSL** Linux;

    ```bash
    psql -d de_db
    ```

    The out put is like this:

    `de_db=#`

---

## Basic SQL database-related Commands
No, I have taken notes the basic database commands as followings:

In psql `de_db=#`;

1. **\c** - Connect to a database.
   ```sql
   \c mydatabase
   ```

2. **\d** - List the tables in the current database.
   ```sql
   \d
   ```

3. **\dt** - Alias for `\d`, lists all tables.
   ```sql
   \dt
   ```

4. **\d tablename** - Show detailed information about a specific table, including columns and data types.
   ```sql
   \d mytable
   ```

5. **\l** - List all databases on the server.
   ```sql
   \l
   ```

6. **\du** - List database owners (superusers).
   ```sql
   \du
   ```

7. **\dn** - List all schemas in the current database.
   ```sql
   \dn
   ```

8. **CREATE DATABASE** - Create a new database.
   ```sql
   CREATE DATABASE mydatabase;
   ```

9. **ALTER DATABASE** - Modify properties of an existing database (e.g., owner).
   ```sql
   ALTER DATABASE mydatabase OWNER TO newowner;
   ```

10. **DROP DATABASE** - Delete a database.
    ```sql
    DROP DATABASE mydatabase;
    ```

---

## Create a simple table

After created a database and a schema inside database, here is how I created a simple table:

In psql (`de_db=#`):

```sql
CREATE TABLE mp_schema.sample_table (
    id INT,
    name VARCHAR(100),
    birt_date DATE,
    email VARCHAR(50),
    phone INT
);
```
Output like:
```sql
CREATE TABLE
```

> Note: 'mp_schema' is my schema name I created before, and 'sample_table' is the name of my table I want to create.

**Check my table** like this:

```sql
\d mp_schema.sample_table;
```
Output like this:

```sql
            Table "mp_schema.sample_table"
   Column   |          Type          | Collation | Nullable | Default
------------+------------------------+-----------+----------+---------
 id         | integer                |           |          |
 name       | character varying(100) |           |          |
 birth_date | date                   |           |          |
 email      | character varying(50)  |           |          |
 phone      | integer                |           |          |
```

---


## Basic SQL table-related and query commands


1. **CREATE TABLE**
   ```sql
   CREATE TABLE employees (
       id INT PRIMARY KEY,
       first_name VARCHAR(50),
       last_name VARCHAR(50),
       email VARCHAR(100)
   );
   ```
   - Used to create a new table in the database.

2. **ALTER TABLE**
   ```sql
   ALTER TABLE employees ADD hire_date DATE;
   ```
   - Modifies an existing table structure, such as adding or removing columns.

3. **DROP TABLE**
   ```sql
   DROP TABLE employees;
   ```
   - Deletes an entire table and all its data from the database.

4. **INSERT INTO**
   ```sql
   INSERT INTO employees (id, first_name, last_name, email)
   VALUES (1, 'John', 'Doe', 'john.doe@example.com');
   ```
   - Adds new records (rows) to a table.

5. **SELECT**
   ```sql
   SELECT * FROM employees;
   ```
   - Retrieves data from one or more tables. The asterisk (`*`) means all columns are selected.

6. **UPDATE**
   ```sql
   UPDATE employees SET email = 'john.doe@newemail.com' WHERE id = 1;
   ```
   - Changes the values of existing records in a table based on specified conditions.

7. **DELETE**
   ```sql
   DELETE FROM employees WHERE id = 1;
   ```
   - Removes rows from a table that match the specified condition(s).

8. **WHERE**
   ```sql
   SELECT * FROM employees WHERE last_name = 'Doe';
   ```
   - Filters records based on specific criteria.

9. **JOIN**
   ```sql
   SELECT e.first_name, e.last_name, d.department_name
   FROM employees e
   JOIN departments d ON e.id = d.employee_id;
   ```
   - Combines rows from two or more tables based on a related column between them.

10. **GROUP BY**
    ```sql
    SELECT department_name, COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_name;
    ```
    - Aggregates data by one or more columns, often used with `COUNT`, `SUM`, etc., to summarize data.

11. **HAVING**
    ```sql
    SELECT department_name, COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_name
    HAVING COUNT(*) > 5;
    ```
    - Filters groups created by the `GROUP BY` clause, similar to how `WHERE` filters individual rows.

12. **ORDER BY**
    ```sql
    SELECT * FROM employees ORDER BY last_name ASC;
    ```
    - Sorts the result set in ascending (`ASC`) or descending (`DESC`) order based on one or more columns.

13. **LIMIT / OFFSET** (or `TOP` in SQL Server)
    ```sql
    SELECT * FROM employees LIMIT 10 OFFSET 20;
    ```
    - Restricts the number of rows returned by a query, often used for pagination.

14. **CREATE INDEX**
    ```sql
    CREATE INDEX idx_last_name ON employees(last_name);
    ```
    - Improves the speed of data retrieval operations on a table, at the cost of additional storage space and
slower writes.

15. **DROP INDEX**
    ```sql
    DROP INDEX idx_last_name ON employees;
    ```
    - Removes an existing index from a table.
16. **TRUNCATE TABLE**
    ```sql
    TRUNCATE TABLE employees;
    ```
    - Quickly removes all rows from a table without logging individual row deletions, which can be faster than
using `DELETE`.

17. **UNION**
    ```sql
    SELECT first_name FROM employees UNION SELECT name FROM customers;
    ```
    - Combines the result sets of two or more `SELECT` statements with optional `DISTINCT` to remove duplicate
rows.

18. **INSERT ... SELECT**
    ```sql
    INSERT INTO new_employees (id, first_name, last_name)
    SELECT id, first_name, last_name FROM employees WHERE department = 'IT';
    ```
    - Inserts the result set of a query into an existing table, useful for copying data between tables.

19. **CREATE VIEW**
    ```sql
    CREATE VIEW employee_details AS
    SELECT id, CONCAT(first_name, ' ', last_name) AS full_name, email
    FROM employees;
    ```
    - Defines a virtual table based on the result of a `SELECT` query, which can simplify complex queries.

20. **ALTER TABLE (Add Column)**
    ```sql
    ALTER TABLE employees ADD job_title VARCHAR(50);
    ```
    - Modifies an existing table by adding new columns or changing column properties after the table has been
created.

21. **ALTER TABLE (Drop Column)**
    ```sql
    ALTER TABLE employees DROP COLUMN hire_date;
    ```
    - Removes a column from an existing table, which can be useful if the column is no longer needed for data
storage.

22. **CREATE FOREIGN KEY**
    ```sql
    ALTER TABLE departments ADD CONSTRAINT fk_employee
    FOREIGN KEY (employee_id) REFERENCES employees(id);
    ```
    - Establishes a relationship between two tables by linking a column in one table to another table’s primary
key, enforcing referential integrity.

23. **RENAME TABLE**
    ```sql
    RENAME TABLE employees TO staff;
    ```
    - Changes the name of an existing table, which can be helpful for renaming without affecting queries that
reference the old name.

24. **EXPORT / IMPORT (Using CSV)**
    ```sql
    -- Export to CSV
    SELECT * FROM employees INTO OUTFILE '/path/to/employees.csv' FIELDS TERMINATED BY ',' ENCLOSED BY '"' LINES TERMINATED BY '\n';
    
    -- Import from CSV
    LOAD DATA INFILE '/path/to/new_employees.csv'
    INTO TABLE employees
    FIELDS TERMINATED BY ',';
    ```
    - Transfers data between the database and external files in a human-readable format (CSV), useful for data
backup, migration, or integration with other systems.

25. **INDEX TYPE: CREATE UNIQUE INDEX**
    ```sql
    CREATE UNIQUE INDEX idx_email_unique ON employees(email);
    ```
    - Ensures that all values in a specified column are unique across the table, which can prevent duplicate
entries and improve query performance for lookups by that key.

These commands expand on basic data manipulation and database management tasks, offering more control over how
data is structured, accessed, and maintained within relational databases. They cover operations like managing
complex queries through unions, handling large deletions efficiently, creating reusable views, establishing
relationships between tables, and performing administrative tasks such as renaming or exporting/importing data.

---

**[↑ Up](/README.md)** | **[← Previous](/01_PostgreSQL-CLI/01-getting-started.md)** | **[Next →](/01_PostgreSQL-CLI/03-data-types.md)**