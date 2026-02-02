# HCL_PROJECT.sqlnb ki Details

Yeh file aapke database project ka ek SQL notebook hai. Ismein alag-alag SQL commands hain jo tables banate hain, data daalte hain, aur database ke logic ko manage karte hain. Aaiye, har ek hisse ko detail mein samajhte hain.

---

## 1. `departments` Table

```sql
-- =========================================
-- File Name  : 01_departments.sql
-- Purpose    : Stores department details
-- =========================================

CREATE TABLE departments (
    department_id NUMBER PRIMARY KEY,
    department_name VARCHAR2(100) NOT NULL UNIQUE
);
```

### Explanation:

*   **`CREATE TABLE departments`**: Yeh command `departments` naam ka ek naya table banata hai. Table database mein data store karne ke liye hota hai, jaise ek spreadsheet.
*   **`department_id NUMBER PRIMARY KEY`**:
    *   `department_id`: Yeh ek column hai jo har department ko ek unique number dega.
    *   `NUMBER`: Iska matlab hai ki is column mein sirf numbers aa sakte hain.
    *   `PRIMARY KEY`: Yeh ek bohot important keyword hai. Iska matlab hai ki `department_id` har row ke liye unique hoga aur kabhi bhi khali (NULL) nahi ho sakta. Primary Key se hum kisi bhi row ko aasani se pehchan sakte hain.
*   **`department_name VARCHAR2(100) NOT NULL UNIQUE`**:
    *   `department_name`: Yeh column department ka naam store karega.
    *   `VARCHAR2(100)`: Iska matlab hai ki is column mein text (strings) aayenge aur maximum 100 characters tak ho sakte hain.
    *   `NOT NULL`: Iska matlab hai ki `department_name` kabhi bhi khali nahi ho sakta. Har department ka naam hona zaroori hai.
    *   `UNIQUE`: Iska matlab hai ki har department ka naam alag hona chahiye. Koi bhi do departments ka naam same nahi ho sakta.

---

## 2. `employees` Table

```sql
-- =========================================
-- File Name  : 02_employees.sql
-- Purpose    : Stores employee information
-- =========================================

CREATE TABLE employees (
    employee_id   NUMBER PRIMARY KEY,
    first_name    VARCHAR2(50) NOT NULL,
    last_name     VARCHAR2(50) NOT NULL,
    email         VARCHAR2(100) UNIQUE,
    salary        NUMBER(10,2) CHECK (salary > 0),
    department_id NUMBER NOT NULL,
    hire_date     DATE DEFAULT SYSDATE,

    CONSTRAINT fk_emp_dept
    FOREIGN KEY (department_id)
    REFERENCES departments(department_id)
);
```

### Explanation:

*   **`CREATE TABLE employees`**: `employees` naam ka ek naya table banata hai.
*   **`employee_id NUMBER PRIMARY KEY`**: Har employee ke liye ek unique ID.
*   **`first_name VARCHAR2(50) NOT NULL`**: Employee ka pehla naam, khali nahi ho sakta.
*   **`last_name VARCHAR2(50) NOT NULL`**: Employee ka aakhri naam, khali nahi ho sakta.
*   **`email VARCHAR2(100) UNIQUE`**: Employee ka email, har employee ke liye unique hona chahiye.
*   **`salary NUMBER(10,2) CHECK (salary > 0)`**:
    *   `NUMBER(10,2)`: Salary store karne ke liye. Total 10 digits ho sakte hain, jisme se 2 decimal ke baad honge (jaise 50000.00).
    *   `CHECK (salary > 0)`: Yeh ek `CHECK` constraint hai. Yeh rule lagata hai ki salary hamesha 0 se zyada honi chahiye.
*   **`department_id NUMBER NOT NULL`**: Yeh batata hai ki employee kaunse department mein hai. Khali nahi ho sakta.
*   **`hire_date DATE DEFAULT SYSDATE`**:
    *   `DATE`: Employee ki joining date store karta hai.
    *   `DEFAULT SYSDATE`: Agar `hire_date` nahi di gayi to by default aaj ki date le lega. `SYSDATE` system ki current date return karta hai.
