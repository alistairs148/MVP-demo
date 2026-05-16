# Healthcare Referral Coordinator Architecture

Original idea: Build a healthcare referral coordination agent that helps clinics prevent failed referrals.

## Components

- React frontend in `src/` for the demo workflow.
- FastAPI backend in `backend/` for health, planning, and intake endpoints.
- Postgres schema in `docs/DATABASE_SCHEMA.sql` for the first persistence pass.
- Pytest smoke tests in `tests/` for generated backend logic.

## Stack Decision

Frontend UI: React or Next.js, Backend API: FastAPI, Database: Supabase Postgres, Vector search: Supabase pgvector, Embeddings: NVIDIA llama-nemotron-embed-1b-v2, Reranking: NVIDIA llama-nemotron-rerank-1b-v2, Orchestrator reasoning: Nemotron reasoning model, GitHub integration: GitHub API or Octokit, Secrets: backend-only environment variables, TypeScript, Tailwind CSS, Python 3.12, Uvicorn, pytest, npm run build

## Implementation Steps

1. Create a minimal API entrypoint.
2. Add a deterministic agent core that mirrors the scoped MVP.
3. Document architecture, build evidence, and demo flow.
4. Commit generated files through the GitHub Agent.