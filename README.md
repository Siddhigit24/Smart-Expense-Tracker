💰 Smart Expense Tracker

📌 Project Overview

Smart Expense Tracker is a full-stack web application developed to help users manage and track their daily expenses efficiently.

The application allows users to record expenses, manage transactions, monitor spending, and organize their financial activities through an interactive user interface.

It is developed using Java, Spring Boot, React.js, MySQL, and JWT Authentication, following a REST API-based architecture.

🚀 Features

- User Registration and Login.
- Secure Authentication using JWT.
- Add new expenses.
- View all expense records.
- Update existing expenses.
- Delete expense records.
- Categorize expenses.
- Track daily expenses.
- Manage personal financial records.
- RESTful API integration.
- MySQL database integration.

🛠️ Technologies Used

Technology| Purpose
Java| Backend Programming
Spring Boot| Backend Framework
Spring Security| Application Security
JWT| User Authentication
Spring Data JPA| Database Operations
Hibernate| ORM Framework
React.js| Frontend Development
HTML & CSS| UI Design
JavaScript| Frontend Logic
MySQL| Database Management
Maven| Dependency Management
Docker| Application Containerization
Postman| API Testing
Git & GitHub| Version Control

🏗️ Project Architecture

          React.js Frontend
                 |
                 |
              REST API
                 |
                 |
          Spring Boot Backend
                 |
          Spring Security
                 |
          JWT Authentication
                 |
                 |
          Spring Data JPA
                 |
                 |
             MySQL DB

📂 Project Structure

smart-expense-tracker/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/expensetracker/
│   │   │   │       └── smart_expense_tracker/
│   │   │   │
│   │   │   └── resources/
│   │   │
│   │   └── test/
│   │
│   └── pom.xml
│
├── frontend/
│   └── React Application
│
├── Dockerfile
└── README.md

Note: Adjust the folder structure according to your actual GitHub repository.

⚙️ Installation and Setup

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Backend Setup

Navigate to the backend project directory.

cd smart-expense-tracker

Install Maven dependencies:

mvn clean install

Run the Spring Boot application:

mvn spring-boot:run

Backend runs on:

http://localhost:8080

3. Database Configuration

The project uses MySQL.

Create a database:

CREATE DATABASE expense_tracker;

Configure your MySQL username, password, and database connection in "application.properties".

4. Frontend Setup

Navigate to the React frontend directory.

cd frontend

Install dependencies:

npm install

Start the React application:

npm start

🔐 Security

- JWT-based authentication.
- Secure user login.
- Spring Security integration.
- Protected API endpoints.
- Authenticated access to application resources.

🧪 API Testing

Postman is used to test REST APIs, including:

- User Registration.
- User Login.
- Add Expense.
- Get Expenses.
- Update Expense.
- Delete Expense.

🎯 Learning Outcomes

- Developed a full-stack application using Java and React.js.
- Implemented RESTful APIs using Spring Boot.
- Learned authentication and authorization using JWT.
- Integrated MySQL using Spring Data JPA.
- Practiced CRUD operations.
- Understood frontend and backend integration.
- Explored Docker for application containerization.
- Improved problem-solving and debugging skills.

👩‍💻 Developer

Siddhi Taware

B.E. Information Technology | 2027 Graduate

Project: Smart Expense Tracker

Domain: Java Full Stack Development

---

⭐ If you find this project useful, consider giving it a star!# Smart-Expense-Tracker