*   **`CONSTRAINT fk_emp_dept FOREIGN KEY (department_id) REFERENCES departments(department_id)`**:
    *   `FOREIGN KEY`: Yeh `employees` table ko `departments` table se jodta hai.
    *   Yeh rule lagata hai ki `employees.department_id` mein sirf wahi `department_id` aa sakti hai jo `departments` table mein pehle se मौजूद ho. Isse data integrity bani rehti hai. Isko referential integrity bhi kehte hain.

---

## 3. `salary_history` Table

```sql
-- =========================================
-- File Name  : 03_salary_history.sql
-- Purpose    : Maintains salary audit history
-- =========================================

CREATE TABLE salary_history (
    history_id   NUMBER PRIMARY KEY,
    employee_id  NUMBER NOT NULL,
    old_salary   NUMBER(10,2),
    new_salary   NUMBER(10,2),
    change_date  DATE DEFAULT SYSDATE,

    CONSTRAINT fk_salary_emp
    FOREIGN KEY (employee_id)
    REFERENCES employees(employee_id)
);
```

### Explanation:

*   Yeh table `salary_history` har employee ki salary kab-kab change hui, iska record rakhta hai.
*   **`history_id NUMBER PRIMARY KEY`**: Har history record ke liye ek unique ID.
*   **`employee_id NUMBER NOT NULL`**: Kaunse employee ki salary change hui. Yeh `employees` table se `FOREIGN KEY` ke through juda hai.
*   **`old_salary NUMBER(10,2)`**: Purani salary.
*   **`new_salary NUMBER(10,2)`**: Nayi salary.
*   **`change_date DATE DEFAULT SYSDATE`**: Kis date ko salary change hui.

---

## 4. Sequences

```sql
-- =========================================
-- File Name  : 04_sequences.sql
-- Purpose    : Auto-generate primary keys
-- =========================================

CREATE SEQUENCE emp_seq START WITH 1 INCREMENT BY 1;
CREATE SEQUENCE salary_history_seq START WITH 1 INCREMENT BY 1;
```

### Explanation:

*   **`CREATE SEQUENCE`**: Sequence ek database object hai jo automatically numbers generate karta hai. Yeh primary keys ke liye bohot useful hai.
*   **`emp_seq`**: `employees` table ke `employee_id` ke liye numbers generate karega. Yeh 1 se shuru hoga aur har baar 1 se badhega (`INCREMENT BY 1`).
*   **`salary_history_seq`**: `salary_history` table ke `history_id` ke liye numbers generate karega.

---

## 5. Triggers

Triggers special procedures hote hain jo kisi event (jaise `INSERT`, `UPDATE`, `DELETE`) ke hone par automatically chal jaate hain.

### Trigger 1: `emp_hire_date_check`

```sql
-- Prevent future hire dates
CREATE OR REPLACE TRIGGER emp_hire_date_check
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF :NEW.hire_date > SYSDATE THEN
        RAISE_APPLICATION_ERROR(-20001, 'Hire date cannot be in the future');
    END IF;
END;
/
```

### Explanation:

*   **`CREATE OR REPLACE TRIGGER`**: Ek naya trigger banata hai ya agar pehle se hai to usko replace kar deta hai.
*   **`BEFORE INSERT ON employees`**: Yeh trigger `employees` table mein naya data `INSERT` karne se `BEFORE` (pehle) chalega.
*   **`FOR EACH ROW`**: Yeh trigger har row ke liye chalega jo insert ho rahi hai.
*   **`:NEW.hire_date`**: `:NEW` us nayi row ko refer karta hai jo insert ho rahi hai. To `:NEW.hire_date` nayi hire date hai.
*   **`IF :NEW.hire_date > SYSDATE THEN ...`**: Yeh check karta hai ki agar hire date future ki hai.
*   **`RAISE_APPLICATION_ERROR(...)`**: Agar hire date future ki hai, to yeh ek custom error throw karega aur `INSERT` operation fail ho jayega.

### Trigger 2: `emp_salary_audit`

