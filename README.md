# VeriSQL – Multi-Agent Text-to-SQL System

<div align="center">

### An MCP-Powered Multi-Agent AI System for Intelligent and Secure SQL Generation

<p>
  <a href="http://www.verisql.in/"><strong>🌐 Live Application</strong></a>
  &nbsp; • &nbsp;
  <a href="https://github.com/Monish-Ram250"><strong>GitHub Profile</strong></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Deployment-AWS-orange?style=for-the-badge&logo=amazonaws" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-green?style=for-the-badge&logo=fastapi" />
  <img src="https://img.shields.io/badge/AI-Multi--Agent-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Protocol-MCP-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Orchestration-LangGraph-black?style=for-the-badge" />
</p>

**Live Website:** https://www.verisql.in/

</div>

---

## 🚀 Live Deployment

VeriSQL is successfully deployed on **Amazon Web Services (AWS)** and publicly accessible.

🌐 **Live Application:** [http://www.verisql.in/](http://www.verisql.in/)

The application enables users to connect relational databases, ask questions in natural language, generate SQL queries, independently verify them, automatically repair incorrect queries and execute approved queries.

---

## 📌 Project Overview

VeriSQL is an MCP-powered multi-agent Text-to-SQL application that converts natural-language questions into SQL queries, independently verifies generated queries, automatically repairs incorrect SQL and executes approved queries against relational databases.

The system uses specialised AI agents and Model Context Protocol (MCP) servers to retrieve database schemas, generate SQL queries, validate query safety, identify errors and perform automated repairs.

It also incorporates long-term semantic memory to retrieve relevant previous query experiences and provide additional context during SQL generation.

**Project Status:** Fully developed, integrated and deployed on AWS.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User Natural Language Query] --> B[FastAPI Backend]

    B --> C[Long-Term Semantic Memory]
    C --> D[Schema MCP Server]

    D --> E[Writer Agent]
    E --> F[Writer MCP Server]

    F --> G[Verifier MCP Server]
    G --> H[Evaluator Agent]

    H --> I{Validation Result}

    I -->|Accepted| J[Read-Only SQL Execution]
    I -->|Needs Repair| K[Writer Agent Repair]

    K --> G

    I -->|Rejected| L[Return Error]

    J --> M[Final Response]
    M --> N[Memory Storage]
    N --> O[Interactive Frontend]

    L --> O
