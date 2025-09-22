# Task-1-
Sql task 1
Task 1 - Database Schema Design (Library Management System)
Library Management System – This schema is designed to manage students, books, and the borrowing process.
Entities & Tables

 \1. Students
student_id (Primary Key, Auto Increment)  
name (Not Null)  
email (Unique)  

### 2. Books
book_id (Primary Key, Auto Increment)  
title (Not Null)  
author

### 3. BorrowedBooks
borrow_id (Primary Key, Auto Increment)  
student_id (Foreign Key → Students.student_id)  
book_id (Foreign Key → Books.book_id)  
borrow_date (Date of borrowing)  

