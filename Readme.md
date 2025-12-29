# Online Assessment Platform

The Online Assessment Platform is a full-stack MERN (MongoDB, Express, React, Node.js) web application designed to facilitate comprehensive online exams. It features automated grading, result analysis, exam scheduling, and role-based access for Admins and Students.

## Project Structure

The project is divided into two main components:

*   **[Frontend](./online-assessment-platform-frontend)**: Built with React.js, Redux-Thunk, and Tailwind CSS.
*   **[Backend](./online-assessment-platform-backend)**: Built with Node.js, Express.js, and MongoDB.

```text
Online_Assessment_Platform/
├── online-assessment-platform-backend/   # Backend Node.js/Express Application
│   ├── config/                           # Database configuration
│   ├── controllers/                      # Route controllers (logic)
│   ├── middleware/                       # Custom middleware (Auth, Error handling)
│   ├── models/                           # Mongoose models (User, Exam, Question)
│   ├── routes/                           # API routes
│   ├── .env                              # Backend environment variables
│   ├── server.js                         # Entry point for backend
│   └── package.json                      # Backend dependencies
│
├── online-assessment-platform-frontend/  # Frontend React Application
│   ├── public/                           # Static files
│   ├── src/
│   │   ├── actions/                      # Redux actions
│   │   ├── components/                   # Reusable UI components
│   │   ├── pages/                        # Page components (AdminDashboard, StudentDashboard)
│   │   ├── reducers/                     # Redux reducers
│   │   ├── App.js                        # Main App component
│   │   └── index.js                      # Entry point for frontend
│   ├── .env                              # Frontend environment variables
│   └── package.json                      # Frontend dependencies
│
└── README.md                             # Root project documentation
```

## Features

### Admin
*   **Question Bank Management**: Create, edit, and manage questions.
*   **Exam Management**: Schedule exams, manage timing, and availability.
*   **Automated Grading**: Auto-grade exams based on predefined answers.
*   **Analytics**: View detailed student performance and result analysis.
*   **User Management**: Manage student profiles and roles.

### Student
*   **Exam Participation**: Take exams scheduled by the admin.
*   **Results**: View exam scores and grading breakdowns.
*   **Progress**: Track individual performance over time.

## Tech Stack

*   **Frontend**: React.js, Redux-Thunk, React-Router, Tailwind CSS.
*   **Backend**: Node.js, Express.js, MongoDB (Mongoose).
*   **Authentication**: JWT (JSON Web Tokens).

## Getting Started

To run the application locally, you must set up both the backend server and the frontend client.

### Prerequisites
*   Node.js installed.
*   MongoDB installed locally or a MongoDB Atlas account.

### 1. Backend Setup
Navigate to the backend directory and install dependencies:

```bash
cd online-assessment-platform-backend
npm install
```

Create a `.env` file in the `online-assessment-platform-backend` directory:
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRE=1h
```

Start the server:
```bash
npm run dev
```

### 2. Frontend Setup
Navigate to the frontend directory and install dependencies:

```bash
cd online-assessment-platform-frontend
npm install
```

Create a `.env` file in the `online-assessment-platform-frontend` directory:
```env
REACT_APP_API_URL=http://localhost:5000 # Or your deployed backend URL
```

Start the client:
```bash
npm start
```
