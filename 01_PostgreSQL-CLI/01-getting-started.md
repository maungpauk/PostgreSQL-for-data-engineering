<h1 align="center">
    <i>Getting Started - PostgreSQL</i>
</h1>
<p align="center">
  <img width="10%" src="https://www.postgresql.org/media/img/about/press/elephant.png" alt="Path to Data Engineering: Notes from the Field">
</p>

<h3 align="center">
    <i>____by Maung Pauk</i>
</h3>


## PostgreSQL Setup on Linux (WSL)
I am a Windows user, but I use the Windows Subsystem for Linux (WSL) for Data Engineering because it provides a native Linux environment on Windows. It enables seamless use of tools like Python, PostgreSQL, Airflow, and Bash. WSL improves compatibility, simplifies development workflows, and avoids dual-boot or virtual machines while maintaining high performance and flexibility. I have taken notes for [**Linux (WSL) setup**](https://github.com/maungpauk/path-to-data-engineer/blob/main/01-learning_notes/02-linux_setup_for_de.md).

### Step 1: PostgreSQL installation
* Enter the WSL Linux environment and update the system:
    ```bash
    sudo apt update && sudo apt upgrade -y
    ```

* Install PostgreSQL
    ```bash
    sudo apt install postgresql postgresql-contrib -y
    ```

* Check if the PostgreSQL service is running:
    ```bash
    sudo service postgresql status
    ```
    or

    ```bash
    sudo systemctl status postgresql
    ```
* If the PostgreSQL service has not started, run the following command:
    ```bash
    sudo systemctl start postgresql
   ```

### Step 2: Access PostgreSQL and Create user
* Access PostgreSQL (within WSL):
    ```bash
    sudo -i -u postgres
    ```
    * and then
        ```bash
        psql
        ```
    * You are now inside the database shell:
        ```bash
        postgres=#
        ```
* Create a Data Engineer user:
    * in "psql"
    ```psql
    CREATE USER de_user WITH PASSWORD 'strongpass'; # Create a custom username
    ALTER USER de_user CREATEDB; # Assign the CREATEDB role to the user
    ```
    * For example:
    ```psql
    CREATE USER maungpauk WITH PASSWORD 'p@s$w0rD123';
    ALTER USER maungpauk CREATEDB;
    ```
*   Manage user roles:
    ```psql
    ALTER USER username WITH SUPERUSER;
    ALTER ROLE username SUPERUSER;
    ALTER USER username WITH NOSUPERUSER;
    ```

### Step 3: Create database and schema
* Create a working database:
    ```sql
    CREATE DATABASE de_db OWNER user;
    ```
    * For example:
    ```sql
    CREATE DATABASE de_db OWNER maungpauk;
    ```
    Now that the database `de_db` has been created, exit the shell to connect to it.

    ```sql
    \q
    ```
    And
    ```bash
    exit
    ```
* Connect to your database and create a schema:
    * Connect to the database you created in WSL:
      in wsl:
      ```bash
      psql -U user -d de_db -h localhost
      ```
      Or
      ```bash
      psql -U user -d de_db
      ```
      Or
      ```
      psql -d de_db
      ```
      I like short
      ```bash
      psql -d de_db
      ```
      Now, I have logged into my own database "de_db" like this:
      ```sql
      de_db=#
      ```
    * Create a schema
      In connected database (de_db):
      ```sql
      CREATE SCHEMA sehema_name;
      ```
      Successful if "CREATE SCHEMA" is showing.


    * Check schemas in the database
      ```sql
      \dn
      ```
      It shows created schemas inside the database like this:
      ```sql
            List of schemas
        Name    |       Owner
        -----------+-------------------
        mp_schema | maungpauk 
        public    | pg_database_owner
        (2 rows)
      ```

---

## Summary: PostgreSQL Setup on WSL

This guide outlines the process of establishing a robust PostgreSQL environment within Windows Subsystem for Linux (WSL), specifically configured for Data Engineering workflows.

---

### 1. Rationale for WSL
Using **WSL** provides a native Linux environment on Windows, which is the industry standard for Data Engineering. It ensures high performance and compatibility for tools like **Airflow**, **Bash**, and **Python** without the complexity of dual-booting.

### 2. Installation & Service Management
*   **System Update:** Prepare the environment using `sudo apt update && sudo apt upgrade`.
*   **Installation:** Install the core database and additional utilities via `postgresql` and `postgresql-contrib`.
*   **Service Control:** Use `systemctl` or `service` commands to start the PostgreSQL engine and verify its status.

### 3. Identity & Access Management
*   **Initial Access:** Enter the database shell via the default system user: `sudo -i -u postgres psql`.
*   **User Creation:** Create a dedicated Data Engineer user with a secure password.
*   **Role Assignment:** Grant `CREATEDB` privileges to the new user to allow for independent project management.

### 4. Database & Schema Architecture
*   **Database Initialization:** Create a primary working database (e.g., `de_db`) and assign ownership to the project user.
*   **Connection Workflow:** Utilize the `psql -d [database_name]` command for direct access.
*   **Logical Organization:** Implement **Schemas** to organize tables and data assets, verifying the structure using the `\dn` meta-command.

---

### Quick Reference Table

| Action | Command |
| :--- | :--- |
| **Start Service** | `sudo systemctl start postgresql` |
| **Default Shell** | `sudo -i -u postgres psql` |
| **Create DB** | `CREATE DATABASE db_name OWNER user_name;` |
| **Connect to DB** | `psql -d db_name` |
| **List Schemas** | `\dn` |
| **Exit Shell** | `\q` |


---

**[↑ Up](/README.md)** | **[← Previous](/README.md)** | **[Next →](/01_PostgreSQL-CLI/02-basic-sql-commands.md)**