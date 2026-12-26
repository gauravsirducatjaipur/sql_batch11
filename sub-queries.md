# Part 1: Basic Subqueries – Single Row

**Q1–Q10 | Suggested Time: 15 Minutes**

## Q1. Find the Student with Maximum Age

**Question:** Display the complete details of the student(s) whose age is equal to the maximum age in the students table.

```sql
SELECT *
FROM students
WHERE age = (
    SELECT MAX(age)
    FROM students
);
```

## Q2. Find Students with Minimum Weight

**Question:** Display the names and email addresses of students whose weight is equal to the minimum weight in the students table.

```sql
SELECT full_name, email
FROM students
WHERE weight = (
    SELECT MIN(weight)
    FROM students
);
```

## Q3. Find Students Older Than Average Age

**Question:** Display the complete details of students whose age is greater than the average age of all students.

```sql
SELECT *
FROM students
WHERE age > (
    SELECT AVG(age)
    FROM students
);
```

## Q4. Find Students Younger Than Average Age

**Question:** Display the complete details of students whose age is less than the average age of all students.

```sql
SELECT *
FROM students
WHERE age < (
    SELECT AVG(age)
    FROM students
);
```

## Q5. Find Students Whose Age Is 2 Years Less Than Maximum Age

**Question:** Display the names, ages, and cities of students whose age is exactly 2 years less than the maximum age.

```sql
SELECT full_name, age, city
FROM students
WHERE age = (
    SELECT MAX(age) - 2
    FROM students
);
```

## Q6. Find Students Heavier Than Average Weight

**Question:** Display the complete details of students whose weight is greater than the average weight of all students.

```sql
SELECT *
FROM students
WHERE weight > (
    SELECT AVG(weight)
    FROM students
);
```

## Q7. Find Students Having the Same Blood Group as the Heaviest Student

**Question:** Display the names and email addresses of students who have the same blood group as the student with the maximum weight.

```sql
SELECT full_name, email
FROM students
WHERE blood_group = (
    SELECT blood_group
    FROM students
    WHERE weight = (
        SELECT MAX(weight)
        FROM students
    )
);
```

## Q8. Find Students Living in the Same City as the Oldest Student

**Question:** Display the complete details of students who live in the same city as the oldest student.

```sql
SELECT *
FROM students
WHERE city = (
    SELECT city
    FROM students
    WHERE age = (
        SELECT MAX(age)
        FROM students
    )
);
```

## Q9. Find Students Whose Age Is Not Equal to Minimum Age

**Question:** Display the names and ages of students whose age is not equal to the minimum age in the students table.

```sql
SELECT full_name, age
FROM students
WHERE age != (
    SELECT MIN(age)
    FROM students
);
```

## Q10. Find Students Whose Age Is Greater Than or Equal to Average Age

**Question:** Display the complete details of students whose age is greater than or equal to the average age of all students.

```sql
SELECT *
FROM students
WHERE age >= (
    SELECT AVG(age)
    FROM students
);
```

---

## Concepts Covered

| Question | Concept |
|---|---|
| Q1 | MAX() |
| Q2 | MIN() |
| Q3 | AVG() with greater than |
| Q4 | AVG() with less than |
| Q5 | MAX() with arithmetic operation |
| Q6 | AVG() with weight |
| Q7 | Nested Subquery with MAX() |
| Q8 | Nested Subquery with MAX() |
| Q9 | MIN() with not equal |
| Q10 | AVG() with greater than or equal to |



# Part 2: Subqueries with WHERE, IN and NOT IN

**Q11–Q20 | Suggested Time: 15 Minutes**

## Q11. Find Students Living in Cities Where Maximum Age Is Greater Than 15

**Question:** Display the details of students who live in cities where the maximum age of students is greater than 15.

```sql
SELECT *
FROM students
WHERE city IN (
    SELECT city
    FROM students
    GROUP BY city
    HAVING MAX(age) > 15
);
```

## Q12. Find Students Living in Cities Where Minimum Age Is Less Than 10

**Question:** Display the names and cities of students who live in cities where the minimum age of students is less than 10.

```sql
SELECT full_name, city
FROM students
WHERE city IN (
    SELECT city
    FROM students
    GROUP BY city
    HAVING MIN(age) < 10
);
```

## Q13. Find Students Belonging to Blood Groups Where Average Age Is Greater Than 14

**Question:** Display the details of students whose blood group belongs to a group having an average age greater than 14.

```sql
SELECT *
FROM students
WHERE blood_group IN (
    SELECT blood_group
    FROM students
    GROUP BY blood_group
    HAVING AVG(age) > 14
);
```

## Q14. Find Students Studying in Classes Where Average Weight Is Greater Than 40

**Question:** Display the details of students who study in classes where the average weight of students is greater than 40.

```sql
SELECT *
FROM students
WHERE class IN (
    SELECT class
    FROM students
    GROUP BY class
    HAVING AVG(weight) > 40
);
```

## Q15. Find Students Living in Cities Where Male Students Are Available

**Question:** Display the names and email addresses of students who live in cities where at least one male student is available.

