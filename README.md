# HDFC Mutual Fund FAQ Assistant

A facts-first retrieval-augmented FAQ assistant for five HDFC mutual fund schemes, with a focus on grounded answers, clear source references, and safeguards against personalised investment advice.

> **Important:** This project is an educational information tool, not investment advice. It does not recommend buying, selling, or switching mutual funds. Users should verify scheme information against the official documents and consult a qualified professional for personal financial decisions.

## What the project does

The application retrieves relevant information from a defined corpus of scheme documents and uses that context to answer factual questions. A rule-based query classifier runs before retrieval to identify requests that should be refused or handled differently.

### Current capabilities documented in the project

- **Document ingestion:** fetches and parses source pages, builds a structured corpus, and chunks content for retrieval.
- **Local embeddings:** uses BGE-small embeddings through sentence-transformers by default.
- **Vector search:** stores and retrieves chunks with ChromaDB.
- **Query safeguards:** classifies queries into categories including factual questions, advisory requests, performance comparisons, personally identifiable information, and out-of-corpus questions.
- **Grounded responses:** assembles retrieved context before generation and provides source references in the chat UI.
- **API:** FastAPI endpoints for chat, health checks, and scheme listing.
- **Daily refresh:** an ingestion pipeline and scheduler configuration for refreshing the corpus.
- **Quality checks:** pytest suites covering parsing, chunking, retrieval, classification, API behaviour, UI and pipeline gates.

## Architecture

The documented request flow is:

1. Receive a question through the chat interface or API.
2. Classify the query before retrieval.
3. Refuse or redirect disallowed query types where appropriate.
4. Retrieve relevant scheme chunks from the ChromaDB index.
5. Assemble grounded context.
6. Generate an answer and validate it.
7. Return the answer with source references and a persistent disclaimer.

The ingestion flow is:

1. Fetch source pages (or use existing raw data in offline mode).
2. Parse pages into structured sections.
3. Chunk the sections.
4. Generate local embeddings.
5. Build or refresh the ChromaDB index.
6. Run validation and test gates.

## Technology

- Python
- FastAPI
- ChromaDB
- sentence-transformers / BGE-small (local embeddings)
- Groq (optional LLM generation)
- pytest
- HTML/JavaScript chat UI

## Quick start

The commands below follow the Windows/PowerShell workflow documented in this repository.

### 1. Create an environment and install dependencies

```powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
```

For the initial setup checks, the project also documents:

```powershell
.venv\\Scripts\\pip install -r requirements-phase0.txt
.venv\\Scripts\\python -m pytest tests/test_config.py -v
```

### 2. Configure environment variables

```powershell
copy .env.example .env
```

Local BGE embeddings are the default. Groq generation requires `GROQ_API_KEY`. `OPENAI_API_KEY` is only needed if you intentionally configure optional paid OpenAI embeddings. Never commit API keys or other secrets.

### 3. Build the corpus and index

```powershell
python scripts/fetch_raw.py
python scripts/build_corpus.py
python scripts/build_index.py --reset
```

If you already have raw source data and want to run ingestion offline:

```powershell
python -m ingestion.run_daily --skip-fetch
```

### 4. Run the application

```powershell
uvicorn app.main:app --reload --port 8000
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

The documented API routes include:

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/chat` | Submit a chat question |
| GET | `/api/health` | Check application health |
| GET | `/api/schemes` | List configured schemes |

## Testing

Run the full test suite from the repository root:

```powershell
python -m pytest -v
```

If the vector store is empty, build it first:

```powershell
python scripts/build_index.py --reset
python -m pytest -v
```

The repository also documents focused test groups for configuration, fetching, parsing, corpus creation, chunking, embeddings, ingestion, classification, retrieval, golden responses, the daily pipeline, scheduler and UI.

## Repository map

```text
app/          Application configuration, FastAPI routes and RAG components
ingestion/    Fetching, parsing, chunking, embedding and indexing pipeline
data/         Raw source data, parsed corpus and chunks
scripts/      Build, smoke-test, reindex and test utilities
scheduler/    Cron, Kubernetes CronJob and scheduler examples
tests/        Automated tests
docs/         Problem statement, implementation plan and supporting docs
ui/           Chat interface
```

Generated data and the local vector store may be ignored by Git; follow the repository's `.gitignore` and do not commit private source material or credentials.

## Safety and responsible use

- This tool is for factual educational information only.
- It is not a financial adviser and must not be presented as one.
- Do not use generated answers as the sole basis for investment decisions.
- Verify facts, dates, risk factors, fees and scheme details against current official documents.
- Treat retrieved documents and user prompts as untrusted input.
- Do not expose API keys, personal data, or confidential material in issues or logs.

## Current scope and limitations

The README and implementation plan describe support for five HDFC schemes. The project plan labels its documentation/deployment phase as planned. Before relying on this software in production, independently verify source freshness, retrieval quality, security configuration, rate limiting, deployment settings and the complete test suite.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Contributions should include tests or a clear explanation when tests are not applicable.

## Security

Please do not report vulnerabilities publicly with secrets or exploitable details. See [SECURITY.md](SECURITY.md) for responsible disclosure guidance.

## Licence

No licence file is currently included in this repository. Until the maintainer adds and commits a licence, do not assume that the code is available for reuse, redistribution or modification. See [Choose a Licence](https://choosealicense.com/) and confirm the intended terms before adding one.
