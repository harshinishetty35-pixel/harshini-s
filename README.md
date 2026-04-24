# SneakElite 👟 — Premium Sneakers Platform

A full-stack e-commerce platform for premium sneakers, built with React, Node.js, Express, and MongoDB.

## 🗂 Project Structure
```
sneakers/
├── backend/          # Node.js + Express API
└── frontend/         # React + Vite app
```

## ⚡ Quick Start

### 1. Start MongoDB
Make sure MongoDB is running locally:
```
mongod
```

### 2. Backend Setup
```bash
cd backend
npm install
npm run seed      # Seeds DB with 12 products + 3 accounts
npm run dev       # Starts on http://localhost:5000
```

### 3. Frontend Setup (new terminal)
```bash
cd frontend
npm install
npm run dev       # Starts on http://localhost:5173
```

## 🔐 Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@sneakelite.com | Admin@123 |
| Sub-Admin | manager@sneakelite.com | Manager@123 |
| User | john@example.com | User@123 |

## 👥 Role Access

| Feature | User | Sub-Admin | Admin |
|---------|------|-----------|-------|
| Browse & Shop | ✅ | ✅ | ✅ |
| Cart & Checkout | ✅ | ✅ | ✅ |
| Manage Products | ❌ | ✅ | ✅ |
| Manage Orders | ❌ | ✅ | ✅ |
| Manage Users | ❌ | ❌ | ✅ |

## 🔌 API Endpoints

| Method | Route | Access |
|--------|-------|--------|
| POST | /api/auth/signup | Public |
| POST | /api/auth/login | Public |
| GET | /api/products | Public |
| POST | /api/products | Admin/Sub-Admin |
| PUT | /api/products/:id | Admin/Sub-Admin |
| DELETE | /api/products/:id | Admin/Sub-Admin |
| POST | /api/orders | Auth |
| GET | /api/orders/mine | Auth |
| GET | /api/orders | Admin/Sub-Admin |
| PUT | /api/orders/:id/status | Admin/Sub-Admin |

## 🎨 Features

- **Premium dark UI** — neon lime accent (#C8F135)
- **Framer Motion** animations throughout
- **360° product viewer** with drag-to-rotate
- **Filter sidebar** — brand, category, price, size, color
- **Cart drawer** with persistence & free shipping threshold
- **JWT auth** with role-based access control
- **Admin panel** with product CRUD, order management, user management
- **Fully responsive** for laptop screens
