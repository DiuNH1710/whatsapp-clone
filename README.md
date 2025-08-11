# 📱 WhatsApp Clone

A **real-time chat application** similar to WhatsApp, built with modern web technologies. Supports multimedia messaging and video calls.

---

## 🚀 Features

- 🔐 User authentication with **Firebase**
- 💬 Real-time messaging using **Socket.IO**
- 📸 Send images, 📄 PDF files, 🎙️ voice messages
- 📹 Video call functionality
- 🔍 Search messages

---

## 🛠️ Technologies Used

| Frontend | Backend            | Database   | Authentication |
| -------- | ------------------ | ---------- | -------------- |
| Next.js  | Node.js, Socket.IO | PostgreSQL | Firebase       |
|          | Prisma             | MongoDB\*  |                |

\* Optional/extendable

---

## ⚙️ Getting Started

### Prerequisites

- Node.js (v14+)
- npm or yarn
- PostgreSQL database
- Firebase project with authentication enabled

### Installation

```bash
# Clone the repo
git clone https://github.com/DiuNH1710/whatsapp-clone.git
cd whatsapp-clone

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install

```

### Running the Application

Open two terminal windows or tabs:

#### Start backend server

```
cd server
npm start
```

#### Start frontend

```
cd client
npm run dev
```

Access the app at: http://localhost:3000

📂 Project Structure

```
whatsapp-clone/
│
├── client/          # Frontend (Next.js, React)
├── server/          # Backend (Node.js, Express, Socket.IO)
└── README.md        # This file
```
