<h1 align="center">🔄 User Flow</h1>

<p align="center">
  <em>From raw spreadsheet to interactive dashboard in four steps.</em>
</p>

---

## End-to-End Journey

```mermaid
graph TD
    START(["🚀 User opens BI Studio"]) --> AUTH{"Authenticated?"}
    AUTH -->|No| LOGIN["🔐 Login Page<br/>Email + Password → JWT"]
    AUTH -->|Yes| HOME["🏠 Home Screen<br/>Quick-action cards"]
    LOGIN --> HOME

    HOME --> UPLOAD["📁 Upload Page<br/>Drag-drop CSV/Excel"]
    HOME --> DATA["📂 My Data<br/>Browse datasets"]
    HOME --> DASH_LIST["📊 Dashboards<br/>Browse existing"]

    UPLOAD --> VALIDATE{"File valid?"}
    VALIDATE -->|"❌ Wrong type/size"| ERROR["⚠️ Error Toast<br/>Try again"]
    VALIDATE -->|"✅ Valid"| INGEST["⚙️ Processing<br/>Parsing + AI Pipeline"]
    ERROR --> UPLOAD

    INGEST --> LAYER1["🔬 Layer 1: Heuristics<br/>dtype, nulls, cardinality"]
    LAYER1 --> LAYER2["🧠 Layer 2: LLM Classification<br/>dimension/measure, semantic role"]
    LAYER2 --> LAYER3["📊 Layer 3: Chart Suggestions<br/>Best chart + rationale"]
    LAYER3 --> RESULTS["✨ Classification Results<br/>Column pills + suggestions"]

    RESULTS --> DATA
    DATA --> PREVIEW["👀 Data Preview<br/>First 100 rows + profiles"]
    PREVIEW --> CREATE_DASH["➕ Create Dashboard"]

    DASH_LIST --> CREATE_DASH
    DASH_LIST --> OPEN_DASH["📋 Open Existing"]

    CREATE_DASH --> BUILDER["🎨 Dashboard Builder<br/>12-column grid canvas"]
    OPEN_DASH --> BUILDER

    BUILDER --> ADD_WIDGET["➕ Add Chart Widget"]
    ADD_WIDGET --> SELECT_DS["1️⃣ Select Dataset"]
    SELECT_DS --> SELECT_CHART["2️⃣ Pick Chart Type"]
    SELECT_CHART --> SELECT_COLS["3️⃣ Choose X/Y Columns"]
    SELECT_COLS --> CONFIG_AGG["4️⃣ Set Aggregation"]
    CONFIG_AGG --> RENDER["📊 Chart Rendered<br/>on Canvas"]

    RENDER --> DRAG["↕️ Drag to Reposition"]
    RENDER --> RESIZE["↔️ Resize Widget"]
    RENDER --> DELETE_W["🗑️ Delete Widget"]
    RENDER --> ADD_WIDGET

    DRAG --> AUTOSAVE["💾 Layout Autosaved"]
    RESIZE --> AUTOSAVE

    style START fill:#059669,stroke:#34d399,color:#f1f5f9
    style AUTH fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style INGEST fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style LAYER1 fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style LAYER2 fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style LAYER3 fill:#059669,stroke:#34d399,color:#f1f5f9
    style BUILDER fill:#b45309,stroke:#f59e0b,color:#f1f5f9
    style RENDER fill:#059669,stroke:#34d399,color:#f1f5f9
    style AUTOSAVE fill:#059669,stroke:#34d399,color:#f1f5f9
    style ERROR fill:#dc2626,stroke:#f87171,color:#f1f5f9
```

---

## Step-by-Step Breakdown

### Step 1 — Upload

```
  User                    Frontend                    Backend
  ─────                   ────────                    ───────
    │                         │                          │
    │  Drags CSV/Excel file   │                          │
    │────────────────────────▶│                          │
    │                         │  POST /api/v1/data/upload│
    │                         │─────────────────────────▶│
    │                         │                          │── Validate extension
    │                         │                          │── Stream to disk (1MB chunks)
    │                         │                          │── Parse with pandas
    │                         │                          │── Profile columns (Layer 1)
    │                         │                          │── Classify columns (Layer 2)
    │                         │                          │── Suggest charts (Layer 3)
    │                         │                          │── Save to PostgreSQL
    │                         │  200 OK + classification │
    │                         │◀─────────────────────────│
    │  Shows column pills     │                          │
    │  + chart suggestions    │                          │
    │◀────────────────────────│                          │
```

> [!TIP]
> Files are streamed in **1 MB chunks** — even a 2 GB file won't exhaust server memory.

---

### Step 2 — Explore Data

