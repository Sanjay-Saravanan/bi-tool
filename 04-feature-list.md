<h1 align="center">✨ Feature List</h1>

<p align="center">
  <em>Everything BI Studio can do today — and what's coming next.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Phase_1-Complete-059669?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Phase_2-In_Progress-f59e0b?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Phase_3-Planned-6366f1?style=for-the-badge" />
</p>

---

## ✅ Shipped — Phase 1 (MVP)

### 📁 Data Upload

| Feature | Details |
|:---|:---|
| **Drag-drop file upload** | Drop zone accepts `.csv`, `.xlsx`, `.xls` — powered by `react-dropzone` |
| **2 GB file support** | Streamed to disk in 1 MB chunks — never loads full file into memory |
| **Multi-format parsing** | pandas handles CSV, modern Excel (openpyxl), and legacy Excel (xlrd) |
| **Upload progress** | Spinner with "Analyzing your data…" state feedback |
| **Instant preview** | Shows first 20 rows immediately after classification |

---

### 🧠 AI Column Profiling — 3-Layer Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Layer 1 — Heuristics         No AI. Pure statistics.           │
│  ├── Data type detection      int, float, string, datetime      │
│  ├── Null % calculation       Flags columns with missing data   │
│  ├── Cardinality analysis     Unique count + unique ratio       │
│  ├── Statistical profile      min, max, mean (numeric cols)     │
│  └── Sample values            First 5 non-null values           │
│                                                                 │
│  Layer 2 — LLM Classification   Semantic understanding.         │
│  ├── Dimension vs Measure     "Is this a label or a number?"    │
│  ├── Semantic role             time, currency, geography,       │
│  │                             percentage, quantity, id,         │
│  │                             category, text, rating, boolean   │
│  ├── Default aggregation      sum, avg, count, min, max         │
│  └── Confidence score         0.0 – 1.0 per column             │
│                                                                 │
│  Layer 3 — Chart Suggestions    Actionable recommendations.     │
│  ├── Chart type                bar, line, pie, scatter, area    │
│  ├── Axis mapping              X column, Y column, group-by    │
│  └── Plain-English rationale   "Revenue by month → line chart"  │
│                                                                 │
│  🔄 No-LLM Fallback           Rule-based detection always      │
│  ├── Date patterns             Regex on column names            │
│  ├── Currency/percentage       Keyword matching                 │
│  ├── ID detection              High cardinality + int dtype     │
│  └── Category detection        Low cardinality + string dtype   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

> [!TIP]
> **The LLM is optional.** Set `LLM_ENABLED=False` (the default) and BI Studio falls back to heuristic classification with `confidence=0.7`. Everything still works.

---

### 📊 Dashboard Builder

| Feature | Details |
|:---|:---|
| **12-column grid canvas** | `react-grid-layout` with responsive breakpoints (lg/md/sm/xs/xxs) |
| **Drag to reposition** | Grab the chart header handle to move widgets |
| **Resize from corners** | Drag widget edges to resize — snaps to grid |
| **Layout autosave** | Every drag/resize auto-saves via debounced PUT call |
| **Add chart modal** | Select dataset → chart type → X/Y columns → aggregation |
| **Delete chart** | Single-click removal with confirmation dialog |
| **Rename dashboard** | Inline edit via prompt dialog |
| **Responsive breakpoints** | 12 cols (desktop) → 8 cols (tablet) → 4 cols (phone) → 2 cols (tiny) |

---

### 📈 Chart Types

<table>
<tr>
<td width="150" align="center">

**📊 Bar**

</td>
<td width="150" align="center">

**📈 Line**

</td>
<td width="150" align="center">

**🥧 Pie**

</td>
</tr>
<tr>
<td align="center"><em>Category comparison</em><br/>Rounded corners, vertical gradient fill</td>
<td align="center"><em>Trend over time</em><br/>Smooth curve, area fill, glow shadow</td>
<td align="center"><em>Part-to-whole</em><br/>Donut style (42-72% radius), scrollable legend</td>
</tr>
<tr>
<td width="150" align="center">

**🔵 Scatter**

</td>
<td width="150" align="center">

**📐 Area**

</td>
<td width="150" align="center">

**📋 Table**

</td>
</tr>
<tr>
<td align="center"><em>Correlation</em><br/>Circle symbols, gradient fill, shadow glow</td>
<td align="center"><em>Volume/timeline</em><br/>Line with gradient area style</td>
<td align="center"><em>Raw data grid</em><br/>HTML table, scrollable, glass-themed</td>
</tr>
</table>

**All charts feature:**
- 8-color curated palette (`#7c5cff`, `#22d3ee`, `#f472b6`, `#5b8cff`, `#34d399`, `#fbbf24`, `#fb7185`, `#a78bfa`)
- Multi-series support via group-by (one series per group value)
- Glass-themed tooltips with backdrop blur
- Auto-rotating X-axis labels when > 8 categories
- Responsive re-rendering on container resize

