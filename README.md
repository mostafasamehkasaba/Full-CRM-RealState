![Real Estate CRM — Project Preview](./docs/home.png)

![Real Estate CRM — Admin Dashboard](./docs/dashboard.png)

# 🏠 Real Estate CRM — Property Management System

**Real Estate CRM** is a full-stack web application for managing real estate properties, clients, invoices, installment plans, payments, and company operations through a modern **public website** and a complete **admin dashboard**.

The project was developed as part of the **NTI (National Telecommunication Institute) training program** and built as a production-style monorepo with **Next.js** on the frontend and **Node.js / Express / MongoDB** on the backend.

---

## 🌐 Live Demo

| Part | Link |
| --- | --- |
| 🌍 Website | https://final-project-crm-system.vercel.app |
| 📊 Admin Dashboard | https://final-project-crm-system.vercel.app/dashboard |
| ⚙️ Backend API | https://back-end-crm-project-3umz.vercel.app |

---

## 📸 Project Overview

The system is designed for real estate businesses to manage their properties and customer relationships from one centralized platform.

### 🌐 Website

A user-facing platform where visitors can:

* Browse available properties
* Filter properties by category, type, region, and price
* View full property details and images
* Add properties to favorites
* Book a property
* Register and log in
* Contact the company

### 📊 Admin Dashboard

A complete management dashboard for administrators:

* **Dashboard overview** with sales, purchases, profit, expenses, and charts
* **Properties management** (create, edit, delete, upload images)
* **Categories management** with dynamic filters
* **Clients & installments management**
* **Invoices management** (cash and installment)
* **Installment plans management**
* **Expenses management**
* **Purchase invoices management**
* **Payments management** (Stripe integration)
* **Profit & loss reporting**
* **Users management**
* **Company settings** (company info, tax number, logo, address, etc.)
* **Notifications** in real time (Socket.IO)

---

## ✨ Key Features

### 🏠 Property Management

* Full CRUD for properties
* Category-based dynamic filters (area, rooms, etc.)
* Multiple image upload with Cloudinary
* Sale and rent listings
* Property status (available, sold, rented, booked)
* Pagination and filtering by type, region, and price

### 👥 Customer & Sales Management

* Client management with property assignment
* Installment tracking (paid / pending)
* Client debt and payment status
* Invoices and installment plans
* Dashboard statistics for clients and sales

### 💳 Payments

* Stripe checkout sessions
* Webhook handling
* Payment records and receipts

### 📊 Dashboard & Reports

* Real-time statistics with charts (Recharts)
* Profit and loss reporting
* Expenses and purchase invoice statistics
* Centralized admin workflow with protected routes

### 📱 Responsive Design

A consistent experience across:

* 📱 Mobile
* 📟 Tablet
* 💻 Desktop

---

## 🛠️ Tech Stack

### Frontend

* **Next.js 16** (App Router)
* **React 19**
* **TypeScript**
* **Tailwind CSS 4**
* **MUI (Material UI)**
* **React Hook Form + Zod**
* **Recharts**
* **Socket.IO Client**
* **Stripe.js**
* **next-themes (dark / light mode)**

### Backend

* **Node.js**
* **Express 5**
* **MongoDB + Mongoose**
* **JWT authentication** (access + refresh tokens)
* **bcryptjs** for password hashing
* **Cloudinary** for image uploads
* **Stripe** for payments
* **Socket.IO** for real-time notifications
* **Nodemailer** for email verification
* **Multer** for file uploads
* **Joi** for validation

### DevOps & Tools

* **Docker & Docker Compose**
* **Git & GitHub**
* **Vercel** (frontend and backend deployment)
* **npm**

---

## 📁 Project Structure

```text
.
├── backend/                 # Node.js + Express REST API
│   ├── src/
│   │   ├── DB/              # Database connection and Mongoose models
│   │   ├── modules/         # auth, property, category, clients, booking,
│   │   │                    # invoices, installment, expenses, payments,
│   │   │                    # purchase invoices, notifications, settings, profile
│   │   ├── common/          # middleware, responses, utils
│   │   ├── config/          # Cloudinary config
│   │   └── services/        # Email service
│   ├── scripts/             # Database seed scripts
│   ├── server.js            # Server entry point
│   └── Dockerfile
├── frontend/                # Next.js application
│   ├── app/                 # Site and dashboard routes (App Router)
│   ├── components/          # Reusable UI components
│   ├── services/            # API service layer
│   ├── context/             # React contexts
│   ├── hooks/               # Custom hooks
│   ├── lib/                 # API base URL and helpers
│   ├── types/               # TypeScript types
│   └── Dockerfile
├── docs/                    # Screenshots and project assets
├── docker-compose.yml
└── README.md
```

---

## 🔄 System Workflow

```text
                      Real Estate CRM
                             │
             ┌───────────────┴───────────────┐
             │                               │
          Website                        Dashboard
             │                               │
      Browse Properties            Manage Properties
             │                               │
      View Details & Book           Manage Categories
             │                               │
      Register / Login             Manage Clients & Invoices
             │                               │
      Contact Company              Payments, Expenses & Reports
```

---

## 🚀 Getting Started

### Option 1 — Docker (recommended)

1. Clone the repository:

```bash
git clone https://github.com/mostafasamehkasaba/Full-CRM-RealState.git
cd Full-CRM-RealState
```

2. Create the environment files:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

3. Fill in the values in `backend/.env` and `frontend/.env.local`.

4. Run everything with Docker Compose:

```bash
docker compose up --build
```

* Frontend: http://localhost:3000
* Backend: http://localhost:8000

### Option 2 — Manual setup

**Backend**

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

**Frontend**

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000 in your browser.

### Create the admin account

```bash
cd backend
node scripts/seed.js
```

---

## 🔑 Environment Variables

### Backend (`backend/.env`)

| Variable | Description |
| --- | --- |
| `MONGODB_URL` | MongoDB connection string |
| `JWT_SECRET` | Access token secret |
| `JWT_REFRESH_SECRET` | Refresh token secret |
| `EMAIL_SECRET` | Email verification token secret |
| `ADMIN_EMAIL` | Admin email for the seed script |
| `ADMIN_PASSWORD` | Admin password for the seed script |
| `ADMIN_PHONE` | Admin phone for the seed script |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `EMAIL_USER` | Gmail user for sending emails |
| `EMAIL_PASS` | Gmail app password |
| `STRIPE_SECRET_KEY` | Stripe secret key |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook secret |

### Frontend (`frontend/.env.local`)

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Backend API base URL (e.g. `http://localhost:8000`) |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |

---

## 📚 What I Learned

Through this project, I gained practical experience in:

* Building production-style Next.js applications with the App Router
* Designing REST APIs with Express and MongoDB
* Authentication with JWT (access and refresh tokens)
* File uploads with Cloudinary
* Payment integration with Stripe
* Real-time updates with Socket.IO
* Building dashboards with charts and protected routes
* Docker and Docker Compose
* Deployment on Vercel
* Git & GitHub workflow

---

## 🏆 Training Project

This project was developed as part of the **NTI training program** as a collaborative team project.

---

## 👨‍💻 About the Developer

**Mostafa Sameh Kasaba**

Full-Stack Developer focused on building modern web applications using:

**JavaScript • TypeScript • React • Next.js • Node.js • Express • MongoDB**

* GitHub: [mostafasamehkasaba](https://github.com/mostafasamehkasaba)

---

⭐ If you find this project interesting, feel free to give it a star!