```
  User                    Frontend                    Backend
  ─────                   ────────                    ───────
    │                         │                          │
    │  Clicks "My Data"       │                          │
    │────────────────────────▶│                          │
    │                         │  GET /api/v1/data/datasets│
    │                         │─────────────────────────▶│
    │                         │  Dataset list            │
    │                         │◀─────────────────────────│
    │  Sees dataset cards     │                          │
    │◀────────────────────────│                          │
    │                         │                          │
    │  Clicks a dataset       │                          │
    │────────────────────────▶│                          │
    │                         │  GET /api/v1/data/{id}   │
    │                         │─────────────────────────▶│
    │                         │  Dataset + 100 rows      │
    │                         │◀─────────────────────────│
    │  Preview table +        │                          │
    │  column profiles +      │                          │
    │  chart suggestions      │                          │
    │◀────────────────────────│                          │
```

---

### Step 3 — Build Dashboard

```
  User                    Frontend                    Backend
  ─────                   ────────                    ───────
    │                         │                          │
    │  Click "+ New Dashboard"│                          │
    │────────────────────────▶│                          │
    │                         │  POST /api/v1/dashboards │
    │                         │─────────────────────────▶│
    │                         │  Dashboard created       │
    │                         │◀─────────────────────────│
    │  Empty canvas opens     │                          │
    │◀────────────────────────│                          │
    │                         │                          │
    │  Click "+ Add Chart"    │                          │
    │────────────────────────▶│                          │
    │  Modal: select dataset, │                          │
    │  chart type, X/Y cols,  │                          │
    │  aggregation            │                          │
    │────────────────────────▶│                          │
    │                         │  POST /dashboards/{id}/charts
    │                         │─────────────────────────▶│
    │                         │  Chart created           │
    │                         │◀─────────────────────────│
    │                         │  POST /api/v1/query      │
    │                         │─────────────────────────▶│
    │                         │  Aggregated data         │
    │                         │◀─────────────────────────│
    │  Chart rendered on grid │                          │
    │◀────────────────────────│                          │
```

---

### Step 4 — Arrange & Save

```
  User                    Frontend                    Backend
  ─────                   ────────                    ───────
    │                         │                          │
    │  Drags widget to new    │                          │
    │  position on grid       │                          │
    │────────────────────────▶│                          │
    │                         │  (debounced)             │
    │                         │  PUT /dashboards/{id}/layout
    │                         │─────────────────────────▶│
    │                         │  Layout saved            │
    │                         │◀─────────────────────────│
    │                         │                          │
    │  Resizes widget corner  │                          │
    │────────────────────────▶│                          │
    │                         │  PUT /dashboards/{id}/layout
    │                         │─────────────────────────▶│
    │                         │  Layout saved            │
    │                         │◀─────────────────────────│
    │  ✅ All changes auto-saved                         │
    │◀────────────────────────│                          │
```

> [!NOTE]
> Layout saves are **debounced** — rapid drag operations batch into a single API call.

---

## Navigation Map

```mermaid
graph LR
    subgraph Sidebar
        HOME["🏠 Home"]
        UPLOAD["📁 Upload"]
        DATA["📂 My Data"]
        DASH["📊 Dashboards"]
        SETTINGS["⚙️ Settings"]
        MANUAL["📖 Manual"]
        TUTORIAL["🎓 Tutorial"]
        ACCOUNT["👤 Account"]
    end

    subgraph "Header Bar"
        SEARCH["🔍 Global Search"]
        NOTIF["🔔 Notifications"]
        PROFILE["👤 Profile Menu"]
    end

    HOME --> UPLOAD
    HOME --> DATA
    HOME --> DASH
    SEARCH -.->|"Finds datasets<br/>& dashboards"| DATA
    SEARCH -.->|"Finds datasets<br/>& dashboards"| DASH

    style HOME fill:#4f46e5,stroke:#818cf8,color:#f1f5f9
    style UPLOAD fill:#059669,stroke:#34d399,color:#f1f5f9
    style DATA fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style DASH fill:#b45309,stroke:#f59e0b,color:#f1f5f9
```

---

## Key Interaction Patterns

| Pattern | Implementation | Details |
|:---|:---|:---|
| **Drag & Drop Upload** | `react-dropzone` | Drop zone accepts `.csv`, `.xlsx`, `.xls` |
| **Drag & Drop Canvas** | `react-grid-layout` | 12-column grid, snap-to-grid, collision detection |
| **Toast Notifications** | Custom Zustand store | Animated slide-in, auto-dismiss 4s, stacked |
| **Global Search** | Header search bar | Filters datasets + dashboards by name |
| **Collapsible Sidebar** | CSS transition | Full labels ↔ icon-only mode (64px) |
| **Autosave** | Debounced PUT | Layout changes saved automatically |
| **Welcome Modal** | First-visit detection | Feature highlights for new users |
| **Interactive Tour** | `TourOverlay` component | Spotlight + tooltip walkthrough |

---

<p align="center">
  <a href="01-elevator-pitch.md">← Elevator Pitch</a> · 
  <a href="03-architecture.md">Architecture →</a>
</p>
