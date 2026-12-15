# ConstructAI

[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688.svg)](https://fastapi.tiangolo.com)
[![Next.js](https://img.shields.io/badge/Next.js-15-black.svg)](https://nextjs.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791.svg)](https://www.postgresql.org)
[![Qdrant](https://img.shields.io/badge/Qdrant-1.12-red.svg)](https://qdrant.tech)
[![Docker](https://img.shields.io/badge/docker-ready-blue.svg)](https://docker.com)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**ConstructAI** is an AI-powered customer-support system for the **Vietnamese construction-materials domain**, serving customers, contractors/engineers, and sales staff. It answers questions about materials, prices, and build costs using the company's own documents and price announcements instead of model memory.

Each turn is routed before retrieval — exact SQL price lookup, document RAG, both, estimate flow, clarify, or general chat — so the LLM only enters a free tool-calling loop for open-ended questions, and every price or quantity is computed by deterministic Python. Knowledge lives in four fixed domain KBs (price announcements, vendor quotes, takeoff methodology, QCVN/TCVN) plus user-created KBs, all fed through one ingestion pipeline.

## 🚀 Features

### Core Capabilities

- **🧭 Deterministic request routing**: Chooses exact structured lookup, document RAG, mixed, estimate, clarify, or general chat before calling the LLM.
- **🧱 Construction-materials knowledge layer**: Four built-in domain KBs for price announcements, vendor quotes, takeoff methodology, and Vietnamese construction codes, plus user-created KBs.
- **📥 Unified ingestion pipeline**: Asynchronous upload → parse/chunk → optional OCR fallback → embed → Qdrant indexing → structured price extraction.
- **🔎 Hybrid retrieval**: Dense embeddings plus BM25 sparse vectors in Qdrant with Reciprocal Rank Fusion.
- **💰 Deterministic pricing & cost estimation**: SQL price lookup by material, region, and period; Python cost formulas; fixed-intent estimate forms.
- **🧰 Agentic tools & deep research**: Custom tool registry and tool-calling loop, MCP server/tools, and LangGraph-based deep research.
- **🎙️ Voice support**: Speech-to-text with `faster-whisper` / PhoWhisper and text-to-speech through OpenRouter.
- **🔐 Multi-user platform**: JWT authentication, OAuth2 with Google/GitHub, projects, notes, search, usage tracking, and conversation history.
- **📈 Monitoring & observability**: Prometheus metrics and Grafana dashboards.

## 📋 Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Request Flow](#request-flow)
- [Document Indexing Pipeline](#document-indexing-pipeline)
- [Construction-Materials Knowledge Layer](#construction-materials-knowledge-layer)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Makefile](#makefile)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [RAG Benchmark Results](#rag-benchmark-results)
- [License](#license)

## 🏗️ Architecture

![Architecture](docs/images/aaa.png)

ConstructAI is organized into the following cooperating areas:

- **Frontend — Next.js Web Application**: Chat interface, knowledge-base management, document upload, voice interaction, project management, research/web search, and user/auth management.
- **API Gateway — FastAPI (REST/SSE)**: Authentication and authorization, rate limiting, request validation, logging/tracing, and REST/SSE endpoints for chat, documents, KBs, search, research, and voice.
- **Backend Orchestration — Agentic RAG Engine**: Request understanding (conversation normalization, follow-up condensation, topic guard, scope resolution), request router, execution layer (structured lookup, hybrid RAG retrieval, agent tool loop, deep research), response generation (LLM, source attribution, SSE streaming), and persistence/observability.
- **Agent Tools — Deterministic & Domain Logic**: Material price lookup, material quantity estimation, construction cost calculation, concrete/mortar/masonry helpers, and other deterministic tools.
- **Ingestion (Async)**: Document upload, metadata validation, RabbitMQ `ingest_jobs` enqueue, ingestion worker, parsing/OCR, table extraction, chunking, dense + sparse embedding, indexing, and structured price extraction.
- **Data & Storage Layer**: PostgreSQL for relational data, Qdrant for vector embeddings, and RabbitMQ for ingestion queues.
- **External Services**: OpenRouter LLM gateway, Firecrawl web search/crawling, PhoWhisper speech-to-text, OpenAI text-to-speech, and MCP server (SSE) for tool integration.
- **Monitoring**: Prometheus for metrics scraping/storage and Grafana for dashboards and alerting.

## 🧰 Tech Stack

| Layer | Technology |
| --- | --- |
| **API** | FastAPI |
| **LLM / embeddings / vision** | OpenRouter |
| **Vector store** | Qdrant |
| **Relational store** | PostgreSQL 16 + SQLAlchemy + Alembic |
| **Job queue** | RabbitMQ |
| **STT** | `faster-whisper` / PhoWhisper |
| **Tool calling / MCP** | Custom `Tool` registry + tool-calling loop |
| **Deep research** | LangGraph |
| **Frontend** | Next.js 15 + React 19, Tailwind, Zustand |
| **Auth** | JWT + OAuth2 Google/GitHub |
| **Monitoring** | Prometheus + Grafana |

## 🔄 Request Flow

Every request enters `POST /api/v1/chat/stream` and is answered by the first matching path, so the main LLM only runs when no cheaper deterministic path applies.

```mermaid
flowchart TD
    REQ["Chat request"]

    subgraph PRE["1 · Pre-checks"]
        FORM{"Form submitted?"}
        COST["Cost tool"]
        ST{"Small talk?"}
        CANNED["Canned reply"]
        INTENT{"Estimate intent?"}
        FRM["Form request"]
    end

    subgraph CTX["2 · Query prep"]
        RESOLVE["Condense query"]
        TOPIC{"Off-topic?"}
        REFUSE["Refusal"]
    end

    subgraph ANS["3 · Answer"]
        ROUTER["Router"]
        PRICE{"Route"}
        SQL["SQL price lookup"]
        FOUND{"Price found?"}
        PRICEANS["Stream answer"]
        NOTFOUND["Not found"]
        LOOP["Tool-calling loop"]
        RAG["Hybrid RAG"]
    end

    DONE["SSE done + persist"]

    REQ --> FORM
    FORM -->|yes| COST
    FORM -->|no| ST
    ST -->|yes| CANNED
    ST -->|no| INTENT
    INTENT -->|yes| FRM
    INTENT -->|no| RESOLVE
    RESOLVE --> TOPIC
    TOPIC -->|yes| REFUSE
    TOPIC -->|no| ROUTER
    ROUTER --> PRICE
    PRICE -->|"price"| SQL
    SQL --> FOUND
    FOUND -->|yes| PRICEANS
    FOUND -->|no| NOTFOUND
    PRICE -->|"estimate or agent"| LOOP
    PRICE -->|"documents"| RAG

    COST --> DONE
    CANNED --> DONE
    FRM --> DONE
    REFUSE --> DONE
    PRICEANS --> DONE
    NOTFOUND --> DONE
    LOOP --> DONE
    RAG --> DONE
```

- **Pre-checks** — a submitted cost form runs the deterministic cost tool on the given numbers; small talk returns a canned reply with no LLM call; the fixed estimate intent returns a `form_request`, so the frontend renders the form instead of the model guessing parameters.
- **Query prep** — the message plus recent history is rewritten into one standalone query, so a follow-up is routed and retrieved on its real subject. The off-topic guard only runs when no KB, project, or skill is in scope.
- **Router** — decides before retrieval: `EXACT_STRUCTURED`, `DOCUMENT_RAG`, `MIXED`, `ESTIMATE`, `CLARIFY`, or `GENERAL_CHAT`.
- **Price paths** — SQL lookup by material, region, and period. A hit streams an answer built from the rows with tool source chips; a miss returns the deterministic not-found/ambiguous text (MIXED may add an explanation, never a number).
- **Other paths** — `ESTIMATE` or `mode=agent` retrieves context and runs the tool-calling loop; `DOCUMENT_RAG`/`GENERAL_CHAT` does hybrid retrieval and a single LLM stream.
- **Finish** — the SSE `done` event carries sources, route, and `rag_context`; the turn and token usage are then persisted.
- **Voice turns** skip the fixed-intent form check and start from the condensed standalone query.

## 📥 Document Indexing Pipeline

An upload never touches the database or Qdrant directly — it is queued, then processed by a worker that parses, chunks, embeds, and indexes the file.

```mermaid
flowchart TD
    UP["Upload"] --> SIZE{"Within 50 MB?"}
    SIZE -->|no| REJECT["400"]
    SIZE -->|yes| CFG["Read KB settings"]
    CFG --> PUB["Queue job"]
    PUB --> CONS["Consumer"]
    CONS --> DOC["Create document"]
    DOC --> PARSE["Parse + chunk"]
    PARSE --> EMPTY{"Chunks?"}
    EMPTY -->|"no (PDF)"| OCR["OCR fallback"]
    EMPTY -->|yes| CAP["Apply caps"]
    OCR --> CAP
    CAP --> EMB["Embed"]
    EMB --> QD["Upsert Qdrant"]
    QD --> ISP{"Price KB?"}
    ISP -->|no| OK["Mark done"]
    ISP -->|yes| EXT["Extract rows"]
    EXT --> PG["Insert material_prices"]
    PG --> OK
```

- **Upload** — `POST /api/v1/documents/upload/{kb_id}` rejects files over 50 MB (HTTP 400) and queues nothing.
- **Queue** — the job carries the file as base64 on RabbitMQ's `ingest_jobs` queue; the endpoint returns a `job_id` immediately (HTTP 202).
- **Consumer** — processes four jobs at a time and picks the price-extraction pipeline when the KB enables it, otherwise the standard one; the document row is created with status `processing`.
- **Parse and chunk** — PDF via PyMuPDF + pdfplumber tables, DOCX/TXT/MD via their own chunkers; token caps and the KB's table profile are applied to the result.
- **OCR fallback** — only for a PDF that produced no chunks: pages are rendered, vision OCR runs, and recovered tables are kept for price extraction.
- **Embed and index** — chunks are embedded in batches through OpenRouter and upserted into Qdrant with a dense vector plus a BM25 sparse vector.
- **Price branch** — tables are mapped to rows (column headers carried across continuation pages, units normalized) and bulk-inserted into `material_prices` with document, KB, region, and period.
- **Completion** — the document is marked done with its chunk count; any failed stage sets status `error` with the reason.

## 🧱 Construction-Materials Knowledge Layer

Every deployment ships with four fixed knowledge bases. Their identity is hardcoded and they start empty — documents are uploaded through the UI, same as any user-created KB.

| KB | Purpose |
| --- | --- |
| **Dự toán giá nhà** | Official Sở Xây dựng price announcements; the only KB that accepts structured price extraction. |
| **Báo giá doanh nghiệp** | Vendor price quotes — narrative RAG only. |
| **Kiến thức về VLXD cho kỹ sư** | Takeoff and cost-estimation methodology. |
| **Quy chuẩn & tiêu chuẩn xây dựng Việt Nam** | QCVN/TCVN construction codes. |

## 📋 Prerequisites

- Docker + Docker Compose v24+
- An OpenRouter API key ([openrouter.ai/keys](https://openrouter.ai/keys)) — required for chat, embeddings, OCR fallback, and TTS
- *(Optional)* NVIDIA GPU for faster local Whisper STT

## ⚡ Quick Start

```bash
git clone https://github.com/schaffen2004/ConstructAI.git
cd ConstructAI
bash scripts/setup.sh              # creates .env with random secrets
# edit .env — fill in OPENROUTER_API_KEY at minimum
docker compose up -d --build
```

| Service | URL |
| --- | --- |
| UI | http://localhost:3210 |
| API docs | http://localhost:8000/docs |
| RabbitMQ | http://localhost:15672 (guest / guest) |
| Qdrant | http://localhost:6333/dashboard |
| Prometheus *(monitoring profile)* | http://localhost:9090 |
| Grafana *(monitoring profile)* | http://localhost:3001 (admin / admin) |

The 4 system knowledge bases exist from the first migration but start **empty** — upload documents through the UI to populate them (see [Construction-Materials Knowledge Layer](#construction-materials-knowledge-layer)).

## 🛠 Makefile

```bash
make setup                      # first-time environment setup
make up / down / restart / logs / shell
make migrate / migrate-down / migrate-gen msg="..."
make test                       # pytest + coverage
make lint && make fmt           # ruff check + format
make monitoring                 # Prometheus + Grafana
```

## 📁 Project Structure

```text
ConstructAI/
├── app/
│   ├── api/v1/               # REST endpoints (auth, chat, documents, kb, search, research, voice)
│   ├── core/
│   │   ├── chunking/         # PDF / DOCX / TXT chunkers
│   │   ├── ingestion/        # Ingestion pipelines, OCR fallback, price_extractor
│   │   ├── construction/     # Deterministic cost-estimation formulas
│   │   ├── chat/             # Router, fixed-intent forms, price answer/lookup
│   │   ├── retrieval/        # Qdrant hybrid retriever
│   │   ├── llm/              # OpenRouter client + tool-calling loop
│   │   ├── research/         # LangGraph research graph
│   │   ├── voice/            # STT/TTS
│   │   ├── mcp/              # MCP server + tools
│   │   └── auth/             # JWT, OAuth, passwords
│   ├── db/                   # SQLAlchemy models/repos + Qdrant client
│   ├── monitoring/           # Prometheus metrics + middleware
│   └── queue/                # RabbitMQ publisher + consumer
├── web/                      # Next.js frontend
├── local-gpu-stt/            # Optional GPU STT server
├── seed_data/                # Reference PDFs — not auto-ingested, see Knowledge Layer
├── scripts/                  # setup.sh + one-off maintenance scripts
├── migrations/               # Alembic migrations
└── docker-compose.yml / Dockerfile
```

## ✅ Testing

```bash
make test        # pytest + coverage
make lint        # ruff check
make fmt         # ruff format
```

The project includes tests for chat routing, hybrid search, sparse retrieval, chunking, price extraction, document deletion, MCP/follow-up behavior, authentication, and health checks.

## 📊 RAG Benchmark Results

Evaluated on **500 questions** (252 price, 248 attribute) plus **70 unanswerable** ones, comparing table-aware **T1500** (2,252 chunks) against recursive **R1500** (790 chunks) under dense and hybrid (dense + BM25, RRF) retrieval, with `text-embedding-3-small` embeddings and `gpt-oss-20b` generation.

| Configuration | R@5 | EM overall | EM price | EM attribute |
| --- | ---: | ---: | ---: | ---: |
| T1500 dense | 343 (68.6%) | 251 (50.2%) | 159 (63.1%) | 92 (37.1%) |
| R1500 dense | 354 (70.8%) | 227 (45.4%) | 162 (64.3%) | 65 (26.2%) |
| T1500 hybrid | **410 (82.0%)** | **292 (58.4%)** | **196 (77.8%)** | **96 (38.7%)** |
| R1500 hybrid | 403 (80.6%) | 256 (51.2%) | 182 (72.2%) | 74 (29.8%) |

- **Hybrid retrieval is the biggest win**: +67 R@5 and +41 EM over dense, mostly on price questions.
- **Table-aware helps attribute questions** (Holm-adjusted significant), not price questions.
- **HTML is the best indexing representation**: R@5 343 vs 306 (key–value) vs 218 (verbalized).
- **Generation representation depends on the model** (Llama 3.1 8B prefers key–value), but every table-aware arm beats the recursive baseline by +24 to +52 EM.
- **Refusal is unchanged**: 44/70 vs 47/70 (`p = 0.66`).
- Metrics are proxy evidence hits (no gold row/cell IDs); results are single-turn with no tools.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
