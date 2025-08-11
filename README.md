# Local RAG Starter

A generic, local-only RAG stack using OpenWebUI, Ollama, and Chroma.
- Runs on localhost
- No cloud calls by default
- Bring your own documents without committing them to git

## Quick start
1. Install Docker Desktop.
2. Clone this repo.
3. Copy `.env.example` to `.env` and set `HOST_DOCS_DIR` to your docs folder.
4. `docker compose up -d`
5. Open http://localhost:${OPENWEBUI_PORT:-3000} and create a knowledge base from `/rag_data`.

## What this repo includes
- `docker-compose.yml` to run OpenWebUI + Ollama
- Read-only mount of your docs folder into the container
- Persistent Chroma index under `./data/openwebui`

## What this repo never includes
- Your documents
- Vector indexes
- Model caches
- Secrets

## Privacy stance
- Local by default. Services bind to 127.0.0.1.
- Narrow scope. Only files under `HOST_DOCS_DIR` are ingested.
- No egress in normal use. Models can be pulled once, then you may block outbound.
- Explicit sharing only. You can zip `./data/openwebui/chroma` to share a local corpus.

See `SECURITY.md` for the threat model and mitigations.
