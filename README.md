# LumiNote — Turn PDFs into Interactive Learning Experiences

**LumiNote** is a document intelligence and learning platform that transforms PDFs into structured lectures, source-cited answers, study guides, and interactive quizzes.

It supports both text-based and scanned PDFs, processes documents asynchronously, and uses a local retrieval pipeline to keep learning outputs grounded in the original document. The default workflow runs without an external API key, with an optional Gemini integration behind a provider abstraction.

---

## Key Features

- **PDF Ingestion & OCR:** Validated PDF uploads, scanned-document OCR fallback, duplicate detection, and page-level metadata.
- **Document Intelligence:** Page-aware, heading-sensitive text chunking with configurable overlap.
- **Local Retrieval Pipeline:** Deterministic 384-dimensional feature-hash vectors, cosine similarity, and lexical relevance scoring.
- **Interactive Lectures:** Structured lessons with simpler explanations, examples, analogies, and deeper explanations.
- **Grounded Document Q&A:** Answers supported by retrieved document passages, with page-level citations and insufficient-evidence handling.
- **Automated Study Materials:** Generates structured study guides and scored quizzes.
- **Asynchronous Processing:** Background ingestion with job status polling and Server-Sent Events.
- **Persistence & Caching:** SQLite-backed document storage, artifact caching, and operational metrics.
- **Engineering & Testing:** Pytest suite, evaluation benchmarks, Docker Compose, and GitHub Actions CI.

---

## The Problem

Reading lengthy PDFs and converting them into useful study material takes time. Generic summaries can lose important context, while unsupported answers make it difficult to trust the results.

LumiNote addresses this by preserving document structure and page-level source information throughout ingestion and retrieval. The same retrieval pipeline powers lectures, study guides, quizzes, and document-based Q&A.

## How It Works

```mermaid
flowchart TD
    A[Upload PDF] --> B[Validation and Deduplication]
    B --> C[Text Extraction / OCR]
    C --> D[Page-aware Chunking]
    D --> E[Local Vector Index]
    E --> F[Similarity Retrieval]
    F --> G[Evidence-grounded Learning]
    G --> H[Interactive React Workspace]
```

FastAPI routes delegate to separate ingestion, retrieval, storage, and learning services. SQLite stores documents, chunks, vectors, and generated artifacts.

For more implementation details, see [Architecture](docs/architecture.md).

## AI & Retrieval Pipeline

LumiNote uses a lightweight local retrieval approach:

1. **Chunking:** Extracted content is divided into page-aware chunks while retaining section and source metadata.
2. **Vectorization:** A deterministic signed feature-hashing algorithm produces 384-dimensional vectors.
3. **Retrieval:** Cosine similarity is combined with lexical overlap to rank relevant chunks.
4. **Evidence Selection:** A configurable relevance threshold filters weak matches.
5. **Learning Generation:** Retrieved evidence is used to construct lectures, study guides, quizzes, and answers.
6. **Citation Handling:** Source metadata is retained so outputs can reference their originating pages.

The default implementation is extractive and does not depend on an external LLM. An `LLMProvider` abstraction and optional Gemini adapter provide a foundation for future model-backed generation.

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, Pydantic |
| Frontend | React 19, Vite, Tailwind CSS |
| Database | SQLite |
| Document Processing | pdfplumber, PyMuPDF, Tesseract |
| Retrieval | Feature Hashing, Cosine Similarity |
| Optional AI Integration | Google Gemini |
| Text-to-Speech | Edge TTS, gTTS |
| Testing | pytest |
| Deployment & CI | Docker, Docker Compose, GitHub Actions |

## Evaluation & Performance

The project includes a versioned benchmark for testing retrieval quality, citation accuracy, answer criteria, and retrieval latency.

Results recorded on September 10, 2026:

| Metric | Result |
|---|---:|
| Retrieval Hit@3 | 1.00 (3/3) |
| Top Citation Accuracy | 1.00 (3/3) |
| Answer Criteria Pass Rate | 1.00 (3/3) |
| Median Retrieval Latency | 0.114 ms |

