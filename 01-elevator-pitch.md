<p align="center">
  <img src="assets/bi-studio-banner.png" alt="BI Studio" width="800" />
</p>

<h1 align="center">BI Studio</h1>

<p align="center">
  <strong>Self-Hosted AI Analytics Platform</strong><br/>
  <em>Drop your data. AI does the rest. Your servers, your rules.</em>
</p>

<p align="center">
  <a href="#the-problem"><img src="https://img.shields.io/badge/Problem-red?style=for-the-badge" alt="Problem" /></a>
  <a href="#what-bi-studio-does"><img src="https://img.shields.io/badge/Solution-blue?style=for-the-badge" alt="Solution" /></a>
  <a href="#the-ai-brain"><img src="https://img.shields.io/badge/AI_Pipeline-purple?style=for-the-badge" alt="AI Pipeline" /></a>
  <a href="#whos-it-for"><img src="https://img.shields.io/badge/Audience-green?style=for-the-badge" alt="Audience" /></a>
</p>

---

## The Problem

Every company sits on mountains of data locked inside spreadsheets.

Analysts spend **hours** staring at columns, figuring out what each one means, and manually building the same charts over and over. It's slow. It's boring. And it doesn't scale.

**Power BI** and **Tableau** exist — but they come with strings attached:

| Pain Point | Reality |
|:---|:---|
| 💰 **Cost** | $10–70/user/month. Hundreds of thousands per year for large teams. |
| ☁️ **Data leaves your servers** | Your spreadsheets sit on Microsoft/Salesforce clouds. |
| 📈 **Learning curve** | Weeks of training before analysts are productive. |
| ⚙️ **Setup time** | Days of configuration, admin portals, license management. |

> [!IMPORTANT]
> **Most teams just need to turn a spreadsheet into a chart.** They don't need a 200-feature enterprise platform. They need something that works in 10 seconds.

---

## What BI Studio Does

BI Studio is an **AI-powered analytics tool you run on your own servers.**

The workflow is four steps:

```
  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
  │   1. DRAG    │────▶│   2. AI      │────▶│   3. BUILD   │────▶│   4. SHARE   │
  │   Drop a CSV │     │   Profiles   │     │   Dashboard  │     │   Internally │
  │   or Excel   │     │   every col  │     │   drag-drop  │     │   stays on   │
  │              │     │   instantly   │     │   charts     │     │   your infra │
  └──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

**That's it.** No configuration. No column tagging. No chart selection headaches. AI handles the thinking.

---

## Why It's Different

<table>
<thead>
<tr>
<th width="200">Dimension</th>
<th width="300">Power BI / Tableau</th>
<th width="300">BI Studio</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>⏱️ Time to first chart</strong></td>
<td>Hours (setup + config + training)</td>
<td><strong>~10 seconds</strong> (drop file → done)</td>
</tr>
<tr>
<td><strong>🧠 Column classification</strong></td>
<td>Manual — user tags each column</td>
<td><strong>Automatic</strong> — AI labels with rationale</td>
</tr>
<tr>
<td><strong>📊 Chart selection</strong></td>
<td>Manual — user picks chart type</td>
<td><strong>AI-suggested</strong> — with plain-English reasoning</td>
</tr>
<tr>
<td><strong>🔒 Data location</strong></td>
<td>Their cloud servers</td>
<td><strong>Your infrastructure</strong>, always</td>
</tr>
<tr>
<td><strong>💸 Cost</strong></td>
<td>$10–70/user/month</td>
<td><strong>Free. Open. Self-hosted.</strong></td>
</tr>
<tr>
<td><strong>📚 Learning curve</strong></td>
<td>Steep (weeks)</td>
<td><strong>Flat</strong> — if you can drag, you can use it</td>
</tr>
</tbody>
</table>

---

## The AI Brain

> No buzzwords. Here's exactly what happens when you upload a file.

When a file lands, three layers execute in sequence:

```mermaid
graph LR
    A["📄 Raw CSV/Excel"] --> B["🔬 Layer 1<br/>Heuristics"]
    B --> C["🧠 Layer 2<br/>LLM Classification"]
    C --> D["📊 Layer 3<br/>Chart Suggestions"]

    style A fill:#1e293b,stroke:#475569,color:#f1f5f9
    style B fill:#1e40af,stroke:#3b82f6,color:#f1f5f9
    style C fill:#7c3aed,stroke:#a78bfa,color:#f1f5f9
    style D fill:#059669,stroke:#34d399,color:#f1f5f9
```

| Layer | What It Does | Example |
|:---:|:---|:---|
| **1 — Heuristics** | Detects data type, null %, cardinality, min/max/mean. No AI needed. | `order_date` → datetime, 0% null, 365 unique |
| **2 — LLM Semantic** | Classifies each column as dimension or measure. Assigns semantic role. | `revenue` → measure, role: `currency` |
| **3 — Suggestions** | Recommends best chart type with plain-English rationale. | "Month vs Revenue → Line chart to show trend over time" |

> [!TIP]
> **No LLM API key?** BI Studio falls back to intelligent rule-based detection. Dates, currencies, percentages, and IDs are detected automatically. **It still works.**

---

## Who's It For

<table>
<tr>
<td width="80" align="center">🏢</td>
<td><strong>Operations Teams</strong> — Need quick visibility into data without waiting for IT to build a report.</td>
</tr>
<tr>
<td align="center">💼</td>
<td><strong>SMBs</strong> — Can't justify Power BI licenses for every employee who needs to look at a chart.</td>
</tr>
<tr>
<td align="center">🔐</td>
<td><strong>Enterprises</strong> — Have sensitive data (financial, medical, legal) that <em>cannot</em> touch third-party clouds.</td>
</tr>
<tr>
<td align="center">⚡</td>
<td><strong>Developers</strong> — Want a lightweight analytics layer they fully control, with an API-first backend.</td>
</tr>
</table>

---

## What Ships Today

- ✅ **Drag-drop file upload** — CSV, Excel, up to 2 GB
- ✅ **3-layer AI classification pipeline** — heuristics → LLM → chart suggestions
- ✅ **6 chart types** — bar, line, pie, scatter, area, table
- ✅ **Drag-drop dashboard builder** — 12-column grid, resize, rearrange
- ✅ **Aggregation engine** — group-by, filter, sort on any column
- ✅ **Enterprise UI** — Salesforce/Pega/Atlassian-inspired design language
- ✅ **Docker one-command deploy** — `docker compose up -d`

---

<p align="center">
  <strong>BI Studio: Drop your data. AI does the rest. Your servers, your rules.</strong>
</p>

<p align="center">
  <a href="02-user-flow.md">User Flow →</a> · 
  <a href="03-architecture.md">Architecture →</a> · 
  <a href="07-deployment-guide.md">Deploy Now →</a>
</p>
