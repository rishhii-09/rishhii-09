<div align="center">

# 𝓡𝓲𝓼𝓱𝓲 𝓟𝓪𝓽𝓮𝓵

`AI/ML Engineer` · `Generative AI` · `Multi-Agent Systems` · `LLM Infrastructure`

Mumbai, India

GitHub: [github.com/rishhii-09](https://github.com/rishhii-09) | LinkedIn: [linkedin.com/in/YOUR_LINKEDIN](https://www.linkedin.com/in/YOUR_LINKEDIN) | Email: [rishipatel092005@gmail.com](mailto:rishipatel092005@gmail.com)

</div>

---

## About

I design and ship LLM-powered systems end to end: agent orchestration, retrieval pipelines, model gateways, and the observability around them. I care about reliability, cost control and measurable results more than demos.

B.Tech in Electronics & Computer Science Engineering at Shah & Anchor Kutchhi Engineering College (2023–2027), CGPA 8.34.

## Focus Areas

| Area | What I work on |
|---|---|
| Agentic AI | Stateful multi-agent workflows, tool calling, bounded re-planning, fallback handling |
| Retrieval | Hybrid dense + keyword search, corrective RAG, GraphRAG for multi-hop reasoning |
| LLM Infrastructure | Multi-provider gateways, routing, retries, rate limits, budget enforcement |
| Observability | Prometheus metrics, structured logging, request tracing, cost and latency analytics |
| Applied ML | Ranking models, leakage-safe validation, baseline-first evaluation |

## Technical Skills

| Category | Stack |
|---|---|
| Languages | Python, C++, SQL, TypeScript |
| AI / ML | LangChain, LangGraph, RAG, Agentic AI, LLMs, Prompt Engineering, Scikit-learn, NumPy, Pandas, OpenCV, NLP |
| Backend | FastAPI, Django, REST APIs, LiteLLM, SQLAlchemy |
| Frontend | React.js, Streamlit, HTML, CSS |
| Data | MongoDB, PostgreSQL, MySQL, SQLite, Qdrant, Neo4j |
| Tools | Git, Docker, Prometheus, Ollama, n8n, Render, Vercel |

## Experience

**AIML Intern, FlyRank** · Remote · July 2026

- Built a content opportunity ranking system on 30,000 anonymized observations to prioritize pages for human review.
- Compared a rule-based baseline (search volume, CTR, average position) against Logistic Regression, Decision Tree and Random Forest models.
- Raised Precision@50 from 0.46 to 0.58 (about 26% over baseline) using client-level holdout validation with zero client overlap between train and test.
- Ran data leakage and validation audits, and turned model outputs into a human-reviewed action playbook with reason codes and review rules.

## Selected Projects

### [Retrivex](https://github.com/rishhii-09/Retrivex): Agentic Hybrid RAG Assistant

A LangGraph state machine that classifies each query and routes it to document retrieval, live web search (Tavily) or a direct LLM answer, so retrieval cost is only paid when needed.

- Hybrid retrieval combining Qdrant dense search with keyword search.
- Corrective loop: LLM relevance grading, query rewriting, bounded retries and web fallback to recover from weak retrieval.
- GraphRAG on Neo4j for entity-relationship retrieval and multi-hop reasoning.
- Full-stack delivery with FastAPI, Streamlit and MongoDB.

Stack: Python, LangChain, LangGraph, FastAPI, Qdrant, MongoDB, Neo4j, Streamlit, Groq

### [NexusAI](https://github.com/rishhii-09/Nexuss): LLM Gateway & Observability Platform

An OpenAI-compatible gateway over OpenAI, Anthropic, Gemini and Groq through LiteLLM, with a unified API, model routing, tool calling, vision and streaming.

- Reliability: retries and model fallbacks.
- Governance: API-key CRUD with revoke, per-key rate limiting and monthly USD budget enforcement.
- Observability: Prometheus metrics for request outcomes, latency, TTFT, tokens, estimated cost, retries and fallbacks, with bounded label cardinality.
- Operations: structured JSON logging, secret redaction and X-Request-ID correlation.

Stack: Python, FastAPI, LiteLLM, SQLAlchemy, PostgreSQL, SQLite, Prometheus

### [Agentic Travel Orchestrator](https://github.com/rishhii-09/Agentic-Travel-Orchestrator): Constraint-Aware Trip Planner

A LangGraph planner that generates multi-day itineraries using real-time place, weather, transport and cost data. [Live demo](YOUR_DEMO_URL)

- Deterministic Python budget validation with INR-first cost calculation, keeping financial logic separate from LLM reasoning for reliable totals.
- Cached graph instances, bounded tool and re-planning cycles, API caching, timeouts and fallbacks to cut redundant calls and improve reliability.

Stack: Python, LangGraph, LangChain, FastAPI, React, Node.js, MongoDB, Groq, Tavily, Google Places, OpenWeatherMap

Also see: [QueryMind](https://github.com/rishhii-09/QueryMind)

## Achievements

- **National IDE Bootcamp (AICTE), 2026:** Selected by the Ministry of Education for an entrepreneurship incubator to build a tech product and pitch the startup framework to venture capitalists.
- **Research Publication, 2025:** *SpecsCart: AI Full-stack Ecosystem Structure Integrated with Modern AI Frameworks*, presented at the National Conference on Data Science & AI (DASDA), SAKEC.
- **Applied ML Result:** Improved Precision@50 by about 26% over a rule-based baseline at FlyRank, validated with zero client overlap.

---

<div align="center">

Open to AI/ML and Generative AI internships and collaborations.

</div>
