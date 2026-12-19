# 🌍 EcoPulse Agent

**Agentic Energy, Carbon & Vision Copilot for Manufacturing**

EcoPulse Agent is an AI copilot that watches a factory's energy use, carbon footprint and camera feeds in one place. It ingests live sensor data, forecasts consumption and emissions 6–72 hours ahead, analyses images with a CNN, and runs a multi-agent pipeline that explains what is going wrong and recommends what to fix, with cited guidelines.

> **Status:** The software core (forecasting, agents, vision module, RAG chat, dashboard, alerts) is built on the open-source EcoPulse AI platform and runs end to end with Docker Compose. The manufacturing-specific parts (energy and carbon data model, plant sensors, industrial knowledge base) are the planned adaptation work. See [Roadmap](#-roadmap).

---

## 👤 About the Builder

**HARISH PALANISAMY**, B.Tech Computer Science & Business Systems (CSBS), V.S.B. Engineering College (2024–2028), CGPA 7.93/10

- 💻 GitHub: [harishp-17](https://github.com/harishp-17)
- 🔗 LinkedIn: [harish-p-137857300](https://linkedin.com/in/harish-p-137857300)
- 📧 Email: phari9074@gmail.com
- 💼 SDE Intern, Infosys (Dec 2025 – Mar 2026) · Business Analytics Intern, Coding Samurai (Oct 2025 – Dec 2025)
- 🛠️ Skills: Java, Python, SQL (MySQL), HTML, Flask, FastAPI, REST APIs, WebSocket, SQLite, Docker (basic), Git/GitHub, MS Excel
- 📜 Certifications: Python Foundation (2025) · Full Stack Development (2025) · Data Analysis using Microsoft Excel (2025) · Introduction to Business Analytics (2025)
- 🎓 Lead Coordinator, College Coding Club

---

## 🎯 The Problem

Industry accounts for nearly 40% of global final energy demand and roughly 37% of CO₂ from fuel combustion (IEA, 2024 data). Yet most factories only see energy and emission problems in monthly bills and audits:

- **Late visibility:** leaks, overloads and idle machines run unnoticed for weeks.
- **Disconnected data:** meters, emission sensors and cameras sit in separate systems.
- **Cameras used only for security:** hot spots and machines left running are never turned into alerts.
- **Tools out of reach:** small and mid-size manufacturers cannot afford enterprise energy-management analytics.

## 💡 The Solution

One platform that **senses, predicts, explains and recommends**:

```
Sense  ─▶  Ingest & Store  ─▶  Agentic Core  ─▶  Act
meters,    FastAPI +           Data Integrity     dashboard,
sensors,   streaming +         Forecast & Risk    alerts,
cameras    TimescaleDB         Mitigation         PDF report,
                                                  chat copilot
```

## ✨ Features

- **Multi-horizon forecasting:** values at +6/12/24/48/72 h. Holt-Winters, damped-trend and seasonal-naive models are compared on a 24 h hold-out and the best one is used. Retrained every 3 hours and when drift is detected.
- **CNN vision module:** ResNet-style PyTorch network producing severity and density scores, shown as a 3D heatmap. It uses heuristic scoring until trained on labelled images.
- **Agentic AI (LangGraph):** Data Integrity Agent → Forecast & Risk Agent → Mitigation Agent. Works deterministically without an LLM; Groq / Gemini add narrative text.
- **Hybrid RAG chatbot:** pgvector + full-text search fused with reciprocal-rank fusion over guideline documents, combined with live sensor and forecast context, streamed over SSE with session memory.
- **MLOps drift monitor:** KS-test and Wasserstein distance against a reference window, triggering retraining.
- **Anomaly detection:** Isolation Forest with a per-hour driver feature; rolling-origin forecast back-testing; optional MLflow tracking.
- **Live dashboard:** Next.js, Tailwind, Recharts, deck.gl map, WebSocket live metrics, one-click Executive PDF report.
- **MCP server:** exposes readings, forecasts, risk assessment and guideline search as tools to any Model Context Protocol client.
- **Accounts & alerts:** JWT sessions in httpOnly cookies, scrypt hashing, viewer / analyst / admin roles, login rate limiting, audit logging, per-user threshold alerts.
- **Streaming ingestion:** Kafka-compatible (Redpanda) with dead-letter topic and idempotent consumers.
- **Observability:** Prometheus metrics and a provisioned Grafana dashboard.

## 🏗️ Architecture

```
Browser ─▶ Nginx ─┬─▶ Next.js dashboard
                  ├─▶ FastAPI ──▶ TimescaleDB + pgvector
                  │      │ ▲            ▲
                  │      ▼ │            │
                  │    Redis ◀──▶ Celery worker + beat
                  │                (ingest · vision · forecasts · drift)
                  └─▶ WebSocket /ws/live-metrics, SSE /api/v1/chat
```

## 🧰 Tech Stack

FastAPI · Python 3.11 · SQLAlchemy 2 · TimescaleDB · pgvector · Celery · Redis · PyTorch · statsmodels · scikit-learn · LangChain / LangGraph · Groq · Gemini · sentence-transformers (all-MiniLM-L6-v2) · Next.js 14 · Tailwind · Recharts · deck.gl · ReportLab · Docker Compose · Nginx · Prometheus · Grafana · Model Context Protocol

## 🔧 Prototype Hardware (planned)

| Item | Purpose |
|---|---|
| Raspberry Pi 5 (4 GB) | Edge gateway |
| ESP32 boards ×3 + PZEM-004T energy meters ×3 | Per-machine power readings |
| PM2.5 / PM10 sensor (PMS5003) | Emission / air quality |
| Camera module + thermal camera (MLX90640) | Vision and hot-spot detection |
| Small demo rig (motor / heater load) | Controlled fault injection |

Estimated material cost ≈ ₹30,900 (approximate, confirm with vendor quotes).

## 🚀 Getting Started

Requires Docker + Docker Compose (a Linux VM or GitHub Codespaces works).

1. Clone this repo.
2. `cp .env.example .env` and set `POSTGRES_PASSWORD`, `SECRET_KEY`, `API_KEYS` (optional: `GROQ_API_KEY`, `GEMINI_API_KEY`, `OPENWEATHER_API_KEY`, `CPCB_API_KEY`, `STATIONS_JSON`).
3. `make up`
4. `./scripts/bootstrap.sh http://localhost YOUR_API_KEY` (seeds the knowledge base, backfills simulated history, trains forecasts)
5. Open `http://localhost` (dashboard) and `http://localhost/docs` (API).

See [`docs/DEPLOY.md`](docs/DEPLOY.md) for the deployment checklist.

## 🔌 Key Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /api/v1/stats/summary` | Latest readings and mean values |
| `GET /api/v1/forecasts` | Station forecast |
| `POST /api/v1/agents/run` | Run the 3-agent pipeline |
| `POST /api/v1/chat` | Streaming RAG chat (SSE) |
| `GET /api/v1/reports/executive` | Executive PDF report |
| `POST /api/v1/satellite/analyze` | Queue CNN analysis of an image |
| `GET /api/v1/mlops/drift` | Latest drift report |
| `WS /ws/live-metrics` | Live readings |

## 📊 Target Metrics (to be validated on the prototype)

| KPI | Target | How measured |
|---|---|---|
| 24 h energy forecast error | MAPE ≤ 15% | Hold-out vs meter data |
| Fault detection | ≥ 90% of injected faults | Fault injection on demo rig |
| Sensor-to-dashboard alert | < 10 s | Timestamp comparison |
| Carbon estimate | ≤ 5% error | kWh × grid emission factor vs manual calculation |
| Vision detection (hot spot / idle) | ≥ 85% on test frames | Labelled test set |
| Energy saving identified | 5–10% of monitored load | Before / after in demo scenarios |
| One-click PDF report | < 30 s | Stopwatch on demo |

## 🗺️ Roadmap

12-week plan:

| Week | Milestone |
|---|---|
| 1 | Requirements, demo-rig design, order parts |
| 2 | Hardware setup: ESP32 + energy meters |
| 3 | Sensor data streaming into the platform |
| 4 | Energy & carbon data model (kWh → CO₂) |
| 5 | Energy forecasting, 24 h hold-out test |
| 6 | Camera / thermal capture, image dataset |
| 7 | Vision model labelling and training |
| 8 | Agent pipeline adapted to manufacturing |
| 9 | Guideline knowledge base + chat copilot |
| 10 | Dashboard, alerts and PDF report |
| 11 | Integration testing, KPI measurement |
| 12 | Final demo, documentation, video |

Later: non-root container images, mTLS between services, per-station API tokens, model registry for the trained vision model, GraphRAG over policy documents.

## 🌐 Why it matters

Supports UN Sustainable Development Goals **7** (Affordable & Clean Energy), **9** (Industry, Innovation & Infrastructure) and **13** (Climate Action) by turning raw plant data into forecasts and actionable, source-cited guidance.

## ⚠️ Honest Limitations

- Without real sensor feeds or API keys the platform uses clearly tagged **simulated** data.
- The vision model uses heuristic scoring until trained on real labelled images.
- Seed guideline documents are summaries; load official documents for production use.
- Manufacturing-specific energy and carbon modules are planned work, not yet complete.
- Decision-support only: recommendations need review by qualified plant staff.

## 🙏 Acknowledgements

Built on the open-source **EcoPulse AI** platform by Nikhil Chary Sriramoju ([Nikhil-creat](https://github.com/Nikhil-creat)). Forecasting, agent pipeline, RAG chat and dashboard originate from that codebase and are being adapted here for manufacturing.

Industry energy and emission statistics: IEA, *Energy Efficiency 2025* and *Greenhouse Gas Emissions from Energy* (2024 data).

## 📄 License

Add a LICENSE file that matches the licence of the upstream project before publishing.
