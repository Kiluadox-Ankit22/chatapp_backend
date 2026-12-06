# 💬 NexChat — Real-Time Chat Application

A full-stack real-time chat application built with **React**, **Node.js**, **Socket.IO**, and **MongoDB**, structured as **independent `frontend/` and `backend/` applications**.

---

## ✨ Features

- **Authentication** — Register, login, logout with JWT tokens
- **Real-time messaging** — Instant messages via WebSockets (Socket.IO)
- **Online presence** — See who's online in real time
- **Typing indicators** — Know when someone is typing
- **Read receipts** — Double-check marks when messages are read
- **Chat dashboard** — View all past conversations with last message preview
- **Unread badges** — Unread message counts per conversation
- **User search** — Find users by username or email
- **Responsive** — Works on desktop and mobile

---

## 🗂️ Project Structure

```
chatApp/
├── backend/                 # Standalone Node.js + Express + Socket.IO API & WebSocket server
│   ├── models/
│   │   ├── User.js          # User schema (auth, online status)
│   │   └── Message.js       # Message schema (sender, receiver, content)
│   ├── routes/
│   │   ├── auth.js          # Register / Login / Logout / Me
│   │   ├── users.js         # List users, search users
│   │   └── messages.js      # Fetch conversation, dashboard
│   ├── middleware/
│   │   └── auth.js          # JWT protect middleware
│   ├── index.js             # Express + Socket.IO server
│   ├── .env.example         # Backend environment variables template
│   └── package.json
│
├── frontend/                # Standalone React SPA (Create React App)
│   ├── src/
│   │   ├── context/
│   │   │   ├── AuthContext.js    # Auth state + axios baseURL config
│   │   │   └── SocketContext.js  # Socket.IO connection + events
│   │   ├── components/
│   │   │   ├── Sidebar.js        # Conversations + People list
│   │   │   └── ChatWindow.js     # Message thread + input
│   │   ├── pages/
│   │   │   ├── AuthPage.js       # Login + Register
│   │   │   └── ChatPage.js       # Main chat dashboard
│   │   ├── App.js               # Router + providers
│   │   ├── App.css              # All global styles
│   │   └── index.js
│   ├── .env.example         # Frontend environment variables template
│   ├── vercel.json          # Vercel config when deploying frontend/ directly
│   └── package.json
│
├── vercel.json              # Vercel config when deploying from repository root
└── README.md
```

---

## 🚀 Local Development

Frontend and backend run independently in separate terminals.

### Prerequisites

- **Node.js** v18+ and npm
- **MongoDB** running locally (`mongodb://localhost:27017`) OR a MongoDB Atlas URI

### 1. Start the Backend

```bash
cd backend
npm install
cp .env.example .env
```

Edit `backend/.env`:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/chatapp
JWT_SECRET=change_this_to_a_long_random_secret
CLIENT_URL=http://localhost:3000
```

Run the backend:

```bash
# Development (with nodemon)
npm run dev

# Or production
npm start
```

Backend runs on `http://localhost:5000`.

### 2. Start the Frontend

In a second terminal:

```bash
cd frontend
npm install
cp .env.example .env
```

Edit `frontend/.env` (defaults to `http://localhost:5000` if omitted):

```env
REACT_APP_API_URL=http://localhost:5000
```

Run the frontend:

```bash
npm start
```

Frontend runs on `http://localhost:3000`.

---

## ☁️ Deployment (Vercel + Node Host)

> **Important:** Because this app relies on persistent **Socket.IO WebSocket connections** and in-memory online presence (`onlineUsers`), the backend requires a persistent Node.js host (such as **Render**, **Railway**, or **Fly.io**) rather than Vercel Serverless Functions. The React frontend is hosted on **Vercel** via `vercel.json`.

### 1. Deploy Backend (Render / Railway / Fly.io)

- **Root Directory:** `backend`
- **Build Command:** `npm install`
- **Start Command:** `npm start`
- **Environment Variables:**
  - `MONGODB_URI` — your MongoDB Atlas connection string
  - `JWT_SECRET` — a long random secret string
  - `CLIENT_URL` — your Vercel frontend URL (supports comma-separated origins, e.g. `https://your-app.vercel.app,http://localhost:3000`)

### 2. Deploy Frontend (Vercel)

You can deploy either from the **repository root** (uses root `vercel.json`) or set **Root Directory** to `frontend` in Vercel (uses `frontend/vercel.json`).

- **Environment Variable on Vercel:**
  - `REACT_APP_API_URL` = your deployed backend URL (e.g. `https://your-backend.onrender.com`)
  - Optional: `REACT_APP_SOCKET_URL` (defaults to `REACT_APP_API_URL`)

After Vercel deploys, copy your Vercel domain into `CLIENT_URL` on your backend host so CORS and Socket.IO allow requests from the hosted frontend.

---

## 🔌 API Endpoints

### Health
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | Service status check |
| GET | `/api/health` | Health check with timestamp |

### Auth
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login with email + password |
| POST | `/api/auth/logout` | Logout (requires token) |
| GET | `/api/auth/me` | Get current user |

### Users
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/users` | List all users (except current) |
| GET | `/api/users/search?q=` | Search users by username/email |

### Messages
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/messages/:userId` | Get conversation with a user |
| GET | `/api/messages/dashboard/conversations` | Dashboard: all conversations with last message |

---

## ⚡ Socket.IO Events

### Client → Server
| Event | Payload | Description |
|-------|---------|-------------|
| `message:send` | `{ receiverId, content }` | Send a message |
| `typing:start` | `{ receiverId }` | User started typing |
| `typing:stop` | `{ receiverId }` | User stopped typing |
| `messages:read` | `{ senderId }` | Mark messages as read |

### Server → Client
| Event | Payload | Description |
|-------|---------|-------------|
| `message:new` | `Message object` | New message received |
| `typing:start` | `{ userId, username }` | Someone started typing |
| `typing:stop` | `{ userId }` | Someone stopped typing |
| `messages:read` | `{ readBy }` | Messages were read |
| `user:online` | `{ userId, username }` | User came online |
| `user:offline` | `{ userId }` | User went offline |
| `users:online` | `[userId, ...]` | Full list of online users |
