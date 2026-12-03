
## 1. Core Concept

`WHERE` is used in SQL to **filter records based on specified conditions**. It returns only the rows that satisfy the given condition.

In simple words, `WHERE` helps us retrieve specific records instead of all records from a table.

## 2. Syntax

```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

## 3. Practical Example

Consider an `employees` table:

| employee_id | name | salary | department |
| --- | --- | --- | --- |
| 1 | Ravi | 30000 | IT |
| 2 | Kumar | 50000 | HR |
| 3 | Priya | 60000 | IT |
| 4 | Arun | 25000 | Finance |

**Requirement:** Fetch employees whose salary is greater than 30,000.

```sql
SELECT *
FROM employees
WHERE salary > 30000;
```

**Output:**

| employee_id | name | salary | department |
| --- | --- | --- | --- |
| 2 | Kumar | 50000 | HR |
| 3 | Priya | 60000 | IT |

Here:

- `WHERE` checks the salary condition for each row.
- Only employees satisfying the condition are returned.

## 4. When and Why Do We Use WHERE?

We use `WHERE` whenever we need to filter data.

Real-world examples:

```sql
-- Fetch employees from IT department
SELECT *
FROM employees
WHERE department = 'IT';

-- Fetch employees with salary between 30000 and 60000
SELECT *
FROM employees
WHERE salary BETWEEN 30000 AND 60000;

-- Fetch employees whose names start with 'A'
SELECT *
FROM employees
WHERE name LIKE 'A%';

-- Fetch employees from IT or HR
SELECT *
FROM employees
WHERE department IN ('IT', 'HR');
```

We can also use `WHERE` with `UPDATE` and `DELETE`:

```sql
-- Update a specific employee's salary
UPDATE employees
SET salary = 40000
WHERE employee_id = 1;

-- Delete a specific employee
DELETE FROM employees
WHERE employee_id = 4;
```

## 5. How Does WHERE Work?

1. SQL evaluates the `WHERE` condition for each row.
2. If the condition is TRUE, the row is included.
3. If FALSE or NULL (unknown), the row is excluded.

## 6. Important Interview Points

**Q1. Can we use multiple conditions in WHERE?**

Yes. Using `AND`, `OR`, and `NOT`.

```sql
SELECT *
FROM employees
WHERE department = 'IT'
AND salary > 40000;
```

**Q2. Can we use WHERE with aggregate functions like COUNT() and SUM()?**

No, aggregate conditions should generally be applied using `HAVING`.

**Q3. Can we use WHERE with UPDATE and DELETE?**

Yes. It helps modify or delete only the required records.

**Q4. What happens if we omit WHERE in UPDATE or DELETE?**

All rows in the table will be updated or deleted.

## 7. WHERE vs HAVING

| WHERE | HAVING |
| --- | --- |
| Filters individual rows | Filters grouped results |
| Applied before GROUP BY | Applied after GROUP BY |
| Cannot directly use aggregate functions | Can use aggregate functions |

Example:

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
WHERE salary > 30000
GROUP BY department
HAVING COUNT(*) > 1;
```

## 8. Common Mistakes

**1. Using `=` instead of `IS NULL`**

Incorrect:

```sql
WHERE department = NULL;
```

Correct:

```sql
WHERE department IS NULL;
```

**2. Forgetting WHERE in UPDATE or DELETE**

Always verify the condition before executing these statements.

**3. Using incorrect string quotes**

```sql
WHERE department = 'IT';
```

Use single quotes for string values in PostgreSQL.

## 9. Best Practices

- Use appropriate conditions to retrieve only required records.
- Use indexed columns in filtering when appropriate.
- Use `IS NULL` and `IS NOT NULL` for NULL checks.
- Use parameterized queries in application code to prevent SQL injection.
- Always verify your `WHERE` condition before executing UPDATE or DELETE.

**Remember:** `WHERE` filters rows based on conditions. It is one of the most frequently used clauses in SQL and is essential for SELECT, UPDATE, and DELETE operations.

* * *

**You:**

Thanks! Is there anything else important I should know about this topic that we haven't covered yet?

Follow these guidelines:

1\. Cover any important concepts, additional methods, best practices, and commonly overlooked details.
2\. Explain each concept in simple, beginner-friendly English.
3\. Provide as many small, practical code examples as possible.
4\. Explain when, why, and where each concept is used.
5\. Include important interview-related points wherever relevant.
6\. Avoid repeating concepts already explained.
7\. Keep explanations clear, concise, and easy to understand.

Goal: Help me gain a complete practical understanding of this topic and prepare confidently for technical interviews.

* * *

**ChatGPT:**

Yes! There are a few important `WHERE` concepts that are worth learning for real-world development and SQL interviews. Let's cover the commonly overlooked ones without repeating the basics.

## 1. AND vs OR — Operator Precedence

When combining multiple conditions, SQL evaluates `AND` before `OR`.

**Example:**

```sql
SELECT *
FROM employees
WHERE department = 'IT'
OR department = 'HR'
AND salary > 40000;
```

SQL interprets this as:

```sql
WHERE department = 'IT'
OR (department = 'HR' AND salary > 40000);
```

If you want both departments to have salaries above 40,000:

```sql
SELECT *
FROM employees
WHERE (department = 'IT' OR department = 'HR')
AND salary > 40000;
```

**Best practice:** Use parentheses to make conditions clear and avoid unexpected results.

## 2. NOT IN vs NOT EXISTS

Both can be used to exclude matching records.

**Using NOT IN:**

```sql
SELECT *
FROM employees
WHERE department_id NOT IN (2, 3);
```

**Using NOT EXISTS:**

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

**Important difference:**

- `NOT IN` can produce unexpected results if its list or subquery contains NULL.
- `NOT EXISTS` handles this situation more safely for exclusion checks.

Use `NOT EXISTS` when checking whether a matching record does not exist in another table.

## 3. EXISTS and WHERE

`EXISTS` checks whether a subquery returns at least one row.

**Example:** Find employees who belong to an existing department.

```sql
SELECT *
FROM employees e
WHERE EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

**When to use:**

- Checking whether related records exist.
- Finding customers who have placed orders.
- Finding employees who have assigned projects.

Interview point: `EXISTS` checks for the existence of rows, not their actual values.

## 4. Filtering Dates Using WHERE

Date filtering is very common in real-world applications.

**Example: Fetch orders placed during 2026.**

```sql
SELECT *
FROM orders
WHERE order_date >= DATE '2026-01-01'
AND order_date < DATE '2027-01-01';
```

Why use this approach?

- It includes all dates in 2026.
- It works correctly when `order_date` contains a timestamp.
- It avoids missing records on the last day.

**Best practice:** Prefer date ranges over applying functions to indexed date columns.

Avoid:

```sql
WHERE EXTRACT(YEAR FROM order_date) = 2026;
```

## 5. CASE Expressions Inside WHERE

You can use conditional logic with `CASE`.

```sql
SELECT *
FROM employees
WHERE
    CASE
        WHEN department = 'IT' THEN salary > 40000
        ELSE salary > 30000
    END;
