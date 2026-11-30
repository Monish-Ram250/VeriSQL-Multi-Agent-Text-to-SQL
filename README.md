<div align="center">

# VeriSQL

### Multi-Agent Text-to-SQL, Verified Before It Runs

*An MCP-powered system that turns natural-language questions into SQL, independently verifies every query, repairs mistakes automatically, and only then executes it, read-only.*

<p>
  <a href="https://www.verisql.in/"><strong>🌐 Live Demo</strong></a>
  &nbsp;•&nbsp;
  <a href="#-system-architecture"><strong>Architecture</strong></a>
  &nbsp;•&nbsp;
  <a href="#-security-model"><strong>Security</strong></a>
  &nbsp;•&nbsp;
  <a href="#-quick-start"><strong>Quick Start</strong></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Orchestration-LangGraph-000000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Protocol-MCP-8A2BE2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LLM-Groq%20·%20GPT--OSS--20B-F55036?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Deployed%20on-AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

</div>

<!-- Add a demo GIF or screenshot here, e.g.:
<p align="center"><img src="docs/demo.gif" width="850" alt="VeriSQL demo" /></p>
-->

---

## 📑 Table of Contents

- [Why VeriSQL](#-why-verisql)
- [Highlights](#-highlights)
- [System Architecture](#-system-architecture)
- [How a Query Flows](#-how-a-query-flows)
- [Components](#-components)
- [Security Model](#-security-model)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Quick Start](#-quick-start)
- [API Reference](#-api-reference)
- [Evaluation](#-evaluation)
- [Deployment](#-deployment)
- [Known Limitations and Roadmap](#-known-limitations-and-roadmap)
- [Contributors](#-contributors)

---

## 🎯 Why VeriSQL

LLMs are good at writing SQL and unreliable at knowing when their SQL is wrong. A generated query can reference a column that doesn't exist, join the wrong tables, filter incorrectly, or, worst of all, modify or expose data it shouldn't.

VeriSQL is built on one principle:

> **Never trust LLM-generated SQL directly. Every query must pass independent validation and controlled execution before results are returned.**

The agent that writes the SQL is never the one that approves it. A separate Verifier MCP server and Evaluator agent check every query, and database-level restrictions back up the application-level checks.

---

## ✨ Highlights

| | |
|---|---|
| 🤖 **Writer / Evaluator agents** | Generation and approval are separated, so the writer cannot grade its own work. |
| 🔌 **Three MCP servers** | Schema, Writer and Verifier are exposed as independent MCP tool servers. |
| 🔁 **Bounded self-repair** | Repairable queries go back to the Writer with feedback, up to 3 attempts, and are re-verified each time. |
| 🛡️ **Defence in depth** | SQLGlot statement checks, schema validation, sensitive-column rules, row limits and read-only connections. |
| 🧠 **Long-term semantic memory** | Past questions, SQL, outcomes and feedback are retrieved by embedding similarity as *context only*, never as trusted SQL. |
| 🗂️ **Multi-database** | SQLite, PostgreSQL and MySQL support with allowlisted database access. |
| ☁️ **Deployed** | Full-stack application live on AWS with a custom domain. |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U["User question"] --> API["FastAPI backend"]
    API --> M

    subgraph LG["LangGraph workflow"]
        M["Retrieve semantic memory"] --> S["Fetch schema context<br/>(Schema MCP)"]
        S --> W["Writer Agent<br/>generate_sql"]
        W --> V["Verifier MCP<br/>syntax, safety, schema, read-only run"]
        V --> E["Evaluator Agent<br/>semantic check"]
        E --> D{"Decision"}
        D -->|"Needs repair (max 3 attempts)"| R["Writer Agent<br/>repair_sql"]
        R --> V
        D -->|"Accepted"| X["Read-only execution"]
        D -->|"Rejected (unsafe or unrepairable)"| ERR["Return error with feedback"]
    end

    X --> RESP["Final response + CSV export"]
    ERR --> RESP
    RESP --> MS[("Store experience in memory")]
    RESP --> UI["Interactive frontend"]
```

---

## 🔄 How a Query Flows

1. **Ask.** The user connects a database and asks a question in plain English.
2. **Recall.** Similar past queries are retrieved from semantic memory as extra context.
3. **Ground.** The Schema MCP server supplies tables, columns, keys and controlled sample values.
4. **Write.** The Writer Agent generates SQL and a short explanation.
5. **Verify.** The Verifier MCP server checks syntax, safety, schema validity and read-only execution.
6. **Evaluate.** The Evaluator Agent judges whether the SQL actually answers the question (joins, columns, filters) and writes actionable feedback.
7. **Route.** Accepted queries execute. Repairable queries loop back to the Writer. Unsafe queries are rejected outright and never sent through repair.
8. **Respond and learn.** Results are returned with the SQL and workflow trace, and the outcome is stored in memory.

---

## 🧩 Components

### Schema MCP Server
Provides controlled database metadata to the agents.
- Lists permitted (allowlisted) databases
- Returns table and column definitions
- Identifies primary and foreign keys
- Retrieves limited, controlled sample values
- Finds columns relevant to a natural-language question

### Writer Agent and Writer MCP Server
Converts questions into SQL using Groq (GPT-OSS-20B), LangChain prompting, Pydantic structured outputs and SQLGlot parsing.

| MCP tool | Purpose |
|---|---|
| `generate_sql` | Generates SQL from a question and schema context |
| `repair_sql` | Corrects earlier SQL using evaluator feedback |

### Verifier MCP Server
An independent validation layer that does not trust the Writer's output.
- SQL syntax validation
- SQL safety validation
- Schema validation of referenced tables and columns
- Read-only query execution
- Sensitive-column restrictions
- Result-row limits

### Evaluator Agent
Combines deterministic checks with semantic evaluation.
- Detects incorrect joins, invalid columns and wrong filters
- Produces feedback the Writer can act on
- Routes repairable queries back for up to three attempts
- Rejects unsafe queries immediately

### Long-Term Semantic Memory
Persistent, cross-session memory of previous query experiences.

| Setting | Value |
|---|---|
| Storage | SQLite |
| Embedding model | `sentence-transformers/all-MiniLM-L6-v2` (384-dim) |
| Retrieval | Cosine similarity |
| Stored | Question, SQL, evaluation outcome, feedback |
| Behaviour | Prioritises accepted experiences; keeps failed-query warnings |

Retrieved memories are **context, not instructions**. Every new query still goes through full verification.

### LangGraph Orchestration
State management and conditional routing across memory retrieval, generation, evaluation, repair, response and memory storage. The repair node always routes back through verification.

### Web Application
HTML/CSS/JavaScript frontend with a query workspace, database connection management, schema explorer, generated-SQL view, agent workflow visibility, result tables, CSV export, and query history.

---

## 🔐 Security Model

LLM-generated SQL can be wrong, destructive or leak sensitive data, so VeriSQL layers its defences.

| Threat | Mitigation |
|---|---|
| Data modification or destruction | SQLGlot statement-type checks reject `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `CREATE`; SQLite connections are read-only with `PRAGMA query_only = ON` |
| Stacked or malformed statements | Syntax validation and single-statement enforcement |
| Hallucinated tables or columns | Validation against the real database schema before execution |
| Exposure of sensitive fields (e.g. emails) | Sensitive-column detection and restricted sample-value retrieval |
| Access to unintended databases | Database allowlisting and controlled connection handling |
| Runaway result sets | Maximum result-row limit |
| Writer approving its own mistakes | Independent Verifier MCP and Evaluator agent |
| Poisoned or stale memory | Memory is advisory context only; nothing bypasses current verification |
| Endless repair loops | Hard cap of three repair attempts; unsafe queries are never repaired |

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Backend | FastAPI |
| LLM provider / model | Groq, GPT-OSS-20B |
| Agent framework | LangChain |
| Orchestration | LangGraph |
| Agent tooling protocol | Model Context Protocol (MCP) |
| SQL parsing | SQLGlot |
| Structured validation | Pydantic |
| Embeddings | Sentence Transformers (`all-MiniLM-L6-v2`) |
| Databases | SQLite, PostgreSQL, MySQL |
| Memory store | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Cloud | AWS |

---

## 📂 Project Structure

```text
VeriSQL/
├── agents/
│   ├── writer.py            # Writer Agent
│   └── evaluator.py         # Evaluator Agent
├── mcp_servers/
│   ├── schema/server.py     # Schema MCP
│   ├── writer/server.py     # Writer MCP
│   └── verifier/server.py   # Verifier MCP
├── frontend/
│   └── index.html
├── data/                    # Demo databases and test data
├── notebooks/
│   ├── 01_schema_mcp.ipynb
│   ├── 02_writer_agent_mcp.ipynb
│   ├── 03_evaluator_agent_mcp.ipynb
│   └── 04_long_term_memory_langgraph_integration.ipynb
├── app.py                   # FastAPI entry point
├── requirements.txt
├── .env.example
└── README.md
```

---

## 🚀 Quick Start

**Prerequisites:** Python 3.10+ and a [Groq API key](https://console.groq.com/).

```bash
# 1. Clone
git clone https://github.com/Monish-Ram250/VeriSQL.git
cd VeriSQL

# 2. Virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install
pip install -r requirements.txt

# 4. Configure
cp .env.example .env            # then add your key

# 5. Run
uvicorn app:app --reload
```

`.env`

```env
GROQ_API_KEY=your_groq_api_key
```

> Never commit your real `.env` file or API keys.

| Service | URL |
|---|---|
| Web app | http://127.0.0.1:8000/ |
| Swagger docs | http://127.0.0.1:8000/docs |
| Health check | http://127.0.0.1:8000/api/health |

---

## 🔌 API Reference

Interactive request/response schemas are available at `/docs` when the server is running.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/database/connect` | Connect to a database |
| `POST` | `/api/database/disconnect` | Disconnect the database |
| `GET` | `/api/database/status` | Connection status |
| `GET` | `/api/database/schema` | Retrieve schema |
| `POST` | `/api/query` | Submit a natural-language question |
| `GET` | `/api/history` | Query history |
| `GET` | `/api/health` | Backend health check |
| `GET` | `/` | Serve the frontend |

---

## 🧪 Evaluation

### Development benchmark (8 test cases)

Coverage: basic generation, salary filtering, missing-JOIN detection, aggregation, invalid columns, incorrect joins and column references, incorrect filters, and sensitive-column access.

| Metric | Result |
|---|---:|
| Test cases | 8 |
| Completed workflows | 8 |
| Accepted / Rejected | 7 / 1 |
| Acceptance rate | 87.5% |
| Repair attempts → successful | 4 → 4 (100%) |

> ⚠️ These are preliminary results from a small development benchmark, not generalised accuracy measurements. Broader benchmarking is on the roadmap.

### Web application test
A multi-table JOIN across `employees`, `employee_projects` and `projects` was generated, verified and executed end to end, returning 10 rows.

---

## ☁️ Deployment

VeriSQL runs on **AWS** with the FastAPI backend, interactive frontend, MCP servers and multi-agent workflow integrated, and is publicly reachable through a custom domain.

**🌐 Live application: https://www.verisql.in/**

---

## 🚧 Known Limitations and Roadmap

**Known security limitation:** wildcard projections such as `SELECT *` may expose restricted columns if sensitive-column checks don't expand wildcards against the real schema. Fixing this is the top planned security improvement.

- [ ] Expand wildcards against the schema and enforce column-level access control
- [ ] Grow the benchmark with more complex SQL and more databases
- [ ] Improve memory retrieval and per-database memory isolation
- [ ] Add authentication and multi-user access controls
- [ ] Add monitoring and reliability improvements
- [ ] Broader end-to-end testing across PostgreSQL and MySQL

---

## 👥 Contributors

| | Role | Responsibilities |
|---|---|---|
| **[Monish Ram](https://github.com/Monish-Ram250)** | Backend Developer · AI/ML Engineer | All three MCP servers; Writer and Evaluator agents; SQL generation, verification and automated repair; security guardrails and read-only execution; semantic memory; LangGraph orchestration; FastAPI backend and integration; backend testing and benchmarking |
| **Raghava Sai** | Frontend Developer · AWS Deployment | HTML/CSS/JS frontend; frontend–backend integration; UI for connections, queries, generated SQL and results; AWS hosting, deployment and custom domain |

---

<div align="center">

### VeriSQL
**Making natural-language database interaction safer through multi-agent verification.**

Built with Python, FastAPI, LangGraph, MCP and AI-powered SQL verification.

</div>
