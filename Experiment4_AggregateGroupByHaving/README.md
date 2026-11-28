# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
-- How many prescriptions were written for each medication?

Sample tablePrescriptions Table
<img width="1082" height="154" alt="image" src="https://github.com/user-attachments/assets/7936a2ac-1414-4651-97f9-6b0da3b0c207" />
For example:

Result
Medication     TotalPrescriptions
-------------  ------------------
Ciprofloxacin  1
Doxorubicin    1
Ibuprofen      1
Levothyroxine  1
Lisinopril     1
MMR            1
Pending        1
Prenatal vita  1
Sertraline     1
Topiramate     1

```sql
SELECT Medication, COUNT(*) AS TotalPrescriptions FROM Prescriptions GROUP BY Medication;
```

**Output:**

<img width="857" height="807" alt="image" src="https://github.com/user-attachments/assets/c6a91fd1-f71b-46b8-af26-7a6a49bda887" />


**Question 2**
---
-- How many prescriptions were written in each frequency category (e.g., once daily, twice daily)?

Sample tablePrescriptions Table
<img width="1082" height="154" alt="image" src="https://github.com/user-attachments/assets/75d98062-cd88-4c2d-8390-737bbfee2b49" />
For example:

Result
Frequency      TotalPrescriptions
-------------  ------------------
Every 3 weeks  1
Every 6 hours  1
Once           1
Once daily     4
Once daily at  1
Pending        1
Twice daily    1
```sql
SELECT Frequency, COUNT(*) AS TotalPrescriptions FROM Prescriptions GROUP BY Frequency;
```

**Output:**
<img width="882" height="622" alt="image" src="https://github.com/user-attachments/assets/ad5f4b45-6bfc-4b8d-b53a-089f3d94c11f" />

**Question 3**
---
-- What is the total number of appointments scheduled by each doctor?

Sample table:Appointments Table
<img width="998" height="163" alt="image" src="https://github.com/user-attachments/assets/0b63e4e4-d369-4999-93d7-1e89ceec918d" />

For example:

Result
DoctorID    TotalAppointments
----------  -----------------
1           1
2           3
5           3
9           2
10          1

```sql
SELECT DoctorID, COUNT(*) AS TotalAppointments FROM Appointments GROUP BY DoctorID;
```

**Output:**
<img width="842" height="722" alt="image" src="https://github.com/user-attachments/assets/8ff69a7e-1705-4512-8302-5d3953b51955" />



**Question 4**
---
-- Write a SQL query to find the customer with longest name?

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER
For example:

Result
name          length
------------  ----------
Preeti Patel  12


```sql
SELECT name, LENGTH(name) AS length FROM customer ORDER BY LENGTH(name) DESC LIMIT 1;
```

**Output:**
<img width="887" height="397" alt="image" src="https://github.com/user-attachments/assets/6e27aa93-66a6-4878-a8ca-46729ee04ef9" />



**Question 5**
---
-- Write a SQL query to find the average length of email addresses (in characters):

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER
For example:

Result
avg_email_length
----------------
15.0


```sql
SELECT AVG(LENGTH(email)) AS avg_email_length FROM customer;
```

**Output:**
<img width="902" height="410" alt="image" src="https://github.com/user-attachments/assets/5af272c8-0f76-4def-8ffa-4686454b28da" />



**Question 6**
---
-- Write a SQL query to find the total amount of fruits with a unit type of 'LB'.

Note: Inventory attribute contains amount of fruits

Table: fruits

name        type
----------  ----------
id          INTEGER
name        TEXT
unit        TEXT
inventory   INTEGER
price       REAL
 

For example:

Result
total
----------
225


```sql
SELECT SUM(inventory) AS total FROM fruits WHERE unit='LB';
```

**Output:**
<img width="902" height="431" alt="image" src="https://github.com/user-attachments/assets/55daac4b-c765-4a1c-be09-e38fa5c28eb8" />



**Question 7**
---
--Write a SQL query to  find the average salary of all employees?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
 

For example:

Result
Average_Salary
--------------
1568750.0


```sql
SELECT AVG(income) AS Average_Salary FROM employee;
```

**Output:**
<img width="895" height="412" alt="image" src="https://github.com/user-attachments/assets/994f2bdb-b148-48fb-ae7b-fdab13ec5188" />



**Question 8**
---
--Write the SQL query that accomplishes the grouping of data by age, calculates the maximum income for each age group, and includes only those age groups where the maximum income is greater than 2,000,000.

Sample table: employee
<img width="1011" height="215" alt="image" src="https://github.com/user-attachments/assets/6fe58184-4276-47f3-b03a-f1ffa4fefc44" />

For example:

Result
age         MAX(income)
----------  -----------
35          5000000
```sql
SELECT age, MAX(income) FROM employee GROUP BY age HAVING MAX(income) > 2000000;
```

**Output:**
<img width="897" height="480" alt="image" src="https://github.com/user-attachments/assets/3d17c08e-9e89-4e63-9f57-40b6282aec58" />



**Question 9**
---
-- Write the SQL query that accomplishes the selection of total cost of all products in each category from the "products" table and includes only those products where the total cost is greater than 50.

Sample table: products
<img width="972" height="212" alt="image" src="https://github.com/user-attachments/assets/0984fcd7-907c-4237-ae4f-bac74f4c3ded" />
For example:

Result
category_id  Total_Cost
-----------  ----------
2            63


```sql
SELECT category_id,SUM(price) AS Total_Cost FROM products GROUP BY category_id HAVING SUM(price) > 50;
```

**Output:**
<img width="880" height="447" alt="image" src="https://github.com/user-attachments/assets/c3520bfc-1c11-408e-88e9-36573f2e19a3" />



**Question 10**
---
-- Write the SQL query that performs grouping by age groups and displays the maximum salary for each group, excluding groups where the maximum salary is not greater than 8000. 

Note: Calculate the age group as multiples of 5.

Eg., 20,22,23 comes in age group 20. 

25,27,29 comes in age group 25.

Sample table: customer1
<img width="992" height="173" alt="image" src="https://github.com/user-attachments/assets/5849c734-48cb-4203-a199-f82715f27aa4" />

For example:

Result
age_group   MAX(salary)
----------  -----------
20          10000
25          8500
```sql
SELECT (age/5)*5 AS age_group, MAX(salary) FROM customer1 GROUP BY  age_group HAVING MAX(salary) > 8000;
```

**Output:**
<img width="887" height="460" alt="image" src="https://github.com/user-attachments/assets/727dc422-bb7d-45c7-82e9-f28946447ac7" />




## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
