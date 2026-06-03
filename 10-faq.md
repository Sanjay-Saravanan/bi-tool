# BI Studio — FAQ

## General

### What is BI Studio?
A self-hosted, AI-powered analytics tool. Upload spreadsheets, get automatic charts, build dashboards by dragging widgets. Think "Power BI Lite, but on your servers."

### Who is it for?
Operations teams, SMBs, enterprises with sensitive data, developers who want a fully controlled analytics layer. Anyone who needs quick data visibility without per-user licensing costs.

### Is it free?
Yes. The code is open and free. The only optional cost is an LLM API key (~$0.001 per file classified) if you want the AI classification features. The system works without it using rule-based fallbacks.

### Does my data leave my server?
No. File uploads, query results, and dashboard configs stay on your PostgreSQL instance. If you enable the LLM, only column metadata (names + types + stats) is sent — never row data.

---

## Setup & Deployment

### What do I need to run it?
- Docker (easiest — `docker compose up -d`)
- Or: Python 3.12+, Node 20+, PostgreSQL 16
- LLM API key (optional — for AI classification)

### Can I run it without Docker?
Yes. See the [Deployment Guide](07-deployment-guide.md) for manual setup instructions.

### Can I use SQLite instead of PostgreSQL?
Yes — perfect for development or single-user setups. Change `DATABASE_URL` in `.env` to `sqlite+aiosqlite:///./bi_studio.db`.

### Which LLMs are supported?
Any OpenAI-compatible API endpoint. This includes:
- OpenAI (GPT-4o-mini, GPT-4o)
- Azure OpenAI
- DigitalOcean Gradient
- Ollama (local, free)
- Any self-hosted model with an OpenAI-compatible wrapper

### Do I need a GPU?
No. The LLM classification runs via API (cloud or local Ollama). The rest of the system runs on CPU.

---

## Features

### What file formats are supported?
CSV (.csv) and Excel (.xlsx, .xls). Max 2GB per file.

### What chart types are available?
Bar, line, pie/donut, scatter, area, and table view.

### Can I connect to my database directly?
Not yet — this is the #1 Phase 2 priority. File upload only for now.

### Can I share dashboards with my team?
Currently, everyone with server access sees all dashboards. Role-based access control (viewer/editor/admin) is planned for Phase 2.

### Can I export dashboards?
PDF and CSV export are planned for Phase 2. For now, screenshots or copy-paste from table view.

### Does it handle millions of rows?
The query engine can, but the upload limit is 2GB. Large-scale direct database connectors are the Phase 2 approach for big data.

---

## AI & Privacy

### What exactly does the AI see?
Only column metadata. Example:
```
Column: "order_date" → dtype: object → sample: ["2024-01-15", "2024-03-22"]
```
The AI never sees actual customer data, names, amounts, or any identifiable row-level information.

### What happens if I don't configure an LLM?
The system falls back to rule-based matching. It looks at column names ("revenue", "date", "city") and data patterns to classify columns. Less accurate than the LLM but catches ~80% of common cases.

### Can I use a local model for privacy?
Yes — configure Ollama with an OpenAI-compatible endpoint. Zero data leaves your machine.

### Is the AI making decisions about my data?
No. It only classifies and suggests. Every chart, every dashboard, every configuration is controlled by you. The AI is an accelerator, not a decision-maker.

---

## Technical

### What's the tech stack?
React (TypeScript) + ECharts + Tailwind on the frontend. FastAPI + SQLAlchemy + pandas on the backend. PostgreSQL + Redis for storage.

### Can I extend it?
Yes — it's your code. The codebase is modular: services are separated from APIs, frontend components are self-contained. Add a new chart type, a new connector, or a new AI capability without touching the rest.

### What's the scale limit?
Designed for small-to-medium teams (10-200 users). Not yet battle-tested at enterprise scale (5,000+ concurrent). Redis caching (Phase 2) will significantly improve scale.

### Is there an API?
Yes — full REST API documented at `/docs` (Swagger UI) when the backend is running. All frontend functionality is available via API.

---

## Compared to Others

### Why not just use Power BI?
- Power BI is cloud-hosted (your data goes to Microsoft)
- Per-user licensing adds up ($10-20/user/month)
- Steep learning curve (DAX formulas, data modeling)
- BI Studio: self-hosted, free, AI does the setup for you

### Why not Metabase?
Metabase is great and mature. BI Studio's differentiator is the AI pipeline — automatic column classification and chart suggestions. If you don't need that, Metabase is a solid choice.

### Why not Tableau?
Tableau is the gold standard for advanced visualization. BI Studio is not trying to replace it — it's the lightweight, AI-first alternative for teams that want 80% of the value with 5% of the complexity.
