# CodeDuel - Real-Time Coding Interview Platform

A production-grade web platform where interviewers and candidates collaborate in real-time coding sessions. 
 
## Tech Stack

### Backend
- Node.js + Express + TypeScript
- PostgreSQL + Prisma ORM
- JWT Authentication
- bcrypt for password hashing

### Frontend
- React 18 + TypeScript
- Vite
- React Router v6
- TailwindCSS
- Axios

## Project Structure

```
codeduel/
├── server/          # Backend API
├── client/          # Frontend React app
└── README.md
```

## Setup Instructions

### Prerequisites
- Node.js 20+
- PostgreSQL 15+
- npm or yarn

### Database Setup
1. Create a PostgreSQL database named `codeduel`
2. Copy `server/.env.example` to `server/.env`
3. Update `DATABASE_URL` in `.env` with your PostgreSQL credentials

### Installation

**Backend:**
```bash
cd server
npm install
npx prisma migrate dev
npm run dev
```

**Frontend:**
```bash
cd client
npm install
npm run dev
```

## Phase 1: Authentication & Session Management

Current implementation includes:
- User registration and login
- JWT-based authentication
- Interview session creation (interviewer)
- Session joining via shareable links (candidate)
- Role-based access control

## Development

- Backend runs on: `http://localhost:5000`
- Frontend runs on: `http://localhost:5173`

## License

MIT
