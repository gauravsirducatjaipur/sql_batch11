# MySQL Assignment – CREATE, ALTER & DROP TABLE

**Level:** Beginner  
**Duration:** 1 Hour  
**Total Questions:** 40 + 1 Bonus Practical  
**Topic:** CREATE TABLE, ALTER TABLE, Constraints, RENAME & DROP TABLE

## Instructions

1. Har question ki SQL query khud likhni hai.
2. Har query execute karke output verify karna hai.
3. `DESC table_name` aur `SHOW TABLES` ka use karke changes check karne hain.
4. Jahan possible ho, existing table par `ALTER TABLE` use karna hai.
5. Har question ka answer notebook mein bhi likhna hai.

---

## Part 1: CREATE TABLE – Basic Practice

**Q1–Q8 | Suggested Time: 10 Minutes**

1. `employees` naam ki table create karo jisme `emp_id`, `emp_name`, `salary` aur `department` columns hon.

2. `courses` naam ki table create karo jisme:
   - course_id (INT)
   - course_name (VARCHAR 100)
   - duration (INT)
   - fees (FLOAT)

3. `products` naam ki table create karo jisme `product_id` PRIMARY KEY ho aur `product_name` NOT NULL ho.

4. `customers` naam ki table create karo jisme email column UNIQUE hona chahiye.

5. `teachers` naam ki table create karo jisme teacher_id PRIMARY KEY aur teacher_name NOT NULL ho.

6. `departments` naam ki table create karo jisme department_id PRIMARY KEY aur department_name UNIQUE ho.

7. `library` naam ki table create karo jisme `book_id`, `book_name`, `author_name`, `price` aur `publication_year` columns hon.

8. `staff` naam ki table create karo jisme:
   - staff_id AUTO_INCREMENT PRIMARY KEY
   - staff_name NOT NULL
   - city DEFAULT 'Jaipur'
   - gender ENUM('M','F','O')

---

## Part 2: CREATE TABLE – Constraints Practice

**Q9–Q15 | Suggested Time: 10 Minutes**

9. `users` table create karo jisme username UNIQUE aur password NOT NULL ho.

10. `accounts` table create karo jisme account_id PRIMARY KEY aur balance ki default value 0 ho.

11. `students` table create karo jisme age par CHECK constraint lagao ki age 5 se 100 ke beech honi chahiye.

12. `vehicles` table create karo jisme vehicle_type ENUM('Car','Bike','Truck') ho.

13. `orders` table create karo jisme order_id AUTO_INCREMENT PRIMARY KEY aur order_status ki default value 'Pending' ho.

14. `mobile_phones` table create karo jisme:
    - mobile_id PRIMARY KEY
    - brand NOT NULL
    - price CHECK (price > 0)
    - model UNIQUE

15. `employees2` table create karo jisme:
    - emp_id AUTO_INCREMENT PRIMARY KEY
    - emp_name NOT NULL
    - email UNIQUE
    - salary DEFAULT 15000
    - city DEFAULT 'Jaipur'
    - gender ENUM('M','F','O')

---

## Part 3: ALTER TABLE – ADD & DROP COLUMN

**Q16–Q23 | Suggested Time: 12 Minutes**

16. `employees` table mein `email` naam ka VARCHAR(100) column add karo.

17. `employees` table mein `joining_date` naam ka DATE column add karo.

18. `courses` table mein `course_description` naam ka VARCHAR(255) column add karo.

19. `products` table mein `stock_quantity` naam ka INT column add karo.

20. `customers` table mein `alternate_mobile` naam ka VARCHAR(15) column add karo.

21. `library` table se `publication_year` column drop karo.

22. `staff` table se `gender` column drop karo.

23. `employees` table mein `bonus` FLOAT aur `experience` INT columns add karo.

---

## Part 4: ALTER TABLE – RENAME & MODIFY

**Q24–Q31 | Suggested Time: 12 Minutes**

24. `employees` table mein `emp_name` column ko rename karke `full_name` karo.

