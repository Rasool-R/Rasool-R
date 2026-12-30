# Rasool Rajabi

### AI Engineer \| Agentic AI, LLM Applications & Python Backend Engineering

Computer Science undergraduate at **Iran University of Science and
Technology (IUST)**, focused on building agentic AI systems, hybrid
retrieval-augmented generation (RAG), and reliable Python backend
services.

I work across the AI engineering stack---from stateful LLM workflows and
tool integration to backend APIs, data infrastructure, evaluation,
testing, and observability.

-   **Focus:** Agentic AI, LLM applications, Hybrid RAG, AI-powered
    workflow automation
-   **Backend:** Python, FastAPI, PostgreSQL, Redis, Celery
-   **AI orchestration:** LangGraph, LangChain, MCP
-   **Engineering:** Docker, automated testing, CI/CD, evaluation,
    monitoring

------------------------------------------------------------------------

## Core Skills

  -----------------------------------------------------------------------
  Area                                Technologies & Concepts
  ----------------------------------- -----------------------------------
  **LLM & Agentic AI**                LangGraph, LangChain, MCP
                                      (FastMCP), OpenAI API, Anthropic
                                      API, Tool Calling, Hybrid RAG, RRF,
                                      Cross-Encoder Reranking,
                                      Human-in-the-Loop, LLM-as-a-Judge,
                                      Offline Evaluation

  **Machine Learning & Deep           PyTorch, TensorFlow/Keras, XGBoost,
  Learning**                          scikit-learn, statsmodels,
                                      Time-Series Forecasting, Anomaly
                                      Detection

  **Backend & Data**                  Python, FastAPI, Pydantic,
                                      PostgreSQL, SQLAlchemy, Alembic,
                                      pgvector, Qdrant, Redis, Celery,
                                      REST APIs, Server-Sent Events (SSE)

  **Infrastructure & Quality**        Docker, Docker Compose, GitHub
                                      Actions, MLflow, Prometheus,
                                      Alertmanager, Grafana, Langfuse,
                                      LangSmith, pytest, Ruff, Bandit,
                                      Trivy

  **Frontend**                        React, Next.js, TypeScript
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Featured Projects

### 1. [Enterprise AI Knowledge & Workflow Platform](https://github.com/Rasool-R/enterprise-ai-platform)

A multi-tenant, bilingual (English/Persian) document question-answering
and workflow platform.

-   Implemented tenant isolation with PostgreSQL Row-Level Security,
    role-based access control, and JWT authentication.
-   Built document ingestion with selective English/Persian OCR for PDF,
    DOCX, and XLSX files.
-   Developed hybrid retrieval using pgvector and PostgreSQL Full-Text
    Search, Reciprocal Rank Fusion (RRF), and cross-encoder reranking.
-   Added citation-verified streaming responses and a bounded LangGraph
    agent with MCP tool discovery and Human-in-the-Loop approvals.
-   Included offline retrieval ablation evaluation and strict
    static/type checks in CI.

**Stack:** Python, FastAPI, LangGraph, PostgreSQL, pgvector, Redis,
Celery, Tesseract OCR, React, TypeScript, Prometheus, Grafana, Langfuse,
Docker.

### 2. [AI SDLC Automation Platform](https://github.com/Rasool-R/ai-sdlc-automation)

A spec-to-PR multi-agent system that automates software development
workflows with controlled human approval points.

-   Built stateful LangGraph workflows with Celery and PostgreSQL
    checkpointing for crash recovery.
-   Combined AST parsing and Qdrant symbol indexing for codebase context
    retrieval.
-   Implemented per-workflow cost limits, GitHub App JWT authentication,
    and Human-in-the-Loop gates for clarification, planning, and
    pull-request approval.
-   Developed an isolated FastAPI sandbox runner for tests and static
    analysis using read-only, network-disabled Docker containers.
-   Streamed execution updates to a Next.js interface through
    Server-Sent Events (SSE).

**Stack:** Python, FastAPI, LangGraph, Celery, PostgreSQL, Qdrant,
Redis, Docker, Next.js, TypeScript, SSE.

### 3. [OpsPilot --- Stateful AIOps & Incident Remediation](https://github.com/Rasool-R/Ops-Pilot)

An incident investigation backend that correlates monitoring alerts and
supports bounded, approval-aware root-cause analysis.

-   Correlated Prometheus and Alertmanager webhooks into unified
    incidents.
-   Built LangGraph investigation workflows using live metrics,
    sanitized logs, and approved runbooks.
-   Enforced separation of duties with fail-closed RBAC, constrained
    state machines, row-locked approvals, and append-only PostgreSQL
    audit triggers.
-   Added automated tests, CI-gated evaluation scenarios, and Trivy
    security scans.
-   Reached approximately 94% test coverage across 136+ tests.

**Stack:** Python, FastAPI, LangGraph, PostgreSQL, Prometheus,
Alertmanager, Grafana, LangSmith, Docker Compose, Trivy, pytest.

### 4. [Predictive Supply Chain Platform](https://github.com/Rasool-R/predictive-supply-chain-platform)

A demand forecasting, anomaly monitoring, and inventory decision-support
system built using Olist e-commerce data.

-   Processed a dataset containing 97,905 orders and more than 1.5
    million raw rows, with 22 pre-load validation checks.
-   Implemented anomaly detection using Median/MAD and Isolation Forest,
    alongside explainable REORDER, HOLD, and REDUCE_ORDER decisions.
-   Benchmarked seven models using leakage-free four-fold walk-forward
    validation with a 28-day forecast horizon.
-   Developed a Keras PatchTST model with RevIN and compared its
    forecasting performance with XGBoost.
-   Added MLflow tracking, PSI/WAPE drift monitoring, and a FastAPI
    dashboard with React and Plotly.

**Reported results:** 38.2% WAPE for PatchTST versus 41.4% for XGBoost;
approximately 150 ms CPU inference for the PatchTST model.

**Stack:** Python, TensorFlow/Keras, XGBoost, scikit-learn, pandas,
MLflow, PostgreSQL, FastAPI, React, TypeScript, Plotly, Docker Compose,
GitHub Actions.

### 5. [Smart Financial Analyst --- MCP Server & Client](https://github.com/Rasool-R/Smart-Financial-Analyst)

A Model Context Protocol (MCP) server and CLI client that exposes
financial data sources through standardized tools.

-   Exposed live TSETMC stock ticker data, global gold prices, and
    USD/Toman rates through FastMCP tools.
-   Built a multi-turn CLI client supporting OpenAI and Anthropic tool
    schemas over standard input/output (stdio).

**Stack:** Python, MCP (FastMCP), OpenAI API, Anthropic API,
pytse-client.

------------------------------------------------------------------------

## Experience

**Teaching Assistant --- Basic & Advanced Programming**\
Iran University of Science and Technology (IUST)

-   Guided undergraduate students through programming fundamentals,
    object-oriented programming, data structures, and debugging.
-   Reviewed and graded assignments and exams, providing structured
    feedback on code quality.

------------------------------------------------------------------------

## Education

**B.Sc. in Computer Science**\
Iran University of Science and Technology (IUST)\
Expected graduation: **2028**

------------------------------------------------------------------------

## Contact

-   **Email:** <rasool.rajabi.ai@gmail.com>
-   **LinkedIn:**
    [linkedin.com/in/rasoolrajabi](https://www.linkedin.com/in/rasoolrajabi/)
-   **GitHub:** [github.com/Rasool-R](https://github.com/Rasool-R)
