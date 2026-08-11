# Kotha — Enterprise Real-Time Chat & Calls Platform 🚀

[![CI Pipeline](https://github.com/kotha/kotha/actions/workflows/ci.yml/badge.svg)](https://github.com/kotha/kotha/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**Kotha** is a production-grade, enterprise-scale real-time communication platform built using the MERN stack (MongoDB, Express.js, React.js, Node.js), Socket.io for low-latency messaging, and WebRTC for peer-to-peer audio/video calls. Inspired by Telegram, WhatsApp, Messenger, and Discord, it features clean architecture, dark/light themes, group administration, and real-time presence indicators.

---

## ⚡ Core Features

- **🔐 Dual-Token Authentication**: Register with Email, Phone Number OTP verification, JWT Access/Refresh tokens stored in HTTP-Only cookies.
- **💬 1-on-1 & Group Chats**: Real-time message delivery, typing indicators, read receipts (`sent`, `delivered`, `seen`), pinned and archived conversations.
- **📹 WebRTC Voice & Video Calls**: Instant peer-to-peer audio/video calling, incoming ringing modal, mute, camera toggle, and screen sharing.
- **📎 Media & File Attachments**: Support for images, videos, audio clips, and documents.
- **🛡️ Enterprise Security**: Rate limiting, Helmet HTTP protection headers, XSS prevention, CORS policy, and password hashing with `bcryptjs`.
- **📊 Admin Dashboard Console**: Real-time system monitoring, user management, metrics analytics, and server health monitoring.

---

## 🏗 System Architecture

```
d:/Project/kotha/
├── backend/                  # Layered Express.js REST & Socket.io Server
│   ├── src/
│   │   ├── config/           # Database & environmental configs
│   │   ├── constants/        # System constants & socket events
│   │   ├── controllers/      # Route logic controllers
│   │   ├── middlewares/      # Security, auth & upload middlewares
│   │   ├── models/           # Mongoose schemas (User, Chat, Message, Call)
│   │   ├── routes/           # REST API routes
│   │   ├── socket/           # Real-time event handlers & WebRTC signaling
│   │   └── server.js         # Express & Socket server launcher
├── frontend/                 # React 18 + Vite SPA
│   ├── src/
│   │   ├── components/       # Reusable components & WebRTC overlays
│   │   ├── contexts/         # Socket.io React Context Provider
│   │   ├── pages/            # Login, Register, Chat Dashboard & Admin pages
│   │   ├── redux/            # Redux store & state slices
│   │   └── services/         # Axios API client with refresh interceptor
└── docker-compose.yml        # Docker orchestrator
```

---

## 🚀 Quick Start Guide

### Prerequisites
- [Node.js](https://nodejs.org/) (v20+)
- [MongoDB](https://www.mongodb.com/) running locally on `mongodb://localhost:27017` (or Docker)

### 1. Backend Setup
```bash
cd backend
npm install
npm run dev
```
The backend server runs on `http://localhost:5000`.

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

---

## 🐳 Docker Deployment

To launch the full stack (MongoDB + Backend + Frontend) via Docker Compose:
```bash
docker-compose up --build -d
```

---

## 📜 Documentation & Specifications
- [API Documentation](file:///d:/Project/kotha/API_DOCUMENTATION.md)
- [Architecture Guide](file:///d:/Project/kotha/ARCHITECTURE.md)