25. `courses` table mein `duration` column ko rename karke `course_duration` karo.

26. `customers` table mein `email` column ka datatype VARCHAR(100) se VARCHAR(150) karo.

27. `products` table mein `product_name` ka datatype VARCHAR(100) se VARCHAR(200) karo.

28. `employees` table mein `salary` column ka datatype FLOAT se DECIMAL(10,2) karo.

29. `teachers` table mein `teacher_name` ko VARCHAR(100) NOT NULL modify karo.

30. `employees` table mein `email` column par NOT NULL constraint apply karo.

31. `accounts` table mein `balance` column ka datatype DECIMAL(12,2) karo.

---

## Part 5: ALTER TABLE – Constraints Practice

**Q32–Q36 | Suggested Time: 8 Minutes**

32. `employees` table mein `salary` par CHECK constraint lagao ki salary 10000 se kam nahi honi chahiye.

33. `students` table mein `email` par UNIQUE constraint add karo.

34. `customers` table mein `contact_no` par UNIQUE constraint add karo.

35. `products` table mein `price` par CHECK constraint lagao ki price 0 se greater hona chahiye.

36. `employees` table mein `emp_id` ko PRIMARY KEY banao. Assume karo ki table mein existing records ke emp_id unique aur NOT NULL hain.

---

## Part 6: RENAME TABLE & DROP TABLE

**Q37–Q40 | Suggested Time: 8 Minutes**

37. `employees` table ka naam change karke `company_employees` karo.

38. `courses` table ka naam change karke `training_courses` karo.

39. `library` table ko permanently delete karo.

40. `staff` table ko delete karne se pehle `DESC staff` aur `SELECT * FROM staff` se verify karo. Uske baad table drop karo.

---

## Final Practical Challenge

**Bonus | Suggested Time: 10 Minutes**

Ek `college` database ke andar `admission` naam ki table create karo.

### Table Requirements

| Column | Datatype / Constraint |
|---|---|
| admission_id | INT, AUTO_INCREMENT, PRIMARY KEY |
| student_name | VARCHAR(100), NOT NULL |
| email | VARCHAR(100), UNIQUE |
| mobile | VARCHAR(15), UNIQUE |
| gender | ENUM('M','F','O') |
| age | INT |
| city | DEFAULT 'Jaipur' |
| course | VARCHAR(100) |
| fees | DECIMAL(10,2) |

### Perform Following Modifications

1. `address` column add karo.
2. `father_name` column add karo.
3. `student_name` ko rename karke `full_name` karo.
4. `course` ka datatype VARCHAR(150) karo.
5. `fees` par CHECK constraint lagao ki fees 0 se greater honi chahiye.
6. `admission` table ko rename karke `student_admission` karo.
7. `DESC student_admission` se final structure verify karo.

---

## Student Self-Assessment

- [ ] I can create a table using CREATE TABLE.
- [ ] I understand PRIMARY KEY, UNIQUE and NOT NULL.
- [ ] I can use AUTO_INCREMENT, DEFAULT and ENUM.
- [ ] I can add and drop columns using ALTER TABLE.
- [ ] I can rename columns and tables.
- [ ] I can modify datatypes and constraints.
- [ ] I can use CHECK constraints.
- [ ] I understand the difference between DROP TABLE and DROP COLUMN.

---

## Important Notes

1. Question 36 mein PRIMARY KEY add karne se pehle existing records mein duplicate ya NULL `emp_id` nahi hone chahiye.
2. Question 30 mein existing NULL emails honge toh pehle unhe valid values deni hongi.
3. Har ALTER operation ke baad `DESC table_name` execute karke verify karo.
4. DROP TABLE execute karne se pehle table ka naam carefully check karo.

**Teacher's Instruction:** Students ko direct solutions mat dena. Agar query mein error aaye, toh error message read karke khud correct karne do. Especially ALTER TABLE, MODIFY, RENAME aur constraints ke syntax mein practice karwayein.