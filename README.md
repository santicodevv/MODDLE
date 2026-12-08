# MODDLE — Academic Management System

An academic management platform integrated with **Moodle** for educational institutions. It provides role-based academic administration, bidirectional Moodle synchronization, grade management, academic projections, payment integration, advanced reporting, and digitally verifiable official transcripts.

---

## Key Features

- **Authentication & Access Control**: JWT authentication, **Microsoft Azure AD (OAuth2 SSO)** with optional institutional email domain restrictions, and Role-Based Access Control (`STUDENT`, `TEACHER`, `ADMIN`).
- **Bidirectional Moodle Sync**: Mirror entities + Outbox pattern backed by Redis and Bull queues, plus incoming Moodle webhooks and audit trails.
- **Academic Management**: Full lifecycle management for academic periods (`planned`, `open`, `closed`), courses, grades, and student re-enrolments.
- **Academic Projections**: Track and project student academic progress across programs and courses.
- **Payments Integration**: Integration with KNOROOMS / GoHighLevel for student payment status and billing workflows.
- **Advanced Reporting**: Generate student, course, period, and institutional summary reports with **Excel** and **PDF** export.
- **Official Transcripts**: PDF transcript generation with **QR code** and **SHA-256** cryptographic verification, plus document revocation support.
- **Observability & Security**: Structured logging with Winston, Kubernetes-ready health checks (Terminus), Helmet security headers, and rate limiting.

---

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Frontend** | React 19, TypeScript, Vite 7, React Router 7 |
| **UI & Styling** | Tailwind CSS 4, Radix UI, Base UI, shadcn, Lucide Icons |
| **State, Forms & Data** | TanStack Query, TanStack Table, React Hook Form, Zod, Axios |
| **Backend** | NestJS 11 (Node.js), TypeScript |
| **Database & ORM** | PostgreSQL 16, TypeORM |
| **Cache & Queues** | Redis 7, Bull |
| **Documents & Exports** | PDFKit, ExcelJS, QRCode |
| **API Documentation** | Swagger / OpenAPI |
| **Infrastructure** | Docker, Docker Compose, Railway (Backend), Vercel (Frontend) |

---

## Prerequisites

- **Node.js** >= 18.x (recommended 20.x+)
- **Docker** and **Docker Compose** (for local PostgreSQL, Redis, and PgAdmin)
- **PostgreSQL** 14+ (or via Docker / managed service such as Railway, Neon, or Supabase)
- **Redis** 7+ (or via Docker)

---

## Quick Start

```bash
# 1. Clone the repository
git clone <repository-url>
cd moddle

# 2. Configure environment variables
cp backend/.env.example backend/.env
# Edit backend/.env and frontend/.env with your local values

# 3. Start infrastructure services with Docker
docker compose up -d postgres redis

# 4. Backend — install dependencies, seed roles, and start dev server
cd backend
npm install
npm run seed:roles          # Seeds initial roles (STUDENT, TEACHER, ADMIN)
npm run start:dev           # Starts NestJS API on http://localhost:3000

# 5. Frontend — in a separate terminal
cd frontend
npm install
npm run dev                 # Starts Vite dev server on http://localhost:5173
```

---

## Development URLs

| Service | URL |
|---------|-----|
| **Frontend** | http://localhost:5173 |
| **Backend API** | http://localhost:3000/api |
| **Swagger Docs** | http://localhost:3000/api/docs |
| **Health Check** | http://localhost:3000/api/health |
| **PgAdmin** *(optional via Docker)* | http://localhost:5050 |

---

## Environment Variables

### Backend (`backend/.env`)

See [`backend/.env.example`](backend/.env.example) for a complete template.

