
# Database Testing – SQL for QA Engineers

## 1. Overview

Database testing verifies the accuracy, consistency, integrity, and reliability of data stored in an application's database.

It helps QA engineers validate whether application operations correctly create, retrieve, update, and delete records.

This document covers SQL fundamentals, database validation techniques, joins, data integrity, and practical database testing scenarios.

**Testing Area:** Database Testing  
**Query Language:** SQL  
**Focus:** Data Validation, Data Integrity, Backend Verification

Note: All table names, records, and queries in this document are illustrative examples. They do not represent an actual company's database structure.

## 2. Objectives

- Validate data stored in the database.
- Verify application operations against database records.
- Identify duplicate or missing records.
- Validate relationships between tables.
- Verify data consistency across application modules.
- Check database constraints and data integrity.
- Support backend validation during API and functional testing.

## 3. Introduction to SQL

SQL stands for Structured Query Language.

It is used to communicate with relational databases to retrieve, insert, update, and delete data.

### Common SQL Commands

| Command | Purpose |
|---|---|
| SELECT | Retrieves records. |
| INSERT | Adds new records. |
| UPDATE | Modifies existing records. |
| DELETE | Removes records. |
| CREATE | Creates database objects. |
| ALTER | Modifies database structures. |
| DROP | Removes database objects. |
| TRUNCATE | Removes all records from a table. |

## 4. SELECT Statement

The SELECT statement retrieves data from a database table.

### Example

```sql
SELECT * FROM employees;
```

Retrieve specific columns:

```sql
SELECT employee_id, employee_name, email
FROM employees;
```

### Using WHERE

The WHERE clause filters records based on a condition.

```sql
SELECT *
FROM employees
WHERE employee_id = 101;
```

Retrieve active employees:

```sql
SELECT *
FROM employees
WHERE status = 'Active';
```

### Using ORDER BY

Sort records:

```sql
SELECT *
FROM employees
ORDER BY employee_name ASC;
```

Descending order:

```sql
SELECT *
FROM employees
ORDER BY created_at DESC;
```

### Using DISTINCT

Retrieve unique values:

```sql
SELECT DISTINCT department
FROM employees;
```

## 5. INSERT Statement

The INSERT statement adds new records to a database table.

### Example

```sql
INSERT INTO employees
(employee_id, employee_name, email, department, status)
VALUES
(101, 'Test User', 'test@example.com', 'QA', 'Active');
```

### Database Testing Validation

After inserting a record, verify that:

- The record is successfully created.
- All submitted values are stored correctly.
- Required fields contain valid values.
- Unique constraints are maintained.
- Default values are applied correctly.

## 6. UPDATE Statement

The UPDATE statement modifies existing records.

### Example

```sql
UPDATE employees
SET department = 'Development'
WHERE employee_id = 101;
```

### Database Testing Validation

- Verify the correct record is updated.
- Verify only the intended columns change.
- Confirm unrelated records remain unchanged.
- Validate updated timestamps where applicable.
- Verify invalid update requests are rejected.

Always use an appropriate WHERE condition when updating records.

## 7. DELETE Statement

The DELETE statement removes records from a database table.

### Example

```sql
DELETE FROM employees
WHERE employee_id = 101;
```

### Database Testing Validation

- Verify the intended record is removed.
- Confirm unrelated records remain unchanged.
- Validate dependent records and relationship behaviour.
- Verify soft-delete behaviour if supported.
- Check whether deleted records remain accessible through the application.

Use caution with DELETE statements, especially in shared or production databases.

## 8. SQL Operators

### Comparison Operators

| Operator | Meaning |
|---|---|
| = | Equal to |
| != or <> | Not equal to |
| > | Greater than |
| < | Less than |
| >= | Greater than or equal to |
| <= | Less than or equal to |

### Logical Operators

| Operator | Purpose |
|---|---|
| AND | All conditions must be true. |
| OR | At least one condition must be true. |
| NOT | Negates a condition. |

### Example

```sql
SELECT *
FROM employees
WHERE department = 'QA'
AND status = 'Active';
```

### BETWEEN

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 30000 AND 60000;
```

### IN

```sql
SELECT *
FROM employees
WHERE department IN ('QA', 'Development');
```

### LIKE

```sql
SELECT *
FROM employees
WHERE employee_name LIKE 'An%';
```

## 9. Aggregate Functions

Aggregate functions perform calculations on multiple records.

| Function | Purpose |
|---|---|
| COUNT() | Counts records. |
| SUM() | Calculates total. |
| AVG() | Calculates average. |
| MIN() | Returns minimum value. |
| MAX() | Returns maximum value. |

### Examples

Count employees:

```sql
SELECT COUNT(*)
FROM employees;
```

Count active employees:

```sql
SELECT COUNT(*)
FROM employees
WHERE status = 'Active';
```

Find average salary:

```sql
SELECT AVG(salary)
FROM employees;
```

Find highest salary:

```sql
SELECT MAX(salary)
FROM employees;
```

## 10. GROUP BY and HAVING

GROUP BY groups records based on common values.

### Example

Count employees by department:

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

HAVING filters grouped results.

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;
```

## 11. SQL JOIN Operations

JOIN operations retrieve related information from multiple tables.

Assume two illustrative tables:

**employees**

