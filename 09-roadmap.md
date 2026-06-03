<h1 align="center">🗺️ Roadmap</h1>

<p align="center">
  <em>Where BI Studio is going — and when.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Phase_1-✅_Complete-059669?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Phase_2-🚧_Q3_2026-f59e0b?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Phase_3-📋_Q4_2026-6366f1?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Phase_4-🔮_2027+-1e293b?style=for-the-badge" />
</p>

---

## Timeline Overview

```mermaid
gantt
    title BI Studio Development Roadmap
    dateFormat YYYY-MM
    axisFormat %b %Y

    section Phase 1 — MVP ✅
    File upload (CSV/Excel)           :done, p1a, 2026-01, 2026-03
    3-layer AI classification         :done, p1b, 2026-02, 2026-04
    Dashboard builder                 :done, p1c, 2026-03, 2026-05
    Query engine                      :done, p1d, 2026-04, 2026-05
    Enterprise UI                     :done, p1e, 2026-04, 2026-06

    section Phase 2 — Production 🚧
    Database connectors               :active, p2a, 2026-07, 2026-09
    Filters & interactivity           :p2b, 2026-07, 2026-08
    Export (PDF/PNG/CSV)              :p2c, 2026-08, 2026-09
    RBAC                              :p2d, 2026-08, 2026-10
    Redis caching                     :p2e, 2026-09, 2026-10

    section Phase 3 — Intelligence 📋
    Natural language query            :p3a, 2026-10, 2026-12
    AI dashboard summaries            :p3b, 2026-10, 2026-11
    Scheduled reports                 :p3c, 2026-11, 2026-12
    SSO / OAuth2                      :p3d, 2026-11, 2027-01

    section Phase 4 — Platform 🔮
    Anomaly detection                 :p4a, 2027-01, 2027-03
    Multi-tenancy                     :p4b, 2027-02, 2027-04
    Custom viz plugins                :p4c, 2027-03, 2027-05
    Workflow automation               :p4d, 2027-04, 2027-06
```

---

## Phase 1 — MVP ✅ _Complete_

> **Status:** Shipped. 24 source files, fully functional.

```
✅ Drag-drop file upload (CSV, Excel, up to 2 GB)
✅ 3-layer AI classification pipeline (heuristics → LLM → suggestions)
✅ 6 chart types (bar, line, pie, scatter, area, table)
✅ Drag-drop dashboard builder (12-column responsive grid)
✅ Aggregation engine (group-by, filter, sort, limit)
✅ "Liquid Glass" dark UI (visionOS-inspired, glassmorphism, aurora)
✅ Docker Compose one-command deployment
✅ Global search across datasets and dashboards
✅ Collapsible sidebar navigation
✅ Layout autosave (debounced)
✅ Welcome modal + spotlight tour + tutorial checklist
✅ In-app user manual (9 sections)
✅ JWT auth scaffolding (bcrypt + HS256)
✅ Production safety guards (key validation, CORS enforcement)
```

---

## Phase 2 — Production 🚧 _Q3 2026 · 8-12 weeks_

### Must-Have (P0)

| Feature | Why | Effort |
|:---|:---|:---:|
| **PostgreSQL connector** | #1 user request — connect to existing databases | Medium |
| **MySQL connector** | Same as above for MySQL/MariaDB | Medium |
| **Date range filters** | Dashboards need time filtering to be useful | Low |
| **Multi-select dropdown filters** | Filter by category, region, status | Low |
| **CSV export** | Download query results as spreadsheet | Low |
| **PDF export** | Download formatted dashboard as PDF | Low |

### Should-Have (P1)

| Feature | Why | Effort |
|:---|:---|:---:|
| **Cross-chart filtering** | Click a bar → other charts filter to that segment | Medium |
| **Chart drill-down** | Click aggregate → see detail rows | Medium |
| **Role-based access control** | Viewer / Editor / Admin roles | High |
| **Redis query caching** | Instant dashboard loads for repeated queries | Medium |

### Nice-to-Have (P2)

| Feature | Why | Effort |
|:---|:---|:---:|
| **REST API connector** | Pull data from any JSON endpoint | Medium |
| **Google Sheets sync** | Live data from shared spreadsheets | Medium |
| **PNG export** | Individual chart as downloadable image | Low |
| **Shareable links** | Read-only dashboard URLs for stakeholders | Low |
| **Dashboard templates** | Pre-built layouts (Sales, Finance, Ops) | Low |

---

## Phase 3 — Intelligence 📋 _Q4 2026_

> AI goes from classification to conversation.

| Feature | Description |
|:---|:---|
| 🗣️ **Natural language query** | "Show me revenue by region for Q2" → auto-generates chart |
| 📝 **AI dashboard summaries** | Weekly digest: "Revenue up 12%, APAC region leading growth" |
| 📧 **Scheduled email reports** | Auto-send dashboard snapshots daily/weekly |
| 🔑 **SSO / OAuth2** | Enterprise login (Google, Microsoft, SAML) |
| 🔒 **Row-level security** | Limit visible data by user role |
| 🌙 **Dark/light theme toggle** | Full theme system with user preference |
| 📱 **Mobile-responsive view** | Read-only dashboard viewing on tablets/phones |
| 🪟 **Dashboard embedding** | iframe embed code for internal tools |
| ⌨️ **Keyboard shortcuts** | Power-user navigation + Ctrl+K command palette |

---

## Phase 4 — Platform 🔮 _2027+_

> From tool to platform.

| Feature | Description |
|:---|:---|
| 🚨 **AI anomaly detection** | "Revenue dropped 40% in region X — flagging for review" |
| 💡 **Automated insight generation** | AI explains _why_ metrics changed, not just _what_ changed |
| 🏢 **Multi-tenancy** | One instance, multiple teams, isolated data |
| 🔔 **Workflow automation** | Metric alert → Slack/Teams notification → action |
| 🧬 **Data lineage** | Which chart uses which column from which source |
| 📜 **Version history** | Git-like diff and rollback for dashboard configurations |
| 🧩 **Custom visualization plugins** | Bring your own D3/ECharts extension |
| 🌊 **Real-time connectors** | WebSocket data streams for live dashboards |
| 🤖 **NL dashboard creation** | "Make me a sales dashboard from this file" → full dashboard |

---

## How Priorities Are Decided

```mermaid
graph TD
    INPUT["Feature Request"] --> IMPACT{"User Impact?"}
    IMPACT -->|"🔥 High"| EFFORT{"Dev Effort?"}
    IMPACT -->|"Medium"| BACKLOG["P2 Backlog"]
    IMPACT -->|"Low"| LATER["P3 — Later"]
    
    EFFORT -->|"Low/Medium"| P0["⚡ P0 — Ship Now"]
    EFFORT -->|"High"| P1["🔧 P1 — Next Sprint"]

    style INPUT fill:#1e293b,stroke:#475569,color:#f1f5f9
    style P0 fill:#059669,stroke:#34d399,color:#f1f5f9
    style P1 fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style BACKLOG fill:#b45309,stroke:#f59e0b,color:#f1f5f9
    style LATER fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
```

---

## How to Influence the Roadmap

This roadmap is a living document. Priorities shift based on real usage.

| If You Need... | Action |
|:---|:---|
| A feature listed above | ⬆️ Open an issue to bump priority |
| A feature not listed | 📝 File a feature request |
| Something is broken | 🐛 File a bug report |
| You want to contribute | 🤝 Check "good first issue" labels |

---

<p align="center">
  <a href="08-comparison.md">← Comparison</a> · 
  <a href="01-elevator-pitch.md">Back to Start →</a>
</p>
