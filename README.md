<div align="center">

# RAG-Powered Document Assistant

### Privacy-first Retrieval-Augmented Generation (RAG) assistant for grounded, citation-backed Q&A over PDFs using ChromaDB, FastAPI, and Ollama

[![Python](https://img.shields.io/badge/Python-3.10%E2%80%933.12-22D3EE?style=for-the-badge&logo=python&logoColor=F4F7FF&labelColor=060B16)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-3B82F6?style=for-the-badge&logo=fastapi&logoColor=F4F7FF&labelColor=060B16)](https://fastapi.tiangolo.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-10B981?style=for-the-badge&logo=ollama&logoColor=F4F7FF&labelColor=060B16)](https://ollama.ai/)
[![License](https://img.shields.io/badge/License-MIT-8B5CF6?style=for-the-badge&labelColor=060B16)](LICENSE)

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [API Reference](#api-reference) · [Getting Started](#getting-started) · [Tech Stack](#tech-stack)

</div>

---

## Overview

**RAG-Powered Document Assistant** is a fully local, privacy-preserving Retrieval-Augmented Generation system built for grounded, citation-backed question answering over university computer science PDFs. By retrieving relevant passages with **Sentence Transformers (`all-MiniLM-L6-v2`)** and **ChromaDB** and running **Ollama** locally, it eliminates external API dependencies and prevents hallucinations.

```text
Raw PDFs ──▶ PyPDF ──▶ Sliding-Window Chunks ──▶ all-MiniLM-L6-v2 ──▶ ChromaDB ──▶ Top-K Retrieval ──▶ Grounded Prompt ──▶ Ollama LLM ──▶ FastAPI ──▶ Streamlit UI
```

---

## Features

- **Strict Document Grounding**: System prompt forces the LLM to rely strictly on retrieved context and respond with *"I could not find this information in the provided documents."* when out of domain.
- **Granular Page-Level Citations**: Every retrieved chunk tracks `{document, page, chunk_id, relevance_score, snippet}` for instant verification.
- **100% Local & Private**: Runs locally with **Ollama** (`llama3:latest`, `phi3:mini`) and local embedding models—zero data leaves your machine.
- **Persistent Vector Store**: Indexed representations persist directly on disk in `backend/data/vector_store/`, removing cold-start rebuilds.
- **FastAPI Lifespan Architecture**: Heavy models and DB clients load once at startup for low per-query latency.
- **Interactive Streamlit UI**: Real-time health indicator badges, expandable citation cards, and adjustable `top_k` retrieval controls.
- **Production DevOps Ready**: Includes `pytest` suite, `Dockerfile`s, and `docker-compose.yml` orchestration.

---

## Architecture

```mermaid
flowchart TD
    subgraph Data_Pipeline ["Offline Data Ingestion & Indexing"]
        A["Raw PDFs (data/raw/*.pdf)"] --> B["PyPDF Text Extraction & Cleaning"]
        B --> C["Sliding-Window Chunking (800 / 150 overlap)"]
        C --> D["Sentence Transformers (all-MiniLM-L6-v2)"]
        D --> E[("ChromaDB Vector Store")]
    end

    subgraph Runtime_Serving ["Online Serving & Inference"]
        U["User"] -->|"Question"| F["Streamlit UI (:8501)"]
        F -->|"POST /query"| G["FastAPI Backend (:8000)"]
        G --> H["Retrieval Service"]
        H --> E
        E -->|"Top-K Chunks"| H
        H --> I["Grounded Prompt Builder"]
        I --> J["Ollama Local LLM (:11434)"]
        J -->|"Grounded Answer"| G
        G -->|"Answer + Citations"| F
    end
```

### Directory Structure

```text
RAG-Powered-Document-Assistant/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI app & lifespan initialization
│   │   ├── api/routes/query.py  # GET /health & POST /query routes
│   │   ├── core/config.py       # Pydantic Settings configuration
│   │   ├── schemas/query.py     # QueryRequest, QueryResponse, SourceItem
│   │   └── services/            # retrieval.py & generation.py
│   ├── data/vector_store/       # Persisted ChromaDB collection
│   ├── tests/test_query.py      # Pytest test suite
│   └── Dockerfile
├── frontend/
│   ├── app.py                   # Streamlit chat interface
│   ├── api_client.py            # HTTP client wrapper
│   └── Dockerfile
├── data/raw/                    # Source CS course PDFs (cs101–cs105)
├── notebooks/rag_pipeline.ipynb # End-to-end interactive notebook
├── evaluation/                  # evaluation_results.csv (12 test queries)
├── scripts/                     # Dataset generator & notebook runner
├── docker-compose.yml
└── requirements.txt
```

---

## API Reference

### `GET /health`
Verifies vector store readiness, total indexed chunks, and Ollama LLM reachability.

### `POST /query`
```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What are the four Coffman conditions for a deadlock?",
    "top_k": 3
  }'
```
Returns `{ answer, sources[], model, retrieval_count }`. Blank or whitespace-only queries are rejected with HTTP `422 Unprocessable Entity`.

### Evaluation Summary
Tested across 12 queries (10 in-domain factual/comparative + 2 adversarial out-of-domain) recorded in [`evaluation/evaluation_results.csv`](evaluation/evaluation_results.csv): **12/12 correct** with grounded refusals and zero hallucinations on out-of-domain questions.

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **API Framework** | FastAPI + Uvicorn | Async REST API & ASGI serving |
| **Validation** | Pydantic & Pydantic-Settings | Request validation & `.env` config |
| **Vector Store** | ChromaDB | Persistent cosine similarity search |
| **Embeddings** | Sentence Transformers (`all-MiniLM-L6-v2`) | 384-dim dense semantic vectors |
| **Local LLM** | Ollama (`llama3:latest`, `phi3:mini`) | Local inference engine |
| **Frontend** | Streamlit | Interactive chat UI with citations |
| **Testing & DevOps** | Pytest + Docker Compose | Automated tests & containers |

---

## Getting Started

### Prerequisites

- **Python** `3.10–3.12`
- **Ollama** installed from [ollama.ai](https://ollama.ai)

### Installation

```bash
# Clone repository
git clone https://github.com/martinwassimx/RAG-Powered-Document-Assistant.git
cd RAG-Powered-Document-Assistant

# Create virtual environment & install dependencies
python -m venv .venv
.venv\Scripts\activate          # Windows (or: source .venv/bin/activate)
pip install -r requirements.txt

# Copy environment configs
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

### Pull Local Model & Run

```bash
# Start Ollama and pull a model
ollama serve
ollama pull llama3:latest

# Terminal 1: FastAPI Backend (http://localhost:8000/docs)
cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Terminal 2: Streamlit Frontend (http://localhost:8501)
cd frontend
streamlit run app.py
```

### Docker & Testing

```bash
# Run with Docker Compose (requires Ollama on host)
docker compose up --build

# Run automated pytest suite
cd backend
pytest tests/ -v
```

---

## License

Released under the [MIT License](LICENSE).

---

<div align="center">

**[Portfolio](https://www.martinx.work/) · [GitHub](https://github.com/martinwassimx) · [LinkedIn](https://www.linkedin.com/in/martin-wassim/) · [Systemize EG](https://www.systemize-eg.tech/) · [Email](mailto:martinwassims@gmail.com)**

<sub>Built & maintained by <b>Martin Wassim</b> · © 2026</sub>

</div>