```sql
SELECT full_name, email
FROM students
WHERE city IN (
    SELECT city
    FROM students
    WHERE gender = 'M'
);
```

## Q16. Find Students Not Living in Cities Where Female Students Are Available

**Question:** Display the complete details of students who do not live in cities where female students are available.

```sql
SELECT *
FROM students
WHERE city NOT IN (
    SELECT city
    FROM students
    WHERE gender = 'F'
);
```

## Q17. Find Students Belonging to Blood Groups Where Minimum Age Is Less Than 10

**Question:** Display the names and cities of students whose blood group belongs to a group having a minimum age less than 10.

```sql
SELECT full_name, city
FROM students
WHERE blood_group IN (
    SELECT blood_group
    FROM students
    GROUP BY blood_group
    HAVING MIN(age) < 10
);
```

## Q18. Find Students Studying in Classes Where Maximum Age Is Greater Than 15

**Question:** Display the details of students who study in classes where the maximum age of students is greater than 15.

```sql
SELECT *
FROM students
WHERE class IN (
    SELECT class
    FROM students
    GROUP BY class
    HAVING MAX(age) > 15
);
```

## Q19. Find Students Living in Cities Where Maximum Weight Is Greater Than 60

**Question:** Display the names and cities of students who live in cities where the maximum weight of students is greater than 60.

```sql
SELECT full_name, city
FROM students
WHERE city IN (
    SELECT city
    FROM students
    GROUP BY city
    HAVING MAX(weight) > 60
);
```

## Q20. Find Students Belonging to Blood Groups Where Average Weight Is Not Greater Than 40

**Question:** Display the complete details of students whose blood group does not belong to any blood group having an average weight greater than 40.

```sql
SELECT *
FROM students
WHERE blood_group NOT IN (
    SELECT blood_group
    FROM students
    GROUP BY blood_group
    HAVING AVG(weight) > 40
);
```

---

## Concepts Covered

| Question | Concept |
|---|---|
| Q11 | IN + GROUP BY + HAVING + MAX() |
| Q12 | IN + GROUP BY + HAVING + MIN() |
| Q13 | IN + GROUP BY + HAVING + AVG() |
| Q14 | IN + GROUP BY + HAVING + AVG() |
| Q15 | IN + WHERE |
| Q16 | NOT IN + WHERE |
| Q17 | IN + GROUP BY + HAVING + MIN() |
| Q18 | IN + GROUP BY + HAVING + MAX() |
| Q19 | IN + GROUP BY + HAVING + MAX() |
| Q20 | NOT IN + GROUP BY + HAVING + AVG() |

## Important Learning Points

1. `IN` checks whether a value matches any value returned by the subquery.
2. `NOT IN` excludes values returned by the subquery.
3. `GROUP BY` groups records based on a particular column.
4. `HAVING` filters grouped records based on aggregate conditions.
5. Aggregate functions like `MAX()`, `MIN()`, `AVG()` and `COUNT()` are useful inside subqueries.


# SQL Subquery Assignment – Part 3
## Intermediate Level (Q21–Q30)

**Table:** `students`

### Q21. Students older than the average age of students living in Jaipur.
```sql
SELECT *
FROM students
WHERE age > (
    SELECT AVG(age)
    FROM students
    WHERE city = 'Jaipur'
);
```

### Q22. Find students whose weight is greater than the maximum weight of students living in Delhi.
```sql
SELECT full_name, city, weight
FROM students
WHERE weight > (
    SELECT MAX(weight)
    FROM students
    WHERE city = 'Delhi'
);
```

### Q23. Find students whose age is equal to the minimum age of female students.
```sql
SELECT *
FROM students
WHERE age = (
    SELECT MIN(age)
    FROM students
    WHERE gender = 'F'
);
```

### Q24. Find students who belong to cities where the average weight is greater than 45.
```sql
SELECT *
FROM students
WHERE city IN (
    SELECT city
    FROM students
    GROUP BY city
    HAVING AVG(weight) > 45
);
```

### Q25. Find students whose age is greater than the average age of male students and whose weight is greater than 40.
```sql
SELECT full_name, age, weight, gender
FROM students
WHERE age > (
    SELECT AVG(age)
    FROM students
    WHERE gender = 'M'
)
AND weight > 40;
```

### Q26. Find students who belong to blood groups having more than 5 students.
```sql
SELECT *
FROM students
WHERE blood_group IN (
    SELECT blood_group
    FROM students
    GROUP BY blood_group
    HAVING COUNT(*) > 5
);
```

### Q27. Find students who are not living in the city of the oldest student.
```sql
SELECT *
FROM students
WHERE city NOT IN (
    SELECT city
    FROM students
    WHERE age = (
        SELECT MAX(age)
        FROM students
    )
);
```

### Q28. Find students whose weight is less than the average weight of students living in their own city.
```sql
SELECT s1.full_name, s1.city, s1.weight
FROM students s1
WHERE s1.weight < (
    SELECT AVG(s2.weight)
    FROM students s2
    WHERE s2.city = s1.city
);
```

