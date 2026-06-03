<h1 align="center">🔧 Tech Stack</h1>

<p align="center">
  <em>Every technology in BI Studio, why we chose it, and where it fits.</em>
</p>

---

## Stack at a Glance

```mermaid
graph TB
    subgraph Frontend ["🖥️ Frontend"]
        REACT["React 18"]
        TS["TypeScript"]
        VITE["Vite 6"]
        ZUSTAND["Zustand 5"]
        RQ["React Query 5"]
        ROUTER["React Router 6"]
        ECHARTS["ECharts 5"]
        RGL["react-grid-layout"]
        DZ["react-dropzone"]
        DND["react-dnd"]
        AXIOS["Axios"]
        TW["Tailwind CSS 3"]
    end

    subgraph Backend ["⚡ Backend"]
        FASTAPI["FastAPI"]
        PYTHON["Python 3.12"]
        SA["SQLAlchemy (async)"]
        PANDAS["pandas"]
        HTTPX["httpx"]
        PYDANTIC["Pydantic v2"]
        JOSE["python-jose"]
        PASSLIB["passlib (bcrypt)"]
    end

    subgraph Infra ["🏗️ Infrastructure"]
        PG["PostgreSQL 16"]
        REDIS["Redis 7"]
        DOCKER["Docker Compose"]
        NODE["Node 20"]
    end

    subgraph AI ["🧠 AI (Optional)"]
        LLM["OpenAI-compatible API"]
        GPT["gpt-4o-mini (default)"]
    end

    Frontend -->|"REST + JSON + JWT"| Backend
    Backend -->|"asyncpg"| PG
    Backend -.->|"planned"| REDIS
    Backend -.->|"column metadata only"| AI

    style Frontend fill:#1e293b,stroke:#475569,color:#f1f5f9
    style Backend fill:#4f46e5,stroke:#818cf8,color:#f1f5f9
    style Infra fill:#059669,stroke:#34d399,color:#f1f5f9
    style AI fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
```

---

## Frontend

<table>
<thead>
<tr>
<th width="180">Technology</th>
<th width="100">Version</th>
<th>Role</th>
<th>Why This?</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>React</strong></td>
<td>18.3</td>
<td>UI framework</td>
<td>Component model, massive ecosystem, concurrent features</td>
</tr>
<tr>
<td><strong>TypeScript</strong></td>
<td>5.6</td>
<td>Language</td>
<td>Type safety catches bugs at compile time, better IDE support</td>
</tr>
<tr>
<td><strong>Vite</strong></td>
<td>6.0</td>
<td>Build tool</td>
<td>Sub-second HMR, ESM-native, 10-50x faster than webpack</td>
</tr>
<tr>
<td><strong>Zustand</strong></td>
<td>5.0</td>
<td>Client state</td>
<td>~1KB, zero boilerplate vs Redux, works with React 18</td>
</tr>
<tr>
<td><strong>TanStack React Query</strong></td>
<td>5.62</td>
<td>Server state</td>
<td>Automatic caching, refetching, optimistic updates, deduplication</td>
</tr>
<tr>
<td><strong>React Router</strong></td>
<td>6.28</td>
<td>Routing</td>
<td>Client-side navigation, nested routes, protected route patterns</td>
</tr>
<tr>
<td><strong>Apache ECharts</strong></td>
<td>5.5</td>
<td>Charts</td>
<td>Declarative config, 20+ chart types, responsive, mobile-friendly</td>
</tr>
<tr>
<td><strong>react-grid-layout</strong></td>
<td>1.4</td>
<td>Dashboard grid</td>
<td>12-column grid, drag-drop, resize, serializable layout state</td>
</tr>
<tr>
<td><strong>react-dropzone</strong></td>
<td>14.3</td>
<td>File upload</td>
<td>Drag-drop API, file type/size validation, accessible</td>
</tr>
<tr>
<td><strong>react-dnd</strong></td>
<td>16.0</td>
<td>Drag & drop</td>
<td>Flexible DnD primitives for widget interactions</td>
</tr>
<tr>
<td><strong>Axios</strong></td>
<td>1.7</td>
<td>HTTP client</td>
<td>Interceptors (JWT), error handling, request/response transforms</td>
</tr>
<tr>
<td><strong>Tailwind CSS</strong></td>
<td>3.4</td>
<td>Styling</td>
<td>Utility-first, custom design tokens, JIT compilation, small bundle</td>
</tr>
</tbody>
</table>

---

## Backend

<table>
<thead>
<tr>
<th width="180">Technology</th>
<th width="100">Version</th>
<th>Role</th>
<th>Why This?</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>FastAPI</strong></td>
<td>0.115</td>
<td>Web framework</td>
<td>Async-first, auto OpenAPI docs, Pydantic validation, type hints</td>
</tr>
<tr>
<td><strong>Python</strong></td>
<td>3.12</td>
<td>Language</td>
<td>Data science ecosystem (pandas, numpy), AI/ML libraries</td>
</tr>
<tr>
<td><strong>SQLAlchemy</strong></td>
<td>2.0</td>
<td>ORM</td>
<td>Async support, database-agnostic, mature migrations (Alembic)</td>
</tr>
<tr>
<td><strong>asyncpg</strong></td>
<td>0.30</td>
<td>PostgreSQL driver</td>
<td>Fastest Python PostgreSQL driver, native async</td>
</tr>
<tr>
<td><strong>pandas</strong></td>
<td>2.2</td>
<td>Data processing</td>
<td>GroupBy, aggregation, filtering — proven data manipulation toolkit</td>
</tr>
<tr>
<td><strong>Pydantic</strong></td>
<td>2.10</td>
<td>Validation</td>
<td>Request/response schemas, settings management, JSON serialization</td>
</tr>
<tr>
<td><strong>httpx</strong></td>
<td>0.28</td>
<td>HTTP client</td>
<td>Async HTTP for LLM API calls, connection pooling</td>
</tr>
<tr>
<td><strong>passlib + bcrypt</strong></td>
<td>1.7</td>
<td>Password hashing</td>
<td>Industry-standard salted hashing, constant-time comparison</td>
</tr>
<tr>
<td><strong>python-jose</strong></td>
<td>3.3</td>
<td>JWT tokens</td>
<td>HS256 signing, expiry verification, claim validation</td>
</tr>
<tr>
<td><strong>openpyxl + xlrd</strong></td>
<td>3.1 / 2.0</td>
<td>Excel parsing</td>
<td>Modern `.xlsx` (openpyxl) + legacy `.xls` (xlrd) support</td>
</tr>
</tbody>
</table>

