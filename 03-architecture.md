<h1 align="center">🏗️ Architecture</h1>

<p align="center">
  <em>A clean, layered architecture designed for extensibility and self-hosted deployment.</em>
</p>

---

## System Overview

```mermaid
graph TB
    subgraph Client ["🖥️ Browser"]
        SPA["React SPA<br/>TypeScript + Vite<br/>:3000"]
    end

    subgraph API ["⚡ API Layer"]
        FASTAPI["FastAPI<br/>Async Python 3.12<br/>:8000"]
    end

    subgraph Services ["🧩 Service Layer"]
        INGEST["Ingestion Service<br/>File parsing + profiling"]
        CLASSIFY["Classification Service<br/>3-layer AI pipeline"]
        QUERY["Query Engine<br/>pandas aggregation"]
        AUTH["Auth Service<br/>JWT + bcrypt"]
    end

    subgraph Data ["💾 Data Layer"]
        PG[("PostgreSQL 16<br/>:5432")]
        REDIS[("Redis 7<br/>:6379")]
        DISK[("File Storage<br/>./uploads")]
    end

    subgraph External ["🌐 External (Optional)"]
        LLM["OpenAI-compatible LLM<br/>gpt-4o-mini"]
    end

    SPA -->|"REST API<br/>JSON + JWT"| FASTAPI
    FASTAPI --> INGEST
    FASTAPI --> CLASSIFY
    FASTAPI --> QUERY
    FASTAPI --> AUTH

    INGEST --> DISK
    INGEST --> PG
    CLASSIFY -->|"Column metadata only<br/>(never raw data)"| LLM
    CLASSIFY -->|"Fallback: heuristics"| CLASSIFY
    QUERY --> PG
    AUTH --> PG
    AUTH -.->|"Rate limiting<br/>(planned)"| REDIS

    style Client fill:#1e293b,stroke:#475569,color:#f1f5f9
    style API fill:#4f46e5,stroke:#818cf8,color:#f1f5f9
    style Services fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style Data fill:#059669,stroke:#34d399,color:#f1f5f9
    style External fill:#b45309,stroke:#f59e0b,color:#f1f5f9
```

---

## Layer Details

### 🖥️ Frontend — React SPA

| Component | Technology | Purpose |
|:---|:---|:---|
| **Framework** | React 18 + TypeScript | Component-based UI |
| **Build Tool** | Vite 6 | Fast HMR, ESM-native bundler |
| **State Management** | Zustand 5 | Lightweight global store |
| **Server State** | TanStack React Query 5 | Caching, refetching, optimistic updates |
| **Routing** | React Router 6 | Client-side navigation |
| **Charts** | ECharts 5 via `echarts-for-react` | Bar, line, pie, scatter, area |
| **Dashboard Grid** | `react-grid-layout` | 12-column drag/resize canvas |
| **File Upload** | `react-dropzone` | Drag-drop with validation |
| **Drag & Drop** | `react-dnd` + HTML5 backend | Widget interaction |
| **HTTP Client** | Axios | JWT interceptor, error handling |
| **Styling** | Tailwind CSS 3 | Utility-first with custom design tokens |

---

### ⚡ API Layer — FastAPI

```
/api/v1/
├── /data
│   ├── POST   /upload              Upload CSV/Excel file
│   ├── GET    /datasets             List all datasets
│   ├── GET    /datasets/{id}        Get dataset + preview
│   └── DELETE /datasets/{id}        Delete dataset
│
├── /dashboards
│   ├── POST   /                     Create dashboard
│   ├── GET    /                     List dashboards
│   ├── GET    /{id}                 Get dashboard + charts
│   ├── PATCH  /{id}                 Update dashboard
│   ├── DELETE /{id}                 Delete dashboard
│   ├── POST   /{id}/charts          Add chart
│   ├── PUT    /{id}/charts/{cid}    Update chart
│   ├── DELETE /{id}/charts/{cid}    Delete chart
│   └── PUT    /{id}/layout          Save grid layout
│
└── /query
    └── POST   /                     Execute aggregation query
```

**Key Design Decisions:**
- Fully async (`asyncpg`, `httpx`, `async/await` throughout)
- CORS configured via environment variables
- JWT auth scaffolding ready but not enforced on routes (MVP)
- Lifespan context manager for startup/shutdown hooks

---

### 🧩 Service Layer

#### Ingestion Service (`services/ingestion.py`)

```mermaid
flowchart LR
    A["📄 Uploaded File"] --> B["Validate Extension<br/>.csv .xlsx .xls"]
    B --> C["Stream to Disk<br/>1 MB chunks"]
    C --> D["Parse with pandas<br/>CSV or Excel engine"]
    D --> E["Profile Columns<br/>dtype, nulls, cardinality,<br/>min/max/mean, samples"]
    E --> F["Store in PostgreSQL<br/>raw_data as JSON"]

    style A fill:#1e293b,stroke:#475569,color:#f1f5f9
    style C fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style D fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style E fill:#059669,stroke:#34d399,color:#f1f5f9
    style F fill:#059669,stroke:#34d399,color:#f1f5f9
```

