
<h1 align="center">
    <i>Basic SQL Data Types</i>
</h1>
<p align="center">
  <img width="10%" src="https://www.postgresql.org/media/img/about/press/elephant.png" alt="Path to Data Engineering: Notes from the Field">
</p>

<h3 align="center">
    <i>____by Maung Pauk</i>
</h3>


 SQL data types are foundational in creating tables as they dictate how data is stored, retrieved, and
manipulated within a database system, influencing performance, security, and overall functionality of the database
application.

## List of common SQL data types along with their typical use cases:

### Numeric Data Types
- **INTEGER**: Whole numbers (e.g., -2147483648 to 2147483647 in many systems).
- **BIGINT**: Larger whole numbers, typically supporting a much wider range than INTEGER.
- **SMALLINT**: Smaller whole numbers compared to INTEGER.
- **DECIMAL(p,s)**: Fixed-point numeric with `p` total digits and `s` digits after the decimal point (e.g.,
DECIMAL(10,2) for 9999.99).
- **NUMERIC(p,s)**: Similar to DECIMAL; often used interchangeably depending on the database.
- **REAL**: Single precision floating-point number (approximate numeric data type).
- **DOUBLE PRECISION**: Double precision floating-point number (higher range and precision than REAL).

### Character Data Types
- **CHAR(n)**: Fixed-length string of `n` characters, padded with spaces if shorter.
- **VARCHAR(n)** or **VARCHAR2(n)**: Variable-length string up to `n` characters.
- **TEXT**: Unrestricted variable-length string (often used for large text data).
- **CLOB** (Character Large Object): Used for storing large amounts of character data.

### Date and Time Data Types
- **DATE**: Represents a date without time (e.g., '2023-04-01').
- **TIME**: Represents a time of day with or without a time zone.
- **TIMESTAMP**: Combines DATE and TIME, often including timezone information.
- **DATETIME**: Similar to TIMESTAMP but may vary in precision across databases.

### Binary Data Types
- **BINARY(n)**: Fixed-length binary data of `n` bytes.
- **VARBINARY(n)**: Variable-length binary data up to `n` bytes.
- **BLOB** (Binary Large Object): Used for storing large binary objects like images or files.

### Boolean Data Type
- **BOOLEAN**: Stores logical values, typically represented as TRUE/FALSE or 1/0.

### JSON and XML Data Types (in modern databases)
- **JSON**: Stores JavaScript Object Notation data structures.
- **XML**: Stores Extensible Markup Language documents.

### Example Table Creation Statements Using These Data Types

```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50),
    Email VARCHAR(100) UNIQUE,
    HireDate DATE,
    Salary DECIMAL(10,2),
    Department VARCHAR(100),
    ContactNumber VARCHAR(15)
);
```

### Notes
- **Precision and Scale**: For numeric types like DECIMAL and NUMERIC, specifying precision (`p`) and scale (`s`)
is crucial for accuracy in financial calculations or measurements requiring specific decimal places.
- **Database Specificity**: Some databases might have variations or additional data types not listed here (e.g.,
PostgreSQL's `INET` for IP addresses).
- **Performance Considerations**: Choosing the right data type can impact performance. For instance, using a
smaller integer type when possible can save storage and improve query performance.

## SQL data types are crucial

SQL data types are crucial when creating tables for several reasons:

1. **Data Integrity**: Data types define what kind of data a column can hold, ensuring that only valid data is
stored (e.g., you cannot store text in an integer field). This helps maintain the integrity and consistency of
your database.

2. **Performance Optimization**: Choosing appropriate data types can affect query performance. For instance, using
smaller data types like `SMALLINT` instead of `BIGINT` for columns that don't require a large range reduces
storage requirements and can lead to faster read/write operations due to less memory usage and potentially quicker
index lookups.

3. **Storage Efficiency**: Different data types have different storage sizes. Selecting the most appropriate type
minimizes unnecessary storage consumption, which is particularly important in environments with limited resources
or high-volume datasets.

4. **Precision and Accuracy**: Numeric data types like `DECIMAL` and `NUMERIC` are essential for applications
requiring precise calculations (e.g., financial transactions), where floating-point numbers (`REAL`, `DOUBLE
PRECISION`) might introduce rounding errors due to their approximate nature.

5. **Filtering and Indexing**: Properly defined data types enable the database engine to optimize query execution
plans by using indexes effectively. For example, columns with indexed data types (e.g., `VARCHAR` for text fields)
can be more efficiently filtered or joined based on specific criteria.

6. **Security and Privacy**: Certain data types may enforce security policies better than others. For instance,
storing sensitive information like passwords in encrypted formats or using secure string types where supported can
help safeguard user privacy.

7. **Compatibility and Interoperability**: Data types need to be compatible across different systems and
applications that interact with the database. Standardized data types ensure consistency when sharing data between
diverse platforms or services.

---



**[↑ Up](/README.md)** | **[← Previous](/01_PostgreSQL-CLI/02-basic-sql-commands.md)** | **[Next →](/02_PostgreSQL-VSCode/04-connect-to-vscode.md)**