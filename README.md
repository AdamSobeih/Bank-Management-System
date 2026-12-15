# Bank Management System

## Overview

A console-based banking management system developed using C++ as part of my programming learning journey.

The project focuses on applying programming fundamentals, problem-solving skills, user management, access control, and file-based data storage.

## Features

### Client Management
- Add new clients.
- Display all clients.
- Search for clients.
- Update client information.
- Delete clients.

### User Management
- User authentication and login.
- Add, update, delete, and search for users.
- Assign individual user permissions.
- Protect the administrator account.
- Access control using bitmasking.

### Financial Transactions
- Deposit money.
- Withdraw money.
- Check and display client balances.
- Calculate total client balances.
- Confirm transactions before execution.

## Programming Concepts Applied

- Structures and Enumerations
- Vectors and Data Structures
- File Handling and Data Persistence
- String Manipulation
- Serialization and Deserialization
- Bitwise Operations and Bitmasking
- Authentication and Authorization
- CRUD Operations
- Pass by Reference and Pass by Value
- Modular Programming
- Input Validation
- Linear Search
- Code Reusability

## Technologies Used

- C++
- Visual Studio
- Text File Storage

## Project Structure

- `Bank.cpp` - Main source code.
- `Clients.txt` - Local client data.
- `Users.txt` - Local user data.
- `README.md` - Project documentation.
- `.gitignore` - Git exclusion rules.

## Getting Started

1. Download or clone this repository.
2. Copy `Users.example.txt` and rename the copy to `Users.txt`.
3. Copy `Clients.example.txt` and rename the copy to `Clients.txt`.
4. Compile and run `Bank.cpp` on Windows using a C++ compiler.
5. Make sure the data files are in the program's working directory.
6. Log in using the demo credentials below.

### Demo Login

- Username: `Admin`
- Password: `demo-only`

All sample data is fictional and intended for educational purposes only. Do not use real banking information or passwords.


## Future Improvements

- Improve input validation.
- Implement password hashing.
- Improve permission management.
- Replace text files with a database.
- Refactor the system using Object-Oriented Programming.

## Learning Purpose

This project was developed as part of Course 8 in the Programming Roadmap by Mohammed Abu-Hadhoud.

It is an educational project and is not intended for real-world banking operations.
