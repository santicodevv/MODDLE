# MODDLE — Academic Management System Integrated with Moodle

> Academic management system for SEBTI that extends Moodle: academic periods, grades, subprogram re-enrolment, academic projection, reporting, digitally verifiable official transcripts, and payments.

[![CI](https://github.com/santicodevv/MODDLE/actions/workflows/ci.yml/badge.svg)](https://github.com/santicodevv/MODDLE/actions/workflows/ci.yml)
[![Secrets](https://github.com/santicodevv/MODDLE/actions/workflows/secretos.yml/badge.svg)](https://github.com/santicodevv/MODDLE/actions/workflows/secretos.yml)

| | |
|---|---|
| **Production (API)** | <https://moddle-production-4be1.up.railway.app/api> — Railway |
| **Frontend** | Vercel (auto-deploy from `main`) |
| **Database** | Neon (PostgreSQL) |
| **Board** | [Jira SEB](https://welin1924-1793141597420.atlassian.net/jira/software/projects/SEB/boards/5) |

---

## Key Features

- **Authentication & Access Control**: JWT authentication, **Microsoft Azure AD (OAuth2 SSO)** with optional institutional email domain restrictions, and Role-Based Access Control (`STUDENT`, `TEACHER`, `ADMIN`).
- **Bidirectional Moodle Sync**: Mirror entities + Outbox pattern backed by Redis and Bull queues, plus incoming Moodle webhooks and audit trails.
- **Academic Management**: Full lifecycle management for academic periods (`planned`, `open`, `closed`), courses, grades, and student re-enrolments by subprogram (students select courses and admins approve, reject, or apply them in Moodle).
- **Academic Projections**: Programs, subprograms, curricula, course/level demand analysis, and student × course grade matrices.
- **Payments Integration**: Student invoices and billing workflows via the Knorooms (GoHighLevel) payments API.
- **Advanced Reporting**: Generate student, course, period, and institutional summary reports with **Excel** and **PDF** export.
- **Official Transcripts**: PDF transcript generation with **QR code** and **SHA-256** cryptographic verification, publicly verifiable and revocable.
- **Observability & Security**: Change auditing, structured logging with Winston, Kubernetes-ready health checks (DB, memory, liveness/readiness), Helmet security headers, and rate limiting.

---

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Frontend** | React 19, TypeScript, Vite 7, Tailwind CSS 4, TanStack Query 5, TanStack Table, React Hook Form, Zod, React Router 7 |
| **UI Components** | Radix UI, Base UI, shadcn, Lucide Icons |
| **Backend** | NestJS 11 (Node.js), TypeScript, TypeORM 0.3, Passport (JWT + Microsoft) |
| **Data & Queues** | PostgreSQL (Neon in production), Redis 7 + Bull |
| **Documents & Exports** | ExcelJS, PDFKit, QRCode |
| **API Documentation** | Swagger / OpenAPI at `/api/docs` |
| **CI / Security** | GitHub Actions: lint, build & tests, Jira ticket check, secret scanning (gitleaks) |

---

## Prerequisites

- **Node.js** 20 (matches CI)
- **Docker** and **Docker Compose** (local PostgreSQL and Redis)
- Access to a **Moodle** instance with a *web services* token to synchronize data

---

## Local Setup

### 1. PostgreSQL & Redis

`docker-compose.yml` uses `moddle_db` / `moddle_user` / `moddle_pass` by default on ports `5432` and `6379`:

```bash
docker compose up -d postgres redis
```

If either port is already in use, pass custom ports **in the same command**. Docker Compose does not read `backend/.env`; it only reads variables from your shell or a root `.env` file:

```bash
DB_PORT=55432 REDIS_PORT=56379 docker compose up -d postgres redis
```

Then set the same values for `DB_PORT` and `REDIS_PORT` in `backend/.env` (step 2).

### 2. Backend (port 3000)

```bash
cd backend
cp .env.example .env
```

Edit `backend/.env` for local development:

- Set `NODE_ENV=development` to enable TypeORM `synchronize` (auto-creates tables). In `production`, migrations are applied on startup.
- Comment out `DATABASE_URL` and uncomment the `DB_*` variables. When `DATABASE_URL` is defined, it always takes precedence and connects with SSL.
- If you changed ports in step 1, set the same `DB_PORT` and add `REDIS_PORT=<port>` (not included in the template by default).
- Set `MOODLE_URL` and `MOODLE_TOKEN` for your test Moodle instance.

```bash
npm install
npm run seed:roles        # Seeds initial roles (STUDENT, TEACHER, ADMIN)
npm run sync:moodle       # (Optional) Syncs categories, courses, and users from Moodle
npm run start:dev
```

### 3. Frontend (port 5173)

In a separate terminal:

```bash
cd frontend
echo "VITE_API_URL=http://localhost:3000/api" > .env.local
npm install
npm run dev
```

### Local Development URLs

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

| Variable | Description |
|----------|-------------|
| `NODE_ENV` | `development` (auto-syncs schema) or `production` (runs migrations) |
| `PORT` | HTTP port (`3000`) |
| `DATABASE_URL` | Full PostgreSQL connection string with SSL (Neon). Takes precedence over `DB_*` |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Local PostgreSQL connection when `DATABASE_URL` is not set |
| `REDIS_HOST`, `REDIS_PORT` / `REDIS_URL` | Bull queues and token blacklist |
| `JWT_SECRET`, `JWT_EXPIRATION` | JWT signing secret and token lifetime |
| `CORS_ORIGINS` | Comma-separated list of allowed origins |
| `FRONTEND_URL` | Redirect target after Microsoft SSO login |
| `APP_BASE_URL` | Public API URL used in transcript QR codes |
| `MICROSOFT_TENANT_ID`, `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_CALLBACK_URL` | Azure AD OAuth2 SSO configuration |
| `ALLOWED_EMAIL_DOMAIN` | Optional allowed email domain for SSO |
| `MOODLE_URL`, `MOODLE_TOKEN`, `MOODLE_WEBHOOK_SECRET` | Moodle web services and webhook integration |
| `PAYMENTS_API_URL`, `PAYMENTS_API_TOKEN`, `PAYMENTS_LOCATION_ID` | Knorooms / GoHighLevel payments API |

### Frontend (`frontend/.env.local`)

| Variable | Description |
|----------|-------------|
| `VITE_API_URL` | Backend API base URL (e.g., `http://localhost:3000/api`) |

---

## Project Structure

```text
moddle/
├── backend/
│   ├── src/
│   │   ├── common/                  # Shared decorators, guards, filters, interceptors
│   │   ├── config/                  # Database, TypeORM data-source, grading, and Redis configs
│   │   ├── migrations/              # TypeORM database migrations
│   │   └── modules/
│   │       ├── academic/            # Periods, courses, grades, student grades, re-enrolment
│   │       ├── academic-projection/ # Programs, subprograms, curricula, demand & grade matrix
│   │       ├── auth/                # JWT & Microsoft Azure AD OAuth2 authentication
│   │       ├── grades/              # Grade management endpoints
│   │       ├── health/              # Health checks (DB, memory, liveness, readiness)
│   │       ├── moodle-integration/  # Moodle API client, sync service, mirror entities
│   │       ├── payments/            # Knorooms / GoHighLevel invoices & payments
│   │       ├── reports/             # Excel & PDF reporting engine
│   │       ├── sync/                # Outbox, Bull queues, scheduler, audit logs, CLI commands
│   │       ├── transcripts/         # Official PDF transcripts with QR & SHA-256 verification
│   │       ├── users/               # User & role management
│   │       └── webhooks/            # Incoming Moodle webhook handlers
│   ├── scripts/                     # One-off operational scripts
│   ├── test/                        # E2E tests
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── providers/           # AuthContext and global providers
│   │   │   └── router/              # AppRouter, routes, ProtectedRoute, GuestRoute, RoleGuard
│   │   ├── modules/
│   │   │   ├── admin/               # Dashboard, users, courses, periods, grades, sync, audit, payments, transcripts
│   │   │   ├── auth/                # Login, registration, SSO flows
│   │   │   ├── student/             # Courses, grades, re-enrolments, payments, transcripts
│   │   │   └── teacher/             # Assigned courses and grading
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

| Prefix | Purpose |
|--------|---------|
| `/api/auth` | Login, registration, token refresh, Microsoft Azure AD SSO |
| `/api/periods` | Academic period lifecycle (`planned`, `open`, `closed`) |
| `/api/grades` | Grade recording, updates, and queries by student or course |
| `/api/re-enrolments` | Student re-enrolment requests and admin approval |
| `/api/academic-projection` | Programs, subprograms, curricula, demand, and grade matrix |
| `/api/reports` | Student, course, period, and global reports (`?format=excel` or `?format=pdf`) |
| `/api/transcripts` | Generation, download, revocation; `verify/:hash` is **public** |
| `/api/payments` | Student invoices and payment management |
| `/api/sync`, `/api/integrations/moodle`, `/api/audit` | Manual sync, status, reconciliation, and audit logs |
| `/api/integrations/moodle/webhook` | Moodle webhook (**public**, validated via `MOODLE_WEBHOOK_SECRET`) |
| `/api/health` | `/`, `db`, `memory`, `live`, `ready` (**public**) |

---

## Available Scripts

### Backend (`backend/`)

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

### Frontend (`frontend/`)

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

Writes to Moodle use the *outbox* pattern: changes are saved to the local database and recorded in `outbox_events`; a Bull worker dispatches them to Moodle with retries, and the mirror tables (`moodle_*`) are updated via sync or webhook.

```text
App ──► local_grades ──► outbox_events ──► Bull Queue (Redis) ──► Moodle API
                                                   │
                                                   ▼
                                         moodle_grades (mirror)
```

---

## Workflow

The team uses **Scrum** (2-week sprints) on the [Jira SEB board](https://welin1924-1793141597420.atlassian.net/jira/software/projects/SEB/boards/5). See [docs/SCRUM.md](docs/SCRUM.md) and [CONTRIBUTING.md](CONTRIBUTING.md) for full details.

1. Pick a `SEB-<n>` ticket and move it to *In Progress*.
2. Create a branch with the ticket key: `feature/SEB-12-description` (or `fix/`, `test/`, `docs/`, `chore/`).
3. Include the ticket key in commits: `feat(auth): SEB-12 description`.
4. Open a PR (`gh pr create`): the ticket automatically moves to *In Review*.
5. The repo owner (`santicodevv`) reviews and merges; the ticket automatically moves to *Done*.

`main` is protected: direct pushes are disabled and all changes must go through a PR with passing *Frontend*, *Backend*, *Jira Ticket*, and *Secret Scan* checks. Only the owner has direct write access; other contributors work from a *fork*.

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
