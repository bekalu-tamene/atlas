# Deploy ATLAS to Render

This guide reflects the current repository configuration in render.yaml, Dockerfile, and src/atlas/config.py.

## Before deployment

Confirm that the repository contains:

- Dockerfile
- render.yaml
- pyproject.toml
- src/atlas/
- data/atlas.db
- data/corpus/

The prebuilt SQLite index at data/atlas.db is included in the repository and is used by the deployed service. The tracked fallback corpus currently contains three sample files: two fictional pump specification sheets and one maintenance manual. Do not describe this snapshot as an eight-document professional reference library; inspect the actual database and source files before publishing document or chunk counts.

## Create the Render service

1. Open the Render dashboard and choose **New → Blueprint**.
2. Connect the bekalutamene160-byte/atlas repository.
3. Render reads the root render.yaml and configures the Docker web service.
4. Provide the secret values described below.
5. Deploy and wait for the health check to pass.

The Blueprint uses the repository Dockerfile, sets ATLAS_DATA_DIR=/app/data, and configures /health as the health-check path.

## Environment variables

The current configuration uses the ATLAS_ prefix. The Render Blueprint already declares the provider names and secret placeholders. Set these in the Render dashboard:

| Variable | Purpose |
|---|---|
| ATLAS_GROQ_API_KEY | Groq API key for language-model inference |
| ATLAS_JINA_API_KEY | Jina API key for remote embeddings |

The Blueprint also sets ATLAS_LLM_PROVIDER=groq, ATLAS_EMBEDDING_PROVIDER=jina, and ATLAS_DATA_DIR=/app/data. Do not use the old unprefixed names GROQ_API_KEY or JINA_API_KEY for this repository unless the application configuration is deliberately changed.

Never commit real API keys or copy them into documentation, screenshots, or issue reports.

## Verify the deployment

After Render reports the service as live, open the service URL and check:

    GET /health
    GET /sources

Confirm that the health endpoint reports a loaded knowledge base and that the source list is non-empty before trying a chat request. Then open /ui and ask a question whose answer is present in the sample corpus, such as the maximum operating pressure for the Atlas-3 pump.

The expected demonstration fact is 5 MPa for the fictional Atlas-3 sample specification. This is test data, not a real equipment rating.

## Troubleshooting

### Knowledge base is empty

1. Confirm data/atlas.db is tracked in Git and present in the deployed image.
2. Check the startup logs for database-loading or ingestion errors.
3. Confirm ATLAS_DATA_DIR resolves to the directory containing the deployed data files.
4. Rebuild the index from the tracked sample corpus if needed:

    python -m atlas.ingestion.ingest --input data/corpus/ --output data/atlas.db

### Provider or embedding errors

- Confirm ATLAS_GROQ_API_KEY and ATLAS_JINA_API_KEY are configured as Render secrets.
- Confirm ATLAS_LLM_PROVIDER=groq and ATLAS_EMBEDDING_PROVIDER=jina.
- Review the service logs for provider rate limits, authentication failures, and timeout errors.

### Slow first request

Render's free web service may sleep while idle. The first request after sleep can take longer while the service starts. This is a hosting limitation, not evidence that retrieval is necessarily broken.

## Operational caution

ATLAS is a document-grounded portfolio assistant with a small demonstration corpus. Before using it with real equipment, ingest approved and current manuals, verify the source provenance and revision dates, review access controls, and have qualified maintenance personnel validate the answers and procedures.
