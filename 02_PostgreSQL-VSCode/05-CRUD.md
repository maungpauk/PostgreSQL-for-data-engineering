
### What is CRUD in SQL?

- **CRUD** represents the core data manipulation tasks that can be performed on databases using SQL (Structured
Query Language).
- These operations allow users to interact with and manage data stored in relational database management systems
(RDBMS).

### Key Operations Explained

#### Create (INSERT)
- **Purpose**: Adds new records (rows) into a table.
- **SQL Command**: `INSERT INTO table_name (column1, column2, ...) VALUES (value1, value2, ...);`
  - *Example*: Adding a new customer to the `Customers` table.

#### Read (SELECT)
- **Purpose**: Retrieves data from one or more tables without changing the existing data.
- **SQL Command**: `SELECT column1, column2, ... FROM table_name WHERE conditions;`
  - *Example*: Fetching all orders for a specific customer.

#### Update (UPDATE)
- **Purpose**: Modifies existing records in a table based on specified criteria.
- **SQL Command**: `UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;`
  - *Example*: Changing the shipping address of an order record.

#### Delete (DELETE)
- **Purpose**: Removes records from a table that match specific conditions.
- **SQL Command**: `DELETE FROM table_name WHERE condition;`
  - *Example*: Deleting inactive customer accounts based on registration date.

### Additional Notes

- **Transaction Control**: While CRUD operations are fundamental, they often work within transactions to ensure
data integrity (e.g., using BEGIN TRANSACTION and COMMIT/ROLLBACK).
- **Permissions**: Access control is crucial; only authorized users or roles should be able to perform certain
CRUD actions.
- **Performance Considerations**: Indexing, query optimization, and proper database design can significantly
affect the performance of these operations, especially `Read` (SELECT) which often involves scanning large
datasets.

### Importance of CRUD

- **Data Management**: CRUD is essential for maintaining accurate and up-to-date databases.
- **User Interface Design**: These operations form the basis for most application interfaces that interact with
databases (e.g., forms in web applications).
- **Database Backups & Recovery**: Understanding CRUD helps in planning backup strategies and recovery processes
to prevent data loss.

**[↑ Up](/README.md)** | **[← Previous](./03-data-types.md)** | **[Next →](/02_PostgreSQL-VSCode/connect-to-vscode.md)**