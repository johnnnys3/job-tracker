# Job Tracker

![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![CI](https://github.com/johnnnys3/job-tracker/actions/workflows/ci.yml/badge.svg)

Job Tracker is a full-stack application for managing a job search pipeline. It helps users track applications, interviews, tags, status changes, notes, and analytics from one authenticated workspace.

## Features

- Email/password registration and login with JWT auth stored in httpOnly cookies
- Application CRUD with pagination, filtering, and search
- Interview tracking per application and user-scoped tags
- Analytics summary for applications, statuses, interviews, and offer rate
- Profile settings and password reset email flow
- Rate limiting, CORS hardening, security headers, request logging, standardized API errors
- Deployment config for Vercel, Railway, and PostgreSQL/Neon

## Tech Stack

Frontend: Next.js 15, React 18, TypeScript, TanStack Query, Tailwind CSS, Radix UI, Lucide icons

Backend: NestJS 11, Prisma ORM, PostgreSQL, Passport JWT, bcrypt, class-validator, Jest

## Installation

```bash
git clone https://github.com/johnnnys3/job-tracker.git
cd job-tracker
cp .env.example .env.local
cp backend/.env.example backend/.env

npm install
cd backend && npm install
```

Fill in `backend/.env` (database, JWT secret, etc.), then run migrations:

```bash
cd backend
npx prisma migrate dev
npx prisma generate
```

## Usage

Start the backend:

```bash
cd backend
npm run start:dev
```

Start the frontend in another terminal:

```bash
npm run dev
```

- Frontend: `http://localhost:3000`
- Backend health: `http://localhost:3002/health`

## Testing

```bash
npm run lint                            # ESLint (next/core-web-vitals)
npm run test:frontend                   # frontend smoke tests
cd backend && npm test -- --runInBand   # backend Jest unit tests
```

CI runs the same checks plus production builds for both apps on every push and pull request.

See [DEPLOYMENT.md](./DEPLOYMENT.md) for production deployment (Vercel + Railway + Neon).

## Project Structure

```text
.
├── app/                 # Next.js app routes
├── components/          # Shared frontend components
├── hooks/               # TanStack Query hooks
├── services/            # Frontend API clients
├── backend/             # NestJS API
│   ├── prisma/          # Prisma schema and migrations
│   └── src/             # Backend modules and common infrastructure
└── DEPLOYMENT.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the branching, commit and pull request workflow.