### Q29. Find students whose age is greater than the average age of students belonging to their own blood group.
```sql
SELECT s1.full_name, s1.blood_group, s1.age
FROM students s1
WHERE s1.age > (
    SELECT AVG(s2.age)
    FROM students s2
    WHERE s2.blood_group = s1.blood_group
);
```

### Q30. Find students whose age and weight are both greater than the average age and weight of female students.
```sql
SELECT full_name, age, weight, gender
FROM students
WHERE age > (
    SELECT AVG(age)
    FROM students
    WHERE gender = 'F'
)
AND weight > (
    SELECT AVG(weight)
    FROM students
    WHERE gender = 'F'
);
```

---

## Concepts Practiced

| Questions | Concepts |
|---|---|
| Q21–Q23 | Subquery with aggregate functions |
| Q24, Q26 | `IN`, `GROUP BY`, `HAVING` |
| Q25, Q30 | Multiple conditions with subqueries |
| Q27 | Nested subquery with `NOT IN` |
| Q28, Q29 | Correlated subqueries |



# SQL Subquery Assignment – Part 4
## Intermediate Level (Q31–Q40)

**Table:** `students`

### Q31. Display the details of students who belong to the same gender as the oldest student.
```sql
SELECT *
FROM students
WHERE gender IN (
    SELECT gender
    FROM students
    WHERE age = (
        SELECT MAX(age)
        FROM students
    )
);
```

### Q32. Display the names, cities, and ages of students who belong to the same blood group as the youngest student.
```sql
SELECT full_name, city, age
FROM students
WHERE blood_group IN (
    SELECT blood_group
    FROM students
    WHERE age = (
        SELECT MIN(age)
        FROM students
    )
);
```

### Q33. Display students whose age is greater than the average age of students living in Jaipur and whose weight is greater than the overall average weight.
```sql
SELECT *
FROM students
WHERE age > (
    SELECT AVG(age)
    FROM students
    WHERE city = 'Jaipur'
)
AND weight > (
    SELECT AVG(weight)
    FROM students
);
```

### Q34. Display the names and email addresses of male students whose age is greater than the average age of students living in Delhi.
```sql
SELECT full_name, email
FROM students
WHERE gender = 'M'
AND age > (
    SELECT AVG(age)
    FROM students
    WHERE city = 'Delhi'
);
```

### Q35. Display students whose weight is greater than the average weight of male students and whose age is greater than the average age of female students.
```sql
SELECT *
FROM students
WHERE weight > (
    SELECT AVG(weight)
    FROM students
    WHERE gender = 'M'
)
AND age > (
    SELECT AVG(age)
    FROM students
    WHERE gender = 'F'
);
```

### Q36. Display all students who belong to cities having more students than the average number of students per city.
```sql
SELECT *
FROM students
WHERE city IN (
    SELECT city
    FROM students
    GROUP BY city
    HAVING COUNT(*) > (
        SELECT COUNT(*) / COUNT(DISTINCT city)
        FROM students
    )
);
```

### Q37. Display the names and ages of students whose age is at least 2 years less than the maximum age of students of their own gender.
```sql
SELECT s1.full_name, s1.age, s1.gender
FROM students s1
WHERE s1.age <= (
    SELECT MAX(s2.age) - 2
    FROM students s2
    WHERE s2.gender = s1.gender
);
```

### Q38. Display students whose weight is greater than the average weight of students living in their own city.
```sql
SELECT s1.full_name, s1.city, s1.weight
FROM students s1
WHERE s1.weight > (
    SELECT AVG(s2.weight)
    FROM students s2
    WHERE s2.city = s1.city
);
```

### Q39. Display all students who belong to blood groups having more than 3 students.
```sql
SELECT *
FROM students
WHERE blood_group IN (
    SELECT blood_group
    FROM students
    GROUP BY blood_group
    HAVING COUNT(*) > 3
);
```

### Q40. Display the names, cities, ages, and weights of students whose age and weight are both greater than the respective averages of students living in their own city.
```sql
SELECT s1.full_name, s1.city, s1.age, s1.weight
FROM students s1
WHERE s1.age > (
    SELECT AVG(s2.age)
    FROM students s2
    WHERE s2.city = s1.city
)
AND s1.weight > (
    SELECT AVG(s3.weight)
    FROM students s3
    WHERE s3.city = s1.city
);
```

---

## Concepts Practiced

| Questions | Concepts |
|---|---|
| Q31–Q32 | Nested subqueries |
| Q33–Q35 | Multiple conditions with aggregate subqueries |
| Q36 | Subquery with `GROUP BY` and `HAVING` |
| Q37–Q38 | Correlated subqueries |
| Q39 | Subquery with `IN` and `COUNT()` |
| Q40 | Multiple correlated subqueries |

**Important Concepts:**

1. **Nested Subquery:** A query inside another subquery.
2. **Correlated Subquery:** An inner query that depends on values from the outer query.
3. **Aggregate Subquery:** A subquery using functions such as `MAX()`, `MIN()`, and `AVG()`.
4. **Multiple Conditions:** Combining subquery results using `AND` or `OR`.