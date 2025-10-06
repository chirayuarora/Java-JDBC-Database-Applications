# Java JDBC Database Applications

## 📌 Overview
This repository contains three Java applications built using **JDBC (Java Database Connectivity)** to demonstrate database interaction, transaction handling, and software architecture (MVC).

---

## 🧩 Part A: Connecting to MySQL and Fetching Data
**Objective:**  
Demonstrates how to connect to a MySQL database and fetch data using JDBC.

**Features:**
- Connects to database using `DriverManager`
- Executes `SELECT` query on `Employee` table
- Displays records with `EmpID`, `Name`, and `Salary`

---

## ⚙️ Part B: CRUD Operations on Product Table
**Objective:**  
Implements a menu-driven CRUD application using JDBC with transaction management.

**Features:**
- Create, Read, Update, Delete operations on `Product` table  
- Uses `PreparedStatement` for parameterized queries  
- Includes `setAutoCommit(false)`, `commit()`, and `rollback()` for data integrity  

**Table Structure:**
ProductID | ProductName | Price | Quantity

---

## 🎓 Part C: Student Management System (MVC Architecture)
**Objective:**  
Demonstrates the **Model-View-Controller** pattern with JDBC.

**Structure:**
- **Model:** `Student` class (StudentID, Name, Department, Marks)
- **View:** Console-based menu for CRUD operations
- **Controller:** Handles all database logic using JDBC and `PreparedStatement`

**Highlights:**
- Clean separation of concerns
- Secure SQL operations
- Modular and scalable design

---

## 💡 Technologies Used
- Java SE
- JDBC API
- MySQL Database
- MVC Architecture
- Transaction Management

---

## 🚀 How to Run
1. Configure your MySQL database:
   - Create tables: `Employee`, `Product`, `Student`
   - Update connection URL, username, and password in code.
2. Compile and run Java files:
   javac *.java
   java Main
Follow menu prompts for CRUD operations.

🧠 Learning Outcomes
Establish JDBC connection with MySQL

Perform CRUD operations safely

Apply MVC pattern in database-driven applications

Handle transactions and exceptions effectively

🧑‍💻 Author
Chirayu Arora