```

This applies different salary conditions depending on the department.

Use it when filtering rules depend on different conditions. However, ordinary `AND` and `OR` conditions are often easier to read.

## 6. Filtering Using Subqueries

You can use a subquery inside `WHERE` to filter records based on another query's result.

**Example: Find employees earning more than the average salary.**

```sql
SELECT *
FROM employees
WHERE salary >
(
    SELECT AVG(salary)
    FROM employees
);
```

**When to use:** When the filtering condition depends on calculated values or data from another query.

## 7. WHERE with Multiple Columns

You can compare multiple columns together using row comparisons in PostgreSQL.

```sql
SELECT *
FROM employees
WHERE (department_id, salary) IN
(
    (1, 50000),
    (2, 60000)
);
```

This returns employees matching either combination.

Useful when filtering based on multiple column combinations.

## 8. Filtering with BETWEEN — Important Detail

`BETWEEN` includes both boundary values.

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 30000 AND 50000;
```

Equivalent to:

```sql
WHERE salary >= 30000
AND salary <= 50000;
```

**Interview point:** `BETWEEN` is inclusive.

## 9. NULL and Three-Valued Logic

SQL conditions can produce three results:

- TRUE
- FALSE
- UNKNOWN

For example:

```sql
SELECT *
FROM employees
WHERE salary > NULL;
```

This doesn't return rows because the comparison produces UNKNOWN.

To handle NULL values:

```sql
SELECT *
FROM employees
WHERE salary IS NOT NULL;
```

Another important example:

```sql
SELECT *
FROM employees
WHERE salary IS DISTINCT FROM 50000;
```

`IS DISTINCT FROM` compares values while treating NULL as a comparable value.

In PostgreSQL, this is useful when NULL-safe comparisons are required.

## 10. WHERE and Index Performance

Indexes can improve filtering performance.

Suppose we frequently search employees by `department_id`.

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

Now:

```sql
SELECT *
FROM employees
WHERE department_id = 2;
```

PostgreSQL may use the index to find matching rows faster.

Check the execution plan:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department_id = 2;
```

**Important:** An index doesn't guarantee faster execution. PostgreSQL chooses between an index scan and sequential scan depending on the query and data distribution.

## 11. Parameterized WHERE Conditions

When writing SQL queries in ASP.NET Core applications, avoid directly concatenating user input.

(Avoid)

```csharp
string query = "SELECT * FROM employees WHERE employee_id = " + employeeId;
```

(Recommended)

```sql
SELECT *
FROM employees
WHERE employee_id = @employeeId;
```

Pass `employeeId` as a parameter through your database library.

Benefits:

- Helps prevent SQL injection.
- Handles values safely.
- Improves query reliability.

---

## 12. Important Interview Questions

| Interview question | Key answer |
| --- | --- |
| Does WHERE support aggregate functions directly? | No, use HAVING for aggregate filtering. |
| What is operator precedence? | AND is evaluated before OR. |
| Is BETWEEN inclusive? | Yes, both boundaries are included. |
| Can WHERE contain subqueries? | Yes. |
| What is EXISTS used for? | Checking whether matching rows exist. |
| Can WHERE filter NULL values? | Yes, using IS NULL / IS NOT NULL. |
| Can WHERE use multiple columns? | Yes. |
| Does WHERE always use an index? | No, the query optimizer decides. |
| What happens if WHERE is omitted in DELETE? | All rows are deleted. |

## 13. Quick Practical Exercises

Try writing these queries yourself using `employees`, `departments`, and `orders` tables.

**1. Find employees whose salary is greater than 40,000 and who belong to the IT department.**

**2. Find employees who don't belong to departments 1, 2, or 3.**

**3. Find employees earning more than the company's average salary.**

**4. Find employees who don't have a matching department.**

* * *

**You:**

1. SELECT \* FROM employees where salary > 40000 AND department = 'IT';

* * *

**ChatGPT:**

(Correct!)

Your query is absolutely correct.

```sql
SELECT *
FROM employees
WHERE salary > 40000
AND department = 'IT';
```

**Explanation:**

- `salary > 40000` → Filters employees earning more than 40,000.
- `department = 'IT'` → Filters employees belonging to the IT department.
- `AND` → Both conditions must be TRUE.

**Interview point:** When using `AND`, a row is returned only when all specified conditions are satisfied.

Great! Move on to Question 2.

* * *

**You:**

select * from employess where department NOT IN (1,2,3);

* * *

**ChatGPT:**

(Correct logic!)  Just one spelling correction.

You wrote `employess`. It should be `employees`.

**Correct query:**

```sql
SELECT *
FROM employees
WHERE department NOT IN (1, 2, 3);
```

**Explanation:**

- `NOT IN (1, 2, 3)` excludes records matching these values.
- Returns employees whose department is not 1, 2, or 3.

**Small improvement:** If `department` is a text column, use:

```sql
WHERE department NOT IN ('IT', 'HR', 'Finance');
```

**Important interview point:** If the column contains `NULL`, `NOT IN` will not return those NULL rows. Use `OR department IS NULL` if you want to include them.

Great! Try Question 3.

* * *

**You:**

select * from employees where salary > (select sum(salary)/count(*) from employees);

* * *

**ChatGPT:**

(Correct!)  Your query is logically correct.

```sql
SELECT *
FROM employees
WHERE salary > (SELECT SUM(salary) / COUNT(*) FROM employees);
```

**Explanation:**

- `SUM(salary)` calculates the total salary.
- `COUNT(*)` counts all employee records.
- `SUM(salary) / COUNT(*)` calculates the average salary.
- The outer query returns employees earning more than that average.

**Better approach:** Use the built-in `AVG()` aggregate function.

```sql
SELECT *
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

**Interview point:** `AVG()` ignores NULL salary values, whereas `COUNT(*)` counts rows even when their salary is NULL. Therefore, your original calculation may produce a different result if salary contains NULL values.

Great work! Try Question 4.

* * *

**You:**

4. select \* from employees e left join department d where e.departmentId <> d.departmentId and e.departmentId is not null;

