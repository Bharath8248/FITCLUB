# FITCLUB – Gym Management System

A MERN-stack gym administration starter project with admin authentication, member management, membership plans, attendance, payment records and dashboard summaries.

## Stack
- Frontend: React + Vite
- Backend: Node.js + Express
- Database: MongoDB + Mongoose
- Authentication: JWT + bcrypt

## Run locally
1. Install Node.js 18+ and MongoDB.
2. Backend:
   ```bash
   cd backend
   cp .env.example .env
   npm install
   npm run dev
   ```
3. Frontend (new terminal):
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
4. Open the Vite URL shown in the terminal.

Create the first admin using `POST /api/auth/register` (the endpoint is open for initial setup; secure/disable it before public deployment).

## API routes
- `POST /api/auth/register`, `POST /api/auth/login`
- `GET/POST /api/members`, `GET/PUT/DELETE /api/members/:id`
- `GET/POST /api/attendance`
- `GET/POST /api/payments`
- `GET /api/dashboard`

This is an educational starter. Add production-grade validation, rate limiting, audit logs, backups, HTTPS and role-based access controls before real deployment.
