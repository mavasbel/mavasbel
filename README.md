# Marco Augusto Vásquez Beltrán

**Research software engineer · Adjunct professor**

I build AI and LLM tooling, full-stack applications, developer tooling and formally verified mathematical software — from local LLM proxies and MCP servers to Lean 4 proofs, control-systems models and gated project starters.

**Website:** [mavasbel.github.io](https://mavasbel.github.io/) · **LinkedIn:** [in/marco-vasquez-beltran](https://www.linkedin.com/in/marco-vasquez-beltran/) · **Email:** [m.a.vasbel@epistelabs.com](mailto:m.a.vasbel@epistelabs.com) · [m.a.vasbel@outlook.com](mailto:m.a.vasbel@outlook.com)

---

## Services

| Service | What I deliver | Selected work |
|---|---|---|
| **AI & LLM Engineering** | Local LLM proxies unifying Anthropic, OpenAI, Gemini and OpenRouter endpoints; guardrailed chatbots on Amazon Bedrock; MCP servers with read-only defaults and audited write gates | [accounts-proxy](https://github.com/mavasbel-devtools/accounts-proxy) · [bedrock-guardrails-chatbot](https://github.com/mavasbel-research/bedrock-guardrails-chatbot) · [postgres-mcp](https://github.com/mavasbel-mcp/postgres-mcp) |
| **Developer Tooling & Agent Harnesses** | Agent harnesses with rules, profiles, skills and validation tooling; OpenCode session management; gated project starters in Python, TypeScript, Vite, Spring Boot, .NET, Nix, Bash, Lean and data stacks | [agent-harness](https://github.com/mavasbel-devtools/agent-harness) · [opencode-session-manager](https://github.com/mavasbel-devtools/opencode-session-manager) · [mcp-server-template](https://github.com/mavasbel-templates/mcp-server-template) |
| **Full-Stack & Data Engineering** | Type-safe web applications, REST APIs with FastAPI, SQLAlchemy, Alembic and JWT over PostgreSQL, real-time stream consumers, relational and non-relational database environments | [non-relational-dbs-labs-setup](https://github.com/mavasbel-itam/non-relational-dbs-labs-setup) · [relational-dbs-labs-setup](https://github.com/mavasbel-itam/relational-dbs-labs-setup) · [stream-consumers](https://github.com/mavasbel-itam/stream-consumers) |
| **Formal Verification & Mathematical Modelling** | Lean 4 / Mathlib proofs of hysteresis operators and recursive remnant control; MATLAB/Simulink Preisach and Duhem models; deformable-mirror simulation; model-order reduction; reinforcement learning | [lean-recursive-remnant-preisach](https://github.com/mavasbel-research/lean-recursive-remnant-preisach) · [lean-butterfly-multiloop-characterization](https://github.com/mavasbel-research/lean-butterfly-multiloop-characterization) · [matlab-preisach-model](https://github.com/mavasbel-research/matlab-preisach-model) |
| **Teaching & Training** | University database courses, reproducible lab environments and instructor tooling at ITAM | [mavasbel-itam](https://github.com/mavasbel-itam) |

---

## Featured work

### [redirector-portfolio](https://github.com/mavasbel/redirector-portfolio) — Redirector / MumuTags platform showcase
A full-stack multi-tenant link-redirection and smart-tag platform: React + Vite + Apollo administration console, Express + Apollo GraphQL API, standalone redirect engine, MongoDB persistence, Stripe and OpenPay billing, and role-based access control, with live application screenshots and 142 OpenPencil design frames.

### [agent-harness](https://github.com/mavasbel-devtools/agent-harness) — versioned OpenCode agent harness
The source of an agent harness: rules, planner and builder profiles, twelve skills with their templates, and validation and installation tooling. It installs into an OpenCode configuration directory from one command.

### [accounts-proxy](https://github.com/mavasbel-devtools/accounts-proxy) — local LLM proxy
A local daemon on `127.0.0.1` that serves the Anthropic Messages, OpenAI Chat Completions, OpenAI Responses and Gemini `generateContent` formats and routes each request to one of eight providers, keeping every credential in one place that no client can read.

### [postgres-mcp](https://github.com/mavasbel-mcp/postgres-mcp) — PostgreSQL MCP server with a layered write gate
An MCP server exposing one tool, `execute_sql`, over stdio. Writes are closed by default: a statement passes a parse-based classifier (`pglast`), a read-only transaction and a least-privilege database role before it runs.

### [lean-recursive-remnant-preisach](https://github.com/mavasbel-research/lean-recursive-remnant-preisach) — formally verified hysteresis control
A Lean 4 and Mathlib formalization of Preisach hysteresis operators and recursive remnant control, with an executable simulation of the control loop and a four-tier test runner.

### [mcp-server-template](https://github.com/mavasbel-templates/mcp-server-template) — gated MCP server starter
A Python 3.15 MCP server starter with stdio transport, read-only tools by default, token-gated audited writes, SQLModel and Alembic persistence behind a dedicated port, and hexagonal architecture with two adapters per port.

### [non-relational-dbs-labs-setup](https://github.com/mavasbel-itam/non-relational-dbs-labs-setup) — multi-database lab environment
Notebook-driven cluster definitions for Cassandra, MongoDB, Hadoop, Hive, Spark, OpenSearch, Redis and Neo4j, with course-aligned datasets and exercises for the ITAM non-relational databases course.

---

## Credibility

**Selected publications**

- *Iterative Multiplexed Remnant Control of Preisach Operators with Coupled Inputs* — IFAC-PapersOnLine, 2025. [DOI](https://doi.org/10.1016/j.ifacol.2025.11.058)
- *Modeling and Analysis of Duhem Hysteresis Operators With Butterfly Loops* — IEEE Transactions on Automatic Control, 2023. [DOI](https://doi.org/10.1109/TAC.2023.3238177)
- *Multi-loop Hysteresis and Recursive Remnant Control* — PhD thesis, University of Groningen, 2022. [DOI](https://doi.org/10.33612/diss.215199709)
- *On the Characterization of Butterfly and Multiloop Hysteresis Behavior* — IEEE Transactions on Automatic Control, 2021. [DOI](https://doi.org/10.1109/TAC.2021.3109533)
- *Recursive Algorithm for the Control of Output Remnant of Preisach Hysteresis Operator* — IEEE Control Systems Letters, 2020. [DOI](https://doi.org/10.1109/LCSYS.2020.3009423)

**Teaching** — Adjunct professor at ITAM; database courses COM-12101 (relational) and COM-22102 (non-relational) with reproducible lab environments and student stream-consumer tooling.

**Research profiles** — [ORCID](https://orcid.org/0000-0001-6199-9813) · [ResearchGate](https://www.researchgate.net/profile/Marco-Vasquez-Beltran)

---

## Contact

Let's talk about your project — AI and LLM engineering, full-stack development, developer tooling, formal verification or mathematical modelling.

- Email: [m.a.vasbel@epistelabs.com](mailto:m.a.vasbel@epistelabs.com)
- Email: [m.a.vasbel@outlook.com](mailto:m.a.vasbel@outlook.com)
- LinkedIn: [marco-vasquez-beltran](https://www.linkedin.com/in/marco-vasquez-beltran/)
- Website: [mavasbel.github.io](https://mavasbel.github.io/)