---

## Infrastructure

<table>
<thead>
<tr>
<th width="180">Technology</th>
<th width="100">Version</th>
<th>Role</th>
<th>Why This?</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>PostgreSQL</strong></td>
<td>16</td>
<td>Primary database</td>
<td>JSON columns for flexible storage, UUID support, ACID compliance</td>
</tr>
<tr>
<td><strong>Redis</strong></td>
<td>7</td>
<td>Cache / Rate limiting</td>
<td>In-memory speed for query caching and auth rate limiting</td>
</tr>
<tr>
<td><strong>Docker Compose</strong></td>
<td>Latest</td>
<td>Orchestration</td>
<td>One-command deployment, consistent environments, easy scaling</td>
</tr>
<tr>
<td><strong>Node.js</strong></td>
<td>20 LTS</td>
<td>Frontend runtime</td>
<td>LTS stability, Alpine image for small container size</td>
</tr>
</tbody>
</table>

---

## AI Layer (Optional)

<table>
<thead>
<tr>
<th width="180">Technology</th>
<th>Role</th>
<th>Details</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>OpenAI-compatible API</strong></td>
<td>LLM classification</td>
<td>Any provider that speaks the OpenAI chat completions format: OpenAI, Azure OpenAI, Ollama, LM Studio, vLLM, etc.</td>
</tr>
<tr>
<td><strong>gpt-4o-mini</strong> (default)</td>
<td>Model</td>
<td>Cost-effective ($0.15/1M input tokens), fast, accurate for classification tasks</td>
</tr>
</tbody>
</table>

> [!IMPORTANT]
> **The LLM is entirely optional.** When disabled (the default), BI Studio uses regex patterns and statistical heuristics to classify columns. The system is designed to work **100% offline** with no external API calls.

---

## Design System — "Liquid Glass"

| Token | Value | Usage |
|:---|:---|:---|
| `--brand-1` | `#7c5cff` (violet) | Primary actions, active states |
| `--brand-2` | `#5b8cff` (blue) | Secondary accents |
| `--brand-3` | `#22d3ee` (cyan) | Highlights, dimension badges |
| `--brand-4` | `#f472b6` (pink) | Alerts, aurora accent |
| `--bg-0` | `#07070d` | Page background |
| `--bg-1` | `#0b0b16` | Card surfaces |
| `--glass-bg` | `rgba(255,255,255,0.04)` | Glassmorphism panels |
| `--glass-border` | `rgba(255,255,255,0.08)` | Subtle borders |
| Font | **Inter** | Google Fonts, modern geometric sans-serif |

**Effects:**
- `backdrop-filter: blur(20px) saturate(160%)` — glass panels
- 3 animated aurora blobs (22-30s animations) — ambient background
- Grain texture overlay — reduces color banding
- `hover-lift` — `translateY(-4px)` with brand glow on hover

---

## Dependency Graph

```
Frontend (React SPA)
├── react 18 + react-dom 18
├── typescript 5.6
├── vite 6 + @vitejs/plugin-react
├── zustand 5 (state)
├── @tanstack/react-query 5 (server state)
├── react-router-dom 6 (routing)
├── echarts 5 + echarts-for-react 3 (charts)
├── react-grid-layout 1 (dashboard grid)
├── react-dropzone 14 (file upload)
├── react-dnd 16 + react-dnd-html5-backend 16 (DnD)
├── axios 1 (HTTP)
└── tailwindcss 3 + postcss + autoprefixer (CSS)

Backend (FastAPI)
├── fastapi 0.115 + uvicorn 0.34
├── sqlalchemy 2.0 + alembic 1.14
├── asyncpg 0.30 + psycopg2-binary 2.9
├── pandas 2.2 + numpy 2.2
├── openpyxl 3.1 + xlrd 2.0
├── pydantic 2.10 + pydantic-settings 2.7
├── httpx 0.28 (LLM client)
├── python-jose 3.3 + passlib 1.7 (auth)
├── redis 5.2 + celery 5.4 (cache/async)
└── python-dotenv 1.0 + python-multipart 0.0.19

Infrastructure
├── PostgreSQL 16 (postgres:16-alpine)
├── Redis 7 (redis:7-alpine)
├── Python 3.12 (python:3.12-slim)
├── Node 20 (node:20-alpine)
└── Docker Compose
```

---

<p align="center">
  <a href="04-feature-list.md">← Feature List</a> · 
  <a href="06-ai-pipeline.md">AI Pipeline →</a>
</p>