```env
NODE_ENV=development
PORT=3000

# Database — Option 1: Connection URL (recommended for Railway/Neon/Supabase)
# DATABASE_URL=postgresql://user:password@host:5432/database?sslmode=require

# Database — Option 2: Individual variables (local development)
DB_HOST=localhost
DB_PORT=5432
DB_USER=moddle_user
DB_PASSWORD=moddle_pass
DB_NAME=moddle_db

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# JWT
JWT_SECRET=change-this-to-a-long-random-secret
JWT_EXPIRATION=8h

# CORS
CORS_ORIGINS=http://localhost:5173,http://localhost:3000

# Microsoft Azure AD (OAuth2 SSO)
MICROSOFT_TENANT_ID=common
ALLOWED_EMAIL_DOMAIN=your-university.edu
MICROSOFT_CLIENT_ID=your-client-id
MICROSOFT_CLIENT_SECRET=your-client-secret
MICROSOFT_CALLBACK_URL=http://localhost:3000/api/auth/microsoft/callback

# Moodle Integration
MOODLE_URL=https://your-moodle.edu/moodle
MOODLE_TOKEN=your-moodle-ws-token
MOODLE_WEBHOOK_SECRET=your-webhook-secret

# Payments (KNOROOMS / GoHighLevel)
PAYMENTS_API_URL=https://services.leadconnectorhq.com
PAYMENTS_API_TOKEN=your-private-integration-token
PAYMENTS_LOCATION_ID=your-location-id
```

### Frontend (`frontend/.env`)

```env
VITE_API_URL=http://localhost:3000/api
```

---

## Project Structure

```text
moddle/
├── backend/
│   ├── src/
│   │   ├── common/                  # Shared decorators, guards, filters, interceptors
│   │   ├── config/                  # Database, TypeORM data-source, and Redis configs
│   │   ├── migrations/              # TypeORM database migrations
│   │   └── modules/
│   │       ├── academic/            # Periods, courses, grades, student grades, re-enrolment
│   │       ├── academic-projection/ # Student curriculum & academic projections
│   │       ├── auth/                # JWT & Microsoft Azure AD OAuth2 authentication
│   │       ├── grades/              # Grade management endpoints
│   │       ├── health/              # Terminus health checks (DB, liveness, readiness)
│   │       ├── moodle-integration/  # Moodle API client, sync service, mirror entities
│   │       ├── payments/            # KNOROOMS / GoHighLevel payments integration
│   │       ├── reports/             # Excel & PDF reporting engine
│   │       ├── sync/                # Outbox processing, audit logs, integration status
│   │       ├── transcripts/         # Official PDF transcripts with QR & SHA-256 verification
│   │       ├── users/               # User & role management
│   │       └── webhooks/            # Incoming Moodle webhook handlers
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── providers/           # AuthContext and global providers
│   │   │   └── router/              # AppRouter, routes, ProtectedRoute, GuestRoute, RoleGuard
│   │   ├── modules/
│   │   │   ├── admin/               # Admin dashboard, users, courses, sync, reports
│   │   │   ├── auth/                # Login, registration, SSO flows
│   │   │   ├── student/             # Student dashboard, grades, re-enrolments, projections
│   │   │   └── teacher/             # Teacher dashboard, assigned courses, grading
│   │   └── shared/
│   │       ├── api/                 # Shared API clients
│   │       ├── components/          # Layout, forms, profile, reusable UI components
│   │       ├── constants/           # App constants
│   │       ├── lib/                 # Axios instance, storage, utility helpers
│   │       ├── pages/               # Profile, NotFound
│   │       └── types/               # Shared TypeScript interfaces
│   ├── vercel.json
│   └── package.json
├── docker-compose.yml               # Local PostgreSQL, Redis, and PgAdmin services
└── README.md
```

---

## API Overview

Full interactive documentation is available via Swagger UI at `http://localhost:3000/api/docs`.

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/login` | Sign in with email and password |
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/refresh` | Refresh access token |
| `GET` | `/api/auth/microsoft` | Initiate Microsoft Azure AD SSO login |

### Academic Periods
| Method | Endpoint | Roles | Description |
|--------|----------|-------|-------------|
| `GET` | `/api/periods` | All | List academic periods |
| `POST` | `/api/periods` | `ADMIN` | Create a new period |
| `POST` | `/api/periods/:id/open` | `ADMIN` | Open a period |
| `POST` | `/api/periods/:id/close` | `ADMIN` | Close a period |

### Grades
| Method | Endpoint | Roles | Description |
|--------|----------|-------|-------------|
| `POST` | `/api/grades` | `TEACHER`, `ADMIN` | Record a grade |
| `PATCH` | `/api/grades/:id` | `TEACHER`, `ADMIN` | Update a grade |
| `GET` | `/api/grades/student/:id` | `STUDENT*`, `TEACHER`, `ADMIN` | View student grades |
| `GET` | `/api/grades/course/:id` | `TEACHER`, `ADMIN` | View grades by course |

