# ATLAS — Agentic RAG for Industrial Maintenance Knowledge

**ATLAS is a Python-based retrieval-augmented generation (RAG) system for asking technical questions about industrial equipment and maintenance documents.** It combines document ingestion, vector retrieval, a multi-stage agent workflow, source-linked answers, and an API with a browser interface.

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Project overview

Industrial maintenance information is often spread across equipment specifications, maintenance procedures, and technical documents. ATLAS provides a question-answering interface over an indexed document collection so a user can retrieve relevant passages and receive an answer with source references.

The system is built around a **planner → retriever → synthesizer → critic** workflow. The planner decides whether a query needs retrieval, synthesis, or refusal; the retriever finds relevant passages; the synthesizer drafts an answer with evidence references; and the critic reviews the draft against the retrieved evidence.

ATLAS is a portfolio engineering project and a document-grounded assistant. It is not a computerized maintenance management system (CMMS), a predictive-maintenance sensor platform, or a substitute for an equipment manufacturer's approved procedures.

## What it includes

- **Agentic RAG pipeline:** separate planning, retrieval, synthesis, and critique stages.
- **Technical document ingestion:** parsing, chunking, embedding, and indexing of supported documents.
- **Evidence-linked answers:** responses include source names and page or section references when available.
- **Interactive web interface:** browser chat, streamed responses, source viewing, and run-stage visibility.
- **FastAPI service:** synchronous chat, server-sent event streaming, health, source, and run-trace endpoints.
- **Local vector index:** SQLite persistence with NumPy-based similarity retrieval.
- **Provider integration:** Groq for language-model inference and Jina for remote embeddings, configurable through environment variables.
- **Operational safeguards:** query sanitization, injection-signal recording, output secret redaction, rate limiting, and structured run traces.
- **Repeatable evaluation support:** benchmark manifests and recorded provider fixtures for lower-cost deterministic replay.

## Current sample knowledge base

The tracked fallback corpus currently contains three sample files:

| File | Purpose |
|---|---|
| data/corpus/atlas-3-spec.txt | Demonstration specification for the fictional Atlas-3 centrifugal pump |
| data/corpus/atlas-5-spec.txt | Demonstration specification for the fictional Atlas-5 centrifugal pump |
| data/corpus/atlas-maintenance-manual.md | Demonstration maintenance, safety, and troubleshooting procedures |

The repository also includes a prebuilt SQLite index at data/atlas.db. The indexed database is a snapshot; its contents should not be confused with the three editable fallback files listed above. The Atlas-3 and Atlas-5 equipment names and specifications are demonstration data, not claims about real manufactured products.

**Important scope note:** the current tracked sample corpus is intentionally small. It demonstrates the retrieval and answer-grounding workflow; it is not yet a broad, independently validated industrial maintenance knowledge library. Users should inspect cited source material before applying technical guidance to real equipment.

## How the system works

1. A user submits a technical question.
2. Input sanitization and inspection run before the query enters the agent.
3. The planner determines whether to retrieve evidence, synthesize an answer, or refuse.
4. The retriever searches the indexed knowledge base.
5. The synthesizer drafts an answer with evidence references.
6. The critic reviews the draft and can request another pass.
7. The API returns an answer or refusal, along with citations and run information.

The critic is a review stage, not a mathematical proof that an answer cannot contain an error. The current implementation also has a graceful-degradation path when critic output cannot be validated; in that situation, the synthesizer's draft may be returned with the fallback recorded. Treat citations as a way to inspect the underlying evidence, not as a guarantee of correctness.

## Technology

| Area | Implementation |
|---|---|
| Language | Python 3.11+ |
| API | FastAPI, Uvicorn, Pydantic |
| Language models | Groq provider integration |
| Embeddings | Jina embeddings provider integration |
| Retrieval | NumPy similarity search and SQLite-backed index |
| Document processing | PDF, DOCX, HTML, Markdown, and text parsing dependencies |
| Observability | Structured logging and JSONL run traces |
| Interface | HTML, CSS, and JavaScript served by FastAPI |
| Deployment | Docker and Render Blueprint |

## Run locally

### Requirements

- Python 3.11 or newer
- API credentials for the providers you choose to use
- Git

### Install

    git clone https://github.com/bekalutamene160-byte/atlas.git
    cd atlas

    python -m venv .venv
    # Windows PowerShell:
    .venv\Scripts\Activate.ps1
    # macOS / Linux:
    # source .venv/bin/activate

    python -m pip install --upgrade pip
    pip install -e ".[dev]"

### Configure

Copy .env.example to .env and fill in the provider settings. ATLAS settings use the ATLAS_ prefix. The deployed Render Blueprint also declares the required Groq and Jina secrets as dashboard values; never commit real API keys.

Typical settings include:

- ATLAS_LLM_PROVIDER=groq
- ATLAS_GROQ_API_KEY=your_groq_key
- ATLAS_EMBEDDING_PROVIDER=jina
- ATLAS_JINA_API_KEY=your_jina_key

### Build or refresh the local index

    python -m atlas.ingestion.ingest --input data/corpus/ --output data/atlas.db

The repository contains a prebuilt index, so this step is only needed when you want to rebuild it from the tracked sample corpus or another supported document collection.

### Start the API

    uvicorn atlas.api.main:app --reload --port 8000

Open http://localhost:8000/ui. The API documentation is available at http://localhost:8000/docs.

## Evaluation and tests

The repository includes a compact six-case benchmark, an extended benchmark manifest, pytest tests, and a fixture provider that can record and replay model responses.

    # Run the test suite
    pytest

    # Inspect available evaluation options
    python -m atlas.eval.runner --help

    # Replay recorded provider fixtures when they are available
    python -m atlas.eval.runner --fixtures --fixture-mode replay

Benchmark manifests and historical baseline files are retained as development artifacts. They are not presented here as a current, independently reproduced accuracy score. Do not interpret an old baseline badge or historical JSON report as proof of current model quality.

## API surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Service and knowledge-base health |
| GET | /ui | Browser interface |
| GET | /docs | OpenAPI / Swagger documentation |
| GET | /sources | Indexed source list |
| GET | /sources/{filename} | Source viewing endpoint |
| POST | /chat | Non-streaming question answering |
| POST | /chat/stream | Server-sent event response stream |
| GET | /runs/{run_id} | Run trace for a completed or past query |

See the implementation and deployment files for the current request and response schemas.

## Deploy with Render

A Render Blueprint is provided in render.yaml; the service is built from the repository Dockerfile. Configure the ATLAS_GROQ_API_KEY and ATLAS_JINA_API_KEY secrets in the Render dashboard, then verify /health after deployment.

The deployment expects the bundled data/atlas.db to be present. Check that the health response reports a loaded knowledge base before testing chat. Render's free service can sleep while idle, so the first request after inactivity may be delayed.

See DEPLOYMENT.md for the deployment checklist.

## Limitations and responsible use

- The current tracked sample corpus is a small demonstration collection, not a comprehensive industrial reference library.
- Sample pump data is fictional. Do not use it as an operating specification for real equipment.
- Retrieval quality depends on the documents, parsing, chunking, and embedding configuration.
- Language-model output can be incomplete or incorrect, including when it includes citations.
- Critic review has a graceful-degradation path; not every returned answer necessarily passed a successful critic validation.
- The project does not connect to machine sensors, PLCs, CMMS/ERP systems, spare-parts inventory, or live equipment telemetry.
- Real deployments need a reviewed, licensed, version-controlled document corpus, access controls, monitoring, and domain-expert validation.

## License

Released under the MIT License. See LICENSE.

---

Built by **Bekalu Tamene**.
