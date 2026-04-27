# 🏢 Enterprise Project Management System (EPMS)

A full-stack web application to manage an organization's internal operations — from HR workflows to project delivery — built with **React.js**, **Node.js (Express)**, and **MySQL**.

---

## 📌 Features

- 🔐 **JWT Authentication** with mandatory HR approval for new accounts
- 👥 **Role-Based Access Control (RBAC)** — HR, Manager, Employee
- 📁 **Project & Task Management** with priority and status tracking
- 🕐 **Attendance Tracking** with auto-calculated work hours
- 🌴 **Leave Request & Approval** workflow
- 💰 **Payroll Management** with auto-calculated net salary
- 🔔 **In-App Notifications**
- 📊 **Reports & Analytics** dashboard
- 🧾 **Audit Logs** for every action in the system

---

## 🧑‍💼 User Roles

| Role | Permissions |
|------|------------|
| **HR** | Approve signups, manage employees, handle payroll & departments |
| **Manager** | Create/manage projects, assign tasks, approve leaves |
| **Employee** | View tasks, log attendance, apply for leaves |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MySQL (raw SQL, no ORM) |
| Auth | JWT (JSON Web Tokens) |
| Real-time | Socket.IO |

---

## 🗄️ Database Schema (13 Tables)

```
Users, Departments, Clients, Projects, Project_Members,
Tasks, Task_Assignments, Attendance, Leave_Requests,
Payroll, Notifications, Audit_Logs, User_Requests
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MySQL (v8+)
- npm

---

### 1. Clone the Repository

```bash
git clone https://github.com/SajalPorey/project_management_system.git
cd project_management_system
```

---

### 2. Database Setup

Open MySQL and run:

```bash
mysql -u root -p < sql/schema.sql
mysql -u root -p < sql/seed.sql
```

---

### 3. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=dbms_project
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
PORT=5000
```

Start the backend:

```bash
npm start
```

---

### 4. Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend/` directory:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

---

## 📂 Project Structure

```
project_management_system/
├── backend/
│   ├── controllers/      # Route handler logic
│   ├── services/         # Business logic & DB queries
│   ├── routes/           # API route definitions
│   ├── middleware/        # Auth & Role middleware
│   ├── db/               # MySQL connection pool
│   └── server.js         # Entry point
├── frontend/
│   └── src/
│       ├── pages/
│       │   ├── auth/     # Login, Signup
│       │   ├── common/   # Dashboard
│       │   ├── hr/       # Employees, Payroll, Reports
│       │   ├── manager/  # Projects, Tasks, Clients
│       │   └── employee/ # Attendance, Leave, Tasks
│       ├── context/      # Auth context
│       └── layouts/      # Header, Sidebar
└── sql/
    ├── schema.sql        # Database schema
    └── seed.sql          # Sample data
```

---

## 🔑 Default Login (after seeding)

| Role | Email | Password |
|------|-------|----------|
| HR | hr@epms.com | password |
| Manager | manager@epms.com | password |
| Employee | employee@epms.com | password |

---

## 📄 License

This project is for academic/educational purposes.
