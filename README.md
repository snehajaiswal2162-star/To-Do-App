# 📋 TaskFlow — Secure To-Do App

A full-stack To-Do List with JWT Authentication, Role-Based Access, and animated UI.

## 🚀 Tech Stack
- **Backend:** Node.js, Express.js, PostgreSQL, Sequelize ORM
- **Auth:** JWT + Bcrypt password hashing
- **Frontend:** Vanilla HTML/CSS/JS (animated)
- **Security:** Helmet, Rate Limiting, Input Validation

## 📁 Folder Structure
```
todo-app/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js   # Register, Login, Profile
│   │   │   └── taskController.js   # CRUD for tasks
│   │   ├── middleware/
│   │   │   └── authMiddleware.js   # JWT protect + admin check
│   │   ├── models/
│   │   │   ├── User.js             # User schema
│   │   │   └── Task.js             # Task schema
│   │   ├── routes/
│   │   │   ├── authRoutes.js       # /api/v1/auth
│   │   │   └── taskRoutes.js       # /api/v1/tasks
│   │   ├── config/
│   │   │   └── database.js         # Sequelize DB config
│   │   └── app.js                  # Main entry point
│   ├── .env                        # Environment variables
│   └── package.json
└── frontend/
    └── index.html                  # Animated UI
```

## ⚙️ Setup & Run

### 1. Install PostgreSQL and create database
```sql
CREATE DATABASE todo_db;
```

### 2. Configure .env
```env
PORT=5000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=todo_db
DB_USER=postgres
DB_PASSWORD=yourpassword
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=7d
```

### 3. Install & Start Backend
```bash
cd backend
npm install
npm run dev
```

### 4. Open Frontend
Open `frontend/index.html` in your browser.

## 🔗 API Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | /api/v1/auth/register | Register user | ❌ |
| POST | /api/v1/auth/login | Login | ❌ |
| GET | /api/v1/auth/profile | Get profile | ✅ |
| POST | /api/v1/tasks | Create task | ✅ |
| GET | /api/v1/tasks | Get all tasks | ✅ |
| GET | /api/v1/tasks/:id | Get one task | ✅ |
| PUT | /api/v1/tasks/:id | Update task | ✅ |
| DELETE | /api/v1/tasks/:id | Delete task | ✅ |

## 📈 Scalability Note
This project is built for scalability:
- **Microservices ready** — Auth and Tasks are separate modules
- **Redis caching** can be added for task lists
- **Load balancing** via Nginx for multiple instances
- **Docker** containerization ready (add Dockerfile)
- **API versioning** (/api/v1) allows future upgrades without breaking changes
-