### Reports
| Method | Endpoint | Roles | Description |
|--------|----------|-------|-------------|
| `GET` | `/api/reports/grades/by-student/:id` | `STUDENT*`, `TEACHER`, `ADMIN` | Student grade report |
| `GET` | `/api/reports/grades/by-course/:id` | `TEACHER`, `ADMIN` | Course grade report |
| `GET` | `/api/reports/grades/by-period/:id` | `ADMIN` | Period grade report |
| `GET` | `/api/reports/global/summary` | `ADMIN` | Global institutional summary |

> Append `?format=excel` or `?format=pdf` to export reports.

### Transcripts
| Method | Endpoint | Roles | Description |
|--------|----------|-------|-------------|
| `POST` | `/api/transcripts` | `ADMIN` | Generate an official transcript |
| `GET` | `/api/transcripts/:id/download` | `STUDENT*`, `ADMIN` | Download transcript PDF |
| `GET` | `/api/transcripts/verify/:hash` | **Public** | Verify document authenticity |
| `PATCH` | `/api/transcripts/:id/revoke` | `ADMIN` | Revoke an issued transcript |

### Health Checks
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Overall service status |
| `GET` | `/api/health/db` | Database connectivity status |
| `GET` | `/api/health/live` | Liveness probe |
| `GET` | `/api/health/ready` | Readiness probe |

*\*Students can only access their own records.*

---

## Available Scripts

### Backend (from `/backend`)

```bash
# Development & Build
npm run start:dev          # Start in watch mode
npm run build              # Compile TypeScript
npm run start:prod         # Run production build

# Database Migrations
npm run migration:generate # Generate a new TypeORM migration
npm run migration:run      # Run pending migrations
npm run migration:revert   # Revert the last migration

# CLI Commands
npm run seed:roles         # Seed initial roles (STUDENT, TEACHER, ADMIN)
npm run sync:moodle        # Run manual synchronization from Moodle

# Code Quality & Testing
npm run lint               # Run ESLint with auto-fix
npm run format             # Format code with Prettier
npm run test               # Run unit tests
npm run test:e2e           # Run end-to-end tests
```

### Frontend (from `/frontend`)

```bash
npm run dev                # Start Vite development server (:5173)
npm run build              # Type-check and build for production
npm run preview            # Preview production build locally
npm run lint               # Run ESLint
```

---

## Architecture

```text
                    ┌─────────────────────┐
                    │      Frontend       │
                    │  (React 19 + Vite)  │
                    │        :5173        │
                    └──────────┬──────────┘
                               │ HTTP / REST
                               ▼
┌──────────────────────────────────────────────────────────┐
│                   NestJS Backend :3000                   │
├──────────┬────────────┬───────────┬──────────┬───────────┤
│   Auth   │  Academic  │  Reports  │ Payments │ Webhooks  │
│  & SSO   │ & Grades   │ & PDFs    │  Module  │  & Sync   │
└──────────┴─────┬──────┴───────────┴──────────┴───────────┘
                 │
     ┌───────────┼───────────────┬───────────────┐
     ▼           ▼               ▼               ▼
┌──────────┐ ┌────────┐    ┌──────────┐    ┌───────────┐
│PostgreSQL│ │ Redis  │    │  Moodle  │    │ Payments  │
│  :5432   │ │ :6379  │    │  WS API  │    │    API    │
└──────────┘ └────────┘    └──────────┘    └───────────┘
```

### Synchronization Pattern

```text
App ──► local_grades ──► outbox_events ──► Bull Queue (Redis) ──► Moodle API
                                                   │
                                                   ▼
                                         moodle_grades (mirror)
```

---

## Security

- Passwords hashed with **bcrypt**
- **JWT** authentication with configurable expiration and refresh tokens
- **Microsoft Azure AD SSO** with optional tenant and email domain restrictions
- **RBAC** (Role-Based Access Control) across all protected routes
- Strict DTO input validation (`class-validator`) on all endpoints
- HTTP security headers via **Helmet** and rate limiting via `@nestjs/throttler`

---

## License

Proprietary — All rights reserved.
