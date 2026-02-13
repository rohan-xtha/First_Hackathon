# 🚗 ParkFlow  
### Smart QR-Based Parking Management System  

> **Scan. Park. Track.**  
> Manage parking transparently in seconds.

---

## 🧠 Overview

**ParkFlow** is a QR-based digital parking management system designed to eliminate manual logging, reduce fraud, and provide real-time parking visibility.

It replaces traditional paper-based parking systems with a secure, fast, and transparent digital workflow.

---

## 🎯 Problem Statement

Traditional parking systems suffer from:

- ❌ Manual vehicle logging (slow & error-prone)
- ❌ Paper-based records
- ❌ No real-time slot tracking
- ❌ Revenue mismanagement risks
- ❌ No centralized dashboard
- ❌ Difficult auditing process

### 🚨 Impact

Manual entry takes 2–3 minutes per vehicle.  
In busy lots, this leads to:

- Long queues  
- Poor tracking  
- Revenue leakage  

---

## 💡 Our Solution

ParkFlow digitizes the entire workflow using QR technology.

### 🔄 System Flow

1. User scans QR at parking entry  
2. System verifies authentication  
3. Slot is automatically assigned  
4. Entry time is logged  
5. Dashboard updates in real time  
6. On exit → duration & fee calculated automatically  

---

## ✨ The Magic Moment

> User scans QR → instantly sees  
> **“Parking Slot Assigned – Slot B12”**

Fast. Transparent. Frictionless.

---

## 🚀 Key Features

- ✅ QR-Based Instant Entry System  
- ✅ Real-Time Admin Dashboard  
- ✅ Automatic Slot Allocation  
- ✅ Entry & Exit Time Logging  
- ✅ Revenue Monitoring  
- ✅ Secure JWT Authentication  
- ✅ Fraud-Resistant Digital Logs  

---

## 📊 Proof of Impact

- ⏱ Reduces manual entry time by ~70%
- 📈 100% digital transaction traceability
- 📊 Real-time slot availability tracking
- 🔐 Secure password hashing with bcrypt

---

## 🏗 Architecture Overview

```
User  
   ↓  
Frontend (React)  
   ↓  
Backend (Node + Express)  
   ↓  
MongoDB Database  
   ↓  
Response to Client
```

### 📦 Stored Data

- User accounts
- Vehicle logs
- Entry/exit timestamps
- Slot allocation
- Admin credentials

---

## 🧱 Tech Stack

### 🔹 Frontend
- React.js
- Tailwind CSS
- Axios

### 🔹 Backend
- Node.js
- Express.js
- JWT Authentication
- bcrypt

### 🔹 Database
- MongoDB
- Mongoose

### 🔹 Tools
- QR Code Generator Library
- dotenv
- Render / Vercel (if deployed)

---

## 🔐 Security & Privacy

- 🔑 Passwords hashed using bcrypt
- 🛡 JWT-based authentication
- 🌍 Environment variables stored in `.env`
- 🚫 No hardcoded credentials
- 🔒 HTTPS (on deployment)

---

## 🌐 Live Demo

🔗 **Live URL:** https://park-fasto.vercel.app/

### 🧪 Test Credentials

**Admin Login**
```
Email: admin123@test.com  
Password: admin123
```

**User Login**
```
Email: arjun123shrestha@gmail.com  
Password: arjun123
```

---

## 🧭 Usage (Happy Path)

1. Open application  
2. Login as Admin  
3. View real-time slot dashboard  
4. User scans QR at entry  
5. Slot assigned automatically  
6. User exits → fee auto-calculated  
7. Dashboard updates instantly  

---

## 🛠 Installation Guide

### 🔹 Prerequisites

- Node.js v18+
- MongoDB
- npm

---

### 🔹 Environment Setup

```
cp .env.example .env
```

Add:

```
MONGO_URI=
JWT_SECRET=
PORT=
```

---

### 🔹 Install Dependencies

Frontend:

```
cd frontend
npm install
npm run dev
```

Backend:

```
cd backend
npm install
npm run dev
```

---

### 🔹 App URL

```
http://localhost:3000
```

---

## 🗓 Hackathon Development Timeline

### 🥇 Day 1
- Problem validation  
- Idea finalization  
- UI wireframes  

### 🥈 Day 2
- Backend API development  
- MongoDB integration  
- QR functionality  

### 🥉 Day 3
- Frontend integration  
- Dashboard analytics  
- Testing & deployment  

---

## 🔮 Future Roadmap

- 💳 Online Payment Integration (Stripe / Khalti)
- 🤖 AI-based License Plate Recognition
- 📱 Mobile App Version
- 📊 Advanced Analytics Dashboard
- 🏢 Multi-location Management System
- 📡 Offline Mode with Sync

---

## 👥 Team – BugSlayers

| Member | Role |
|--------|------|
| Rohan Maske | Frontend / UI & UX / Backend|
| Samar Mharjan| Frontend / Backend / API & Database |
| Sujan Shrestha | Presentation & Documentation |
| Samyam Shrestha | Testing & Research |

---

## 📜 License

MIT License

---

## 🏆 Why ParkFlow Wins

- Real-world practical solution  
- Strong business viability  
- Secure & scalable architecture  
- Clear monetization potential  
- Solves transparency problem  


