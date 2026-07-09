# ArchiveAI

ArchiveAI is a document intelligence workspace for turning unstructured files into a searchable knowledge base. Upload documents, explore their structure, search across their contents, and chat with grounded, cited answers.

Built by Sevenbitlabs.

## What it does

- Ingests PDF, DOCX, PPTX, HTML, TXT, and Markdown files.
- Extracts content and document structure with Docling.
- Stores semantic document chunks in PostgreSQL with pgvector.
- Provides semantic search, document management, and structure exploration.
- Streams Gemini-powered, source-cited document Q&A over Server-Sent Events.
- Persists chat sessions in PostgreSQL.

## Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS, Zustand
- **API:** FastAPI and Uvicorn
- **AI:** LangGraph, LangChain, and Google Vertex AI Gemini
- **Document processing:** Docling
- **Data:** PostgreSQL and pgvector

## Prerequisites

- Python 3.11+
- Node.js 22+ with Corepack
- Docker and Docker Compose
- A Google Cloud project with Vertex AI enabled
- Local [Application Default Credentials](https://cloud.google.com/docs/authentication/provide-credentials-adc) for that project, for example `gcloud auth application-default login`

## Run locally

1. Create the backend environment file and set your Google Cloud project ID:

   ```bash
   cp backend/.env.example backend/.env
   ```

   Set `GOOGLE_CLOUD_PROJECT` in `backend/.env`. The remaining database defaults match the local Compose service.

2. Start PostgreSQL with pgvector:

   ```bash
   docker compose up -d
   ```

3. Start the API in a separate terminal:

   ```bash
   cd backend
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   uvicorn src.main:app --reload --port 8000
   ```

4. Start the frontend in another terminal:

   ```bash
   cd frontend
   corepack enable
   pnpm install --frozen-lockfile
   cp .env.example .env.local
   pnpm dev
   ```

Open [http://localhost:3000](http://localhost:3000). The API is available at [http://localhost:8000](http://localhost:8000), and its interactive reference is at [http://localhost:8000/docs](http://localhost:8000/docs).

`NEXT_PUBLIC_API_URL` defaults to `http://localhost:8000/api/v1`; change it in `frontend/.env.local` only when using a different API address.

## Development checks

Run the backend smoke check from the repository root:

```bash
python scripts/smoke_backend.py
```

Run the frontend checks from `frontend/`:

```bash
pnpm lint
NEXT_TELEMETRY_DISABLED=1 CI=1 pnpm build
```

## Repository layout

```text
backend/       FastAPI API, document processing, RAG agent, and persistence
frontend/      Next.js application
docker/        Local PostgreSQL/pgvector initialization
scripts/       Repository verification scripts
```

Runtime uploads, extracted Markdown, and document structures are stored under `backend/data/` and are intentionally excluded from version control. Local environment files are excluded too; never commit cloud credentials or database connection strings.

## License

Copyright 2026 Sevenbitlabs. This project is licensed under the [Apache License 2.0](LICENSE).