* * *

**ChatGPT:**

(Needs correction)

Your approach is close, but there are two issues:

1. You need an `ON` condition to connect the two tables.
2. For finding employees who don't have a matching department, use `NOT EXISTS` or a `LEFT JOIN` with `IS NULL`.

### Correct query using LEFT JOIN

```sql
SELECT e.*
FROM employees e
LEFT JOIN departments d
ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

### Explanation

- `LEFT JOIN` returns all employees, including those without a matching department.
- `ON` matches employees with their respective departments.
- `WHERE d.department_id IS NULL` identifies employees without a matching department.

### Alternative using NOT EXISTS

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

**Interview point:** Both approaches can find employees without matching departments. `NOT EXISTS` is often clearer when checking whether a related record exists.

**One important distinction:** These queries also include employees whose `department_id` is NULL. If you want to exclude them, add:

```sql
AND e.department_id IS NOT NULL
```

Good attempt! You've now covered an important real-world SQL scenario: finding records without matching records in another table.

* * *

**You:**

can you explain this query simply to understand easily. so i can use not exists perfectly in future. i did not understand yet.
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);

* * *

**ChatGPT:**

Absolutely! Let's understand `NOT EXISTS` step by step with a simple real-world example. Once you understand the logic, you'll be able to use it confidently in future SQL queries.

## 1. First, understand the requirement

Suppose we have two tables.

**employees**

| employee_id | name | department_id |
| --- | --- | --- |
| 1 | Ravi | 101 |
| 2 | Kumar | 102 |
| 3 | Priya | 103 |
| 4 | Arun | 105 |
| 5 | Raju | NULL |

**departments**

| department_id | department_name |
| --- | --- |
| 101 | IT |
| 102 | HR |
| 103 | Finance |
| 104 | Marketing |

**Question:** Find employees who don't have a matching department.

Look at the data:

- Ravi → Department 101 exists.
- Kumar → Department 102 exists.
- Priya → Department 103 exists.
- Arun → Department 105 doesn't exist.
- Raju → Department ID is NULL.

So, we want Arun and Raju.

## 2. Understand EXISTS first

`EXISTS` checks whether a subquery returns at least one row.

Example:

```sql
SELECT *
FROM employees e
WHERE EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

This returns employees who have a matching department.

In simple words:

**Does this employee's department exist in the departments table?**

- Yes → Return employee.
- No → Don't return employee.

## 3. Now understand NOT EXISTS

`NOT EXISTS` does exactly the opposite.

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

In simple words:

**Return employees whose department does NOT exist in the departments table.**

- Matching department found → Don't return employee.
- No matching department found → Return employee.

## 4. How does this query work internally?

Let's understand it using each employee.

**Employee 1: Ravi**

`e.department_id = 101` · (Match found)

Department 101 exists. NOT EXISTS is FALSE, so Ravi is excluded.

---

**Employee 2: Kumar**

`e.department_id = 102` · (Match found)

Department 102 exists. Kumar is excluded.

---

**Employee 3: Priya**

`e.department_id = 103` · (Match found)

Department 103 exists. Priya is excluded.

---

**Employee 4: Arun**

`e.department_id = 105` · (No match)

NOT EXISTS is TRUE → Arun is returned.

---

**Employee 5: Raju**

`e.department_id = NULL` · (No match)

NOT EXISTS is TRUE → Raju is returned.

**Final output:**

| employee_id | name | department_id |
| --- | --- | --- |
| 4 | Arun | 105 |
| 5 | Raju | NULL |

## 5. Understand each line of the query

```sql
SELECT *
FROM employees e
```

Fetch employees. `e` is an alias for the employees table.

```sql
WHERE NOT EXISTS
```

Check whether the following subquery returns zero rows.

```sql
SELECT 1
FROM departments d
```

Check the departments table. `d` is its alias.

Why `SELECT 1`?

We only need to check whether a matching row exists. We don't need actual department details.

```sql
WHERE d.department_id = e.department_id
```

This is the most important line.

It compares:

- `d.department_id` → Department ID from departments table.
- `e.department_id` → Department ID from the current employee.

If a matching department is found, the subquery returns a row.

If no matching department is found, the subquery returns nothing.

## 6. The most important concept: Correlated Subquery

Our query uses a **correlated subquery**.

Why?

Because the inner query references `e.department_id` from the outer query.

In simple terms:

The inner query depends on the current employee being checked by the outer query.

Think of it like this:

**Simple execution flow**

**Outer query**

Get one employee

↓

**Inner query**

Check whether that employee's department exists

↓

**Match found**

Exclude employee

**No match**

Include employee

This is a logical way to understand the query. PostgreSQL's optimizer may execute it differently for better performance.

## 7. Where can you use NOT EXISTS in real-world applications?

These are common scenarios.

**Example 1: Customers who have never placed an order**

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS
(
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

**Example 2: Products that have never been sold**

```sql
SELECT *
FROM products p
WHERE NOT EXISTS
(
    SELECT 1
    FROM order_items oi
    WHERE oi.product_id = p.product_id
);
```

**Example 3: Employees who don't have assigned projects**

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM employee_projects ep
    WHERE ep.employee_id = e.employee_id
);
```

Notice the common pattern in all three queries.

You are checking whether a related record does not exist.

## 8. Practice: Test your understanding

**Question 1. Find customers who have never placed an order.**

- [ ] EXISTS

- [ ] NOT EXISTS

---

**Question 2. Find employees who have at least one assigned project.**

- [ ] EXISTS

- [ ] NOT EXISTS

---

**Question 3. Find products that are not available in inventory.**

- [ ] EXISTS

- [ ] NOT EXISTS

Check answers

---

## Remember this simple rule

**EXISTS**

Returns records when a matching record **exists**.

---

**NOT EXISTS**

Returns records when a matching record **does not exist**.

**My interview tip:** Whenever you see a question containing phrases like *never purchased, no matching record, not assigned, without orders, doesn't exist*, immediately think about `NOT EXISTS`.

Once you master this pattern, you'll be able to solve many SQL interview questions easily.

* * *

**You:**

yeah, i need this interview tips more. can you please give on it.

* * *

**ChatGPT:**

Absolutely! These are the kinds of small interview tricks that help you identify the correct SQL concept immediately instead of struggling to write a query.

Let's build a **SQL Interview Keyword → Concept Cheat Sheet**, starting with `EXISTS`, `NOT EXISTS`, JOINs, filtering, aggregation, and subqueries.

# 1. SQL keywords to identify the correct concept

## A. EXISTS and NOT EXISTS

| Interview question contains | Think about |
| --- | --- |
| Customers who have placed orders | `EXISTS` |
| Customers who never placed orders | `NOT EXISTS` |
| Employees without projects | `NOT EXISTS` |
| Products that have been sold | `EXISTS` |
| Products never sold | `NOT EXISTS` |
| Records with matching records | `EXISTS` |
| Records without matching records | `NOT EXISTS` |

**Easy trick:**

- Has / At least one / Any matching record → `EXISTS`
- Never / Without / No matching record → `NOT EXISTS`

## B. JOIN concepts

| Interview question contains | Think about |
| --- | --- |
| Combine data from two tables | `INNER JOIN` |
| All records from the first table | `LEFT JOIN` |
| Records without matching records | `LEFT JOIN + IS NULL` |
| All records from both tables | `FULL OUTER JOIN` |
| Match records from the same table | `SELF JOIN` |
| Every possible combination | `CROSS JOIN` |

Example: Find employees without matching departments.

```sql
SELECT e.*
FROM employees e
LEFT JOIN departments d
ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

