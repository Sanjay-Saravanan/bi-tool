<h1 align="center">🚀 Deployment Guide</h1>

<p align="center">
  <em>Get BI Studio running — from zero to dashboard in under 5 minutes.</em>
</p>

<p align="center">
  <a href="#docker-compose-recommended"><img src="https://img.shields.io/badge/Docker-Recommended-059669?style=for-the-badge&logo=docker&logoColor=white" /></a>
  <a href="#manual-setup"><img src="https://img.shields.io/badge/Manual-Advanced-6366f1?style=for-the-badge" /></a>
</p>

---

## Prerequisites

| Tool | Version | Check |
|:---|:---|:---|
| **Docker** + Docker Compose | 20.10+ | `docker --version` |
| **Git** | Any | `git --version` |
| **Node.js** (manual only) | 20 LTS | `node --version` |
| **Python** (manual only) | 3.12+ | `python --version` |
| **PostgreSQL** (manual only) | 16+ | `psql --version` |

---

## Docker Compose (Recommended)

> One command. Four containers. Everything configured.

### Step 1 — Clone

```bash
git clone https://github.com/your-org/bi-tool.git
cd bi-tool
```

### Step 2 — Configure Environment

```bash
cd backend
cp .env.example .env
```

Edit `.env` with your settings:

```bash
# Required
DATABASE_URL=postgresql+asyncpg://bitool:bitool_dev@db:5432/bitool
REDIS_URL=redis://redis:6379/0
SECRET_KEY=change-me-to-a-random-string-at-least-32-chars

# Optional — AI classification
LLM_ENABLED=False                    # Set True to enable AI classification
LLM_API_KEY=                         # Your OpenAI API key (or compatible)
LLM_API_URL=https://api.openai.com/v1/chat/completions
LLM_MODEL=gpt-4o-mini
```

> [!WARNING]
> **Change `SECRET_KEY`** to a random string of at least 32 characters. The app will refuse to start in production mode with a weak key.

### Step 3 — Launch

```bash
cd docker
docker compose up -d
```

### Step 4 — Verify

```bash
# Check all containers are running
docker compose ps

# Expected output:
# NAME        STATUS      PORTS
# frontend    running     0.0.0.0:3000->3000/tcp
# backend     running     0.0.0.0:8000->8000/tcp
# db          running     0.0.0.0:5432->5432/tcp
# redis       running     0.0.0.0:6379->6379/tcp
```

### Step 5 — Open

