<h1 align="center">🧠 AI Pipeline Explainer</h1>

<p align="center">
  <em>How BI Studio turns raw columns into intelligent chart recommendations — step by step.</em>
</p>

---

## The Big Picture

When you upload a CSV or Excel file, BI Studio runs a **3-layer AI pipeline** that transforms raw data into actionable intelligence. No manual configuration required.

```mermaid
graph LR
    FILE["📄 Raw File<br/>CSV / Excel"] --> L1["🔬 Layer 1<br/>HEURISTICS<br/>~instant"]
    L1 --> L2["🧠 Layer 2<br/>LLM CLASSIFICATION<br/>~1-3 seconds"]
    L2 --> L3["📊 Layer 3<br/>CHART SUGGESTIONS<br/>~instant"]
    L3 --> OUT["✨ Ready<br/>Classified columns +<br/>recommended charts"]

    style FILE fill:#1e293b,stroke:#475569,color:#f1f5f9
    style L1 fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style L2 fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style L3 fill:#059669,stroke:#34d399,color:#f1f5f9
    style OUT fill:#b45309,stroke:#f59e0b,color:#f1f5f9
```

---

## Layer 1 — Heuristic Profiling

> **No AI involved.** Pure statistical analysis of raw data.

**What happens:** For every column in your dataset, the system computes:

| Metric | How | Example |
|:---|:---|:---|
| **Data type** | `dtype` inspection + `pd.to_datetime()` probe | `order_date` → `datetime` |
| **Null count & %** | `series.isnull().sum()` | 3 nulls out of 500 → `0.6%` |
| **Unique count** | `series.nunique()` | 12 unique values |
| **Unique ratio** | `unique / total` | `12/500 = 2.4%` (low → likely dimension) |
| **Min / Max / Mean** | Numeric columns only | revenue: min=100, max=50000, mean=12340 |
| **Sample values** | First 5 non-null values | `["New York", "London", "Tokyo", "Paris", "Berlin"]` |

**Output:** An array of `ColumnProfile` objects — one per column.

```json
{
  "name": "revenue",
  "dtype": "float64",
  "unique_count": 487,
  "total_count": 500,
  "null_count": 0,
  "null_pct": 0.0,
  "unique_pct": 97.4,
  "min": 100.5,
  "max": 49875.0,
  "mean": 12340.67,
  "sample_values": [4500.0, 12000.0, 875.5, 33400.0, 7650.0]
}
```

> [!NOTE]
> Layer 1 runs in **milliseconds** regardless of file size. It's the foundation for everything that follows.

---

## Layer 2 — Semantic Classification

> **The brain.** Understands what each column _means_, not just what it contains.

### Path A: LLM Classification (when `LLM_ENABLED=True`)

The system sends column **metadata only** to an OpenAI-compatible LLM:

```
╔══════════════════════════════════════════════════════════╗
║  WHAT GETS SENT TO THE LLM (metadata only)             ║
║                                                         ║
║  Column: "revenue"                                      ║
║  Type: float64                                          ║
║  Unique: 487/500 (97.4%)                                ║
║  Nulls: 0%                                              ║
║  Range: 100.5 – 49,875.0                                ║
║  Mean: 12,340.67                                        ║
║                                                         ║
║  WHAT NEVER GETS SENT                                   ║
║                                                         ║
║  ✗ Row-level data                                       ║
║  ✗ Individual cell values                               ║
║  ✗ Personal or sensitive information                    ║
║  ✗ The actual file                                      ║
╚══════════════════════════════════════════════════════════╝
```

**LLM prompt asks for:**

| Field | Values | Example |
|:---|:---|:---|
| **Classification** | `dimension` or `measure` | `measure` |
| **Semantic role** | `time`, `geography`, `currency`, `percentage`, `quantity`, `identifier`, `category`, `text`, `rating`, `url`, `boolean`, `unknown` | `currency` |
| **Default aggregation** | `sum`, `avg`, `count`, `min`, `max`, `none` | `sum` |
| **Confidence** | 0.0 – 1.0 | `0.95` |

**LLM parameters:**
- Model: `gpt-4o-mini` (configurable)
- Temperature: `0.1` (near-deterministic)
- Max tokens: `1000`
- Response format: JSON

### Path B: Heuristic Fallback (when `LLM_ENABLED=False` or LLM fails)

```mermaid
flowchart TD
    COL["Column Profile"] --> NAME{"Column name<br/>contains..."}
    
    NAME -->|"date, time, year,<br/>month, day, timestamp, dt"| TIME["🕐 dimension / time"]
    NAME -->|"country, city, region,<br/>state, location, area, zone"| GEO["🌍 dimension / geography"]
    NAME -->|"id, code + high cardinality"| ID["🔑 dimension / identifier"]
    NAME -->|"None of above"| DTYPE{"Data type?"}
    
    DTYPE -->|"Numeric"| NUMERIC_CHECK{"Name contains..."}
    NUMERIC_CHECK -->|"price, cost, amount,<br/>revenue, salary, fee"| CURRENCY["💰 measure / currency"]
    NUMERIC_CHECK -->|"%, rate, ratio,<br/>percentage"| PCT["📊 measure / percentage"]
    NUMERIC_CHECK -->|"rating, score, stars"| RATING["⭐ measure / rating"]
    NUMERIC_CHECK -->|"Other numeric"| QTY["📐 measure / quantity"]
    
    DTYPE -->|"String / Other"| CAT["📁 dimension / category"]

    style COL fill:#1e293b,stroke:#475569,color:#f1f5f9
    style TIME fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style GEO fill:#059669,stroke:#34d399,color:#f1f5f9
    style ID fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style CURRENCY fill:#b45309,stroke:#f59e0b,color:#f1f5f9
    style PCT fill:#b45309,stroke:#f59e0b,color:#f1f5f9
    style RATING fill:#b45309,stroke:#f59e0b,color:#f1f5f9
    style QTY fill:#b45309,stroke:#f59e0b,color:#f1f5f9
    style CAT fill:#059669,stroke:#34d399,color:#f1f5f9
```