## C. WHERE and HAVING

| Interview question contains | Think about |
| --- | --- |
| Filter individual records | `WHERE` |
| Filter grouped records | `HAVING` |
| Departments having more than 5 employees | `GROUP BY + HAVING` |
| Employees earning above 50,000 | `WHERE` |
| Departments with average salary above 60,000 | `HAVING` |

Example:

```sql
SELECT department_id, COUNT(*) AS total
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

## D. Aggregate functions

| Interview question contains | Think about |
| --- | --- |
| Total salary | `SUM()` |
| Average salary | `AVG()` |
| Number of records | `COUNT()` |
| Highest salary | `MAX()` |
| Lowest salary | `MIN()` |
| Unique departments | `DISTINCT` |

Example:

```sql
SELECT department_id, MAX(salary)
FROM employees
GROUP BY department_id;
```

# 2. Common interview question patterns

These are especially important for .NET Full Stack Developer interviews.

| Interview question | SQL concept |
| --- | --- |
| Second highest salary | Subquery / `DENSE_RANK()` |
| Nth highest salary | `DENSE_RANK()` |
| Highest salary in each department | `PARTITION BY` |
| Duplicate records | `GROUP BY + HAVING` |
| Employees earning above average salary | Subquery + `AVG()` |
| Customers who never ordered | `NOT EXISTS` |
| Latest order for each customer | `ROW_NUMBER()` |
| First and last purchase date | `MIN()` / `MAX()` |
| Month-over-month sales growth | `LAG()` |
| Running total of sales | `SUM() OVER()` |
| Find missing records between tables | `NOT EXISTS` / `LEFT JOIN` |
| Find consecutive records | Window functions |
| Find employees with the same salary | Self-join / `GROUP BY` |

# 3. Important SQL interview keywords

Pay attention to these words in interview questions.

| Keyword in question | SQL technique |
| --- | --- |
| Unique | `DISTINCT` |
| Duplicate | `GROUP BY + HAVING` |
| Between two values | `BETWEEN` |
| Starts with | `LIKE 'A%'` |
| Ends with | `LIKE '%A'` |
| Contains | `LIKE '%A%'` |
| Does not match | `<>` |
| Any of these values | `IN` |
| None of these values | `NOT IN` |
| Missing / NULL | `IS NULL` |
| Top N records | `LIMIT` |
| Skip first N records | `OFFSET` |
| Previous row | `LAG()` |
| Next row | `LEAD()` |
| Rank records | `RANK()` / `DENSE_RANK()` |
| Conditional output | `CASE WHEN` |

# 4. Five important tricks interviewers expect you to know

**Trick 1: Second highest distinct salary**

```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Trick 2: Find duplicate salaries**

```sql
SELECT salary, COUNT(*)
FROM employees
GROUP BY salary
HAVING COUNT(*) > 1;
```

**Trick 3: Find employees earning more than their department average**

