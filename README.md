# 🚖 CabXpress — Taxi Booking Platform

A full-stack taxi booking system designed to simulate real-world ride-hailing platforms with secure authentication, role-based access, and scalable architecture.

---

## 📌 Overview

CabXpress is a full-stack web application that allows users to book rides, drivers to manage trips, and administrators to control system operations.

It demonstrates real-world software engineering practices including REST APIs, authentication, database design, and modern frontend development.

---

## ✨ Key Features

### 👤 User Features
- Register and login securely
- Book a taxi instantly
- View ride history
- Track booking status

### 🚗 Driver Features
- Accept or reject ride requests
- Manage trip status
- View assigned rides

### 🛠 Admin Features
- Manage users and drivers
- Monitor all bookings
- System-level control dashboard

---

## 🧱 Tech Stack

### Frontend
- React.js
- TypeScript
- HTML5 / CSS3

### Backend
- Java
- Spring Boot
- RESTful APIs

### Database
- MySQL

### Authentication
- JWT (JSON Web Token)

---

## 🏗 System Architecture
Frontend (React)
↓
REST API (Spring Boot)
↓
Database (MySQL)

---

## 🚀 Getting Started

### Prerequisites
- Node.js
- Java 17+
- MySQL
- Maven

---

### ⚙️ Backend Setup

cd backend
mvn clean install
mvn spring-boot:run
Backend runs on: http://localhost:8080

💻 Frontend Setup
cd frontend
npm install
npm start
Frontend runs on: http://localhost:3000

🗄 Database Setup
CREATE DATABASE cabxpress;

Configure application.properties:
spring.datasource.url=jdbc:mysql://localhost:3306/cabxpress
spring.datasource.username=root
spring.datasource.password=your_password

🔐 Authentication
JWT-based authentication system
Secure login/logout flow
Role-based access (User / Driver / Admin)

📸 Screenshots
<img width="1910" height="1074" alt="Screenshot 2026-05-19 210848" src="https://github.com/user-attachments/assets/fbddf631-2642-4d3b-a70a-6b002ba43f6b" />

📁 Project Structure
CabXpress/
│
├── backend/
├── frontend/
├── database/
├── screenshots/
└── README.md

🎯 Learning Outcomes
Full-stack application development
REST API design
JWT authentication system
Database design & integration
Role-based access control
Frontend-backend integration

👨‍💻 Author
Nimsara Perera
IT Undergraduate
GitHub: https://github.com/NimsaraP

📌 Future Improvements
Real-time ride tracking (Google Maps API)
Payment gateway integration
Live notifications
Mobile app version





