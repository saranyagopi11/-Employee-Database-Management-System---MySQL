# Employee Database Management System (MySQL)

## 📌 Project Overview

This project demonstrates how to create and manage an Employee Database using MySQL. It includes table creation, employee records, and SQL queries used to retrieve meaningful business insights.

The project is designed to practice SQL concepts such as:

- Database Creation
- Table Creation
- Data Insertion
- Data Retrieval
- Filtering
- Aggregate Functions
- GROUP BY
- Sorting
- Employee Data Analysis

---

## 📂 Project Structure

```
Employee Database/
│
├── EmployeeDB_1200 in sql.sql      # SQL Script
├── EmployeeDB_1200_Records.csv     # Employee Dataset
├── Screenshots/
│   ├── database.png
│   ├── table_structure.png
│   ├── query_output_1.png
│   ├── query_output_2.png
│   └── query_output_3.png
└── README.md
```

---

## 🗄 Database Information

**Database Name**

```
emp1
```

**Table Name**

```
employees_1
```

---

## 📊 Table Columns

| Column | Data Type |
|----------|-----------|
| Employee | INT |
| EmpName | VARCHAR(20) |
| Gender | VARCHAR(10) |
| Department | VARCHAR(30) |
| Designation | VARCHAR(50) |
| Salary | INT |
| Age | INT |
| Experience | INT |
| City | VARCHAR(30) |
| JoinDate | DATE |

---

## 📁 Dataset

The project includes a CSV file containing employee information such as:

- Employee ID
- Employee Name
- Gender
- Department
- Designation
- Salary
- Age
- Experience
- City
- Join Date

---

## 🔍 SQL Queries Performed

### View All Employees

```sql
SELECT * FROM employees_1;
```

---

### Employees with Salary Greater Than 20,000

```sql
SELECT EmpName, Department, Salary
FROM employees_1
WHERE Salary >= 20000;
```

---

### Average Salary by Department

```sql
SELECT Department,
AVG(Salary)
FROM employees_1
GROUP BY Department;
```

---

## 📈 SQL Concepts Used

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- Aggregate Functions
- AVG()
- Database Design
- Table Creation
- Data Types

---

## 🖥 Tools Used

- MySQL Workbench
- MySQL Server
- CSV Dataset
- GitHub

---

## 📷 Project Screenshots

### Database

(Add database screenshot)

### Table Structure

(Add table screenshot)

### Query Results

(Add query screenshots)

---

## 🎯 Learning Outcomes

After completing this project, I gained practical experience in:

- Designing relational databases
- Creating SQL tables
- Importing CSV data into MySQL
- Writing SQL queries
- Using aggregate functions
- Filtering records
- Grouping data for analysis
- Managing employee information

---

## 👩‍💻 Author

Sara

Aspiring Data Analyst

Skills:
- SQL
- MySQL
- Power BI
- Excel
- Python (Beginner)
