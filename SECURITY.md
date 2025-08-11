# Security and privacy

## Threat model
- Overbroad file access
- Accidental network egress
- Cloud backends enabled by mistake
- Logs containing sensitive content

## Mitigations
- Read-only bind of `${HOST_DOCS_DIR}` to `/rag_data` in the container
- Services bound to 127.0.0.1 only
- Use local backends (Ollama). Do not configure remote model APIs
- Keep logs local and minimal. Do not commit logs

## Definition of done (privacy)
- No documents or indexes committed to git
- `netstat` shows listeners only on 127.0.0.1
- Normal Q&A generates no outbound traffic
- Removing a doc and reindexing removes it from results
