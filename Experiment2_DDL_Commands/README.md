# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Write a SQL Query  to change the name of attribute "name" to "first_name"  and add mobilenumber as number ,DOB as Date in the table Companies. 

 
```sql
ALTER TABLE Companies RENAME COLUMN name TO first_name;
ALTER TABLE Companies ADD COLUMN mobilenumber number;
ALTER TABLE Companies ADD COLUMN DOB Date;
```

**Output:**
<img width="1217" height="465" alt="image" src="https://github.com/user-attachments/assets/a2dda2b7-cea2-4a7c-9fd4-9b2c51c5d59c" />


**Question 2**
---
-- In the Cusomers table, insert a record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

CustomerID  Name          Address      City        ZipCode
----------  ------------  ----------   ----------  ----------
306         Diana Prince  Themyscira
307         Bruce Wayne   Wayne Manor  Gotham      10007
308         Peter Parker  Queens                   11375
 

```sql
INSERT INTO Customers (CustomerID,Name,Address,City,Zipcode) VALUES(306,'Diana Prince','Themyscira',NULL,NULL);
INSERT INTO Customers(CustomerID,Name,Address,City,Zipcode) VALUES(307,'Bruce Wayne','Wayne Mano','Gotham',10007);
INSERT INTO Customers(CustomerID,Name,Address,City,Zipcode) VALUES(308,'Peter Parker','Queens',NULL,11375);
```

**Output:**

<img width="877" height="375" alt="image" src="https://github.com/user-attachments/assets/55835c10-73cf-403e-82f2-f458bca5964e" />


**Question 3**
---
--Create a table named Products with the following constraints:
ProductID as INTEGER should be the primary key.
ProductName as TEXT should be unique and not NULL.
Price as REAL should be greater than 0.
StockQuantity as INTEGER should be non-negative.
For example:

Test	Result
INSERT INTO Products (ProductID, ProductName, Price, StockQuantity) VALUES (1, 'Laptop', 999.99, 10);
select * from Products;

```sql
CREATE TABLE Products(ProductID INTEGER PRIMARY KEY,ProductName TEXT UNIQUE NOT NULL,Price REAL CHECK(Price>0),StockQuantity INTEGER CHECK(StockQuantity >= 0));
```

**Output:**
<img width="897" height="380" alt="image" src="https://github.com/user-attachments/assets/517fb2c9-1332-4f96-98f3-a311d4869906" />

**Question 4**
---
-- Insert all students from Archived_students table into the Student_details table.

cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           RollNo      INT           0                       1
1           Name        VARCHAR(100)  0                       0
2           Gender      VARCHAR(10)   0                       0
3           Subject     VARCHAR(50)   0                       0
4           MARKS       INT           0                       0
For example:

Test	Result
select * from student_details;
RollNo      Name           Gender      Subject     MARKS
----------  -------------  ----------  ----------  ----------
1           Alice Johnson  Female      Math        85
2           Bob Smith      Male        Science     90
3           Charlie Brown  Male        English     78


```sql
INSERT INTO Student_details SELECT*FROM Archived_Students;
```

**Output:**

<img width="892" height="387" alt="image" src="https://github.com/user-attachments/assets/176c3809-aa52-4481-bbba-bccfa9aa9dfa" />


**Question 5**
---
-- Write a SQL Query  to add attribute ISBN as varchar(30) and domain_dept as varchar(30) in the table 'books'

 

 

For example:

