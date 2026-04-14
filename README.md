# 📊 SQL Employee Database Assignment

This assignment focuses on database creation, data manipulation, and advanced SQL querying using an employee dataset.

---

## 🧩 Task 1 — Table Creation  
**Difficulty: Moderate**

### 🔹 Task 1.1 — Employees Table

In your company, there hasn't been a database table with all the employee information yet.  

Create a table called **`employees`** with appropriate columns.

**Constraints:**
- The following columns must have `NOT NULL` constraints:
  - `first_name`
  - `last_name`
  - `job_position`
  - `start_date` (DATE)
  - `birth_date` (DATE)

---

### 🔹 Task 1.2 — Departments Table

Create an additional table called **`departments`**.

**Requirements:**
- Define appropriate columns.
- **No column should allow NULL values.**

---

## 🔧 Task 2 — Table Alterations  
**Difficulty: Moderate**

Modify the `employees` table as follows:

- Set the column `department_id` to `NOT NULL`
- Add a default value of `CURRENT_DATE` to `start_date`
- Add a new column `end_date` with an appropriate data type
- Add a constraint named `birth_check` to prevent future birth dates
- Rename column `job_position` to `position_title`

---

## 📥 Task 3 — Data Insertion  
**Difficulty: Moderate**

### 🔹 Task 3.1 — Insert Employee Data

Insert the provided dataset into the `employees` table.

**Note:**
- You will likely encounter errors.
- Identify and fix them before successfully inserting the data.

**Columns:**