| Service | URL |
|:---|:---|
| **Frontend** | [http://localhost:3000](http://localhost:3000) |
| **API Docs** | [http://localhost:8000/docs](http://localhost:8000/docs) |
| **Health Check** | [http://localhost:8000/health](http://localhost:8000/health) |

> [!TIP]
> The database tables are created automatically on first startup. No manual migration needed.

---

## Docker Architecture

```
docker compose up -d
         │
         ├── frontend   (node:20-alpine)       → :3000
         │   └── npm run dev -- --host 0.0.0.0
         │
         ├── backend    (python:3.12-slim)      → :8000
         │   └── uvicorn main:app --host 0.0.0.0 --port 8000 --reload
         │   └── Volumes: ../backend:/app, uploads (named)
         │
         ├── db         (postgres:16-alpine)    → :5432
         │   └── Volume: pgdata (persistent)
         │   └── User: bitool / bitool_dev
         │
         └── redis      (redis:7-alpine)        → :6379
```

---

## Manual Setup

> For development or when Docker isn't available.

### 1. Database

```bash
# Start PostgreSQL (if not running)
# Create database and user
psql -U postgres -c "CREATE USER bitool WITH PASSWORD 'bitool_dev';"
psql -U postgres -c "CREATE DATABASE bitool OWNER bitool;"
```

### 2. Backend

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate (Linux/Mac)
source venv/bin/activate

# Activate (Windows)
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your DATABASE_URL pointing to your local PostgreSQL

# Start server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 3. Frontend

```bash
cd frontend

# Install dependencies
npm install

# Start dev server
npm run dev
# → http://localhost:3000
```

### 4. Redis (Optional)

```bash
# Only needed for rate limiting (planned feature)
# Install and start Redis locally, or skip for now
redis-server
```

---

## Environment Variables Reference

| Variable | Default | Required | Description |
|:---|:---|:---:|:---|
| `DATABASE_URL` | `postgresql+asyncpg://...` | ✅ | PostgreSQL connection string |
| `REDIS_URL` | `redis://localhost:6379/0` | ❌ | Redis connection string |
| `SECRET_KEY` | `change-me` | ✅ | JWT signing key (≥32 chars in prod) |
| `JWT_ALGORITHM` | `HS256` | ❌ | JWT algorithm |
| `JWT_EXPIRY_MINUTES` | `1440` (24h) | ❌ | Token expiry |
| `CORS_ORIGINS` | `http://localhost:3000` | ❌ | Comma-separated allowed origins |
| `LLM_ENABLED` | `False` | ❌ | Enable LLM classification |
| `LLM_API_KEY` | `""` | ❌ | OpenAI API key |
| `LLM_API_URL` | `https://api.openai.com/v1/...` | ❌ | LLM endpoint URL |
| `LLM_MODEL` | `gpt-4o-mini` | ❌ | LLM model name |
| `UPLOAD_DIR` | `./uploads` | ❌ | File storage directory |
| `MAX_UPLOAD_MB` | `2048` | ❌ | Max file upload size (MB) |
| `LOGIN_MAX_ATTEMPTS` | `10` | ❌ | Rate limit per IP |
| `LOGIN_WINDOW_SECONDS` | `300` | ❌ | Rate limit window (5 min) |
| `PASSWORD_MIN_LENGTH` | `8` | ❌ | Minimum password length |

---

## Production Checklist

> [!CAUTION]
> Before deploying to production, verify these settings.

- [ ] **`SECRET_KEY`** — Random string, ≥32 characters. App refuses to start with weak key.
- [ ] **`CORS_ORIGINS`** — Set to your actual domain. App refuses wildcard `*` in production.
- [ ] **`DATABASE_URL`** — Production PostgreSQL with strong credentials.
- [ ] **`UPLOAD_DIR`** — Persistent volume with appropriate disk space.
- [ ] **HTTPS** — Reverse proxy (nginx/Caddy) with TLS termination.
- [ ] **Backups** — Automated PostgreSQL backup schedule.
- [ ] **Firewall** — Only expose ports 80/443 externally.

---

## Common Operations

### View Logs

```bash
# All services
docker compose logs -f

# Backend only
docker compose logs -f backend

# Last 100 lines
docker compose logs --tail 100 backend
```

### Restart Services

```bash
# Restart everything
docker compose restart

# Restart single service
docker compose restart backend
```

### Update

```bash
git pull
docker compose build
docker compose up -d
```

### Reset Database

```bash
# ⚠️ Destroys all data
docker compose down -v
docker compose up -d
```

### Backup Database

```bash
docker compose exec db pg_dump -U bitool bitool > backup_$(date +%Y%m%d).sql
```

### Restore Database

```bash
cat backup.sql | docker compose exec -T db psql -U bitool bitool
```

---

## Troubleshooting

| Problem | Solution |
|:---|:---|
| **Port 3000 in use** | `docker compose down` then retry, or change port in `docker-compose.yml` |
| **Database connection refused** | Wait 10s for postgres to initialize, check `docker compose ps` |
| **Backend can't reach db** | Ensure `DATABASE_URL` uses `db` (Docker service name), not `localhost` |
| **LLM classification fails** | Check `LLM_API_KEY` is set, verify connectivity, falls back to heuristics |
| **File upload fails** | Check `MAX_UPLOAD_MB` setting and available disk space |
| **App won't start in production** | Verify `SECRET_KEY` ≥32 chars and `CORS_ORIGINS` isn't `*` |

---

<p align="center">
  <a href="06-ai-pipeline.md">← AI Pipeline</a> · 
  <a href="08-comparison.md">Comparison →</a>
</p>
