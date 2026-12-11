# Airbnb Clone

A full-stack Airbnb-like property rental platform built with Spring Boot and Angular. Supports two roles — **Landlords** who list properties and **Tenants** who search and book them.

🌐 **Live:** [airbnb.mostafadarwesh.com](https://airbnb.mostafadarwesh.com)

---

## Screenshots

**Listing page**

![Listing page](images/listing-page.webp)

**Search: choosing a destination**

![Search dialog](images/search-location-dialog.webp)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 17, Spring Boot 3.3.5 |
| Frontend | Angular 18, PrimeNG |
| Database | PostgreSQL 16 |
| Auth | Auth0 (SPA login, backend validates JWTs) |
| Reverse Proxy | Traefik (TLS) → nginx in the frontend container (`/api/*` → backend) |
| CI/CD | GitHub Actions → SSH → `docker compose build` on the server |

---

## Repositories

| Repo | Description |
|------|-------------|
| [`airbnb-backend`](https://github.com/m0stafa7med/airbnb-backend) | Spring Boot REST API |
| [`airbnb-frontend`](https://github.com/m0stafa7med/airbnb-frontend) | Angular SPA |

---

## Features

- OAuth2 login via Auth0
- Property listings with image uploads
- Map-based search with Leaflet
- Booking system with availability calendar
- Role-based access (Landlord / Tenant)
- Auto SSL via Traefik + Let's Encrypt
- CI/CD: push to `master` → server pulls and rebuilds the containers

---

## Project Structure

```
airbnb-clone/
├── airbnb-backend/          # Spring Boot API (submodule)
├── airbnb-frontend/         # Angular app (submodule)
├── images/                  # Screenshots used in this README
├── postgres/
│   └── init.sql             # Creates airbnb_backend schema on first boot
├── docker-compose.prod.yml  # Production services
├── .env.example             # Environment variable template
└── .github/
    └── workflows/
        └── deploy.yml       # CI/CD pipeline
```

---

## Running Locally

### Prerequisites
- Java 17, Maven
- Node.js 20, npm
- Docker (for PostgreSQL)

```bash
git clone --recurse-submodules https://github.com/m0stafa7med/airbnb-clone.git
cd airbnb-clone
```

**Start the database:**
```bash
cd airbnb-backend
docker compose -f compose.yaml up -d
```

**Start the backend** (needs the Auth0 variables from `.env.example` exported in your shell):
```bash
export AUTH0_ISSUER=https://airbnb-backend.us.auth0.com/ AUTH0_AUDIENCE=https://airbnb-api \
       AUTH0_CLIENT_ID=... AUTH0_CLIENT_SECRET=... AUTH0_ROLE_LANDLORD_ID=...
./mvnw spring-boot:run
# Runs on http://localhost:8081
```

**Start the frontend (new terminal):**
```bash
cd airbnb-frontend
npm install
npm start
# Runs on http://localhost:4200
```

---

## Production Deployment

Production runs on a VPS that already hosts a shared Traefik container (external network `traefik-net`) and a monitoring stack (external network `monitoring-net`, Prometheus scrapes the backend's `/actuator/prometheus`).

```
Browser ─TLS─▶ Traefik ─▶ frontend (nginx :80)
                            ├── /api/*  ─▶ backend:8081 ─▶ postgres:5432
                            └── /*      ─▶ Angular SPA
```

Only the frontend is exposed through Traefik; the backend and database are reachable only on the internal docker network.

### 1. GitHub Secrets

**Settings → Secrets and variables → Actions**:

| Secret | Description |
|--------|-------------|
| `VPS_HOST` | Server IP or hostname |
| `VPS_USER` | SSH username |
| `VPS_SSH_KEY` | Private SSH key content |

### 2. One-time server setup

```bash
mkdir -p ~/projects && cd ~/projects
git clone --recurse-submodules git@github.com:m0stafa7med/airbnb-clone.git
cd airbnb-clone
cp .env.example .env   # then fill in real values
```

See [`.env.example`](.env.example) for the variables (`POSTGRES_*`, `AUTH0_*`).

### 3. Push to master

The workflow SSHes into the server and, in `~/projects/airbnb-clone`:
1. `git pull` the parent repo and checks out the **pinned** submodule commits
2. `docker compose -f docker-compose.prod.yml up -d --build`
3. prunes dangling images

To ship a backend/frontend change: commit and push it in the submodule repo, then commit the updated submodule pointer here and push.

---

## CI/CD Pipeline

```
push to master
    │
    └── deploy (SSH)
          ├── git pull + git submodule update --init (pinned commits)
          ├── docker compose build + up -d
          └── docker image prune
```
