# Event Management Platform

Microservices-based platform for managing events, ticket packages, and clients (SOA course project). Python services for identity (gRPC+JWT), events/tickets (REST, MariaDB), and clients (MongoDB), plus a React+TypeScript frontend with role-based access. Dockerized, CORS-enabled.

## Architecture

| Service | Tech | Responsibility |
|---|---|---|
| `idm-service` | Python, gRPC, TLS, SQLite | Authentication (login, JWT issuing/validation, logout/blacklist), user management |
| `events-manager-service` | Python, FastAPI, MariaDB | Events, event packages, tickets (REST API) |
| `clients-service` | Python, FastAPI, MongoDB | Client profiles, ticket purchases, ticket validation |
| `frontend/pos-web` | React, TypeScript, Vite | Web UI (guest / client / owner-event / admin) |

Each backend service runs in its own Docker container, communicating over REST and gRPC (TLS-secured for the IDM channel). The frontend talks to `events-manager-service` and `clients-service` over CORS-enabled HTTP.

## Roles

- **guest** (unauthenticated) — browse public events and packages
- **client** — manage own profile, view/buy tickets, view own purchase history
- **owner-event** — full CRUD on own events/packages, view public info of clients who bought their tickets
- **admin** — manage users and clients

## Prerequisites

- Docker Desktop
- Node.js 18+ (for the frontend)

## Setup

### 1. Environment variables

```bash
cp .env.example .env
```
Edit `.env` and fill in real values (DB names/users, JWT secret, internal service token).

### 2. Docker secrets

Create the following files under `secrets/` (see `secrets/README.md`):
```
secrets/db_root_pass.txt
secrets/db_user_pass.txt
secrets/db_admin_pass.txt
secrets/mongo_admin_pass.txt
secrets/mongo_db_owner_pass.txt
secrets/mongo_app_pass.txt
```
Each file contains a single line with the corresponding password.

### 3. TLS certificate for the IDM service

```bash
cd certs
openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout idm.key -out idm.crt \
  -days 825 \
  -config idm_openssl.cnf -extensions req_ext
```

### 4. Start the backend

```bash
docker compose up -d --build
docker compose ps   # all services should be "healthy" / "Up"
```

### 5. Start the frontend

```bash
cd frontend/pos-web
cp .env.example .env
npm install
npm run dev
```

Open `http://localhost:5173`.

## Seed accounts

| Email | Password | Role |
|---|---|---|
| admin@test.com | admin123 | admin |
| owner@test.com | owner123 | owner-event |
| client@test.com | client123 | client |

## Service ports

| Service | Port |
|---|---|
| events-manager-service | 8000 |
| clients-service | 8001 |
| idm-service (gRPC) | 50051 |
| MariaDB | 3306 (internal) |
| MongoDB | 27017 (internal) |
| Frontend (Vite dev server) | 5173 |

## Health checks

```bash
curl http://localhost:8000/health
curl http://localhost:8001/health
```

## API docs

FastAPI auto-generates interactive OpenAPI docs:
- `http://localhost:8000/docs`
- `http://localhost:8001/docs`