```

---

## ✨ Key Features

### 1. Schema MCP Server

Responsible for retrieving database metadata and providing schema context to the agents.

- Lists permitted databases.
- Retrieves table and column definitions.
- Identifies primary-key and foreign-key relationships.
- Retrieves controlled sample values.
- Finds relevant columns based on natural-language questions.
- Uses database allowlisting and controlled metadata access.

### 2. Writer Agent

Converts natural-language questions into SQL queries.

- Uses Groq with GPT-OSS-20B.
- Retrieves schema context before generating SQL.
- Uses LangChain for prompt construction and model interaction.
- Uses Pydantic for structured outputs.
- Uses SQLGlot for SQL parsing and validation.
- Generates SQL explanations.
- Supports automatic SQL repair using evaluator feedback.

### 3. Writer MCP Server

Exposes SQL generation and repair capabilities through MCP tools.

**Available Tools:**

| Tool | Description |
|---|---|
| `generate_sql` | Generates SQL from a natural-language question and schema context. |
| `repair_sql` | Corrects previously generated SQL using evaluator feedback. |

### 4. Verifier MCP Server

Independently validates generated SQL before execution.

**Verification Capabilities:**

- SQL syntax validation.
- SQL safety validation.
- Database schema validation.
- Read-only query execution.
- Sensitive-column restrictions.
- Result-row limits.

The Verifier MCP acts as an independent validation layer rather than trusting the Writer Agent's output.

### 5. Evaluator Agent

Evaluates whether generated SQL is valid and correctly answers the original question.

- Combines deterministic validation with semantic evaluation.
- Checks syntax, safety, schema compatibility and execution.
- Evaluates semantic correctness.
- Identifies incorrect joins, invalid columns and incorrect filters.
- Generates actionable feedback.
- Routes incorrect but repairable queries back to the Writer Agent.
- Supports a bounded repair loop of up to three attempts.

### 6. Long-Term Semantic Memory

VeriSQL uses persistent semantic memory to reuse relevant previous query experiences across sessions.

**Implementation:**

- SQLite-based persistent memory storage.
- Sentence Transformers for embedding generation.
- Embedding model: `sentence-transformers/all-MiniLM-L6-v2`.
- Embedding dimension: 384.
- Cosine similarity for retrieving relevant experiences.
- Stores previous questions, SQL queries, evaluation outcomes and feedback.
- Prioritises useful accepted experiences while retaining failed-query warnings.

Retrieved memories are used as additional context, not as trusted SQL instructions. Every newly generated query must undergo fresh verification.

### 7. LangGraph Orchestration

LangGraph coordinates the multi-agent workflow through state management and conditional routing.

**Workflow Components:**

1. Memory retrieval.
2. SQL generation.
3. SQL evaluation.
4. Conditional routing.
5. SQL repair when required.
6. Final response generation.
7. Long-term memory storage.

The repair node routes back to evaluation so that every repaired query is checked again.

### 8. Interactive Web Application

The frontend provides an interface for interacting with VeriSQL.

**Features Include:**

- Natural-language query workspace.
- Database connection management.
- Schema exploration.
- Generated SQL display.
- Agent workflow visibility.
- Query execution results.
- CSV export.
- Query history and memory information.

The frontend is built using HTML, CSS and JavaScript and communicates with the FastAPI backend.

---

## 🔐 Security Architecture and Guardrails

Security is a core part of VeriSQL. Since LLM-generated SQL can contain incorrect, destructive or potentially sensitive operations, the system implements multiple layers of validation and database-level restrictions.

### 1. Database Access Guardrails

- Database allowlisting to restrict access to permitted databases.
- Controlled database connection handling.
- Read-only SQLite connections for query execution.
- SQLite `PRAGMA query_only = ON` to prevent database modifications.
- Restricted access to database metadata and sample values.

### 2. SQL Syntax and Statement Guardrails

SQLGlot is used to parse generated SQL and inspect its structure.

Implemented checks include:

- SQL syntax validation.
- Single-statement validation.
- SQL statement-type validation.
- Rejection of destructive and data-modifying operations.

**Restricted Operations:**

```sql
INSERT
UPDATE
DELETE
DROP
ALTER
CREATE
```

### 3. Sensitive Data Protection

- Sensitive-column detection.
- Restrictions on retrieving sensitive sample values.
- Validation of referenced tables and columns against the actual schema.
- Restrictions on accessing sensitive fields such as email addresses.

### 4. Query Execution Guardrails

- Read-only SQL execution.
- Maximum result-row limits.
- Schema validation before execution.
- Independent verification before returning query results.
- Database-level restrictions complementing application-level SQL validation.

### 5. Agent-Level Guardrails

- The Writer Agent generates SQL but does not independently approve its output.
- The Evaluator checks generated SQL using deterministic and semantic validation.
- Unsafe queries are rejected rather than sent through the automatic repair loop.
- SQL repair is limited to a maximum of three attempts.
- Every repaired query must undergo fresh verification.

### 6. Long-Term Memory Safety

- Retrieved memories are used only as contextual assistance.
- Previous SQL queries are not treated as trusted or automatically executable instructions.
- Memory does not bypass current schema or security validation.
- Every new query must pass the current verification process.

**Known Security Limitation:** The current implementation has a known limitation involving wildcard projections such as `SELECT *`, which may expose restricted columns if sensitive-column checks do not expand wildcard selections against the database schema. Strengthening wildcard handling and column-level access control is a planned security improvement.

**Security Principle:** Never trust LLM-generated SQL directly. Every query must pass independent validation and controlled execution before its results are returned.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | FastAPI |
| AI Model Provider | Groq |
| AI Model | GPT-OSS-20B |
| Agent Framework | LangChain |
| Workflow Orchestration | LangGraph |
| Agent Communication | Model Context Protocol (MCP) |
| SQL Parsing | SQLGlot |
| Structured Validation | Pydantic |
| Embeddings | Sentence Transformers |
| Embedding Model | all-MiniLM-L6-v2 |
| Database | SQLite, PostgreSQL, MySQL |
| Memory Storage | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Cloud Deployment | AWS |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
VeriSQL/
│
├── agents/
│   ├── writer.py
│   └── evaluator.py
│
├── mcp_servers/
│   ├── schema/
│   │   └── server.py
│   ├── writer/
│   │   └── server.py
│   └── verifier/
│       └── server.py
│
├── frontend/
│   └── index.html
│
├── data/
│   └── Demo databases and test data
│
├── notebooks/
│   ├── 01_schema_mcp.ipynb
│   ├── 02_writer_agent_mcp.ipynb
│   ├── 03_evaluator_agent_mcp.ipynb
│   └── 04_long_term_memory_langgraph_integration.ipynb
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## ⚙️ Local Setup and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/VeriSQL-Multi-Agent-Text-to-SQL.git

cd VeriSQL-Multi-Agent-Text-to-SQL
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

**Activate on Windows:**

```bash
venv\Scripts\activate
```

**Activate on Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

Add the required credentials:

```env
GROQ_API_KEY=your_groq_api_key
```

Add any other environment variables required by your configuration.

**Important:** Never commit your actual `.env` file or API keys to GitHub.

### 5. Start the FastAPI Application

```bash
uvicorn app:app --reload
```

### 6. Access the Application

| Service | URL |
|---|---|
| VeriSQL Web Application | http://127.0.0.1:8000/ |
| FastAPI Swagger Documentation | http://127.0.0.1:8000/docs |
| Backend Health Check | http://127.0.0.1:8000/api/health |

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/database/connect` | Connect to a database |
| POST | `/api/database/disconnect` | Disconnect the database |
| GET | `/api/database/status` | Retrieve connection status |
| GET | `/api/database/schema` | Retrieve database schema |
| POST | `/api/query` | Submit a natural-language SQL query |
| GET | `/api/history` | Retrieve query history |
| GET | `/api/health` | Check backend health |
| GET | `/` | Serve the frontend |

