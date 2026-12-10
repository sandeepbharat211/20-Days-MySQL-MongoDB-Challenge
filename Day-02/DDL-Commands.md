# Day 2 – MySQL DDL Commands

## Topics Covered
- CREATE
- DROP
- ALTER
- TRUNCATE

## 1. CREATE
The CREATE command creates a database or table.

```sql
CREATE DATABASE company;
USE company;

CREATE TABLE employee (
    emp_id INT,
    emp_name VARCHAR(50),
    salary INT,
    department VARCHAR(50)
);
```

## 2. ALTER
The ALTER command changes the structure of an existing table.

Add a column:
```sql
ALTER TABLE employee ADD email VARCHAR(50);
```

Modify a column's datatype:
```sql
ALTER TABLE employee MODIFY salary DECIMAL(10,2);
```

Rename a column:
```sql
ALTER TABLE employee RENAME COLUMN emp_name TO employee_name;
```

## 3. TRUNCATE
TRUNCATE removes all rows from a table while keeping its structure.

```sql
TRUNCATE TABLE employee;
```

## 4. DROP
DROP removes a database object, such as a table, including its structure and data.

```sql
DROP TABLE employee;
```

## Verification
```sql
SHOW TABLES;
```

After dropping the employee table, MySQL returned `Empty set`, confirming that no tables remained in the selected database.

## Key Differences

| Command | Purpose |
|---|---|
| CREATE | Creates a database or table |
| ALTER | Changes table structure |
| TRUNCATE | Removes all rows; keeps table structure |
| DROP | Removes the table and its structure |

## Practice Summary
Successfully executed:
- Created the `company` database.
- Selected the database.
- Created the `employee` table.
- Added an `email` column.
- Changed `salary` to `DECIMAL(10,2)`.
- Renamed `emp_name` to `employee_name`.
- Truncated the table.
- Dropped the table and verified with `SHOW TABLES`.

**Note:** Use clear and consistent column names. For example, use `department` rather than the misspelled `dipartment`.

## Next Topic
Day 3 – INSERT, UPDATE, DELETE, and SELECT.