```sql
SELECT *
FROM employees e
WHERE salary >
(
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**Trick 4: Find employees who have no department**

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

**Trick 5: Find the latest order for each customer**

```sql
SELECT *
FROM
(
    SELECT *,
           ROW_NUMBER() OVER
           (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM orders
) t
WHERE rn = 1;
```

# 5. Practice identifying SQL concepts

Before writing a query, identify which concept is needed.

**SQL concept identification test** · (8 questions)

Choose the SQL concept that best solves each requirement.

**Q1. Find customers who have never placed an order.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q2. Find the third highest distinct salary.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q3. Find departments having more than 10 employees.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q4. Find employees whose salary is greater than their department's average salary.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q5. Find the previous month's sales.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q6. Find duplicate email addresses.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q7. Find employees without assigned projects.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q8. Calculate running total of sales.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

Check my answers

# 6. My most important interview advice

Whenever an interviewer gives you a SQL problem, follow this order:

1. **Understand the requirement:** What records do they actually want?
2. **Identify keywords:** Never, duplicate, highest, latest, previous, average, etc.
3. **Identify the tables:** Which tables contain the required information?
4. **Choose the concept:** JOIN, EXISTS, GROUP BY, subquery, or window function.
5. **Handle edge cases:** NULL values, duplicate values, and ties.
6. **Write and verify the query:** Test it against sample data.

**One important tip:** Don't memorize SQL queries. Learn to recognize the problem pattern. The same SQL concept can solve many differently worded interview questions.

My suggestion is to master these topics in this order: `WHERE` → `JOINs` → `GROUP BY / HAVING` → `Subqueries` → `EXISTS / NOT EXISTS` → `CTEs` → `Window Functions`.

---
title: "Explain SQL WHERE"
source: "https://chatgpt.com/g/g-p-692716567b908191bd17872cdc43dd9f-sql/c/6b1172dc-a490-83ec-a701-fe28f2762940"
---

**You:**

Explain WHERE in SQL in a simple, short, and precise way.

Follow these rules:

1. Core concept: Explain what it is in 2–3 simple sentences.
2. Syntax: Show the basic SQL syntax if applicable.
3. Code example: Provide one small, practical SQL query with sample data if needed. Explain the important parts briefly.
4. When and why: Explain when, why, and where we use it in real-world database applications.
5. How it works: Briefly explain its working mechanism if understanding it is important.
6. Interview points: Include important SQL interview questions or points wherever relevant.
7. Related concepts: Explain important differences from similar SQL concepts when necessary.
8. Common mistakes: Highlight important mistakes developers should avoid, if applicable.
9. Best practices: Mention essential SQL best practices without overcomplicating the explanation.

Instructions:

- Use simple, beginner-friendly English.
- Keep explanations short, clear, and technically accurate.
- Prefer practical SQL queries over theoretical explanations.
- Use PostgreSQL-compatible syntax and examples.
- Mention differences between PostgreSQL and SQL Server only when relevant.
- Avoid lengthy explanations, unnecessary details, and complex terminology.
- Don't repeat information unnecessarily.
- Don't force additional sections when they aren't relevant.

Goal: Help me understand SQL concepts clearly, write queries confidently, use them in real-world applications, and answer SQL interview questions effectively.

* * *

**ChatGPT:**

## 1. Core Concept

`WHERE` is used in SQL to **filter records based on specified conditions**. It returns only the rows that satisfy the given condition.

In simple words, `WHERE` helps us retrieve specific records instead of all records from a table.

## 2. Syntax

```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

## 3. Practical Example

Consider an `employees` table:

| employee_id | name | salary | department |
| --- | --- | --- | --- |
| 1 | Ravi | 30000 | IT |
| 2 | Kumar | 50000 | HR |
| 3 | Priya | 60000 | IT |
| 4 | Arun | 25000 | Finance |

**Requirement:** Fetch employees whose salary is greater than 30,000.

```sql
SELECT *
FROM employees
WHERE salary > 30000;
```

**Output:**

| employee_id | name | salary | department |
| --- | --- | --- | --- |
| 2 | Kumar | 50000 | HR |
| 3 | Priya | 60000 | IT |

Here:

- `WHERE` checks the salary condition for each row.
- Only employees satisfying the condition are returned.

## 4. When and Why Do We Use WHERE?

We use `WHERE` whenever we need to filter data.

Real-world examples:

```sql
-- Fetch employees from IT department
SELECT *
FROM employees
WHERE department = 'IT';

-- Fetch employees with salary between 30000 and 60000
SELECT *
FROM employees
WHERE salary BETWEEN 30000 AND 60000;

-- Fetch employees whose names start with 'A'
SELECT *
FROM employees
WHERE name LIKE 'A%';

-- Fetch employees from IT or HR
SELECT *
FROM employees
WHERE department IN ('IT', 'HR');
```

We can also use `WHERE` with `UPDATE` and `DELETE`:

```sql
-- Update a specific employee's salary
UPDATE employees
SET salary = 40000
WHERE employee_id = 1;

-- Delete a specific employee
DELETE FROM employees
WHERE employee_id = 4;
```

## 5. How Does WHERE Work?

1. SQL evaluates the `WHERE` condition for each row.
2. If the condition is TRUE, the row is included.
3. If FALSE or NULL (unknown), the row is excluded.

## 6. Important Interview Points

**Q1. Can we use multiple conditions in WHERE?**

Yes. Using `AND`, `OR`, and `NOT`.

```sql
SELECT *
FROM employees
WHERE department = 'IT'
AND salary > 40000;
```

**Q2. Can we use WHERE with aggregate functions like COUNT() and SUM()?**

No, aggregate conditions should generally be applied using `HAVING`.

**Q3. Can we use WHERE with UPDATE and DELETE?**

Yes. It helps modify or delete only the required records.

**Q4. What happens if we omit WHERE in UPDATE or DELETE?**

All rows in the table will be updated or deleted.

## 7. WHERE vs HAVING

| WHERE | HAVING |
| --- | --- |
| Filters individual rows | Filters grouped results |
| Applied before GROUP BY | Applied after GROUP BY |
| Cannot directly use aggregate functions | Can use aggregate functions |

Example:

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
WHERE salary > 30000
GROUP BY department
HAVING COUNT(*) > 1;
```

## 8. Common Mistakes

**1. Using `=` instead of `IS NULL`**

Incorrect:

```sql
WHERE department = NULL;
```

Correct:

```sql
WHERE department IS NULL;
```

**2. Forgetting WHERE in UPDATE or DELETE**

Always verify the condition before executing these statements.

**3. Using incorrect string quotes**

```sql
WHERE department = 'IT';
```

Use single quotes for string values in PostgreSQL.

## 9. Best Practices

- Use appropriate conditions to retrieve only required records.
- Use indexed columns in filtering when appropriate.
- Use `IS NULL` and `IS NOT NULL` for NULL checks.
- Use parameterized queries in application code to prevent SQL injection.
- Always verify your `WHERE` condition before executing UPDATE or DELETE.

**Remember:** `WHERE` filters rows based on conditions. It is one of the most frequently used clauses in SQL and is essential for SELECT, UPDATE, and DELETE operations.

* * *

**You:**

Thanks! Is there anything else important I should know about this topic that we haven't covered yet?

Follow these guidelines:

1\. Cover any important concepts, additional methods, best practices, and commonly overlooked details.
2\. Explain each concept in simple, beginner-friendly English.
3\. Provide as many small, practical code examples as possible.
4\. Explain when, why, and where each concept is used.
5\. Include important interview-related points wherever relevant.
6\. Avoid repeating concepts already explained.
7\. Keep explanations clear, concise, and easy to understand.

Goal: Help me gain a complete practical understanding of this topic and prepare confidently for technical interviews.

* * *

**ChatGPT:**

Yes! There are a few important `WHERE` concepts that are worth learning for real-world development and SQL interviews. Let's cover the commonly overlooked ones without repeating the basics.

## 1. AND vs OR — Operator Precedence

When combining multiple conditions, SQL evaluates `AND` before `OR`.

**Example:**

```sql
SELECT *
FROM employees
WHERE department = 'IT'
OR department = 'HR'
AND salary > 40000;
```

SQL interprets this as:

```sql
WHERE department = 'IT'
OR (department = 'HR' AND salary > 40000);
```

If you want both departments to have salaries above 40,000:

```sql
SELECT *
FROM employees
WHERE (department = 'IT' OR department = 'HR')
AND salary > 40000;
```

**Best practice:** Use parentheses to make conditions clear and avoid unexpected results.

## 2. NOT IN vs NOT EXISTS

Both can be used to exclude matching records.

**Using NOT IN:**

```sql
SELECT *
FROM employees
WHERE department_id NOT IN (2, 3);
```

**Using NOT EXISTS:**

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

**Important difference:**

- `NOT IN` can produce unexpected results if its list or subquery contains NULL.
- `NOT EXISTS` handles this situation more safely for exclusion checks.

Use `NOT EXISTS` when checking whether a matching record does not exist in another table.

## 3. EXISTS and WHERE

`EXISTS` checks whether a subquery returns at least one row.

**Example:** Find employees who belong to an existing department.

```sql
SELECT *
FROM employees e
WHERE EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

**When to use:**

- Checking whether related records exist.
- Finding customers who have placed orders.
- Finding employees who have assigned projects.

Interview point: `EXISTS` checks for the existence of rows, not their actual values.

## 4. Filtering Dates Using WHERE

Date filtering is very common in real-world applications.

**Example: Fetch orders placed during 2026.**

```sql
SELECT *
FROM orders
WHERE order_date >= DATE '2026-01-01'
AND order_date < DATE '2027-01-01';
```

Why use this approach?

- It includes all dates in 2026.
- It works correctly when `order_date` contains a timestamp.
- It avoids missing records on the last day.

**Best practice:** Prefer date ranges over applying functions to indexed date columns.

Avoid:

```sql
WHERE EXTRACT(YEAR FROM order_date) = 2026;
```

## 5. CASE Expressions Inside WHERE

You can use conditional logic with `CASE`.

```sql
SELECT *
FROM employees
WHERE
    CASE
        WHEN department = 'IT' THEN salary > 40000
        ELSE salary > 30000
    END;
```

This applies different salary conditions depending on the department.

Use it when filtering rules depend on different conditions. However, ordinary `AND` and `OR` conditions are often easier to read.

## 6. Filtering Using Subqueries

You can use a subquery inside `WHERE` to filter records based on another query's result.

**Example: Find employees earning more than the average salary.**

```sql
SELECT *
FROM employees
WHERE salary >
(
    SELECT AVG(salary)
    FROM employees
);
```

**When to use:** When the filtering condition depends on calculated values or data from another query.

## 7. WHERE with Multiple Columns

You can compare multiple columns together using row comparisons in PostgreSQL.

```sql
SELECT *
FROM employees
WHERE (department_id, salary) IN
(
    (1, 50000),
    (2, 60000)
);
```

This returns employees matching either combination.

Useful when filtering based on multiple column combinations.

## 8. Filtering with BETWEEN — Important Detail

`BETWEEN` includes both boundary values.

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 30000 AND 50000;
```

Equivalent to:

```sql
WHERE salary >= 30000
AND salary <= 50000;
```

**Interview point:** `BETWEEN` is inclusive.

## 9. NULL and Three-Valued Logic

SQL conditions can produce three results:

- TRUE
- FALSE
- UNKNOWN

For example:

```sql
SELECT *
FROM employees
WHERE salary > NULL;
```

This doesn't return rows because the comparison produces UNKNOWN.

To handle NULL values:

```sql
SELECT *
FROM employees
WHERE salary IS NOT NULL;
```

Another important example:

```sql
SELECT *
FROM employees
WHERE salary IS DISTINCT FROM 50000;
```

`IS DISTINCT FROM` compares values while treating NULL as a comparable value.

In PostgreSQL, this is useful when NULL-safe comparisons are required.

## 10. WHERE and Index Performance

Indexes can improve filtering performance.

Suppose we frequently search employees by `department_id`.

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

Now:

```sql
SELECT *
FROM employees
WHERE department_id = 2;
```

PostgreSQL may use the index to find matching rows faster.

Check the execution plan:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department_id = 2;
```

**Important:** An index doesn't guarantee faster execution. PostgreSQL chooses between an index scan and sequential scan depending on the query and data distribution.

## 11. Parameterized WHERE Conditions

When writing SQL queries in ASP.NET Core applications, avoid directly concatenating user input.

(Avoid)

```csharp
string query = "SELECT * FROM employees WHERE employee_id = " + employeeId;
```

(Recommended)

```sql
SELECT *
FROM employees
WHERE employee_id = @employeeId;
```

Pass `employeeId` as a parameter through your database library.

Benefits:

- Helps prevent SQL injection.
- Handles values safely.
- Improves query reliability.

---

## 12. Important Interview Questions

| Interview question | Key answer |
| --- | --- |
| Does WHERE support aggregate functions directly? | No, use HAVING for aggregate filtering. |
| What is operator precedence? | AND is evaluated before OR. |
| Is BETWEEN inclusive? | Yes, both boundaries are included. |
| Can WHERE contain subqueries? | Yes. |
| What is EXISTS used for? | Checking whether matching rows exist. |
| Can WHERE filter NULL values? | Yes, using IS NULL / IS NOT NULL. |
| Can WHERE use multiple columns? | Yes. |
| Does WHERE always use an index? | No, the query optimizer decides. |
| What happens if WHERE is omitted in DELETE? | All rows are deleted. |

## 13. Quick Practical Exercises

Try writing these queries yourself using `employees`, `departments`, and `orders` tables.

**1. Find employees whose salary is greater than 40,000 and who belong to the IT department.**

**2. Find employees who don't belong to departments 1, 2, or 3.**

**3. Find employees earning more than the company's average salary.**

**4. Find employees who don't have a matching department.**

* * *

**You:**

1. SELECT \* FROM employees where salary > 40000 AND department = 'IT';

* * *

**ChatGPT:**

(Correct!)

Your query is absolutely correct.

```sql
SELECT *
FROM employees
WHERE salary > 40000
AND department = 'IT';
```

**Explanation:**

- `salary > 40000` → Filters employees earning more than 40,000.
- `department = 'IT'` → Filters employees belonging to the IT department.
- `AND` → Both conditions must be TRUE.

**Interview point:** When using `AND`, a row is returned only when all specified conditions are satisfied.

Great! Move on to Question 2.

* * *

**You:**

select * from employess where department NOT IN (1,2,3);

* * *

**ChatGPT:**

(Correct logic!)  Just one spelling correction.

You wrote `employess`. It should be `employees`.

**Correct query:**

```sql
SELECT *
FROM employees
WHERE department NOT IN (1, 2, 3);
```

**Explanation:**

- `NOT IN (1, 2, 3)` excludes records matching these values.
- Returns employees whose department is not 1, 2, or 3.

**Small improvement:** If `department` is a text column, use:

```sql
WHERE department NOT IN ('IT', 'HR', 'Finance');
```

**Important interview point:** If the column contains `NULL`, `NOT IN` will not return those NULL rows. Use `OR department IS NULL` if you want to include them.

Great! Try Question 3.

* * *

**You:**

select * from employees where salary > (select sum(salary)/count(*) from employees);

* * *

**ChatGPT:**

(Correct!)  Your query is logically correct.

```sql
SELECT *
FROM employees
WHERE salary > (SELECT SUM(salary) / COUNT(*) FROM employees);
```

**Explanation:**

- `SUM(salary)` calculates the total salary.
- `COUNT(*)` counts all employee records.
- `SUM(salary) / COUNT(*)` calculates the average salary.
- The outer query returns employees earning more than that average.

**Better approach:** Use the built-in `AVG()` aggregate function.

```sql
SELECT *
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

**Interview point:** `AVG()` ignores NULL salary values, whereas `COUNT(*)` counts rows even when their salary is NULL. Therefore, your original calculation may produce a different result if salary contains NULL values.

Great work! Try Question 4.

* * *

**You:**

4. select \* from employees e left join department d where e.departmentId <> d.departmentId and e.departmentId is not null;

* * *

**ChatGPT:**

(Needs correction)

Your approach is close, but there are two issues:

1. You need an `ON` condition to connect the two tables.
2. For finding employees who don't have a matching department, use `NOT EXISTS` or a `LEFT JOIN` with `IS NULL`.

### Correct query using LEFT JOIN

```sql
SELECT e.*
FROM employees e
LEFT JOIN departments d
ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

### Explanation

- `LEFT JOIN` returns all employees, including those without a matching department.
- `ON` matches employees with their respective departments.
- `WHERE d.department_id IS NULL` identifies employees without a matching department.

### Alternative using NOT EXISTS

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

**Interview point:** Both approaches can find employees without matching departments. `NOT EXISTS` is often clearer when checking whether a related record exists.

**One important distinction:** These queries also include employees whose `department_id` is NULL. If you want to exclude them, add:

```sql
AND e.department_id IS NOT NULL
```

Good attempt! You've now covered an important real-world SQL scenario: finding records without matching records in another table.

* * *

**You:**

can you explain this query simply to understand easily. so i can use not exists perfectly in future. i did not understand yet.
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);

