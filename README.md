# Document Intelligence | FastAPI

A lightweight document search and question-answering application that turns uploaded text into searchable information without a hosted language model.

**Portfolio focus:** Backend API design, information retrieval, local persistence and automated testing.

## Capabilities

- Ingest documents via JSON or UTF-8 text upload.
- Persist content and metadata locally.
- Rank documents using keyword relevance.
- Extract summaries and answers from source sentences.
- Interact with the API through a browser client or Swagger UI.

The retrieval and answer generation are deterministic, not embedding-based or generative. This makes the project inexpensive to operate and provides an interpretable baseline for future RAG experiments.

## Architecture

```mermaid
flowchart LR
    A[HTML / JavaScript client] --> B[FastAPI REST API]
    B --> C[Document service]
    B --> D[Intelligence service]
    C --> E[Local document repository]
    D --> E
    D --> F[Text analytics]
```

## Quick start

```bash
git clone https://github.com/karthikmk007/AI-Document_search-.git
cd AI-Document_search-
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
cd backend
uvicorn app.main:app --reload
```

Visit [Swagger UI](http://localhost:8000/docs). Open `frontend/index.html` from the repository while the API is running.

## API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /health | Health check |
| POST | /documents | Ingest text |
| POST | /documents/upload | Upload text file |
| GET | /documents | List documents |
| GET | /documents/{id} | Read document |
| DELETE | /documents/{id} | Delete document |
| POST | /search | Ranked keyword retrieval |
| POST | /documents/{id}/summary | Extractive summary |
| POST | /documents/{id}/qa | Extractive answer |

## Tests

From the **repository root**, run:

```bash
python -m pip install -r backend/requirements-dev.txt
python -m pytest backend/tests
```

The committed tests cover document persistence, retrieval ranking, summarization and question answering. See [test_services.py](backend/tests/test_services.py).

## Next engineering milestones

Add authenticated access, restricted CORS, structured persistence, semantic retrieval and a benchmark comparing keyword and embedding-based search. The current implementation is a local prototype, not a production-ready RAG service.
