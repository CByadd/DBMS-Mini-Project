# Blood Banking Management System (BBMS)

A modern, full-stack DBMS project built with React, Node.js, and simulated JSON storage. This application mimics a real-world blood bank management system with multi-role access (Admin, Donor, Patient).

## 🚀 Features

- **Auth System**: JWT-based authentication with bcrypt password hashing.
- **Simulated DB**: Uses JSON files as a persistent storage layer with relational-like behavior.
- **Admin Dashboard**: Analytics, blood stock monitoring, request approval workflow, and donor management.
- **Donor Portal**: Track donation history, check eligibility, and view impact stats.
- **Patient Portal**: Submit blood requests and track status in real-time.
- **Blood Stock Management**: Dynamic stock updates based on donations and approvals.

## 🛠️ Tech Stack

- **Frontend**: React.js (Vite), Tailwind CSS, Framer Motion, Recharts, Lucide Icons, Axios.
- **Backend**: Node.js, Express.js.
- **Storage**: JSON File System (Simulated DBMS).

## 📂 Project Structure

```text
├── backend/
│   ├── config/         # DB Utility & Config
│   ├── controllers/    # API Logic
│   ├── data/           # JSON Storage (Simulated Tables)
│   ├── middleware/     # Auth & Protection
│   ├── routes/         # API Endpoints
│   └── server.js       # Entry Point
└── frontend/
    ├── src/
    │   ├── api/        # Axios Instance
    │   ├── components/ # Shared UI
    │   ├── context/    # Auth State
    │   ├── pages/      # Route Components
    │   └── layouts/    # Protected Layouts
```

## 🚦 Getting Started

### Prerequisites
- Node.js installed on your system.

### Installation

1. **Backend Setup**
   ```bash
   cd backend
   npm install
   npm start
   ```

2. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

## 📝 API Documentation

### Auth
- `POST /api/auth/register` - Create new user (Donor/Patient)
- `POST /api/auth/login` - Authenticate and get JWT
- `GET /api/auth/me` - Get current user profile

### Blood Management
- `GET /api/blood/analytics` - (Admin) Get overview data
- `GET /api/blood/stock` - Get current blood inventory
- `POST /api/blood/donate` - Record a new donation
- `GET /api/blood/requests` - List blood requests
- `PATCH /api/blood/requests/:id` - (Admin) Approve/Reject requests

## 🔒 Security
- Passwords are never stored in plain text (BCrypt).
- All sensitive routes are protected via JWT middleware.
- JSON file operations use asynchronous `fs/promises` for performance.

---
Built as a DBMS Mini Project demonstrating full-stack engineering principles without a traditional SQL/NoSQL database.