**All heuristic classifications get `confidence: 0.7`** — lower than LLM (typically 0.85–0.95) but still reliable.

> [!TIP]
> The heuristic fallback covers the most common column patterns (dates, currencies, IDs, categories). For ambiguous columns, the LLM provides significantly better accuracy.

---

## Layer 3 — Chart Suggestions

> **Actionable output.** Recommends the best visualization for your data.

The system analyzes the classified columns and recommends 2-4 chart views:

| Pattern Detected | Suggested Chart | Rationale |
|:---|:---:|:---|
| Time dimension + numeric measure | 📈 **Line** | "Show trend over time" |
| Category dimension + numeric measure | 📊 **Bar** | "Compare values across categories" |
| Geography dimension + numeric measure | 📊 **Bar** | "Compare values across regions" |
| 2+ numeric measures | 🔵 **Scatter** | "Explore correlation between measures" |
| Single category dimension | 🥧 **Pie** | "Show part-to-whole composition" |
| Any combination | 📋 **Table** | "View raw data in tabular format" |

**Example output:**

```json
{
  "suggested_views": [
    {
      "chart_type": "line",
      "x": "order_date",
      "y": "revenue",
      "group_by": null,
      "rationale": "Revenue trend over time — line chart shows temporal patterns"
    },
    {
      "chart_type": "bar",
      "x": "region",
      "y": "revenue",
      "group_by": null,
      "rationale": "Revenue by region — bar chart for category comparison"
    },
    {
      "chart_type": "scatter",
      "x": "revenue",
      "y": "quantity",
      "group_by": "region",
      "rationale": "Revenue vs quantity correlation, grouped by region"
    }
  ]
}
```

---

## Complete Pipeline — Sequence Diagram

```mermaid
sequenceDiagram
    participant F as 🖥️ Frontend
    participant A as ⚡ FastAPI
    participant I as 📥 Ingestion
    participant C as 🧠 Classifier
    participant L as 🤖 LLM (optional)
    participant DB as 💾 PostgreSQL

    F->>A: POST /api/v1/data/upload (file)
    A->>I: save_upload(file)
    Note over I: Stream to disk<br/>1 MB chunks
    I-->>A: file_path
    
    A->>I: parse_file(path)
    Note over I: pandas read_csv<br/>or read_excel
    I-->>A: DataFrame
    
    A->>I: profile_columns(df)
    Note over I: Layer 1:<br/>dtype, nulls, cardinality,<br/>min/max/mean, samples
    I-->>A: column_profiles[]
    
    A->>C: classify_columns(profiles)
    
    alt LLM Enabled + API Key Set
        C->>L: POST /chat/completions
        Note over C,L: Sends column metadata ONLY<br/>temperature=0.1, max_tokens=1000
        L-->>C: JSON classification
    else LLM Disabled or Error
        Note over C: Heuristic rules:<br/>regex + cardinality + dtype
    end
    
    Note over C: Layer 3: Generate<br/>chart suggestions
    C-->>A: ClassificationResult
    
    A->>DB: INSERT Dataset
    Note over DB: raw_data (JSON)<br/>columns_meta (JSON)
    
    A-->>F: 200 OK
    Note over F: Renders column pills<br/>+ chart suggestion cards
```

---

## Privacy & Cost

### What the LLM Sees vs. Doesn't See

| ✅ Sent to LLM | ❌ Never Sent |
|:---|:---|
| Column names | Row-level data |
| Data types | Individual cell values |
| Null percentages | Personal information |
| Cardinality stats | The actual file |
| Min/max/mean (aggregate) | Query results |

### Cost Estimate

| Scenario | Columns | LLM Tokens | Cost (gpt-4o-mini) |
|:---:|:---:|:---:|:---:|
| Small file | 5 columns | ~300 tokens | **< $0.001** |
| Medium file | 20 columns | ~800 tokens | **~$0.001** |
| Large file | 50 columns | ~1500 tokens | **~$0.002** |

> [!NOTE]
> **Cost is per-upload, not per-row.** A 1-million-row file with 10 columns costs the same as a 100-row file with 10 columns — because only column metadata is sent.

---

## Configuration

```bash
# .env file
LLM_ENABLED=True                                     # Toggle LLM on/off
LLM_API_KEY=sk-your-key-here                         # OpenAI API key
LLM_API_URL=https://api.openai.com/v1/chat/completions  # Or any compatible endpoint
LLM_MODEL=gpt-4o-mini                                # Model to use
```

**Compatible LLM providers:**

| Provider | `LLM_API_URL` | Notes |
|:---|:---|:---|
| OpenAI | `https://api.openai.com/v1/chat/completions` | Default |
| Azure OpenAI | `https://{resource}.openai.azure.com/...` | Enterprise |
| Ollama (local) | `http://localhost:11434/v1/chat/completions` | Fully offline |
| LM Studio | `http://localhost:1234/v1/chat/completions` | Local GUI |
| vLLM | `http://localhost:8000/v1/chat/completions` | High throughput |
| Any OpenAI-compatible | Custom URL | Just needs `/chat/completions` format |

> [!TIP]
> **For fully offline operation:** Run Ollama with a small model like `llama3.2:3b` — gets you LLM classification without any internet dependency.

---

<p align="center">
  <a href="05-tech-stack.md">← Tech Stack</a> · 
  <a href="07-deployment-guide.md">Deployment Guide →</a>
</p>