#### Classification Service (`services/classifier.py`)

```mermaid
flowchart TD
    PROFILES["Column Profiles<br/>from Layer 1"] --> CHECK{"LLM Enabled<br/>+ API Key?"}
    CHECK -->|"Yes"| LLM["🧠 LLM Classification<br/>POST to OpenAI-compatible API<br/>temperature=0.1, max_tokens=1000"]
    CHECK -->|"No"| HEURISTIC["📐 Heuristic Fallback<br/>Regex + cardinality rules"]
    
    LLM --> PARSE["Parse JSON Response"]
    PARSE -->|"Success"| RESULT["ClassificationResult<br/>columns + suggested_views"]
    PARSE -->|"Error"| HEURISTIC
    HEURISTIC --> RESULT

    style PROFILES fill:#1e293b,stroke:#475569,color:#f1f5f9
    style LLM fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style HEURISTIC fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style RESULT fill:#059669,stroke:#34d399,color:#f1f5f9
```

#### Query Engine (`services/query_engine.py`)

```mermaid
flowchart LR
    REQ["QueryRequest"] --> LOAD["Load raw_data<br/>from PostgreSQL"]
    LOAD --> DF["Create pandas<br/>DataFrame"]
    DF --> FILTER["Apply Filters<br/>eq, neq, gt, lt,<br/>gte, lte, in, contains"]
    FILTER --> GROUP["Group By<br/>dimensions"]
    GROUP --> AGG["Aggregate<br/>sum, count, avg,<br/>min, max"]
    AGG --> SORT["Sort<br/>asc / desc"]
    SORT --> LIMIT["Limit<br/>default 1000"]
    LIMIT --> RES["QueryResult<br/>columns + rows"]

    style REQ fill:#1e293b,stroke:#475569,color:#f1f5f9
    style FILTER fill:#dc2626,stroke:#f87171,color:#f1f5f9
    style GROUP fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style AGG fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style SORT fill:#b45309,stroke:#f59e0b,color:#f1f5f9
    style RES fill:#059669,stroke:#34d399,color:#f1f5f9
```

---

### 💾 Data Layer

#### Database Schema (PostgreSQL)

```mermaid
erDiagram
    USERS {
        uuid id PK
        string email UK
        string hashed_password
        string name
        timestamp created_at
    }

    DATA_SOURCES {
        uuid id PK
        uuid user_id FK
        string name
        string source_type
        json config
        timestamp created_at
    }

    DATASETS {
        uuid id PK
        uuid source_id FK "nullable"
        string name
        json columns_meta
        int row_count
        json raw_data
        timestamp created_at
    }

    DASHBOARDS {
        uuid id PK
        uuid user_id FK
        string name
        json layout
        int is_public
        timestamp created_at
        timestamp updated_at
    }

    CHARTS {
        uuid id PK
        uuid dashboard_id FK
        uuid dataset_id FK
        string name
        string chart_type
        json config
        json grid_position
        timestamp created_at
    }

    USERS ||--o{ DATA_SOURCES : owns
    USERS ||--o{ DASHBOARDS : owns
    DATA_SOURCES ||--o{ DATASETS : produces
    DASHBOARDS ||--o{ CHARTS : contains
    DATASETS ||--o{ CHARTS : "data source"
```

**Key design notes:**
- All tables use **UUID primary keys** (`uuid.uuid4()`)
- `raw_data` stores the entire dataset as JSON (MVP — planned migration to columnar storage)
- `Dataset.source_id` is nullable for direct file uploads vs. database connectors
- `Chart.grid_position` stores `{x, y, w, h}` for `react-grid-layout`
- Dashboard → Charts uses **cascade delete** (delete dashboard = delete all charts)

---

### 🔒 Security Architecture

```mermaid
flowchart TD
    LOGIN["POST /auth/login<br/>email + password"] --> VERIFY["bcrypt verify<br/>passlib CryptContext"]
    VERIFY -->|"✅ Valid"| MINT["Mint JWT<br/>HS256, 24h expiry<br/>claims: sub, iat, exp, type"]
    VERIFY -->|"❌ Invalid"| REJECT["401 Unauthorized"]
    MINT --> CLIENT["Client stores token<br/>localStorage"]
    CLIENT --> REQUEST["API Request<br/>Authorization: Bearer token"]
    REQUEST --> DECODE["decode_access_token()<br/>Verify signature + expiry"]
    DECODE -->|"✅ Valid"| LOAD_USER["Load user from DB<br/>by sub claim"]
    DECODE -->|"❌ Invalid"| REJECT

    style LOGIN fill:#1e293b,stroke:#475569,color:#f1f5f9
    style VERIFY fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style MINT fill:#059669,stroke:#34d399,color:#f1f5f9
    style REJECT fill:#dc2626,stroke:#f87171,color:#f1f5f9
    style DECODE fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
```