A separate local performance snapshot, based on seven warm runs over the demo document:

| Operation | Median Time |
|---|---:|
| Extraction, chunking & embedding | 11.98 ms |
| Grounded lecture construction | 1.44 ms |

**Evaluation note:** These results are from a small, three-question demonstration benchmark. They are intended as regression checks, not claims of general-purpose RAG accuracy or production throughput.

## Getting Started

### Prerequisites

- Python 3.9+
- Node.js 22+
- Tesseract OCR (optional, for scanned PDFs)

### 1. Clone the repository

```bash
git clone https://github.com/bhoomiguptaaa/luminote.git
cd luminote
```

### 2. Set up the backend

```bash
python3 -m venv .venv
source .venv/bin/activate

pip install -r backend/requirements.txt
cp backend/.env.example .env

uvicorn backend.main:app --reload --port 8000
```

### 3. Set up the frontend

Open another terminal:

```bash
cd frontend

npm ci
cp .env.example .env

npm run dev
```

### 4. Launch the application

Open:

- **Application:** http://localhost:5173
- **API Documentation:** http://localhost:8000/docs

Upload the included demo document at `examples/learning-science-demo.pdf` to explore the learning workflow.

The default workflow does not require a Gemini API key.

## Running with Docker

```bash
docker compose up --build
```

The frontend runs on port `5173`, and the backend API runs on port `8000`. SQLite data persists through the configured Docker volume.

## Running Tests

```bash
source .venv/bin/activate

python -m pytest backend/tests -q
python -m evaluation.evaluate

npm --prefix frontend run build
```

The test suite covers document chunking, PDF processing, retrieval ranking and rejection, citation construction, artifact caching, API validation, and document ingestion-to-Q&A integration.

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/documents` | Upload and process a PDF |
| GET | `/documents` | Retrieve document library |
| GET | `/documents/{id}/status` | Check processing status |
| GET | `/documents/{id}/events` | Stream processing updates |
| GET | `/documents/{id}/lecture` | Retrieve structured lecture |
| GET | `/documents/{id}/study-guide` | Retrieve study guide |
| POST | `/documents/{id}/ask` | Ask document-based questions |
| GET | `/documents/{id}/quiz` | Generate a cited quiz |
| POST | `/documents/{id}/explain` | Generate alternative explanations |
| GET | `/metrics` | Retrieve operational metrics |
| GET | `/health` | Check service health |

## Project Structure

```text
luminote/
├── backend/
│   ├── main.py
│   ├── ingestion.py
│   ├── chunking.py
│   ├── retrieval.py
│   ├── learning.py
│   ├── storage.py
│   ├── models.py
│   ├── provider.py
│   └── tests/
├── frontend/
│   └── src/
├── evaluation/
├── examples/
├── docs/
├── .github/workflows/
├── Dockerfile
├── docker-compose.yml
└── README.md
```

## Engineering Decisions

- **Local-first retrieval:** Avoids mandatory API credentials and makes the default workflow reproducible.
- **Modular architecture:** Separates ingestion, retrieval, learning, storage, and API responsibilities.
- **Content-based deduplication:** Uses SHA-256 document hashes to avoid unnecessary repeated processing.
- **Evidence-based answers:** Rejects unsupported questions instead of presenting weak matches as reliable answers.
- **Explicit observability:** Tracks operational metrics without inventing token usage or cost estimates.

## Current Limitations

LumiNote is currently designed as a local, single-instance showcase application.

- Background jobs are not durable across process restarts.
- SQLite is intended for single-instance storage.
- The local feature-hash embedding is lexical rather than neural.
- Learning artifacts are currently extractive by default.
- Authentication, tenant isolation, rate limiting, malware scanning, and hosted object storage are not implemented.

The application should not be exposed directly to untrusted public uploads without additional security controls.

## Future Improvements

- Schema-constrained LLM-generated learning content.
- Groundedness verification for generated responses.
- Larger independently labeled retrieval evaluation datasets.
- Durable background job processing.
- Authenticated document ownership and multi-user support.

---

**Built with Python, FastAPI, React, and a local-first document retrieval pipeline.**
