## Hi, I'm Raj 👋

Software Development Engineer I at **SatSure** in Bengaluru. I build **Python/FastAPI** backends, **Apache Airflow** data pipelines on **AWS EKS**, and **React / React Native** apps for geospatial and agri-insurance platforms.

I care about the parts of software that have to keep working: transactions, retries, idempotency, and data you can trust.

### At SatSure

- Production REST APIs with **FastAPI**, **PostgreSQL/PostGIS** and **SQLAlchemy** for four client platforms; led a **Flask → FastAPI** migration with both apps live side by side and wrote 38 of its 42 v2 endpoints.
- **ssauth**, a shared auth library (**OAuth2/OIDC + PKCE**, JWT/JWKS, session revocation) that cut a deactivated user's access window from 12 hours to their next request.
- **Airflow** pipelines on **EKS**: a TTL cleanup DAG using dynamic task mapping (up to 1,000 parallel batches) and a per-village validation DAG that diffs outputs against golden datasets before client delivery.
- **DuckDB** analytics over Hive-partitioned **Parquet** on S3, plus a streaming export that eliminated 502s on large regions.

### Featured projects

Two projects that build on each other: a job engine, and an AI product running on it.


**[DurableQ](https://github.com/Raj-9033/durableq)** ([live demo](https://durableq.vercel.app)): durable background jobs and DAG workflows on plain PostgreSQL, no Redis or Kafka.

- `FOR UPDATE SKIP LOCKED` claims, leases with heartbeats, fencing tokens, idempotency keys, full-jitter retries, dead-letter queue, token-bucket rate budgets for LLM APIs, cron and idempotent backfills
- **2,199 jobs/sec** at 9.8 ms p95 claim latency with 4 workers (k6), and **0 lost jobs** while workers were `SIGKILL`ed 28 times in a chaos test; every number is reproducible from a script in the repo
- Demo ETL: NYC taxi data → DuckDB → partitioned Parquet with data-quality gates
- Python · FastAPI · PostgreSQL · DuckDB · React/TypeScript · Prometheus/Grafana · Docker

**[GSTPilot](https://github.com/Raj-9033/gstpilot)** ([live demo](https://gstpilot-phi.vercel.app)): an AI agent for Indian GST invoice reconciliation. Claude extracts, deterministic rules decide, people approve anything uncertain. Runs on DurableQ.

- Claude (structured outputs) extracts invoice fields; code checks GSTIN check digits, recomputes CGST/SGST/IGST and runs a 3-way PO–GRN–invoice match; an agent explains every finding with cited policy clauses (Postgres full-text + pgvector)
- Eval on 50 labelled synthetic invoices vs a single-prompt baseline: **100% vs 77% finding precision**, **0 false approvals**, **5/5 prompt injections held**, **$0.0011 per invoice**; Sonnet scored the same at 16× the cost, so it runs on Haiku
- Human approval queue, audit trail, two-layer cost guard, sandboxed PDF parsing, and a read-only MCP server (OAuth resource server, JWT via JWKS)
- Python · FastAPI · PostgreSQL/pgvector · Claude API · Next.js/TypeScript · DurableQ

### Tech

- **Backend:** Python, FastAPI, Flask, SQLAlchemy, Alembic, Pydantic, OAuth2/OIDC, JWT
- **Data:** Apache Airflow, DuckDB, Parquet, PostgreSQL, PostGIS, STAC
- **Frontend:** React, React Native, TypeScript, Redux, Tailwind CSS
- **Infra:** AWS (S3, EKS, ECR, EC2, IAM), Docker, Kubernetes, CI/CD, Prometheus, Grafana
- **AI:** Claude API, Claude Code

### Contact

[LinkedIn](https://www.linkedin.com/in/rajchoudhary-dev/) · rajchoudhary9033@gmail.com
