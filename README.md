# Healthcare Referral Coordinator

Build a healthcare referral coordination agent that helps clinics prevent failed referrals.

## MVP Workflow

1. Capture the user's messy intake.
2. Turn the intake into a prioritized action plan.
3. Show the current work queue in the browser.
4. Serve the same plan from a FastAPI backend.
5. Keep a database schema ready for persistence.

## Stack

Frontend UI: React or Next.js, Backend API: FastAPI, Database: Supabase Postgres, Vector search: Supabase pgvector, Embeddings: NVIDIA llama-nemotron-embed-1b-v2, Reranking: NVIDIA llama-nemotron-rerank-1b-v2, Orchestrator reasoning: Nemotron reasoning model, GitHub integration: GitHub API or Octokit, Secrets: backend-only environment variables, TypeScript, Tailwind CSS, Python 3.12, Uvicorn, pytest, npm run build

## Run Locally

```bash
npm install
npm run dev
```

In another terminal:

```bash
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

## Test

```bash
pytest
```