# TaskManager

A full-stack Task Manager application built with Node.js, Express.js, React (Vite), and Prisma ORM, following the MVC (Model-View-Controller) architecture. The application provides secure user authentication using JWT (JSON Web Tokens), robust input validation, and efficient database management.

# Features

 * User Registration and Login
 * JWT-based Authentication & Authorization
 * Create, Read, Update, and Delete (CRUD) Todo Tasks
 * Protected Routes for Authenticated Users
 * Input Validation and Error Handling
 * Prisma ORM for Database Operations
 * MVC Architecture for Better Code Organization
 * RESTful API Design
 * Responsive React Frontend built with Vite used ant design
 * Secure Token Management

#Tech Stack

Backend
 Node.js
 Express.js
 Prisma ORM
 JWT Authentication
 Express Validator / Validation Middleware
 MVC Architecture
 
Frontend
 React.js
 Vite
 Axios
 React Router DOM
 Ant Design

# Project Structure
Backend (MVC Pattern)
backend/
├── controllers/
├── models/
├── routes/
├── middleware/
├── validations/
├── prisma/
├── dbConfig/
└── server.js

Frontend
frontend/
├── src/
│   ├── components/
│   ├── views/
│   ├── validations/
│   └── App.jsx
└── vite.config.js

#Authentication Flow

User registers or logs in.
<img width="1366" height="605" alt="Screenshot (1202)" src="https://github.com/user-attachments/assets/305f7455-5a2d-4df5-acb5-40dd51688f3a" />
<img width="1365" height="607" alt="Screenshot (1201)" src="https://github.com/user-attachments/assets/1befdd9c-6466-486c-85a8-f29c2f462b68" />


Server validates request data.
JWT token is generated upon successful authentication.
Token is used to access protected API routes.
Authorized users can manage their todo tasks securely.
Key Learning Outcomes
Implementing MVC architecture in Express.js
Using Prisma ORM for database management
Building secure authentication with JWT
Creating reusable validation middleware
Developing REST APIs with Node.js and Express
Integrating React frontend with backend services
Managing application state and protected routes