| employee_id | employee_name | department_id |
|---|---|---|
| 101 | Anil | 1 |
| 102 | Rahul | 2 |
| 103 | Priya | 1 |

**departments**

| department_id | department_name |
|---|---|
| 1 | QA |
| 2 | Development |
| 3 | HR |

### INNER JOIN

Returns records with matching values in both tables.

```sql
SELECT
    employees.employee_name,
    departments.department_name
FROM employees
INNER JOIN departments
ON employees.department_id = departments.department_id;
```

### LEFT JOIN

Returns all records from the left table and matching records from the right table.

```sql
SELECT
    employees.employee_name,
    departments.department_name
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.department_id;
```

### RIGHT JOIN

Returns all records from the right table and matching records from the left table.

```sql
SELECT
    employees.employee_name,
    departments.department_name
FROM employees
RIGHT JOIN departments
ON employees.department_id = departments.department_id;
```

### FULL OUTER JOIN

Returns matching and non-matching records from both tables.

```sql
SELECT
    employees.employee_name,
    departments.department_name
FROM employees
FULL OUTER JOIN departments
ON employees.department_id = departments.department_id;
```

Note: FULL OUTER JOIN is not directly supported by some database systems, including MySQL.

## 12. Database Testing Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| DB-001 | Verify newly created employee record | Record is stored correctly. |
| DB-002 | Verify employee update | Correct record is updated. |
| DB-003 | Verify employee deletion | Intended record is removed or marked deleted. |
| DB-004 | Check duplicate email | Duplicate is rejected if uniqueness is required. |
| DB-005 | Verify mandatory fields | Required fields cannot be stored as NULL. |
| DB-006 | Verify foreign key relationship | Invalid references are rejected. |
| DB-007 | Verify record count | Database count matches expected application data. |
| DB-008 | Verify status update | Correct status is stored. |
| DB-009 | Verify date and timestamp | Correct date and timezone handling is maintained. |
| DB-010 | Verify data consistency | Related records remain consistent. |
| DB-011 | Verify search results | Database results match application search results. |
| DB-012 | Verify role assignment | Correct role is associated with the user. |

## 13. Data Integrity Testing

Data integrity ensures that information remains accurate and consistent throughout its lifecycle.

### Primary Key

A primary key uniquely identifies each record.

Example:

```sql
SELECT employee_id, COUNT(*)
FROM employees
GROUP BY employee_id
HAVING COUNT(*) > 1;
```

This query identifies duplicate employee IDs if the database permits them.

### Duplicate Email Validation

```sql
SELECT email, COUNT(*)
FROM employees
GROUP BY email
HAVING COUNT(*) > 1;
```

### NULL Value Validation

```sql
SELECT *
FROM employees
WHERE email IS NULL;
```

### Foreign Key Validation

A foreign key maintains relationships between tables.

Example:

```sql
SELECT employees.*
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.department_id
WHERE departments.department_id IS NULL;
```

This query identifies employee records with no matching department.

## 14. API and Database Validation

Database validation can be used alongside API testing to verify whether API operations correctly update stored data.

### Example: Create Employee API

**API Request:**

```http
POST /api/employees
Content-Type: application/json
```

Request body:

```json
{
  "employee_name": "Test User",
  "email": "test@example.com",
  "department": "QA"
}
```

### Validation Approach

1. Send the API request.
2. Verify the API response status.
3. Retrieve the created employee record from the database.
4. Compare submitted values with stored values.
5. Verify generated identifiers and timestamps.
6. Check for duplicate or unexpected records.

The API response and database record should be consistent with the agreed application requirements.

## 15. Important Database Testing Concepts

| Concept | Description |
|---|---|
| Primary Key | Uniquely identifies a table record. |
| Foreign Key | Establishes a relationship between tables. |
| Unique Constraint | Prevents duplicate values in specified columns. |
| NOT NULL | Prevents NULL values in a column. |
| Default Value | Defines a value when none is provided. |
| Index | Helps improve data retrieval performance. |
| Transaction | Groups database operations into a logical unit. |
| Commit | Permanently saves a transaction. |
| Rollback | Reverses uncommitted transaction changes. |

## 16. SQL Transactions

Transactions help maintain data consistency when multiple database operations are performed together.

### Example

```sql
BEGIN TRANSACTION;

UPDATE employees
SET department = 'QA'
WHERE employee_id = 101;

COMMIT;
```

If validation fails before committing:

```sql
ROLLBACK;
```

Transaction syntax can vary between database systems.

## 17. Database Testing Best Practices

- Understand table structures and relationships before testing.
- Use SELECT queries to verify records.
- Validate both positive and negative scenarios.
- Check primary and foreign key constraints.
- Verify duplicate and NULL handling.
- Compare API responses with database records.
- Validate date, time, and timezone behaviour.
- Use controlled test data.
- Avoid destructive queries on shared environments.
- Use read-only access wherever possible.
- Never expose confidential database records or credentials.

## 18. Portfolio Summary

This section demonstrates SQL and database testing concepts relevant to QA engineering, including data retrieval, record validation, CRUD operations, joins, aggregate functions, data integrity, relational database validation, and API-to-database verification.

**Execution Status:** Illustrative SQL documentation. Queries have not been claimed as executed against a live database.
