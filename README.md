# Task 2: Form Data Persistence with Spring Boot & MySQL

This repository contains the implementation for **Task 2** of the Java Full Stack Web Development Internship at **Maincrafts Technology**. Building upon the static landing page from Task 1, this milestone focuses on data persistence, database integration, and creating a REST API endpoint.

## Project Overview
The objective of this task is to capture user details submitted through a frontend contact form, transmit that data to a Spring Boot backend, and securely persist it into a local MySQL relational database using Spring Data JPA. Additionally, a dedicated GET endpoint exposes the saved entries in raw JSON format.

---

## Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript (Fetch API)
- **Backend:** Java 21, Spring Boot (Web, Data JPA)
- **Database:** MySQL
- **Build Tool:** Maven

---

## Features
- **Full-Stack Data Flow:** Demonstration of complete frontend ➔ backend ➔ database data pipeline.
- **ORM Mapping:** Object-Relational Mapping (ORM) handles automatic table construction via Hibernate.
- **Data Persistence:** User feedback/contact data is retained permanently inside a database.
- **RESTful JSON Endpoint:** Exposes a clean API for reading submitted contact records.

---

## 📋 Pre-requisites & Database Setup

Before running the application locally, you must set up your local MySQL schema:

1. Open your **MySQL Command Line Client**, **MySQL Workbench**, or **XAMPP Shell**.
2. Execute the following SQL query to create a blank database:
   ```sql
   CREATE DATABASE maincrafts_db;
3. Open src/main/resources/application.properties in your IDE and update the connection credentials to match your local setup:
   ```
   spring.datasource.url=jdbc:mysql://localhost:3306/maincrafts_db?useSSL=false&serverTimezone=UTC
   spring.datasource.username=YOUR_MYSQL_USERNAME
   spring.datasource.password=YOUR_MYSQL_PASSWORD

   # Automatically updates database schema on startup
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
## How to Run and Test

1. Run the Backend Server
Import this repository as a Maven project inside IntelliJ IDEA or VS Code, locate DemoApplication.java, and execute it. Alternatively, launch it via terminal from the root folder:
   ```Bash
   ./mvnw spring-boot:run
   
2. Submit Data via Frontend
Open your index.html file inside a web browser, complete the form fields (Name, Email, Message), and hit Send Message.

3. Verify Database Insertion
Verify that data has successfully settled into your database by executing:
   ```SQL
   USE maincrafts_db;
   SELECT * FROM contacts;
   
4. Check JSON Output
Navigate to the following browser address to view the JSON output fetched straight from your database tracking table:
   ```Plaintext
   http://localhost:8080/contacts