Test	Result
pragma table_info('books');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           book_id     INT         0                       1
1           title       VARCHAR(15  0                       0
2           author      VARCHAR(10  0                       0
3           genre       VARCHAR(50  0                       0
4           publicatio  INT         0                       0
5           ISBN        varchar(30  0                       0
6           domain_dep  varchar(30  0                       0

```sql
ALTER TABLE books ADD COLUMN ISBN varchar(30);
ALTER TABLE books ADD COLUMN domain_dept varchar(30);
```

**Output:**

<img width="872" height="477" alt="image" src="https://github.com/user-attachments/assets/c58bb991-a859-4bb4-941a-ffc91e7d8565" />


**Question 6**
---
--Insert a product with ProductID 104, Name Tablet, and Category Electronics into the Products table, where Price and Stock should use default values.

For example:

Test	Result
SELECT ProductID, Name, Category, Price, Stock 
FROM Products 
WHERE ProductID = 104;
ProductID   Name        Category     Price       Stock
----------  ----------  -----------  ----------  ----------
104         Tablet      Electronics  100         50

```sql
INSERT INTO Products(ProductID,Name,Category) VALUES(104,'Tablet','Electronics');
```

**Output:**

<img width="880" height="335" alt="image" src="https://github.com/user-attachments/assets/95cf192b-572e-40bd-84b4-ff507349e822" />


**Question 7**
---
-- Create a table named Shipments with the following constraints:
ShipmentID as INTEGER should be the primary key.
ShipmentDate as DATE.
SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID).
OrderID as INTEGER should be a foreign key referencing Orders(OrderID).
For example:

Test	Result
INSERT INTO Shipments (ShipmentID, ShipmentDate, SupplierID, OrderID) VALUES (2, '2024-08-03', 99

```sql
CREATE TABLE Shipments(ShipmentID INTEGER PRIMARY KEY,ShipmentDate DATE,SupplierID INTEGER,orderID INTEGER,FOREIGN KEY(SupplierID) REFERENCES Suppliers(SupplierID),FOREIGN KEY(OrderID) REFERENCES Orders(OrderID));
```

**Output:**
<img width="886" height="320" alt="image" src="https://github.com/user-attachments/assets/12b25af2-a732-40c5-826c-f3da8b963a0c" />



**Question 8**
---
--create a table named jobs including columns job_id, job_title, min_salary and max_salary, and make sure that, the default value for job_title is blank and min_salary is 8000 and max_salary is NULL will be entered automatically at the time of insertion if no value assigned for the specified columns.
For example:

Test	Result
INSERT INTO jobs (job_id, job_title, min_salary, max_salary) VALUES (1, 'Software Engineer', 9000, 15000);
SELECT * FROM jobs;
```sql
CREATE TABLE jobs(job_id INTEGER PRIMARY KEY,job_title TEXT DEFAULT '',min_salary INTEGER DEFAULT 8000,max_salary INTEGER DEFAULT NULL); 
```

**Output:**
<img width="866" height="426" alt="image" src="https://github.com/user-attachments/assets/fecae19d-b749-4f41-9a2f-066c08830640" />

**Question 9**
---
-- Create a table named Employees with the following constraints:

EmployeeID should be the primary key.
FirstName and LastName should be NOT NULL.
Email should be unique.
Salary should be greater than 0.
DepartmentID should be a foreign key referencing the Departments table.
For example:

Test	Result
-- Attempt to insert a record with NULL FirstName
INSERT INTO Employees (EmployeeID, FirstName, LastName, Email, Salary, DepartmentID)
VALUES (1, NULL, 'Doe', 'john.doe@example.com', 50000, 1);
```sql
 CREATE TABLE Employees(EmployeeID INTEGER PRIMARY KEY,FirstName TEXT NOT NULL,LastName TEXT NOT NULL,Email TEXT UNIQUE,Salary REAL CHECK(Salary>0),DepartmentID INTEGER,FOREIGN KEY(DepartmentID) REFERENCES Departments(DepartmentID));
```

**Output:**

<img width="877" height="507" alt="image" src="https://github.com/user-attachments/assets/7e2fefec-ed28-4400-bbbc-555059ffed75" />


**Question 10**
---
--Create a table named Events with the following columns:

EventID as INTEGER
EventName as TEXT
EventDate as DATE
For example:

Test	Result
pragma table_info('Events');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           EventID     INTEGER     0                       0
1           EventName   TEXT        0                       0
2           EventDate   DATE        0                       0


```sql
 CREATE TABLE Events(EventID INTEGER,EventName TEXT,EventDate DATE);
 
```

**Output:**
<img width="872" height="455" alt="image" src="https://github.com/user-attachments/assets/4d34276a-245a-4448-a7d5-267afd508cc4" />




## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