---

## 🧪 Evaluation and Testing

The initial development benchmark contains eight test cases covering:

- Basic SQL generation.
- Salary filtering.
- Missing JOIN detection.
- Aggregation queries.
- Invalid column detection.
- Incorrect JOIN and column references.
- Incorrect filter conditions.
- Sensitive-column access.

### Recorded Development Results

| Metric | Result |
|---|---:|
| Total test cases | 8 |
| Completed workflows | 8 |
| Accepted workflows | 7 |
| Rejected workflows | 1 |
| Acceptance rate | 87.5% |
| Repair attempts | 4 |
| Successful repairs | 4 |
| Repair success rate | 100% |

These are preliminary results from a small development benchmark, not generalised accuracy measurements.

### Web Application Testing

The application has also been tested with a multi-table JOIN query involving:

- `employees`
- `employee_projects`
- `projects`

The application successfully generated, verified and executed the query, returning 10 rows in the observed test.

---

## ☁️ AWS Cloud Deployment

VeriSQL is successfully deployed on **Amazon Web Services (AWS)**.

**Deployment Highlights:**

- AWS cloud hosting.
- FastAPI backend integration.
- Interactive frontend deployment.
- Integrated multi-agent workflow.
- MCP server integration.
- Database connectivity and query execution.
- Public accessibility through a custom domain.

### Live Application

<div align="center">

**🌐 http://www.verisql.in/**

<a href="http://www.verisql.in/">
  <strong>Visit VeriSQL</strong>
</a>

</div>

---

## 👨‍💻 Project Contributors and Responsibilities

### Monish Ram

**Role: Backend Developer | AI/ML Engineer**

Responsible for developing the complete backend and agentic AI workflow of VeriSQL.

**Key Contributions:**

- Designed and developed all three MCP servers: Schema, Writer and Verifier.
- Developed the Writer Agent and Evaluator Agent.
- Implemented natural-language-to-SQL generation.
- Developed SQL verification, validation and automated repair mechanisms.
- Implemented SQL security guardrails and read-only query execution.
- Designed and integrated long-term semantic memory using Sentence Transformers.
- Implemented LangGraph-based multi-agent orchestration.
- Developed the FastAPI backend.
- Integrated agents, MCP servers, database operations and memory into the backend application.
- Conducted backend testing and benchmark evaluation.

**GitHub:** [Monish-Ram250](https://github.com/Monish-Ram250)

### Raghava Sai

**Role: Frontend Developer | AWS Cloud Deployment**

Responsible for frontend development and cloud deployment of VeriSQL.

**Key Contributions:**

- Developed the interactive frontend using HTML, CSS and JavaScript.
- Integrated the frontend with the FastAPI backend.
- Implemented the user interface for database connections, natural-language queries, generated SQL and query results.
- Worked on AWS cloud deployment.
- Configured application hosting and deployment.
- Contributed to making the application publicly accessible through its custom domain.

### Collaboration

Monish Ram is responsible for backend development, including MCP servers, AI agents, SQL generation and verification, long-term memory, LangGraph orchestration and FastAPI integration.

Raghava Sai is responsible for frontend development and AWS cloud deployment.

Together, we developed and deployed VeriSQL as a complete multi-agent Text-to-SQL application.

---

## 🔮 Future Improvements

- Strengthen wildcard SQL and column-level security.
- Expand benchmark coverage with more complex SQL queries.
- Improve memory retrieval and database isolation.
- Implement stronger authentication and multi-user access controls.
- Improve application monitoring and reliability.
- Conduct broader end-to-end testing across supported databases.

---

## 🎥 Project Demonstration

**Live Application:** [http://www.verisql.in/](http://www.verisql.in/)

---

<div align="center">

### VeriSQL

**Making Natural Language Database Interaction Safer Through Multi-Agent Intelligence.**

Built with Python, FastAPI, LangGraph, MCP and AI-powered SQL verification.

</div>
