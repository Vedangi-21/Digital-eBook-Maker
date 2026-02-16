# 📚 Digital eBook Maker

A full-stack web application that enables users to create, edit, preview, and download digital books with secure authentication and Google Sign-In.

---

## 🎯 Overview

Digital eBook Maker provides an integrated platform for creating, customizing, managing, and exporting digital books using structured templates and secure user authentication.

The system supports email/password login, Google OAuth authentication, JWT-based security, real-time editing, plagiarism checking, and PDF export functionality.

---

## 🏗️ System Architecture

Frontend (React + Vite)
⬇
REST APIs
⬇
Backend (.NET Core for Authentication & APIs)
⬇
Database (MongoDB / MySQL)

---

## ✨ Features

* User Registration & Login
* Google Sign-In Integration
* JWT-based Authentication
* Role-based Protected Routes
* Dashboard for Book Management
* Template-Based eBook Creation
* Real-Time eBook Editing
* Plagiarism Checker
* Download eBook as PDF
* Responsive UI Design

---

## 📦 Modules

### 1️⃣ Authentication Module

* Email/Password Registration
* Secure Login System
* Google OAuth Integration
* JWT Token Generation & Validation
* Forgot Password & Reset Password

### 2️⃣ Dashboard Module

* View Created Books
* Edit or Delete Drafts
* Manage Templates

### 3️⃣ Editor Module

* Rich Text Editing
* Structured Chapter Management
* Template Customization
* Save & Preview Functionality

### 4️⃣ Export Module

* Convert eBook content into PDF
* Maintain layout and formatting in downloaded file

### 5️⃣ Explore & Reader Module

* Browse Public eBooks
* Reader View Mode

---

## 🛠️ Technologies Used

### Frontend

* React (Vite)
* JavaScript
* CSS
* Axios

### Backend

* .NET Core
* REST APIs
* JWT Authentication
* Google OAuth Integration

### Database

* MongoDB / MySQL

### Tools

* Git & GitHub
* Postman
* VS Code

---

## 🔐 Authentication Flow

* User logs in using Email/Password or Google Sign-In
* Backend validates credentials using .NET
* JWT token is generated and returned to frontend
* Protected routes verify token before granting access
* Backend APIs validate token for secured operations

Security Measures:

* Secure password hashing
* Token expiration handling
* Role-based access control
* Server-side validation

---

## 📈 Project Highlights

* Implemented secure authentication system using .NET Core
* Integrated Google Sign-In functionality
* Developed complete frontend workflow using React
* Enabled structured digital content creation
* Implemented PDF download feature
* Achieved seamless frontend-backend integration

---

## 👩‍💻 Team Contribution

This project was developed collaboratively by a 4-member team.

---

### 🔹 Vedangi Pagar – Authentication Module

* Designed and implemented the complete authentication system using .NET Core
* Developed REST APIs for User Registration and Login
* Implemented JWT token generation, validation, and expiration handling
* Integrated Google Sign-In using OAuth
* Developed Login, Register, Forgot Password, and Reset Password pages in React
* Connected frontend authentication flows with backend APIs
* Implemented secure password hashing and server-side validation

---

### 🔹 Sadhna Patidar – Dashboard Module

* Developed core eBook CRUD APIs (Create, Read, Update, Delete)
* Implemented book management functionality within the dashboard
* Integrated backend APIs with frontend dashboard interface
* Implemented protected routing in React for secure access
* Developed PDF export functionality for downloading eBooks
* Managed server-side validations for book-related operations

---

### 🔹 Gayatri Ingale – Editor Module

* Designed and implemented the eBook Editor functionality
* Developed rich text editing and structured content management features
* Implemented template selection and customization logic
* Managed chapter organization and dynamic content rendering
* Integrated editor module with backend APIs
* Ensured proper formatting preservation during PDF export

---

### 🔹 Monika Barge – Testing & Documentation Module

* Created comprehensive API test cases
* Performed functional and integration testing of all modules
* Conducted authentication and role-based access testing
* Identified and reported bugs during development
* Prepared technical documentation and user workflow documentation
* Assisted in debugging and final deployment verification

---

## 🚀 Future Enhancements

* Cloud Deployment (AWS / Azure)
* EPUB export functionality
* AI-powered writing assistance
* Multi-language support
* Advanced plagiarism detection