* * *

**ChatGPT:**

Absolutely! Let's understand `NOT EXISTS` step by step with a simple real-world example. Once you understand the logic, you'll be able to use it confidently in future SQL queries.

## 1. First, understand the requirement

Suppose we have two tables.

**employees**

| employee_id | name | department_id |
| --- | --- | --- |
| 1 | Ravi | 101 |
| 2 | Kumar | 102 |
| 3 | Priya | 103 |
| 4 | Arun | 105 |
| 5 | Raju | NULL |

**departments**

| department_id | department_name |
| --- | --- |
| 101 | IT |
| 102 | HR |
| 103 | Finance |
| 104 | Marketing |

**Question:** Find employees who don't have a matching department.

Look at the data:

- Ravi → Department 101 exists.
- Kumar → Department 102 exists.
- Priya → Department 103 exists.
- Arun → Department 105 doesn't exist.
- Raju → Department ID is NULL.

So, we want Arun and Raju.

## 2. Understand EXISTS first

`EXISTS` checks whether a subquery returns at least one row.

Example:

```sql
SELECT *
FROM employees e
WHERE EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

This returns employees who have a matching department.

In simple words:

**Does this employee's department exist in the departments table?**

- Yes → Return employee.
- No → Don't return employee.

## 3. Now understand NOT EXISTS

`NOT EXISTS` does exactly the opposite.

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

In simple words:

**Return employees whose department does NOT exist in the departments table.**

- Matching department found → Don't return employee.
- No matching department found → Return employee.

## 4. How does this query work internally?

Let's understand it using each employee.

**Employee 1: Ravi**

`e.department_id = 101` · (Match found)

Department 101 exists. NOT EXISTS is FALSE, so Ravi is excluded.

---

**Employee 2: Kumar**

`e.department_id = 102` · (Match found)

Department 102 exists. Kumar is excluded.

---

**Employee 3: Priya**

`e.department_id = 103` · (Match found)

Department 103 exists. Priya is excluded.

---

**Employee 4: Arun**

`e.department_id = 105` · (No match)

NOT EXISTS is TRUE → Arun is returned.

---

**Employee 5: Raju**

`e.department_id = NULL` · (No match)

NOT EXISTS is TRUE → Raju is returned.

**Final output:**

| employee_id | name | department_id |
| --- | --- | --- |
| 4 | Arun | 105 |
| 5 | Raju | NULL |

## 5. Understand each line of the query

```sql
SELECT *
FROM employees e
```

Fetch employees. `e` is an alias for the employees table.

```sql
WHERE NOT EXISTS
```

Check whether the following subquery returns zero rows.

```sql
SELECT 1
FROM departments d
```

Check the departments table. `d` is its alias.

Why `SELECT 1`?

We only need to check whether a matching row exists. We don't need actual department details.

```sql
WHERE d.department_id = e.department_id
```

This is the most important line.

It compares:

- `d.department_id` → Department ID from departments table.
- `e.department_id` → Department ID from the current employee.

If a matching department is found, the subquery returns a row.

If no matching department is found, the subquery returns nothing.

## 6. The most important concept: Correlated Subquery

Our query uses a **correlated subquery**.

Why?

Because the inner query references `e.department_id` from the outer query.

In simple terms:

The inner query depends on the current employee being checked by the outer query.

Think of it like this:

**Simple execution flow**

**Outer query**

Get one employee

↓

**Inner query**

Check whether that employee's department exists

↓

**Match found**

Exclude employee

**No match**

Include employee

This is a logical way to understand the query. PostgreSQL's optimizer may execute it differently for better performance.

## 7. Where can you use NOT EXISTS in real-world applications?

These are common scenarios.

**Example 1: Customers who have never placed an order**

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS
(
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

**Example 2: Products that have never been sold**

```sql
SELECT *
FROM products p
WHERE NOT EXISTS
(
    SELECT 1
    FROM order_items oi
    WHERE oi.product_id = p.product_id
);
```

**Example 3: Employees who don't have assigned projects**

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM employee_projects ep
    WHERE ep.employee_id = e.employee_id
);
```

