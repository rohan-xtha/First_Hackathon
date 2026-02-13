# 🛡️ BugSlayers: Smart Parking Management System

## 🚀 Project Overview

**BugSlayers** is a comprehensive full-stack solution designed to solve the growing problem of urban parking. It provides a real-time, interactive platform for users to find and manage parking spaces, while giving administrators powerful tools to monitor and optimize parking lot operations.

---

## 🚩 Problem Statement

In modern cities, finding a parking spot is time-consuming, leads to increased traffic congestion, and adds to environmental pollution. Existing systems often lack:

- Real-time availability updates.
- Transparent and automated billing.
- Integrated mapping for navigation.
- Data-driven insights for lot owners.

---

## 💡 Our Solution

Our system bridges the gap between parking lot owners and drivers through:

1. **Interactive Geospatial Map**: Real-time visualization of available spots using Leaflet.
2. **Automated Session Tracking**: Instant "Start/Stop" parking with precise billing.
3. **Dual-Interface System**: Separate, specialized dashboards for Users and Administrators.
4. **Visual Analytics**: Data-driven decision-making for admins via interactive charts.

---

## 🛠️ Tech Stack

### **Frontend**

- **React (v19)**: Modern UI development.
- **Vite**: Ultra-fast build tool and dev server.
- **React-Leaflet**: Geospatial mapping and interactive markers.
- **Recharts**: Data visualization for occupancy and revenue.
- **Lucide-React**: Clean and modern iconography.

### **Backend**

- **Node.js & Express.js**: Scalable and fast server-side environment.
- **MongoDB & Mongoose**: Flexible NoSQL database for complex data relationships.
- **JWT**: Secure, stateless authentication.
- **Cloudinary**: Cloud-based image management for parking lot assets.
- **Multer**: Efficient file handling for uploads.

---

## ✨ Key Features

### **For Users**

- **Real-time Map**: Locate the nearest parking lots with live status markers.
- **Dynamic Search**: Search for parking by name or location.
- **One-Tap Parking**: Start a session with a single click; the system tracks the time automatically.
- **Live Billing**: View your current bill incrementing in real-time as you stay parked.
- **Vehicle Selection**: Tailored experience for both Cars and Bikes.

### **For Administrators**

- **Management Dashboard**: Overview of all parking lots, occupancy rates, and total revenue.
- **Add/Edit Lots**: Easily manage parking inventory, set pricing, and upload photos via Cloudinary.
- **Real-time Monitoring**: See active sessions and occupancy status at a glance.
- **Data Analytics**: Visualize parking trends to optimize space utilization and pricing.

---

## 🏗️ Architecture

The project follows a modular, clean architecture:

- **Models**: Defines data structures for Users, Parking Lots, and Sessions.
- **Controllers**: Contains business logic for handling requests.
- **Routes**: Clearly defined API endpoints for clean separation of concerns.
- **Middleware**: Handles authentication and error management globally.

---

## 🏁 Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/rohan-xtha/First_Hackathon.git
   ```
2. **Backend Setup**:
   - Navigate to `/Backend`, run `npm install`.
   - Configure `.env` with `MONGODB_URI`, `JWT_SECRET`, and Cloudinary keys.
   - Run `npm run dev` to start the server.
3. **Frontend Setup**:
   - Navigate to `/frontend`, run `npm install`.
   - Run `npm run dev` to launch the dashboard.

---

## 🔮 Future Enhancements

- **Pre-booking System**: Allow users to reserve spots in advance.
- **Integrated Payments**: Support for digital wallets and credit cards.
- **AI-Powered Predictions**: Predict peak hours and suggest optimal pricing.
- **Mobile App**: Dedicated Android/iOS applications for on-the-go access.

---

**Developed with ❤️ by Team BugSlayers**
