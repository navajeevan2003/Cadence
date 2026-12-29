# Cadence — Real-Time Collaborative Project Tracker

**Cadence** is a production-grade, Linear-inspired project management SaaS built with **Next.js (App Router)**, **TypeScript**, **PostgreSQL**, **Drizzle ORM**, **Server-Sent Events (SSE)**, **4-tier RBAC**, and **immutable audit logging**.

Designed as a flagship full-stack portfolio showcase demonstrating end-to-end engineering rigor: relational schema design, transaction-safe mutations, security hardening, optimistic UI with rollback, automated tests, Docker, and GitHub Actions CI.

---

## Key Features

- **Real-Time Collaboration (SSE)** — Server-Sent Events (`/api/workspaces/[slug]/events`) broadcast issue moves, creates, edits, comments, and member updates live across tabs with heartbeat keepalives and exponential-backoff reconnection with jitter.
- **4-Tier Role-Based Access Control (RBAC)** — `OWNER`, `ADMIN`, `MEMBER`, and `VIEWER` roles enforced on **every API route** via a pure, unit-tested permission matrix (`src/lib/rbac.ts`), with UI reflection and optimistic rollback on `403`.
- **Drag-and-Drop Kanban + Grouped List Views** — Smooth `@dnd-kit/core` drag-and-drop board across 6 workflow states (`BACKLOG`, `TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`, `CANCELED`), inline status switching, priority/project/search filters, and slide-over Issue Detail Drawer.
- **Atomic Sequential Issue Keys** — Single-statement PostgreSQL `UPDATE workspaces SET issue_counter = issue_counter + 1 ... RETURNING issue_counter` inside a DB transaction guarantees zero duplicate keys (`CAD-1`, `CAD-2`, …) under concurrent creation.
- **Immutable Audit Log & Safe CSV Export** — Structured trail of every mutation with entity filters, search, and RBAC-gated CSV export featuring RFC 4180 quoting and spreadsheet formula-injection neutralization.
- **Live Analytics Dashboard** — Real-time Recharts visualizations for 14-day activity trends, status breakdown, priority distribution, team workload balance, and project delivery progress.
- **Command Palette & Keyboard Shortcuts** — Press `Cmd/Ctrl + K` to search issues or jump between views, `C` to create an issue, and `1–5` to navigate tabs.
- **Production Auth & Security Hardening** — Salted Node `scrypt` password hashing with `timingSafeEqual`, revocable server-side DB sessions with HMAC-SHA256 hashed tokens, `HttpOnly`/`SameSite=Lax` cookies, Zod input validation, and security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`).
- **Light & Dark Themes** — Crisp Linear-inspired dark theme by default with instant light-mode toggle persisted in `localStorage`.

---

## Architecture

```mermaid
flowchart LR
  Client["Next.js Client UI\n(Kanban · List · Analytics · Audit)"]
  RSC["App Router Server Components"]
  API["REST Route Handlers\n(Zod · RBAC · Transactions)"]
  SSE["SSE Event Stream\n(/api/workspaces/:slug/events)"]
  Bus["Workspace Event Bus"]
  DB["PostgreSQL (pg / Neon / Docker)\nor embedded PGlite (local dev)"]

  Client <-->|HTTPS JSON| API
  Client <-->|EventSource| SSE
  Client --> RSC
  RSC --> DB
  API --> DB
  API --> Bus
  Bus --> SSE
```

### Dual PostgreSQL Runtime (Zero-Config Local Dev + Production Postgres)
- **Production / Docker (`DATABASE_URL` set):** Connects to standard PostgreSQL via `node-postgres` (`pg.Pool`). Compatible with Neon, Supabase, Railway, RDS, or `docker-compose.yml`.
- **Zero-Config Local Dev (`DATABASE_URL` unset):** Runs genuine **embedded PostgreSQL (`@electric-sql/pglite`)** persisted to `.data/pglite` — 100% real Postgres SQL (`pgEnum`, `uuid`, `jsonb`, composite indexes, transactions) with zero Docker setup required.

---

## Quick Start

### 1. Run locally (zero Docker required)

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. The database schema and demo workspace (`acme-product`) auto-initialize and seed on first request.

### 2. Try Instant Demo Roles

Use the **one-click role buttons** on the landing page (or switch roles live from the workspace sidebar), or sign in with password `Password123!`:

| Role   | Email                | Capabilities                                     |
| ------ | -------------------- | ------------------------------------------------ |
| OWNER  | `owner@cadence.dev`  | Full access, role & ownership control            |
| ADMIN  | `admin@cadence.dev`  | Projects, members, invites, CSV audit export     |
| MEMBER | `member@cadence.dev` | Create/edit/move issues & comments               |
| VIEWER | `viewer@cadence.dev` | Read-only (drag a card to test 403 rollback!)    |

### 3. Run with Docker + PostgreSQL 16

```bash
docker compose up --build
```

---

## Scripts

| Command             | Purpose                                          |
| ------------------- | ------------------------------------------------ |
| `npm run dev`       | Start Next.js dev server with Turbopack          |
| `npm run build`     | Build production standalone bundle               |
| `npm run lint`      | Run ESLint checks                                |
| `npm run typecheck` | Run strict TypeScript checking (`tsc --noEmit`)  |
| `npm test`          | Run Vitest unit test suite                       |
| `npm run db:push`   | Push Drizzle schema to `DATABASE_URL`            |
| `npm run db:seed`   | Explicitly run idempotent seed script            |

---

## Resume Bullet Points (Copy & Customize)

> - Engineered **Cadence**, a full-stack real-time project tracker using **Next.js (App Router), TypeScript, PostgreSQL, and Drizzle ORM**, supporting drag-and-drop Kanban boards, live analytics, and command-palette workflows.
> - Implemented **4-tier workspace RBAC** (`OWNER`/`ADMIN`/`MEMBER`/`VIEWER`) enforced across REST API endpoints and optimistic UI mutations with automatic rollback on `403`, backed by revocable DB sessions and salted `scrypt` password hashing.
> - Built real-time **Server-Sent Events (SSE)** synchronization with exponential-backoff reconnection and heartbeat keepalives, plus transaction-safe atomic sequential issue key generation in PostgreSQL.
> - Designed an **immutable audit log** with composite PostgreSQL indexing and RFC 4180 formula-injection-safe CSV export; added **Vitest** unit tests, **Docker Compose**, and **GitHub Actions CI**.

---

## Deployment Notes

For serverless / multi-instance deployments (e.g., Vercel + Neon):
1. Set `DATABASE_URL` to your managed PostgreSQL connection string.
2. Set a strong 32-byte random `SESSION_SECRET`.
3. To fan out SSE events across multiple server replicas, swap the in-process `EventEmitter` in `src/lib/realtime.ts` for Redis Pub/Sub (Upstash/ioredis) or PostgreSQL `LISTEN/NOTIFY`.
