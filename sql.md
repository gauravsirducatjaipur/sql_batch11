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