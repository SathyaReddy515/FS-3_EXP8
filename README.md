# 📘 Student REST API using Spring Boot

## 📌 Experiment Title
Implementation of REST API using Spring Boot with MySQL Database (CRUD Operations)

---

## 🎯 Objective
To develop a RESTful web service using Spring Boot that performs CRUD operations (Create, Read, Update, Delete) on a Student entity and connects to a MySQL database.

---

## 🛠️ Technologies Used
- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- MySQL Database
- IntelliJ IDEA / Eclipse
- Postman

---

## 📂 Project Structure

com.example.restapi

├── controller  
├── service  
├── repository  
├── model  
└── RestapiApplication.java  

---

## 🧩 Components Description

### 1️⃣ Model
- Represents Student entity
- Contains fields:
  - id (Primary Key)
  - name
  - course

---

### 2️⃣ Repository
- Interface for database operations
- Provides built-in CRUD functionality

---

### 3️⃣ Service
- Contains business logic
- Handles communication between controller and repository

---

### 4️⃣ Controller
- Handles HTTP requests
- Base URL: `/api/students`

---
### Application Running
![App Screenshot](./Images/Screenshot 2026-03-23 122340.png)

---
## 🌐 REST API Endpoints

### 🔹 1. Get All Students
- Method: GET  
- URL:  
  http://localhost:8080/api/students  

📸 Screenshot:  
![App Screenshot](./Images/get.png)

---

### 🔹 2. Add New Student
- Method: POST  
- URL:  
  http://localhost:8080/api/students  

- Request Body (JSON):
{
"name": "Rahul",
"course": "Spring Boot"
}

📸 Screenshot:  
![App Screenshot](./Images/post.png)

---

### 🔹 3. Update Student
- Method: PUT  
- URL:  
  http://localhost:8080/api/students/{id}  

- Request Body (JSON):
{
"name": "Updated Name",
"course": "Updated Course"
}

📸 Screenshot:  
![App Screenshot](./Images/Put.png)

---

### 🔹 4. Delete Student
- Method: DELETE  
- URL:  
  http://localhost:8080/api/students/{id}  

📸 Screenshot:  
![App Screenshot](./Images/Delete.png)

---

### 🔹 5. Database Output (MySQL)
- Table is automatically created by Spring Boot
- Data is inserted, updated, and deleted using API

📸 Screenshot:  
(Add MySQL table screenshot here)

---

## ⚙️ Configuration (application.properties)

- Database URL: jdbc:mysql://localhost:3306/studentdb  
- Username: root  
- Password: YOUR_PASSWORD  
- JPA Auto Update Enabled  
- Server Port: 8080  

---

## 🗄️ Database Setup

- Create database using:
  CREATE DATABASE studentdb;

- No need to create tables manually

---

## ▶️ How to Run the Project

1. Open project in IntelliJ or Eclipse  
2. Run the main application file  
3. Server starts at:  
   http://localhost:8080  

---

## 🧪 Testing

- Tool used: Postman  
- Tested API methods:
  - GET
  - POST
  - PUT
  - DELETE  

---

## ✅ Result

- REST API successfully created  
- All CRUD operations performed successfully  
- Application connected to MySQL database  
- Data stored, retrieved, updated, and deleted successfully  

---

## 📌 Conclusion

This experiment demonstrates how to build a RESTful web service using Spring Boot and MySQL. It shows how CRUD operations are implemented using layered architecture and tested using Postman.

---

## 🚀 Future Enhancements

- Add validation  
- Add exception handling  
- Integrate Swagger UI  
- Implement security  

---