```sql
-- Audit salary changes
CREATE OR REPLACE TRIGGER emp_salary_audit
AFTER UPDATE OF salary ON employees
FOR EACH ROW
BEGIN
    INSERT INTO salary_history (
        history_id,
        employee_id,
        old_salary,
        new_salary
    )
    VALUES (
        salary_history_seq.NEXTVAL,
        :OLD.employee_id,
        :OLD.salary,
        :NEW.salary
    );
END;
/
```

### Explanation:

*   **`AFTER UPDATE OF salary ON employees`**: Yeh trigger `employees` table mein `salary` column `UPDATE` hone ke `AFTER` (baad) chalega.
*   **`:OLD` aur `:NEW`**:
    *   `:OLD` purani values ko refer karta hai (update se pehle).
    *   `:NEW` nayi values ko refer karta hai (update ke baad).
*   **`INSERT INTO salary_history ...`**: Jab bhi kisi employee ki salary update hogi, yeh trigger automatically `salary_history` table mein ek nayi entry daal dega jismein purani salary (`:OLD.salary`) aur nayi salary (`:NEW.salary`) ka record hoga.
*   **`salary_history_seq.NEXTVAL`**: `salary_history_seq` sequence se agla number nikal kar `history_id` mein daal deta hai.

---

## 6. `emp_management` Package

Package ek container hota hai jismein related procedures aur functions ko group kiya jaata hai. Iske do hisse hote hain: Specification (Spec) aur Body.

### Package Specification (`emp_management`)

```sql
-- Package Spec: Employee management interface
CREATE OR REPLACE PACKAGE emp_management AS
    PROCEDURE hire_employee (...);
    PROCEDURE update_salary (...);
    FUNCTION calculate_bonus (...) RETURN NUMBER;
    PROCEDURE terminate_employee (...);
END emp_management;
/
```

### Explanation:

*   **`PACKAGE` Spec**: Yeh package ka public interface hai. Yeh batata hai ki package ke andar kaun-kaun se procedures aur functions available hain aur unke parameters kya hain. Isko "header" file ki tarah samajh sakte hain.

### Package Body (`emp_management`)

```sql
-- Package Body: Business logic implementation
CREATE OR REPLACE PACKAGE BODY emp_management AS
    PROCEDURE hire_employee (...) IS BEGIN ... END;
    PROCEDURE update_salary (...) IS BEGIN ... END;
    FUNCTION calculate_bonus (...) RETURN NUMBER IS BEGIN ... END;
    PROCEDURE terminate_employee (...) IS BEGIN ... END;
END emp_management;
/
```

### Explanation:

*   **`PACKAGE BODY`**: Ismein package spec mein declare kiye gaye procedures aur functions ka actual code (logic) likha hota hai.
    *   **`PROCEDURE hire_employee`**: Naya employee `INSERT` karta hai.
    *   **`PROCEDURE update_salary`**: Employee ki salary `UPDATE` karta hai.
    *   **`FUNCTION calculate_bonus`**: Employee ki salary par bonus calculate karke `RETURN` karta hai. **Function** hamesha ek value return karta hai, jabki **Procedure** nahi karta.
    *   **`PROCEDURE terminate_employee`**: Employee ko `DELETE` karta hai.

---

## 7. Indexes

```sql
-- =========================================
-- File Name  : 08_indexes.sql
-- Purpose    : Performance optimization
-- =========================================

CREATE INDEX idx_emp_dept   ON employees(department_id);
CREATE INDEX idx_emp_salary ON employees(salary);
CREATE INDEX idx_emp_name   ON employees(UPPER(last_name));
```

### Explanation:

*   **`CREATE INDEX`**: Index database mein searching ko fast karne ke liye banaya jaata hai. Yeh ek book ke index ki tarah kaam karta hai. Jab aap kisi column par index banate hain, to database us column ki values ko
    ek sorted order mein store kar leta hai, jisse data dhoondhna bohot tez ho jaata hai.
*   **`idx_emp_dept`**: `employees` table ke `department_id` column par index banaya gaya hai. Isse department ke basis par employees ko search karna fast ho jayega.
*   **`idx_emp_salary`**: `salary` column par index banaya gaya hai.
*   **`idx_emp_name`**: Yeh ek **function-based index** hai. Yeh `last_name` ko `UPPER` case mein convert karke uspar index banata hai. Isse case-insensitive search (chahe aap 'Doe' search karein ya 'doe') fast ho jaata hai.

