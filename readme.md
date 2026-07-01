# AnonChat

> **A secure, real-time anonymous messaging platform for educational institutes.**

AnonChat is a full-stack MERN application developed as a Final Year Project. It enables students to communicate anonymously within institute-managed groups while providing authorized moderators with the tools necessary to manage communities responsibly.

Unlike traditional messaging platforms, AnonChat protects students' identities inside group conversations. Only authorized administrators can reveal a student's identity when investigating reports or misconduct.

---

## Features

### Authentication

- Institutional email registration
- Email OTP verification
- Secure login
- Forgot password
- Password reset
- JWT authentication
- Protected routes
- Automatic role assignment by the backend

---

### Anonymous Group Chat

- Real-time messaging using Socket.IO
- Anonymous identities inside groups
- Group-based conversations
- Join request system
- File sharing support
- Online communication

---

### Group Management

- Create groups
- Join groups
- Approve or reject join requests
- Manage group members
- Group administration dashboard

---

### Administration

- Department management
- Section management
- Add administrators
- Role-based authorization
- Dashboard for administrators

---

### Security

- JWT Authentication
- Password hashing
- Email verification
- Protected API routes
- Role-based access control
- Server-side authorization
- Secure file uploads using Cloudinary

---

## Tech Stack

### Frontend

- React
- Vite
- Redux Toolkit
- React Router
- Tailwind CSS
- shadcn/ui
- Axios
- Socket.IO Client

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- JWT
- bcrypt
- Nodemailer
- Cloudinary

---

## Folder Structure

```text
AnonChat-FYP
│
├── backend
│   ├── config
│   ├── controllers
│   ├── middlewares
│   ├── models
│   ├── routes
│   ├── templates
│   ├── utils
│   ├── index.js
│   └── package.json
│
├── frontend
│   ├── public
│   ├── src
│   │   ├── components
│   │   ├── custom_components
│   │   ├── pages
│   │   ├── redux
│   │   ├── services
│   │   ├── utils
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/Mushaf-Hafeez/AnonChat-FYP.git
```

```bash
cd AnonChat-FYP
```

---

## Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the **backend** directory.

Example:

```env
PORT=5000

MONGODB_URI=

JWT_SECRET=

CLIENT_URL=http://localhost:5173

EMAIL_USER=

EMAIL_PASS=

CLOUDINARY_CLOUD_NAME=

CLOUDINARY_API_KEY=

CLOUDINARY_API_SECRET=
```

Run the backend:

```bash
npm run dev
```

---

## Frontend Setup

```bash
cd frontend
npm install
```

Run the frontend:

```bash
npm run dev
```

The application will be available at:

```text
Frontend: http://localhost:5173

Backend: http://localhost:5000
```

---

## Screenshots

Add screenshots or GIFs of the following pages:

- Login
- Signup
- OTP Verification
- Dashboard
- Chat
- Group Management
- Join Group
- Department Management
- Section Management
- Admin Dashboard

---

## Future Enhancements

- Read receipts
- Typing indicators
- Message reactions
- Message editing
- Message deletion
- Push notifications
- Voice messages
- Video calls
- Search conversations
- Message pinning

---

## Author

**Mushaf Hafeez**

BS Information Technology

Islamia University of Bahawalpur

MERN Stack Developer

GitHub: https://github.com/Mushaf-Hafeez

---

## Repository

https://github.com/Mushaf-Hafeez/AnonChat-FYP

---

## License

This project was developed as a Final Year Project for academic purposes.
