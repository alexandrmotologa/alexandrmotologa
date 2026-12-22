# Alexandr Motologa

### Senior AI Engineer & Automation Architect | RAG, pgvector, LangGraph, Guardrails & n8n

Senior AI Engineer building production RAG systems (`pgvector`, `Qdrant`, Hybrid Search, Reranking, PostgreSQL RLS), stateful LangGraph workflows, deterministic LLM guardrails, model evaluation pipelines, enterprise n8n automations, mobile growth tooling, and SaaS products (15+ shipped MVPs across 5+ years at EazyCode). Founder of MTLG Labs.

[mtlg.site](https://mtlg.site) • [mtlglabs.space](https://mtlglabs.space) • [LinkedIn](https://www.linkedin.com/in/alexandr-motologa/)

---

## Featured AI Systems & Live Interactive Demos

| Project | Live Demo | Stack & Focus | Description |
|:---|:---|:---|:---|
| **[graphops](https://github.com/alexandrmotologa/graphops)** | [Vercel Studio](https://graphops-psi.vercel.app) | Python 3.12, FastAPI, LangGraph, pgvector | Stateful multi-agent supervisor runtime with PostgreSQL checkpointing, hybrid `pgvector` + `tsvector` policy RAG, `interrupt()` HITL gates, and time-travel thread forking. |
| **[reranklab](https://github.com/alexandrmotologa/reranklab)** | [Vercel Bench](https://reranklab.vercel.app) | Python 3.12, FastAPI, pgvector, BM25 | Four-pipeline retrieval and reranking benchmark comparing Dense Vector, BM25/`tsvector`, Hybrid RRF, and Contextual Retrieval with `Recall@K`, `MRR`, and `NDCG@K`. |
| **[tenantrag](https://github.com/alexandrmotologa/tenantrag)** | [Vercel Gateway](https://tenantrag.vercel.app) | PostgreSQL RLS, pgvector, tsvector, FastAPI | Multi-tenant RAG gateway combining Row-Level Security, HNSW, and GIN full-text search via Reciprocal Rank Fusion with a 12-assertion cross-tenant leak test suite. |
| **[temporag](https://github.com/alexandrmotologa/temporag)** | [Vercel Archive](https://temporag.vercel.app) | PostgreSQL daterange, GiST, pgvector | Bi-temporal versioned RAG with `as-of` queries, recency decay scoring, expired-clause suppression, and deterministic policy version diffs. |
| **[sqlrag](https://github.com/alexandrmotologa/sqlrag)** | [Vercel Router](https://sqlrag-two.vercel.app) | PostgreSQL, MySQL, sqlglot, pgvector | Dual-plane hybrid query router fusing AST-verified read-only SQL with entity-scoped `pgvector` HNSW document retrieval. |
| **[n8n-nodes-guardrails](https://github.com/alexandrmotologa/n8n-nodes-guardrails)** | [Vercel Playground](https://n8n-nodes-guardrails-playground.vercel.app) | TypeScript, n8n, AES-256-GCM | Zero-leak bidirectional PII masking vault, multilingual prompt injection defense, spend circuit breaker, and GDPR audit engine for n8n AI workflows. |
| **[n8n-enterprise-ai-pack](https://github.com/alexandrmotologa/n8n-enterprise-ai-pack)** | [Vercel Cockpit](https://n8n-enterprise-ai-pack.vercel.app) | n8n, pgvector, Qdrant, Slack HITL | Enterprise n8n automation workflows with 3-way invoice matching, continuous pgvector/Qdrant RAG memory, and Slack human-in-the-loop approvals (HMAC-SHA256). |
| **[evalarena](https://github.com/alexandrmotologa/evalarena)** | [Vercel Demo](https://evalarena-green.vercel.app) | React 19, SQLite, Go | Self-hosted pairwise blind model evaluation arena comparing LLM quality, latency, and cost-efficiency on a live Pareto frontier. |
| **[promptevolve](https://github.com/alexandrmotologa/promptevolve)** | [Vercel Sandbox](https://promptevolve.vercel.app) | WebAssembly, Go, LLM Evals | Automated prompt evolution compiler and few-shot optimizer with statistical gating, clause ablation, and cost-per-million call projections. |
| **[swarmpulse](https://github.com/alexandrmotologa/swarmpulse)** | [Vercel Simulator](https://swarmpulse-gules.vercel.app) | WebAssembly, OTLP, Go | Real-time multi-agent observability proxy, loop and deadlock detector, time-travel trace scrubber, and circuit breaker for LLM swarms. |
| **[mcp-studio](https://github.com/alexandrmotologa/mcp-studio)** | [Web Portal](https://mcp.mtlglabs.space) | Electron, React 19, MCP | Desktop IDE and testing workbench for the Model Context Protocol with JSON Schema inspection and config exports for Claude and Cursor. |
| **[oneira](https://www.oneira.space)** | [Live App](https://www.oneira.space) | Next.js, Gemini, Android Kotlin | AI emotional wellbeing product shipped across web (Next.js, Firebase) and native Android on Google Play. |
| **[asocraft](https://github.com/alexandrmotologa/asocraft)** | [CLI & Specs](https://github.com/alexandrmotologa/asocraft) | TypeScript, Zod, Fastlane | Automated multi-language App Store & Google Play ASO localization pipeline with strict character limits and Fastlane export. |

---

## Open source contributions

- **[diskwatch](https://github.com/alexandrmotologa/diskwatch)**: Contributed Windows cross-platform support to an open-source real-time storage diagnostic tool originally written for Linux and macOS.

---

## Core tech stack

- **RAG, Search & Retrieval:** Production RAG Pipelines, Hybrid Search (`pgvector` HNSW + `tsvector` GIN + RRF), Contextual Retrieval, Reranking, Bi-Temporal `daterange` (GiST), Row-Level Security (RLS), Dual-Plane SQL + RAG
- **AI Security, Guardrails & Evals:** Reversible PII Vaulting (AES-256-GCM), Prompt Injection Defense, Spend Circuit Breakers, LLM Preference & Regression Evals, LangSmith, OpenTelemetry (OTLP)
- **Workflow Automation & Orchestration:** LangGraph (StateGraph, Checkpointers, HITL `interrupt()`), n8n (Docker & Custom Nodes), Model Context Protocol (MCP), Claude / OpenAI / Gemini APIs, Zod & Pydantic v2, Slack HITL, Fastlane
- **Full-Stack & Languages:** TypeScript, JavaScript, Node.js, Python 3.12 (FastAPI), React 19, Next.js, TailwindCSS, Go, WebAssembly (WASM)
- **Databases & Vector Storage:** PostgreSQL, MySQL, pgvector, Qdrant, Supabase, Firebase, SQLite
- **SaaS & Product Delivery:** 15+ Production SaaS MVPs, Stripe Connect, RBAC, Bubble.io & Custom JS/Node.js Plugins, Electron, Android (Kotlin, Jetpack Compose), Docker, Vercel, GitHub Actions CI/CD

**Verified Credentials:** Anthropic (`Claude Code in Action`, `AI Capabilities and Limitations`, `Building with the Claude API`, `MCP: Advanced Topics`, `Claude on Google Cloud`), LangChain Academy (`Introduction to Deep Agents`, `Improving Agents With Evals`, `Introduction to LangGraph - Python`, `Introduction to LangChain - Python`), OpenAI (`Agents and Workflows`), Microsoft (`GitHub Foundations & Copilot Fundamentals`, Azure AI credentials), and Certified Bubble Developer.

---

## Connect

- LinkedIn: [linkedin.com/in/alexandr-motologa](https://www.linkedin.com/in/alexandr-motologa/)
- Personal Hub: [mtlg.site](https://mtlg.site)
- Software Lab: [mtlglabs.space](https://mtlglabs.space)
- NPM Packages: [npmjs.com/~mtlg](https://www.npmjs.com/~mtlg)
- Google Play: [MTLG Labs](https://play.google.com/store/apps/developer?id=MTLG+Labs)
