# θ Theosophia — The Company Brain for Fintech AI

> *The missing layer between messy company data and reliable AI automation.*

[![Python](https://img.shields.io/badge/Python-3.14-blue?style=flat-square&logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com)
[![MCP](https://img.shields.io/badge/Protocol-MCP_JSON--RPC_2.0-purple?style=flat-square)](https://modelcontextprotocol.io)
[![Tests](https://img.shields.io/badge/Tests-4%2F4_Passing-brightgreen?style=flat-square)](./tests)
[![License](https://img.shields.io/badge/License-MIT-white?style=flat-square)](./LICENSE)

---

## 🎬 Live Demo

**[▶ Watch 3-Minute Product Demo](https://drive.google.com/file/d/1s5Vy69Te401UK-yXnStmV8TLFWb_nmho/view?usp=sharing)**

---

## The Problem

Companies run on institutional knowledge nobody wrote down. It lives in Slack threads, support tickets, and the heads of whoever has been there longest.

For fifty years, that was fine — humans are good at vaguely knowing where things are.

But AI agents cannot operate on vague. If you want to automate a company with AI, the agent needs to know exactly how that company works — every policy, every hard financial limit, every escalation path.

There is currently no system that gives them that.

---

## What Theosophia Does

Theosophia is a **company brain** that:

1. **Ingests** unstructured internal communications (Slack, tickets, threads)
2. **Extracts** institutional rules, thresholds, roles, and escalation paths automatically
3. **Structures** them into a living bi-temporal knowledge graph
4. **Compiles** them into executable skill packages with deterministic AST boundary guards
5. **Enforces** those boundaries in **< 2ms** when AI agents take financial actions
6. **Logs** every decision to a cryptographic SM&CR audit receipt for regulators

Any agent — Claude, LangChain, AutoGPT, or proprietary bots — connects via Anthropic's open **Model Context Protocol (MCP)**.

---

## Architecture

```
Raw Comms (Slack · Tickets · Docs)
        ↓
Ingestion Engine (30-min window chunker)
        ↓
Knowledge Extractor (entity · confidence scoring)
        ↓
Bi-Temporal Knowledge Graph (asserted_at vs. valid_until)
        ↓
Skill Compiler (YAML DSL + AST boundary guards)
        ↓
Skill Execution Runtime / SER (< 2ms enforcement)
        ↓
AI Agents (via MCP JSON-RPC 2.0)
```

---

## Key Features

| Feature | Description |
|---|---|
| **Sub-2ms AST Interception** | Mathematical boundary evaluation halts rogue agent calls before transactions execute |
| **Bi-Temporal Graph** | Every policy node tracks `asserted_at` vs `valid_until` — nothing silently drifts |
| **Live Ingestion Studio** | Paste raw Slack threads → new knowledge nodes appear on the graph in real time |
| **Rogue Agent Sandbox** | Live adversarial demo: prompt injection attempt intercepted before money moves |
| **SM&CR Compliance Export** | Maps AI decisions to FCA Senior Management Functions with SHA-256 audit receipts |
| **MCP Standard** | No vendor lock-in — connects to any agent framework via open protocol |

---

## Tech Stack

- **Backend:** Python 3.14, FastAPI, SQLite
- **Graph:** Custom bi-temporal property graph (`theosophia_graph.db`)
- **Frontend:** Cytoscape.js, Tailwind CSS, JetBrains Mono + EB Garamond
- **Protocol:** Anthropic Model Context Protocol (MCP) JSON-RPC 2.0
- **Safety:** AST boundary evaluation, SHA-256 cryptographic audit receipts
- **Tests:** Pytest — 4/4 passing

---

## Quickstart

```bash
# Clone the repository
git clone https://github.com/06-preetinder/theosophia.git
cd theosophia

# Install dependencies
pip install -r requirements.txt

# Run the server
python -m uvicorn src.api.main:app --host 127.0.0.1 --port 8000

# Open in browser
# http://127.0.0.1:8000
```

---

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/health` | GET | Service health check |
| `/v1/knowledge/graph` | GET | Full bi-temporal knowledge graph |
| `/v1/knowledge/search` | GET | Search entities by keyword |
| `/v1/knowledge/ingest-stream` | POST | Ingest raw communication stream |
| `/v1/skills/compile` | POST | Compile policy into executable skill |
| `/v1/skills/{id}/execute` | POST | Execute skill through SER |
| `/v1/skills/simulate-agent` | POST | Rogue agent attack simulation |
| `/v1/compliance/dossier/export` | GET | SM&CR cryptographic audit export |
| `/v1/mcp` | POST | Model Context Protocol JSON-RPC 2.0 |

---

## Run Tests

```bash
python -m pytest
# 4 passed in 0.65s
```

---

## Why Fintech First

Fintech is where the cost of an AI hallucination is highest. Under the **UK FCA SM&CR**, executives face personal liability for unconstrained AI decisions. Under **EU DORA** (effective Jan 2025), financial firms must demonstrate operational resilience of automated workflows. Under **US FinCEN AML**, any automated transaction flagging must meet strict explainability requirements.

Theosophia addresses all three — not as a compliance checkbox, but as a structural property of the architecture.

---

## Built By

**Preetinderjeet Singh** — Founder  
Final Year B.Tech (CS) · Systems Engineer · AI Infrastructure Builder  
[GitHub](https://github.com/06-preetinder) · [Portfolio](https://jia.build)

---

*If you're building the company brain for every business in the world — you should apply to YC.*  
*We did.*
