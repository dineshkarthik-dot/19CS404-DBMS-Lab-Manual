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

What is the most common diagnosis among patients?

Sample table:MedicalRecords Table



For example:

Result
Diagnosis              DiagnosisCount
---------------------  --------------
Childhood vaccination  3
Answer:(penalty regime: 0 %)
```sql
SELECT Diagnosis, COUNT(*) AS DiagnosisCount
FROM MedicalRecords
GROUP BY Diagnosis
ORDER BY DiagnosisCount DESC
LIMIT 1;
```

**Output:**
<img width="867" height="390" alt="image" src="https://github.com/user-attachments/assets/3cfbca15-1703-4e9c-881a-068a6b70fa7e" />

![Output1](output.png)

**Question 2**

How many appointments are scheduled for each doctor?

Sample table:Appointments Table



For example:

Result
DoctorID    TotalAppointments
----------  -----------------
3           3
4           2
6           1
7           3
10          1
Answer:(penalty regime: 0 %)

```sql
SELECT DoctorID, COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID
ORDER BY DoctorID;
```

**Output:**
<img width="872" height="711" alt="image" src="https://github.com/user-attachments/assets/03a22ce3-d92d-476c-839f-cfb2b55c1324" />

![Output2](output.png)

**Question 3**

How many patients are covered by each insurance company?

Sample table:Insurance Table

name               type
-----------------  ----------
InsuranceID        INTEGER
PatientID          INTEGER
InsuranceCompany   TEXT
PolicyNumber       TEXT
PolicyHolder       TEXT
ValidityPeriod     TEXT
For example:

Result
InsuranceCompany   TotalPatients
-----------------  -------------
DEF Insurance      1
GHI Insurance      1
GLM Insurance      2
JKL Insurance      1
MNO Insurance      3
PQR Insurance      1
YZA Insurance      1


```sql
SELECT InsuranceCompany, COUNT(DISTINCT PatientID) AS TotalPatients
FROM Insurance
GROUP BY InsuranceCompany
ORDER BY InsuranceCompany;
```

**Output:**
<img width="867" height="760" alt="image" src="https://github.com/user-attachments/assets/042ba9bd-f7ad-4e89-934a-389580d95122" />

![Output3](output.png)

**Question 4**

Write a SQL query to find the total income of employees aged 40 or above.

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
total_income
------------
1800000
Answer:(penalty regime: 0 %)

```sql
SELECT SUM(income) AS total_income
FROM employee
WHERE age >= 40;
```

**Output:**
<img width="872" height="382" alt="image" src="https://github.com/user-attachments/assets/aefc2cec-362c-4efd-a560-23d430d83d39" />

![Output4](output.png)

**Question 5**

Write a SQL query to find What is the age difference between the youngest and oldest employee in the company.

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
age_difference
--------------
13
Answer:(penalty regime: 0 %)
```sql
SELECT MAX(age) - MIN(age) AS age_difference
FROM employee;
```

**Output:**
<img width="782" height="375" alt="image" src="https://github.com/user-attachments/assets/ba76bd91-9b48-4d90-ab64-8975951a3a90" />

![Output5](output.png)

**Question 6**

Write a SQL query to calculate total purchase amount of all orders. Return total purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

For example:

Result
TOTAL
----------
17541.18
Answer:(penalty regime: 0 %)


```sql
SELECT SUM(purch_amt) AS TOTAL
FROM orders;
```

**Output:**
<img width="777" height="390" alt="image" src="https://github.com/user-attachments/assets/14862f3e-8ae4-433b-96af-dfc94ed06c45" />

![Output6](output.png)

**Question 7**

Write a SQL query to find the average length of names for people living in Chennai?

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
avg_name_length
---------------
10.0

```sql
SELECT AVG(LENGTH(name)) AS avg_name_length
FROM customer
WHERE city = 'Chennai';
```

**Output:**
<img width="872" height="407" alt="image" src="https://github.com/user-attachments/assets/0c49f621-17f2-4aea-99cb-869af8ef851c" />

![Output7](output.png)

**Question 8**

Write the SQL query that accomplishes the selection of average price for each category from the "products" table and includes only those products where the average price falls between 10 and 15.

Sample table: products



For example:

Result
category_id  AVG(Price)
-----------  ----------
1            12.375
Answer:(penalty regime: 0 %)

```sql
SELECT category_id, AVG(price) AS "AVG(Price)"
FROM products
GROUP BY category_id
HAVING AVG(price) BETWEEN 10 AND 15;
```

**Output:**
<img width="871" height="427" alt="image" src="https://github.com/user-attachments/assets/2ddedff8-5a73-4ccc-950f-1f5606a505cc" />

![Output8](output.png)

**Question 9**

Write the SQL query that accomplishes the selection of number of products for each category from products table which includes only those products where the category ID is greater than 2.

Sample table: products



For example:

Result
category_id  COUNT
-----------  ----------
3            3
Answer:(penalty regime: 0 %)
```sql
SELECT category_id, COUNT(*) AS COUNT
FROM products
WHERE category_id > 2
GROUP BY category_id;
```

**Output:**
<img width="868" height="430" alt="image" src="https://github.com/user-attachments/assets/6c086c11-ec1f-41db-ad7a-9cff2f49036e" />

![Output9](output.png)

**Question 10**

Write the SQL query that accomplishes the grouping of data by joining date (jdate), calculates the minimum work hours for each date, and excludes dates where the minimum work hour is not less than 10.

Sample table: employee1



For example:

Result
jdate       MIN(workhour)
----------  -------------
2002.0      9
2004.0      9
2006.0      9
Answer:(penalty regime: 0 %)

```sql
SELECT jdate, MIN(workhour) AS "MIN(workhour)"
FROM employee1
GROUP BY jdate
HAVING MIN(workhour) < 10;
```

**Output:**
<img width="882" height="508" alt="image" src="https://github.com/user-attachments/assets/62e428d4-0d82-41cb-a98c-85ab4bde9c04" />

![Output10](output.png)


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
