# Syntax
## CREATE TABLE

```
CREATE TABLE table_name (
    column1 datatype constraint,
    column2 datatype constraint,
    column3 datatype constraint,
   ....
);
```
### Example
```
CREATE TABLE Persons (
  PersonID int PRIMARY KEY,
  LastName varchar(255) NOT NULL,
  FirstName varchar(255),
  Address varchar(255),
  City varchar(255)
);
```

### ALTER TABLE - ADD Column
```
ALTER TABLE table_name ADD column_name datatype;
ALTER TABLE Customers ADD Email varchar(255);
```

### ALTER TABLE - DROP COLUMN
```
ALTER TABLE table_name DROP COLUMN column_name;
ALTER TABLE Customers DROP COLUMN Email;
```

### ALTER TABLE - RENAME COLUMN
```
ALTER TABLE table_name RENAME COLUMN old_name to new_name;
```

### ALTER TABLE - MODIFY Datatype
```
ALTER TABLE table_name MODIFY column_name new_datatype constraint;
ALTER TABLE Customers MODIFY Email varchar(100) NOT NULL;
```

### ALTER TABLE - ADD CONSTRAINT
```
ALTER TABLE table_name ADD CONSTRAINT constraint_name constraint_definition;
ALTER TABLE Members ADD CONSTRAINT CHK_Age CHECK (Age >= 18);
```

### ALTER TABLE - Rename table
```
ALTER TABLE table_name RENAME TO new_table_name;
ALTER TABLE Customers RENAME TO Clients;
```

### DROP TABLE
```
DROP TABLE table_name;
```



```
create database rajat;
use rajat;
show tables;

CREATE TABLE students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(50) NOT NULL,
    address VARCHAR(255),
    city VARCHAR(50) DEFAULT 'Jaipur',
    email VARCHAR(70) UNIQUE NOT NULL,
    contact_no VARCHAR(14) UNIQUE NOT NULL,
    gender ENUM('M', 'F', 'O') NOT NULL,
    age INT,
    weight FLOAT,
    blood_group VARCHAR(7),
    class ENUM(
        '1st', '2nd', '3rd', '4th',
        '5th', '6th', '7th', '8th',
        '9th', '10th', '11th', '12th'
    ) NOT NULL DEFAULT '5th'
);

desc students;

drop table students;

INSERT INTO students(full_name, email, contact_no, gender)
VALUES ('Rahul Sharma', 'rahul@gmail.com', '9876543210', 'M');

select * from students;

desc students;

select * from students;

INSERT INTO students
(full_name, address, city, email, contact_no,
gender, age, weight, blood_group, class)
VALUES
('Priya Sharma', 'Mansarovar', 'Delhi', 'priya@gmail.com', '9876543211',
'F', 15, 48.5, 'O+', '10th');


INSERT INTO students
(full_name, address, city, email, contact_no,
gender, age, weight, blood_group, class)
VALUES
('Amit Kumar', 'Malviya Nagar', 'Jaipur', 'amit@gmail.com','9876543212',
'M', 16, 62.5, 'A+', 11);


select * from students;

INSERT INTO students
(full_name, address, city, email, contact_no,
gender, age, weight, blood_group, class)
VALUES('Neha Singh', 'Jagatpura', 'Jaipur', 'neha@gmail.com', '9876543213',
2, 13, 45.5, 'AB+', 8);

INSERT INTO students
(full_name, address, city, email, contact_no, gender, age, weight, blood_group, class)
VALUES
('Rajat Chawla', 'Sanganer', 'Jaipur', 'rajat@gmail.com', '9876543214', 'M', 17, 68.5, 'O-', '12th'),
('Anjali Meena', 'Jhotwara', 'Jaipur', 'anjali@gmail.com', '9876543215', 'F', 12, 40.5, 'B-', '7th');


INSERT INTO students
(full_name, address, city, email, contact_no, gender, age, weight, blood_group, class)
VALUES
('Vikas Yadav', 'Tonk Road', 'Kota', 'vikas@gmail.com', '9876543216', 'M', 11, 38.5, 'A-', '6th'),
('Pooja Sharma', 'Civil Lines', 'Ajmer', 'pooja@gmail.com', '9876543217', 'F', 10, 35.5, 'B+', '5th'),
('Karan Singh', 'Adarsh Nagar', 'Delhi', 'karan@gmail.com', '9876543218', 'M', 18, 72.5, 'O+', '12th'),
('Simran Kaur', 'Model Town', 'Chandigarh', 'simran@gmail.com', '9876543219', 'F', 15, 50.5, 'AB-', '10th'),
('Deepak Joshi', 'Shastri Nagar', 'Jaipur', 'deepak@gmail.com', '9876543220', 'M', 9, 32.5, 'A+', '4th'),
('Kavita Patel', 'Bapu Nagar', 'Ahmedabad', 'kavita@gmail.com', '9876543221', 'F', 8, 29.5, 'B-', '3rd'),
('Mohit Agarwal', 'Raja Park', 'Jaipur', 'mohit@gmail.com', '9876543222', 'M', 7, 25.5, 'O+', '2nd'),
('Sneha Jain', 'Gopalpura', 'Jaipur', 'sneha@gmail.com', '9876543223', 'F', 6, 22.5, 'A-', '1st'),
('Arjun Rathore', 'Pratap Nagar', 'Udaipur', 'arjun@gmail.com', '9876543224', 'M', 16, 64.5, 'AB+', '11th');

select * from students;
```