---

## 8. Data Manipulation (INSERT, UPDATE)

```sql
-- Insert sample departments
INSERT INTO departments (department_id, department_name) VALUES (10, 'IT');
...
COMMIT;

-- Insert sample employees
INSERT INTO employees(...) VALUES (...);
...
COMMIT;

-- Test Salary Update trigger
UPDATE employees SET salary = 55000 WHERE employee_id = 101;
...
COMMIT;
```

### Explanation:

*   **`INSERT INTO ... VALUES ...`**: Table mein naya data daalne ke liye use hota hai.
*   **`UPDATE ... SET ... WHERE ...`**: Table mein existing data ko modify karne ke liye use hota hai. `WHERE` clause batata hai ki kaunsi rows ko update karna hai. Agar `WHERE` nahi lagaya to saari rows update ho jayengi.
*   **`COMMIT`**: Jab aap `INSERT`, `UPDATE`, ya `DELETE` karte hain, to changes temporary hote hain. `COMMIT` command in changes ko permanent (save) kar deta hai.

---

## 9. Data Retrieval (SELECT)

```sql
-- Employees earning above department average
SELECT e.first_name, e.salary,
       (SELECT AVG(salary) FROM employees WHERE department_id = e.department_id) AS dept_avg
FROM employees e
WHERE e.salary > (SELECT AVG(salary) FROM employees WHERE department_id = e.department_id);
```

### Explanation:

*   **`SELECT`**: Table se data nikalne (fetch karne) ke liye use hota hai.
*   Yeh query un employees ko select karti hai jinki salary unke department ki average salary se zyada hai. Ismein **subquery** (ek query ke andar doosri query) ka istemal hua hai.

```sql
-- Rank employees by salary within department
SELECT first_name, salary, department_id,
       RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rank_in_dept
FROM employees;
```

### Explanation:

*   Yeh query **Analytical Function** (`RANK() OVER (...)`) ka use karti hai.
*   **`PARTITION BY department_id`**: Data ko department ke groups mein baant-ta hai.
*   **`ORDER BY salary DESC`**: Har group ke andar salary ke hisab se descending order mein sort karta hai.
*   **`RANK()`**: Har employee ko uske department mein salary ke hisab se rank deta hai.

---

## 10. PL/SQL Blocks (Testing)

```sql
-- hire employee test
BEGIN
    emp_management.hire_employee(...);
    DBMS_OUTPUT.PUT_LINE('Employee hired');
END;
/

-- calculate bonus test
DECLARE
    v_bonus NUMBER;
BEGIN
    v_bonus := emp_management.calculate_bonus(101, 0.15);
    DBMS_OUTPUT.PUT_LINE('Bonus = ' || v_bonus);
END;
/
```

### Explanation:

*   Yeh **anonymous PL/SQL blocks** hain. Inka use procedures aur functions ko test karne ke liye kiya jaata hai.
*   **`BEGIN ... END;`**: PL/SQL block ko define karta hai.
*   **`DECLARE`**: Is section mein local variables declare kiye jaate hain (jaise `v_bonus`).
*   **`DBMS_OUTPUT.PUT_LINE(...)`**: Output ko screen par print karta hai (debugging ke liye useful).

Umeed hai isse aapko is SQL notebook ka har hissa aache se samajh aa gaya hoga!

email check for all domains

ALTER TABLE employees
ADD CONSTRAINT chk_valid_email
CHECK (
    email IS NULL
    OR (
        INSTR(email, '@') > 1
        AND INSTR(email, '@') = INSTR(email, '@', 1, 1)
        AND INSTR(email, '.', INSTR(email, '@')) > INSTR(email, '@') + 1
        AND email NOT LIKE '%@.%'
        AND email NOT LIKE '%.@%'
        AND email NOT LIKE '%..%'
        AND email NOT LIKE '@%'
        AND email NOT LIKE '%@'
    )
);
