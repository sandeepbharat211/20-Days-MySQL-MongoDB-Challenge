# Day 3 – MySQL DML Commands

## Topics Covered
- INSERT
- UPDATE
- DELETE
- SELECT
- WHERE clause
- DECIMAL data type

## 1. INSERT
The INSERT command adds new records to a table.

```sql
INSERT INTO employee
(emp_id, emp_name, salary, dipartment, email)
VALUES
(1, 'Sandeep Bharat', 85000, 'IT', 'sandeep@gmail.com'),
(2, 'Nisha', 45000.80, 'IT', 'nisha@gmail.com'),
(3, 'Sumit', 35000.8765, 'HR', 'sumit@gmail.com'),
(4, 'Vipin', 45000.657, 'IT Suport', 'vipin@gmail.com'),
(5, 'Rohit', 8000, 'clerk', 'rohit@gmail.com');
```

## 2. UPDATE
The UPDATE command modifies existing records. The WHERE clause selects the record to update.

Update an employee's salary:
```sql
UPDATE employee
SET salary = 75000.876
WHERE emp_id = 2;
```

Update an employee's department:
```sql
UPDATE employee
SET dipartment = 'clener'
WHERE emp_id = 5;
```

## 3. DELETE
The DELETE command removes records from a table.

```sql
DELETE FROM employee
WHERE emp_id = 5;
```

## 4. SELECT
The SELECT command retrieves data from a table.

```sql
SELECT * FROM employee;
```

After deleting the employee with emp_id = 5, four records remained in the table.

## 5. DECIMAL Data Type
The salary column was changed to `DECIMAL(10,2)`. This stores values with two digits after the decimal point. Values with more than two decimal places are rounded to two places.

Examples from the practice:
- 35000.8765 is stored as 35000.88.
- 45000.657 is stored as 45000.66.
- 75000.876 is stored as 75000.88.

Use `SHOW WARNINGS;` after a statement that reports warnings to inspect them.

## Important Note
Always use a WHERE clause when you intend to update or delete only selected records. Without WHERE, an UPDATE can change every row and a DELETE can remove every row.

The practice table used the column name `dipartment`. In future tables, use the correctly spelled name `department`.

## Key Differences

| Command | Purpose |
|---|---|
| INSERT | Adds new records |
| UPDATE | Modifies existing records |
| DELETE | Removes selected records |
| SELECT | Retrieves records |

## Practice Summary
Successfully completed:
- Inserted five employee records.
- Updated an employee's salary.
- Updated an employee's department.
- Deleted the employee with emp_id = 5.
- Retrieved and checked the remaining four records.

## Next Topic
Day 4 – MySQL SELECT queries and filtering data.
