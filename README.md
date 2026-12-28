# University Management System

A Java-based desktop application for managing core university operations, including student and faculty records, leave management, examination results, and fee information.

**Academic context:** QUEST ( Quaid-e-Awam University of Engineering, Science & Technology), Nawabshah.

## Overview

The university Management System is built with Java Swing for the desktop interface and MySQL for database storage. JDBC is used to connect the application to the database.

## Features

- Student information management
- Faculty information management
- View and update student and faculty records
- Student and faculty leave entry and leave details
- Examination results and marks entry
- Fee structure and student fee forms
- Login interface
- Utility options such as Notepad and Calculator

## Technology Stack

- **Language:** Java
- **Desktop UI:** Java Swing
- **Database:** MySQL
- **Database connectivity:** JDBC / MySQL Connector
- **IDE:** Use the Java IDE of your choice

## Project Structure

```text
university-management-system/
└── src/
    └── UniversityManagementSystem/
        ├── Conn.java
        └── ...
```

The source tree may contain additional classes and resources; see the repository for the complete project.

## Getting Started

1. Install a compatible JDK.
2. Install MySQL Server.
3. Create the database expected by the application and configure its tables.
4. Add the MySQL Connector/J driver to the project classpath.
5. Configure the database connection using environment variables:
   - `DB_URL` — JDBC connection URL, for example `jdbc:mysql://localhost:3306/universitymanagementsystem`
   - `DB_USER` — MySQL username
   - `DB_PASSWORD` — MySQL password
6. Open the project in your Java IDE, build it, and run the application's login/main class.

> Database schema and table names must match the SQL queries used by the source code. This README does not assume a schema that has not been supplied.

## Security

- Do not commit database passwords, API keys, or other secrets.
- Keep local environment files out of version control.
- If credentials were previously committed to a public repository, rotate them; deleting them from the latest file does not remove them from Git history.

## Academic Project

This project is presented as part of the user's academic and software-development portfolio associated with **QUEST Nawabshah**.

## Future Improvements

- Add database schema and setup scripts.
- Improve input validation and error handling.
- Add role-based access control.
- Add automated tests and deployment documentation.

---

**Repository:** [University Management System](https://github.com/firza-malik/2nd-project)  
**Developer:** [Firza Malik](https://github.com/firza-malik)  
**University:** QUEST, Nawabshah