Notice the common pattern in all three queries.

You are checking whether a related record does not exist.

## 8. Practice: Test your understanding

**Question 1. Find customers who have never placed an order.**

- [ ] EXISTS

- [ ] NOT EXISTS

---

**Question 2. Find employees who have at least one assigned project.**

- [ ] EXISTS

- [ ] NOT EXISTS

---

**Question 3. Find products that are not available in inventory.**

- [ ] EXISTS

- [ ] NOT EXISTS

Check answers

---

## Remember this simple rule

**EXISTS**

Returns records when a matching record **exists**.

---

**NOT EXISTS**

Returns records when a matching record **does not exist**.

**My interview tip:** Whenever you see a question containing phrases like *never purchased, no matching record, not assigned, without orders, doesn't exist*, immediately think about `NOT EXISTS`.

Once you master this pattern, you'll be able to solve many SQL interview questions easily.

* * *

**You:**

yeah, i need this interview tips more. can you please give on it.

* * *

**ChatGPT:**

Absolutely! These are the kinds of small interview tricks that help you identify the correct SQL concept immediately instead of struggling to write a query.

Let's build a **SQL Interview Keyword → Concept Cheat Sheet**, starting with `EXISTS`, `NOT EXISTS`, JOINs, filtering, aggregation, and subqueries.

