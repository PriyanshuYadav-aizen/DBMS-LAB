## DBMS Lab – Employee & Department Schema

This repository contains SQL scripts and documentation for a DBMS lab based on a classic **EMPLOYEE / DEPARTMENT** schema.

- **`EXP.sql`**: Full SQL script to create the schema, insert sample data, and run experiment queries (EXP1–EXP6).
- **`EXP.md`**: Human‑readable documentation explaining each experiment and query with labels (EXP1–EXP6) and questions.

---

## Files

- **`EXP.sql`**
  - Creates database `2cse20_0396`.
  - Defines `DEPARTMENT` and `EMPLOYEE` tables with primary/foreign keys.
  - Inserts sample records for departments and employees.
  - Contains experiment sections:
    - **EXP1** – Basic DDL/DML (`CREATE TABLE AS`, `DELETE`, `UPDATE`, `ALTER`, `DROP`).
    - **EXP2** – `SELECT` with `WHERE`, `IN`, `BETWEEN`, `DISTINCT`, `LIKE`.
    - **EXP3** – Ordering, advanced `LIKE` patterns, logical operators, aggregate use with `GROUP BY`.
    - **EXP4** – Date conditions, string functions, derived columns, salary components.
    - **EXP5** – Aggregate and string functions (`COUNT`, `SUM`, `MAX`, `MIN`, `AVG`, `LENGTH`, `UPPER`, `LOWER`, `CONCAT`).
    - **EXP6** – `CASE` expressions and date/time functions (`DATEDIFF`, `TIMESTAMPDIFF`, `DATE_FORMAT`, `DATE_ADD`, `DATE_SUB`, etc.).

- **`EXP.md`**
  - Mirrors the structure of `EXP.sql`.
  - Breaks each experiment into clearly numbered questions with the exact SQL statements.

---

## How to Run

1. **Open a MySQL-compatible client**  
   (e.g. MySQL CLI, MySQL Workbench, XAMPP/MySQL shell).

2. **Execute the script**

   ```sql
   SOURCE path/to/EXP.sql;
   ```

   Or copy-paste sections from `EXP.sql` in order (schema + inserts, then individual EXP blocks).

3. **Study the documentation**
   - Use `EXP.md` alongside your client to understand what each query does and which experiment/question it belongs to.

---

## Notes

- The scripts assume a MySQL/MariaDB environment (usage of functions like `IFNULL`, `LENGTH`, `DATE_FORMAT`, `TIMESTAMPDIFF`, etc.).
- You can modify the data or add new experiments by extending `EXP.sql` and documenting them in `EXP.md`.