**Production safety guards:**
- Rejects `SECRET_KEY` shorter than 32 characters in production
- Rejects wildcard `*` CORS origins in production
- Rate limiting config: 10 attempts per 5-minute window (enforcement planned)
- Passwords: bcrypt with salt, constant-time verification, fail-closed on malformed hash

> [!IMPORTANT]
> **Privacy guarantee:** The LLM API call sends **only column metadata** (column names + statistical profiles). **Row-level data never leaves your server.**

---

## Docker Deployment Architecture

```mermaid
graph TB
    subgraph Docker ["🐳 Docker Compose"]
        FE["frontend<br/>Node 20 Alpine<br/>:3000"]
        BE["backend<br/>Python 3.12 Slim<br/>:8000"]
        DB[("db<br/>PostgreSQL 16<br/>:5432")]
        RD[("redis<br/>Redis 7 Alpine<br/>:6379")]
    end

    FE -->|"REST API"| BE
    BE -->|"asyncpg"| DB
    BE -.->|"planned"| RD

    VOL_PG[("📦 pgdata<br/>Named Volume")]
    VOL_UP[("📦 uploads<br/>Named Volume")]
    VOL_SRC[("📂 ../backend<br/>Bind Mount")]

    DB --- VOL_PG
    BE --- VOL_UP
    BE --- VOL_SRC

    style Docker fill:#1e293b,stroke:#475569,color:#f1f5f9
    style FE fill:#059669,stroke:#34d399,color:#f1f5f9
    style BE fill:#4f46e5,stroke:#818cf8,color:#f1f5f9
    style DB fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style RD fill:#dc2626,stroke:#f87171,color:#f1f5f9
```

| Service | Image | Port | Volume | Depends On |
|:---|:---|:---:|:---|:---|
| `frontend` | `node:20-alpine` | 3000 | — | backend |
| `backend` | `python:3.12-slim` | 8000 | `uploads` + bind mount | db, redis |
| `db` | `postgres:16-alpine` | 5432 | `pgdata` (persistent) | — |
| `redis` | `redis:7-alpine` | 6379 | — | — |

---

## Data Flow — Complete Pipeline

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant F as 🖥️ Frontend
    participant A as ⚡ FastAPI
    participant I as 📥 Ingestion
    participant C as 🧠 Classifier
    participant Q as 📊 Query Engine
    participant DB as 💾 PostgreSQL
    participant LLM as 🤖 LLM (optional)

    Note over U,LLM: Phase 1 — Upload & Classify
    U->>F: Drop CSV file
    F->>A: POST /api/v1/data/upload
    A->>I: save_upload(file)
    I->>I: Stream to disk (1MB chunks)
    I-->>A: file_path
    A->>I: parse_file(path)
    I->>I: pandas read_csv / read_excel
    I-->>A: DataFrame
    A->>I: profile_columns(df)
    I-->>A: Column profiles
    A->>C: classify_columns(profiles)
    alt LLM enabled
        C->>LLM: POST /chat/completions (metadata only)
        LLM-->>C: JSON classification
    else Fallback
        C->>C: Heuristic rules
    end
    C-->>A: ClassificationResult
    A->>DB: INSERT Dataset (raw_data + meta)
    A-->>F: 200 OK + classification
    F-->>U: Column pills + chart suggestions

    Note over U,LLM: Phase 2 — Dashboard
    U->>F: Create dashboard + add chart
    F->>A: POST /dashboards + POST /charts
    A->>DB: INSERT Dashboard + Chart
    F->>A: POST /api/v1/query
    A->>Q: query_dataset(raw_data, params)
    Q->>Q: filter → group → aggregate → sort → limit
    Q-->>A: QueryResult
    A-->>F: Aggregated data
    F-->>U: Rendered ECharts widget

    Note over U,LLM: Phase 3 — Interact
    U->>F: Drag/resize widget
    F->>A: PUT /dashboards/{id}/layout (debounced)
    A->>DB: UPDATE layout JSON
    A-->>F: 200 OK
```

---

## Technology Decision Rationale

| Decision | Why |
|:---|:---|
| **FastAPI over Django/Flask** | Async-first, automatic OpenAPI docs, Pydantic validation, modern Python |
| **PostgreSQL over SQLite** | JSON columns, UUID support, production-grade, concurrent access |
| **pandas for query engine** | Rapid MVP development; planned migration to SQL views for scale |
| **Zustand over Redux** | Minimal boilerplate, no action types/reducers, works with React 18 |
| **ECharts over D3** | Declarative config, built-in chart types, responsive, smaller learning curve |
| **react-grid-layout** | Battle-tested, 12-column grid, snap-to-grid, serializable layout state |
| **LLM as optional layer** | System works 100% offline; LLM adds intelligence without creating dependency |
| **JSON storage for raw data** | MVP trade-off for speed; enables immediate querying without ETL |
| **Docker Compose** | One-command deployment, consistent environments, easy horizontal scaling later |

---

<p align="center">
  <a href="02-user-flow.md">← User Flow</a> · 
  <a href="04-feature-list.md">Feature List →</a>
</p>