# 1. SQL keywords to identify the correct concept

## A. EXISTS and NOT EXISTS

| Interview question contains | Think about |
| --- | --- |
| Customers who have placed orders | `EXISTS` |
| Customers who never placed orders | `NOT EXISTS` |
| Employees without projects | `NOT EXISTS` |
| Products that have been sold | `EXISTS` |
| Products never sold | `NOT EXISTS` |
| Records with matching records | `EXISTS` |
| Records without matching records | `NOT EXISTS` |

**Easy trick:**

- Has / At least one / Any matching record → `EXISTS`
- Never / Without / No matching record → `NOT EXISTS`

## B. JOIN concepts

| Interview question contains | Think about |
| --- | --- |
| Combine data from two tables | `INNER JOIN` |
| All records from the first table | `LEFT JOIN` |
| Records without matching records | `LEFT JOIN + IS NULL` |
| All records from both tables | `FULL OUTER JOIN` |
| Match records from the same table | `SELF JOIN` |
| Every possible combination | `CROSS JOIN` |

Example: Find employees without matching departments.

```sql
SELECT e.*
FROM employees e
LEFT JOIN departments d
ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

## C. WHERE and HAVING

| Interview question contains | Think about |
| --- | --- |
| Filter individual records | `WHERE` |
| Filter grouped records | `HAVING` |
| Departments having more than 5 employees | `GROUP BY + HAVING` |
| Employees earning above 50,000 | `WHERE` |
| Departments with average salary above 60,000 | `HAVING` |

Example:

```sql
SELECT department_id, COUNT(*) AS total
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

## D. Aggregate functions

| Interview question contains | Think about |
| --- | --- |
| Total salary | `SUM()` |
| Average salary | `AVG()` |
| Number of records | `COUNT()` |
| Highest salary | `MAX()` |
| Lowest salary | `MIN()` |
| Unique departments | `DISTINCT` |

Example:

```sql
SELECT department_id, MAX(salary)
FROM employees
GROUP BY department_id;
```

# 2. Common interview question patterns

These are especially important for .NET Full Stack Developer interviews.

| Interview question | SQL concept |
| --- | --- |
| Second highest salary | Subquery / `DENSE_RANK()` |
| Nth highest salary | `DENSE_RANK()` |
| Highest salary in each department | `PARTITION BY` |
| Duplicate records | `GROUP BY + HAVING` |
| Employees earning above average salary | Subquery + `AVG()` |
| Customers who never ordered | `NOT EXISTS` |
| Latest order for each customer | `ROW_NUMBER()` |
| First and last purchase date | `MIN()` / `MAX()` |
| Month-over-month sales growth | `LAG()` |
| Running total of sales | `SUM() OVER()` |
| Find missing records between tables | `NOT EXISTS` / `LEFT JOIN` |
| Find consecutive records | Window functions |
| Find employees with the same salary | Self-join / `GROUP BY` |

# 3. Important SQL interview keywords

Pay attention to these words in interview questions.

| Keyword in question | SQL technique |
| --- | --- |
| Unique | `DISTINCT` |
| Duplicate | `GROUP BY + HAVING` |
| Between two values | `BETWEEN` |
| Starts with | `LIKE 'A%'` |
| Ends with | `LIKE '%A'` |
| Contains | `LIKE '%A%'` |
| Does not match | `<>` |
| Any of these values | `IN` |
| None of these values | `NOT IN` |
| Missing / NULL | `IS NULL` |
| Top N records | `LIMIT` |
| Skip first N records | `OFFSET` |
| Previous row | `LAG()` |
| Next row | `LEAD()` |
| Rank records | `RANK()` / `DENSE_RANK()` |
| Conditional output | `CASE WHEN` |

# 4. Five important tricks interviewers expect you to know

**Trick 1: Second highest distinct salary**

```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Trick 2: Find duplicate salaries**

```sql
SELECT salary, COUNT(*)
FROM employees
GROUP BY salary
HAVING COUNT(*) > 1;
```

**Trick 3: Find employees earning more than their department average**

```sql
SELECT *
FROM employees e
WHERE salary >
(
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**Trick 4: Find employees who have no department**

```sql
SELECT *
FROM employees e
WHERE NOT EXISTS
(
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

**Trick 5: Find the latest order for each customer**

```sql
SELECT *
FROM
(
    SELECT *,
           ROW_NUMBER() OVER
           (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM orders
) t
WHERE rn = 1;
```

# 5. Practice identifying SQL concepts

Before writing a query, identify which concept is needed.

**SQL concept identification test** · (8 questions)

Choose the SQL concept that best solves each requirement.

**Q1. Find customers who have never placed an order.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q2. Find the third highest distinct salary.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q3. Find departments having more than 10 employees.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q4. Find employees whose salary is greater than their department's average salary.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q5. Find the previous month's sales.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q6. Find duplicate email addresses.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q7. Find employees without assigned projects.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

---

**Q8. Calculate running total of sales.**

- [ ] NOT EXISTS

- [ ] DENSE_RANK()

- [ ] GROUP BY + HAVING

- [ ] Correlated subquery

- [ ] LAG()

- [ ] SUM() OVER()

Check my answers

# 6. My most important interview advice

Whenever an interviewer gives you a SQL problem, follow this order:

1. **Understand the requirement:** What records do they actually want?
2. **Identify keywords:** Never, duplicate, highest, latest, previous, average, etc.
3. **Identify the tables:** Which tables contain the required information?
4. **Choose the concept:** JOIN, EXISTS, GROUP BY, subquery, or window function.
5. **Handle edge cases:** NULL values, duplicate values, and ties.
6. **Write and verify the query:** Test it against sample data.

**One important tip:** Don't memorize SQL queries. Learn to recognize the problem pattern. The same SQL concept can solve many differently worded interview questions.

My suggestion is to master these topics in this order: `WHERE` → `JOINs` → `GROUP BY / HAVING` → `Subqueries` → `EXISTS / NOT EXISTS` → `CTEs` → `Window Functions`.
