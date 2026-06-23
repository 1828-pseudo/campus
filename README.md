# Campus Suite – College Management System

Campus Suite is a web-based college management system designed to simplify day-to-day academic and administrative tasks. The project provides a centralized platform where student information, attendance records, academic details, and other campus-related activities can be managed efficiently.

## Overview

Managing student records manually can be time-consuming and prone to errors. Campus Suite aims to digitize these processes by providing an easy-to-use interface for handling student data and academic operations.

The project follows a full-stack architecture with a frontend for user interaction and a backend API for data management and authentication.

## Features

* Student record management
* Secure user authentication
* Attendance tracking
* Academic information management
* Responsive user interface
* RESTful API integration
* MongoDB database connectivity

## Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication & Security

* JSON Web Tokens (JWT)
* bcryptjs

## Project Structure

```text
Campus-Suite/
│
├── frontend/
│   ├── HTML pages
│   ├── CSS files
│   └── JavaScript files
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/campus-suite.git
cd campus-suite
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the backend directory and add:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 4. Start the server

```bash
npm run dev
```

or

```bash
npm start
```

The backend will run on:

```text
http://localhost:5000
```

## API Endpoints

### Authentication

```http
POST /api/auth/register
POST /api/auth/login
```

### Students

```http
GET    /api/students
POST   /api/students
PUT    /api/students/:id
DELETE /api/students/:id
```

## Learning Outcomes

This project helped in understanding:

* Full-stack web development
* REST API design
* Database modeling with MongoDB
* User authentication using JWT
* Backend architecture using Express.js
* CRUD operations and data management

## Future Improvements

* Faculty management module
* Timetable management
* Examination portal
* Result generation system
* Notifications and announcements
* Role-based access control
* Dashboard analytics

## Author

Developed as an academic project to explore modern web development concepts and build a practical college management solution.
