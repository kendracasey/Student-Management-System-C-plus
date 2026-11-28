# Student-Management-System-C++

# Project Overview

The Student Management System (SMS) is a console-based application developed using **C++ and Object-Oriented Programming (OOP) principles.** The system is designed to simplify the management of student records by providing an administrator with a structured way to:
- Add, view, update, delete, search, import, and export student information.

The application uses a **menu-driven interface**, allowing the administrator to interact with student records through a set of clearly defined operations.

Each student record contains:

- Student ID
- Full Name
- Age
- Registered Course
- GPA
- Phone Number

The main objective of this project is to apply fundamental C++ programming concepts, including **classes, objects, encapsulation, inheritance, file handling, and dynamic data structures.**

# Main Menu

<img width="562" height="414" alt="image" src="https://github.com/user-attachments/assets/f542669b-ae16-4986-a8a4-2e7a51de702e" />

# Workflow
- Login
- The system checks the entered credentials.
- The application displays the Student Management System menu.
- The administrator selects an operation.
- The selected function performs the requested operation.
- The system displays the result.
- The administrator can continue selecting operations until choosing to exit.

# Features
1. Administrator Login
2. Add Student Records
3. View Student Records
4. Edit Student Information
5. Delete Student Records
6. Search Student by ID
7. Import Student Records
8. mport Student Records

# Classes

## 1. Student Class - Encapsulation 

The Student class represents an individual student within the system.
It contains private attributes:
- sid
- fullName
- stdage
- regcourse
- cgpa
- phoneNumber

## 2. StudentDatabase Class

The StudentDataBase class manages the collection of student records. It uses a vector<Student> to store student objects dynamically.

Main responsibilities:
- addStudent() – Adds a student object to the database.
- viewStudents() – Displays all stored student records.
- editStudent() – Updates an existing student record.
- deleteStudent() – Removes a student record.
- searchStudent() – Searches for student records using an ID or keyword.
- saveStudentsToFile() – Exports student information to a file.
- importfile() – Imports student information from a file.

## 3. User Class

The User class contains protected attributes for:

Username

Password

## 4. Admin Class - Inheritance

The Admin class inherits from both User and StudentDataBase.

# How to Run the Project

## Prerequisites
A C++ compiler such as GCC or MinGW.
Visual Studio Code, Visual Studio, or another C++ development environment.
## Compile the Application
If the source file is named main.cpp, compile it using:

g++ main.cpp -o student_management

Run the Application
- On Windows:
**student_management.exe**
- On Linux or macOS:
**./student_management**

# NOTE: 
Find the below credentials for entering the system if you have the access to run the application

username : admin

password : 123

## Author: Kendra Casey
