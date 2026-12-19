# ALLSTAR

[![CI Backend](https://github.com/guggie11/allstar-backend/actions/workflows/ci.yml/badge.svg)](https://github.com/guggie11/allstar-backend/actions/workflows/ci.yml)
[![CI Frontend](https://github.com/guggie11/allstar-frontend/actions/workflows/ci.yml/badge.svg)](https://github.com/guggie11/allstar-frontend/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**The app for the ALLSTAR inline skate club.**

ALLSTAR is built on [Appbase](https://github.com/guggie11/appbase-infrastructure) v1.4.2 (tag `v1.4.2-base`): authentication, RBAC, dynamic menus, audit logs, and notifications come from the template; club features are added on top.

---

## Preview

| Dashboard | User Management | Audit Logs |
|-----------|----------------|------------|
| [Screenshot Dashboard] | [Screenshot Users] | [Screenshot Audit Logs] |

> **Demo:** [allstar-demo.example.com](https://allstar-demo.example.com) *(coming soon)*

---

## Features

- 🔐 **Authentication** — JWT access + refresh tokens, email verification, password reset
- 👥 **User Management** — Invite flow, soft delete, profile management
- 🛡️ **RBAC** — Role-based access control with fine-grained permissions per endpoint
- 📋 **Dynamic Menus** — Menus configured from DB, visibility driven by user roles
- 📊 **Dashboard** — Summary stats, activity feed, ready-to-extend widgets
- 📜 **Audit Logs** — Immutable log of every state-changing action with actor, IP, timestamp
- 🔔 **Notifications** — In-app notification system with read/unread state
- ⚙️ **Settings** — Per-tenant configuration panel
- 🚦 **Rate Limiting** — SlowAPI integration on auth endpoints
- 📧 **Email Integration** — SMTP with Mailpit for local development
- 🐳 **Docker-first** — One command to run the full stack in production mode
- 🧪 **Test Suite** — pytest (backend) + Vitest + Playwright (frontend) with CI pre-configured

---

## Tech Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19 | UI framework |
| TypeScript | 6 | Type safety |
| Vite | 8 | Build tool |
| TailwindCSS | 4 | Styling |
| TanStack Query | 5 | Server state / caching |
| TanStack Table | 8 | Data tables |
| Zustand | 5 | Client state |
| React Router | 7 | Routing |
| React Hook Form | 7 | Form management |
| Orval | 7 | OpenAPI → typed hooks codegen |
| Vitest | 3 | Unit testing |
| Playwright | 1.46 | E2E testing |

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Python | 3.11+ | Language |
| FastAPI | 0.115+ | API framework |
| SQLAlchemy | 2 (async) | ORM |
| Alembic | 1.13+ | Database migrations |
| PostgreSQL | 16 | Primary database |
| Redis | 7 | Token blacklist / cache |
| Pydantic v2 | — | Validation & settings |
| python-jose | — | JWT signing |
| pwdlib (argon2) | — | Password hashing |
| SlowAPI | — | Rate limiting |
| uv | — | Package manager |

### Infrastructure
| Technology | Purpose |
|------------|---------|
| Docker + Compose | Container orchestration |
| Nginx | Reverse proxy (production) |
| Mailpit | Local email testing |
| GitHub Actions | CI/CD |

---

## Quick Start

**Prerequisites:** Docker, Docker Compose, Git

```bash
# 1. Clone all three repos into a shared workspace
# Keep the folder names: the compose files reference these exact siblings.
mkdir my-project && cd my-project
git clone https://github.com/guggie11/allstar-infrastructure
git clone https://github.com/guggie11/allstar-backend
git clone https://github.com/guggie11/allstar-frontend

# 2. Set up backend environment
cp allstar-backend/.env.example allstar-backend/.env
# Generate your own SECRET_KEY:
#   python -c "import secrets; print(secrets.token_urlsafe(48))"

# 3. Start the full stack
cd allstar-infrastructure
make up

# 4. Run database migrations
docker compose exec app uv run alembic upgrade head

# 5. Create the first super admin
#    A fresh install has no users at all, so this step is required.
docker compose exec app uv run python scripts/create_superadmin.py --seed \
    --email you@example.com --password 'ChangeMe@Str0ng1' --name 'Admin'
```


The API is now running at **http://localhost:8000** and the frontend at **http://localhost:5173** (dev) or **http://localhost:80** (production Docker).

---

## Project Structure

ALLSTAR is organized as three separate repositories that work together:

```
my-project/
├── infrastructure/          # ← allstar-infrastructure (this repo)
│   ├── docker-compose.yml       # Dev stack (all services)
│   ├── docker-compose.prod.yml  # Production stack
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   ├── nginx.conf
│   └── Makefile
│
├── backend/                 # ← allstar-backend
│   ├── src/app/
│   │   ├── api/v1/          # Route handlers (auth, users, roles, menus…)
│   │   ├── core/            # Config, security, database session
│   │   ├── models/          # SQLAlchemy ORM models
│   │   ├── schemas/         # Pydantic request/response schemas
│   │   ├── middleware/      # Audit log, CORS
│   │   └── utils/           # Email, token helpers
│   ├── alembic/             # Migration scripts
│   └── tests/
│
└── frontend/                # ← allstar-frontend
    └── src/
        ├── app/             # App shell (router, providers)
        ├── pages/           # Route-level components
        ├── features/        # Feature slices (FSD)
        ├── entities/        # Domain entities
        ├── widgets/         # Composite UI blocks
        └── shared/          # Shared utilities, UI primitives
```

---

## Relationship to Appbase

ALLSTAR was created from the Appbase GitHub Template at **v1.4.2**. Each repo carries the tag `v1.4.2-base` marking that starting point.

Backporting an upstream fix:

```bash
# One-time: add the upstream remote (per repo)
git remote add upstream https://github.com/guggie11/appbase-backend.git
git fetch upstream

# Take a specific fix
git cherry-pick <commit-sha>
```

Record every backport in `CHANGELOG.md` so the drift from Appbase stays visible.

---

## Development Guide

### Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Docker | 24+ | [docs.docker.com](https://docs.docker.com/get-docker/) |
| Docker Compose | v2 | Included with Docker Desktop |
| Python | 3.11+ | [python.org](https://python.org) |
| uv | latest | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Node.js | 20+ | [nodejs.org](https://nodejs.org) |
| pnpm | 9+ | `npm i -g pnpm` |

### Local Development Mode

Run infrastructure services only (DB, Redis, Mailpit), then run backend and frontend natively for hot reload:

```bash
# Terminal 1 — infra only
cd allstar-infrastructure
make infra   # starts db + redis + mailpit only

# Terminal 2 — backend
cd allstar-backend
uv sync
uv run alembic upgrade head
uv run fastapi dev src/app/main.py

# Terminal 3 — frontend
cd allstar-frontend
pnpm install
pnpm dev
```

### Production Docker Mode

```bash
cd allstar-infrastructure
make up   # builds and starts all services including app + nginx
```

Access:
- API: http://localhost:8000
- Frontend: http://localhost:80
- Mailpit: http://localhost:8025
- API Docs: http://localhost:8000/docs

### HTTPS (production server)

`docker-compose.prod.yml` serves https://allstarinlineskate.com with nginx config
`nginx.prod.conf`. Port 80 only answers Let's Encrypt challenges and redirects
everything else to HTTPS; `www` and the bare IP redirect to the apex domain.
Certificates are issued by Certbot on the host and mounted read-only.

One-time setup on the server (port 80 must be free while the first certificate
is issued, so the frontend is stopped briefly):

```bash
sudo apt-get install -y certbot
sudo mkdir -p /var/www/certbot
docker compose -p allstar -f docker-compose.prod.yml stop frontend
sudo certbot certonly --standalone --cert-name allstarinlineskate.com \
  -d allstarinlineskate.com -d www.allstarinlineskate.com \
  --email you@example.com --agree-tos --no-eff-email
docker compose -p allstar -f docker-compose.prod.yml up -d frontend

# Renew through nginx from now on, and reload nginx after each renewal
sudo certbot reconfigure --cert-name allstarinlineskate.com \
  --webroot -w /var/www/certbot \
  --deploy-hook "docker exec allstar-frontend-1 nginx -s reload"
sudo certbot renew --dry-run
```

`certbot.timer` renews automatically. Set `COOKIE_SECURE=true` in
`allstar-backend/.env.prod`.

### Coming Soon and the development subdomain

Until launch, guests on https://allstarinlineskate.com only get the static page
in `coming-soon/` (every path, including `/api`). The full app runs on
https://dev.allstarinlineskate.com, currently **open without Basic Auth** (owner's
decision; re-lock by adding `auth_basic`/`auth_basic_user_file` to the dev server
block, see the comment there). `/api` always stays out of Basic Auth because the
app sends its own `Authorization: Bearer` header, and the API is protected by app
login. The dev host sends `X-Robots-Tag: noindex`.

Setup on the server, in this order:

```bash
# 1. Basic Auth file, outside the repo (override path with HTPASSWD_FILE).
#    Create it BEFORE `docker compose up`: if the file is missing Docker mounts an
#    empty directory instead, and every dev request fails with 500.
mkdir -p ~/allstar-secrets
printf 'allstar:%s\n' "$(openssl passwd -apr1 'choose-a-password')" > ~/allstar-secrets/htpasswd
test -f ~/allstar-secrets/htpasswd

# 2. Deploy nginx (serves the ACME challenge for dev on port 80).
docker compose -p allstar -f docker-compose.prod.yml up -d frontend

# 3. DNS: A record dev -> server IP. Then add dev to the certificate (no downtime):
sudo certbot certonly --webroot -w /var/www/certbot --cert-name allstarinlineskate.com \
  -d allstarinlineskate.com -d www.allstarinlineskate.com -d dev.allstarinlineskate.com --expand
```

The countdown target (1 January 2027, 00:00 WIB) is in `coming-soon/index.html`.

Use `https://dev.allstarinlineskate.com` for `CORS_ORIGINS` and `FRONTEND_URL`
in `allstar-backend/.env.prod` so email links (invitation, password reset) open
the app.

**Launch:** point the `allstarinlineskate.com` server block back at the app
(the same as the dev block), and switch `CORS_ORIGINS`/`FRONTEND_URL` back
to the apex domain.

### Running Tests

**Backend:**
```bash
cd allstar-backend
uv run pytest tests/ -v
```

**Frontend (unit):**
```bash
cd allstar-frontend
pnpm test
```

**Frontend (E2E):**
```bash
cd allstar-frontend
pnpm test:e2e
```

### Alembic Migration Workflow

```bash
# Generate a new migration after changing models
uv run alembic revision --autogenerate -m "add_feature_x"

# Apply pending migrations
uv run alembic upgrade head

# Roll back one step
uv run alembic downgrade -1

# View migration history
uv run alembic history --verbose
```

---

## Configuration Reference

All environment variables are read from `backend/.env`. Copy `.env.example` as your starting point.

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_NAME` | `ALLSTAR` | Application display name |
| `DEBUG` | `False` | Enable debug mode (never `True` in production) |
| `DATABASE_URL` | `postgresql+psycopg://allstar:allstar@localhost:5432/allstar` | PostgreSQL connection string |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection string |
| `SECRET_KEY` | *(required)* | JWT signing key — generate with `openssl rand -hex 32` |
| `ALGORITHM` | `HS256` | JWT algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `15` | Access token lifetime |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Refresh token lifetime |
| `CORS_ORIGINS` | `http://localhost:5173` | Comma-separated allowed origins |
| `SMTP_HOST` | `localhost` | SMTP server host |
| `SMTP_PORT` | `1025` | SMTP server port (1025 = Mailpit dev) |
| `FRONTEND_URL` | `http://localhost:5173` | Used in email links |

---

## Architecture

```
                          ┌─────────────────────────────────┐
                          │           Browser                │
                          └────────────────┬────────────────┘
                                           │ HTTPS
                          ┌────────────────▼────────────────┐
                          │           Nginx (prod)           │
                          │  /        → frontend (React)     │
                          │  /api/*   → backend (FastAPI)    │
                          └────────┬──────────────┬──────────┘
                                   │              │
               ┌───────────────────▼──┐    ┌──────▼───────────────────┐
               │   FastAPI Backend    │    │   React Frontend (Vite)   │
               │                      │    │                            │
               │  /api/v1/auth        │    │  TanStack Query            │
               │  /api/v1/users       │    │  Zustand store             │
               │  /api/v1/roles       │    │  Orval-generated hooks     │
               │  /api/v1/menus       │    │  React Router v7           │
               │  /api/v1/audit-logs  │    └────────────────────────────┘
               │  /api/v1/notifs      │
               └───────┬──────┬───────┘
                        │      │
          ┌─────────────▼──┐  ┌▼──────────────┐
          │  PostgreSQL 16  │  │   Redis 7      │
          │  (primary data) │  │  (token BL /  │
          └─────────────────┘  │   cache)      │
                               └───────────────┘
```

---

## Roadmap

Defined by the ALLSTAR PRD (not written yet).

---

## Contributing

Contributions, issues, and feature requests are welcome. Please read the contribution guidelines before submitting a PR.

1. Branch from `dev`: `git checkout -b feature/your-feature dev`
2. Commit using conventional commits: `git commit -m "feat(scope): add thing"`
3. Push and open a Pull Request against `dev` (`main` only receives releases from `dev`)
4. Ensure all CI checks pass before requesting review

**Branch naming:** `feature/`, `fix/`, `hotfix/`  
**Commit style:** [Conventional Commits](https://www.conventionalcommits.org/)

---

## License

MIT © 2024 [guggie11](https://github.com/guggie11)

See [LICENSE](LICENSE) for full text.
