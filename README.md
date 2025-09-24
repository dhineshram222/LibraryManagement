# LibraryManagement

# Overview

The Library Management System is a database-driven application designed to automate and manage common library operations such as adding books, registering members, issuing and returning books, calculating fines, and managing authors, publishers, and suppliers.

This project is developed using:

Java Swing for the user interface

Oracle Database for data storage

JDBC for connectivity between frontend and backend

---

# Objectives

Automate manual library processes

Provide role-based access (Admin and Member)

Manage book availability and borrowing transactions

Systematically calculate fines for overdue books

Maintain consistent and structured library records

---

# Features

## Admin

Add, update, or delete books

Manage authors, publishers, and suppliers

Register and manage members

Issue, return, and renew books

View borrowing history

## Member

Login with credentials

Search for books by title, author, or ISBN

Borrow available books

Return or renew borrowed books

View pending fines

## Database Schema (Simplified)

ADMIN → Stores admin login credentials

MEMBER → Stores member details

AUTHOR_DETAILS → Stores author information

PUBLISHER → Stores publisher details

SUPPLIER → Stores supplier details

BOOK_DETAILS → Stores book ISBN, title, and category

BOOK → Stores individual copies of each book and their availability status

BORROW → Tracks issue/return/renew details along with fines

# Workflow

Login → System validates credentials (Admin or Member).

Admin Dashboard → Manage books, members, and transactions.

Member Dashboard → Search, borrow, return, renew books, and check fines.

Borrow Process → Updates BORROW and changes book status to Issued.

Return Process → Updates BORROW with return date, calculates fine if overdue, and resets book status to Available.

Renew Process → Extends due date in BORROW.

---

# Tech Stack

Frontend: Java Swing

Backend: Java (JDBC)

Database: Oracle DB

IDE: NetBeans

---

# How to Run

Install Oracle Database and configure connection.

Create required tables using the provided schema.

Open the project in NetBeans.

Update JDBC connection settings in the code.

Run the project → Login as Admin or Member.