---

### ⚙️ Query Engine

| Capability | Operators |
|:---|:---|
| **Aggregation** | `SUM`, `COUNT`, `AVG`, `MIN`, `MAX` |
| **Group By** | Any dimension column(s) |
| **Filter** | `eq`, `neq`, `gt`, `lt`, `gte`, `lte`, `in`, `contains` |
| **Sort** | `asc` / `desc` on any column |
| **Limit** | Default 1000, configurable |
| **Full dataset** | Aggregates entire dataset when no dimensions specified |

---

### 🎨 UI/UX — "Liquid Glass" Design System

| Feature | Details |
|:---|:---|
| **Dark mode** | Apple visionOS-inspired dark UI with glassmorphism |
| **Aurora background** | 3 animated gradient blobs (violet, cyan, pink) with grain texture |
| **Collapsible sidebar** | Desktop: 68px collapsed ↔ 240px expanded. Mobile: off-canvas drawer |
| **Global search** | Header search bar → filters datasets + dashboards by name |
| **Toast notifications** | Animated slide-in, auto-dismiss 4s, stacked |
| **Welcome modal** | 4-slide carousel for first-time users |
| **Spotlight tour** | 6-step walkthrough targeting UI elements with highlight ring |
| **Tutorial checklist** | Live progress tracker (upload → dashboard → chart) |
| **In-app manual** | 9-section documentation with table of contents |
| **Profile menu** | Avatar dropdown with navigation + logout |
| **Responsive** | Desktop → tablet → phone breakpoints |
| **Inter font** | Modern typography via Google Fonts |

---

### 🏗️ Infrastructure

| Feature | Details |
|:---|:---|
| **Docker Compose** | One command: `docker compose up -d` (4 containers) |
| **FastAPI async** | Non-blocking I/O with asyncpg, httpx, async/await |
| **SQLAlchemy ORM** | Database-agnostic models with UUID primary keys |
| **JWT auth scaffold** | bcrypt passwords, HS256 tokens, 24h expiry — ready for enforcement |
| **Production guards** | Rejects weak secrets and wildcard CORS in production mode |
| **Environment config** | All settings via `.env` file with Pydantic validation |

---

## 🚧 Coming Next — Phase 2

### 🔌 Data Connectors

- [ ] **PostgreSQL connector** — Connect to existing databases, schedule refreshes
- [ ] **MySQL connector** — Same for MySQL/MariaDB
- [ ] **REST API connector** — Pull data from any JSON endpoint
- [ ] **Google Sheets** — Live sync

### 🎛️ Filters & Interactivity

- [ ] **Date range picker** — Filter dashboards by time period
- [ ] **Multi-select dropdowns** — Filter by category, region, status
- [ ] **Cross-chart filtering** — Click a bar → all other charts filter to that segment
- [ ] **Drill-down** — Click aggregate → see underlying detail rows

### 📤 Export & Sharing

- [ ] **PDF export** — Download dashboard as formatted PDF
- [ ] **PNG export** — Individual chart as image
- [ ] **CSV export** — Download query results
- [ ] **Shareable links** — Read-only dashboard URLs

### 🔐 Access Control

- [ ] **RBAC** — Viewer / Editor / Admin roles
- [ ] **Row-level security** — Limit visible rows by role
- [ ] **SSO** — OAuth2 / SAML for enterprise login
- [ ] **Audit log** — Who viewed/edited/deleted what, when

---

## 🔮 Future — Phase 3

- [ ] Natural language query ("show me revenue by region for Q2")
- [ ] AI-generated dashboard summaries (weekly digest)
- [ ] Scheduled email reports
- [ ] Redis query caching
- [ ] Real-time data connectors (WebSockets)
- [ ] Custom visualization plugins
- [ ] Version history + rollback for dashboards
- [ ] AI anomaly detection
- [ ] Multi-tenancy

---

## 📊 Priority Matrix

| Feature | Impact | Effort | Priority |
|:---|:---:|:---:|:---:|
| PostgreSQL connector | 🔥 High | Medium | **P0** |
| Date range filters | 🔥 High | Low | **P0** |
| Cross-chart filtering | 🔥 High | Medium | **P1** |
| PDF export | Medium | Low | **P1** |
| RBAC | 🔥 High | High | **P1** |
| Drill-down | Medium | Medium | **P2** |
| SSO | Medium | High | **P2** |
| NL query | 🔥 High | High | **P2** |
| Dashboard templates | Low | Low | **P3** |

---

<p align="center">
  <a href="03-architecture.md">← Architecture</a> · 
  <a href="05-tech-stack.md">Tech Stack →</a>
</p>
