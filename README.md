# 🎓 College Management System (Backend)

> 🚀 A scalable, modular and role-driven backend system built using **FastAPI + PostgreSQL**, designed to manage complete college operations with precision, security, and performance.

---

## 🧠 System Architecture & Workflow

![Architecture Diagram](./architecture.png)

> 🔥 This diagram represents the complete workflow:

* User Login → JWT Authentication → Role-Based Access
* Faculty Modules → Perform Operations → Save to Database
* Admin Panel → Reads all system data (central control)

---

## 🔐 Role-Based Access Control (RBAC)

This system is built with a **strict RBAC architecture** ensuring secure and controlled access.

### 🔑 Features

* 🛡️ JWT-based Authentication
* 🎯 Role validation at API level
* 🚫 Unauthorized access blocked via middleware
* ⚙️ Dynamic role enforcement using dependency injection

### 🎭 Roles

| Role          | Access                |
| ------------- | --------------------- |
| 👑 ADMIN      | Full system authority |
| 🎓 STUDENT    | Student module        |
| 📅 ATTENDANCE | Attendance control    |
| 💳 FEES       | Financial operations  |
| 📚 COURSE     | Course management     |

---

## ⚡ Core Capabilities

### 🔄 Centralized Data Flow

All modules operate on a **single shared database**, ensuring real-time consistency across the system.

---

### 🧩 Modular Architecture

Clean structure:

```bash
Routes → Services → Models
```

Each module is independent and scalable.

---

### 💡 Dynamic Fee Engine

* Automatically calculates fees based on course duration
* No hardcoded values

---

### 📅 Smart Attendance System

* Date-based filtering
* Multi-course support
* Attendance history tracking

---

### 💳 Transaction Tracking

* Full payment lifecycle
* Status tracking + breakdown

---

### 🧑‍💼 Admin-Controlled Faculty

* Admin registers faculty
* Assigns role-based permissions

---

## 🏗️ Backend Design Philosophy

* 🔹 Clean separation of concerns
* 🔹 Scalable architecture
* 🔹 Minimal coupling
* 🔹 High readability
* 🔹 Production-ready APIs

---

## 🔥 Highlights

* 💡 Zero hardcoded logic
* 🔐 Fully secured endpoints
* 📦 Service-based architecture
* 🧠 Smart fee distribution algorithm
* ⚙️ Easily extendable modules

---

## 🚀 API Ecosystem

| Endpoint      | Description          |
| ------------- | -------------------- |
| `/auth`       | Authentication & JWT |
| `/students`   | Student operations   |
| `/attendance` | Attendance system    |
| `/courses`    | Course management    |
| `/fees`       | Financial management |
| `/admin`      | Central admin APIs   |
| `/faculty`    | Faculty management   |

---

## 🗄️ Tech Stack

* ⚡ FastAPI
* 🐘 PostgreSQL
* 🔐 JWT Authentication
* 🧠 SQLAlchemy ORM

---

## 🛠️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/AbhayJagatiya/College_Management_System.git
cd backend
```

---

### 2️⃣ Create Virtual Environment (IMPORTANT ⚡)

```bash
python -m venv venv
```

👉 Activate:

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Setup Environment Variables

📁 Create `.env` file:


## 🔐 Environment Setup

Copy `.env.example` and create `.env` file:

cp .env.example .env

---

### 5️⃣ Run Server

```bash
uvicorn main:app --reload
```

---

### 6️⃣ Open Swagger Docs

```
http://127.0.0.1:8000/docs
```

---

## 🔐 Default Credentials

| Role       | Email                                               | Password      |
| ---------- | --------------------------------------------------- | ------------- |
| ADMIN      | [admin@gmail.com](mailto:admin@gmail.com)           | Admin123      |
| STUDENT    | [student@gmail.com](mailto:student@gmail.com)       | Student123    |
| ATTENDANCE | [attendance@gmail.com](mailto:attendance@gmail.com) | Attendance123 |
| COURSE     | [course@gmail.com](mailto:course@gmail.com)         | Course123     |
| FEES       | [fees@gmail.com](mailto:fees@gmail.com)             | Fees123       |

---

## 📌 Future Scope

* 🔐 Password hashing (bcrypt)
* 📊 Analytics dashboard
* 🌐 Cloud deployment
* 📁 File handling system
* ⚡ Real-time updates (WebSockets)

---

## 👨‍💻 Author

**Abhay Jagatiya**

---

## ⭐ Final Note

This project demonstrates:

* 💼 Real-world backend architecture
* 🔐 Secure RBAC implementation
* ⚙️ Scalable system design

> 🚀 Built with a focus on production-level engineering standards.
