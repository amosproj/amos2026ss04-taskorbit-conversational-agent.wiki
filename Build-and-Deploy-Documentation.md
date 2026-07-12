# TaskOrbit Build & Deploy Documentation

**Issue:** [#74 Documentation](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/74)

This page is the developer-facing quick start for running TaskOrbit locally.
For deep dives, see:

- [CI/CD Configuration](CiCD-Configuration) — all 7 GitHub Actions workflows in detail
- [Cloud Deployment](Cloud-Deployment) — how the `prod` deployment, GCP auth, and Terraform infrastructure work
- [LiveKit Cloud Setup](LiveKit-Cloud-Setup) — full voice/LiveKit credential walkthrough
- [System Architecture](System-Architecture) — pipeline and backend structure

---

## Prerequisites

**Docker path (recommended):**
- Docker Desktop — handles Python, Node.js, and PostgreSQL automatically. No other runtimes required.
- Git

**Local development path (outside Docker):**
- Python 3.11
- Poetry — Python dependency and virtualenv manager
- Node.js 20 or later with npm
- Git

## Local Development

### Running the Full Stack with Docker

**Step 1. Clone the repository.**
```bash
git clone https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent.git
cd amos2026ss04-taskorbit-conversational-agent
```

**Step 2. Copy environment files.**
```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

Voice requires LiveKit Cloud credentials in `backend/.env` — see
[LiveKit Cloud Setup](LiveKit-Cloud-Setup) for how to get them. Without them,
the text path still works.

**Step 3. Start the stack.**
```bash
docker compose up --build
```

`docker-compose.yml` defines **8 services** with no profile gating, so this
single command starts all of them: `postgres` (host port **5435**, mapped to
container `5432` — deliberately offset to avoid clashing with a local Postgres
install), `backend` (FastAPI, `:8000`), `worker` (LiveKit voice agent,
`:8001`, exposes `/metrics`), `frontend` (Vite, `:5173`), `prometheus`
(`:9090`), `loki` (`:3100`), `promtail`, and `grafana` (`:3000`, anonymous
admin login — **dev only**, never expose this configuration outside your
machine).

**Step 4. Verify the backend.**
```bash
curl http://localhost:8000/health
```
Expected response: `{"status": "ok", "service": "taskorbit-backend", "version": "0.1.0"}`

**Step 5.** Open http://localhost:5173 to access the frontend. Grafana is at
http://localhost:3000 if you want to look at metrics/logs locally.

To stop: `docker compose down`

### Running the Backend Locally (Outside Docker)

```bash
docker compose up -d postgres
cd backend
poetry install
DATABASE_URL="postgresql://taskorbit:taskorbit@localhost:5435/taskorbit" \
  poetry run taskorbit-api --reload --port 8000
```

The `DATABASE_URL` override is required here: the default in `config.py`
points at port `5432` (correct for container-to-container traffic inside
`docker-compose`), but the host-exposed port is `5435`. `taskorbit-api` is
the same entrypoint used in CI (see [CI/CD Configuration](CiCD-Configuration)).

### Running the Frontend Locally (Outside Docker)

```bash
cd frontend
npm install
npm run dev
```

Frontend available at http://localhost:5173.

## Environment Variables

All credentials go in `backend/.env`. Never commit this file — it is gitignored.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string. Default: `postgresql://taskorbit:taskorbit@localhost:5432/taskorbit` — override to port `5435` when connecting from outside Docker (see above). |
| `OPENAI_API_KEY` / `OPENAI_MODEL` | OpenAI provider. Default model: `gpt-4o-mini` |
| `GOOGLE_API_KEY` / `GOOGLE_MODEL` | Google Gemini provider. Default model: `gemini-2.5-flash` |
| `OPENROUTER_API_KEY` / `OPENROUTER_MODEL` | OpenRouter provider (open-source models, free tier available) |
| `OLLAMA_BASE_URL` / `OLLAMA_MODEL` | Self-hosted Ollama provider. Empty `OLLAMA_BASE_URL` disables it. |
| `DEEPGRAM_API_KEY` / `DEEPGRAM_MODEL` / `DEEPGRAM_LANGUAGE` | Deepgram — can serve STT or TTS, per agent |
| `ELEVENLABS_API_KEY` / `ELEVENLABS_VOICE_ID` / `ELEVENLABS_MODEL` | ElevenLabs — can serve STT or TTS, per agent |
| `LIVEKIT_URL` / `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | LiveKit Cloud credentials — see [LiveKit Cloud Setup](LiveKit-Cloud-Setup) |

TaskOrbit supports **four** LLM providers (OpenAI, Google/Gemini, OpenRouter,
Ollama) selected per-agent, and **two** dual-capable STT/TTS providers
(Deepgram, ElevenLabs) also selected per-agent — see
[System Architecture §3–4](System-Architecture#3-llm-provider-layer) for how
provider selection works in code.

For the frontend, set `VITE_LIVEKIT_URL` in `frontend/.env.local` to the same LiveKit server URL.

## Database

TaskOrbit uses PostgreSQL 16 managed via SQLAlchemy (async) and Alembic.

Start the database:
```bash
docker compose up -d postgres
```

Run all pending migrations:
```bash
cd backend
poetry run alembic upgrade head
```

To generate a new migration after changing SQLAlchemy models:
```bash
cd backend
poetry run alembic revision --autogenerate -m "describe the change"
```

Review the generated file in `backend/migrations/versions/` before applying it.

## Testing

### Backend Tests

```bash
cd backend
poetry run pytest tests/ -v
```

All tests use mocks — no running database or external API keys required.

```bash
poetry run ruff check .
poetry run ruff format --check .
```

### Frontend Tests

```bash
cd frontend
npm run lint
npm run format:check
```

### Pre-commit Hooks

Install:
```bash
poetry -C backend run pre-commit install
cd frontend && npm install
```

Every commit automatically runs trailing whitespace checks, ruff lint and
format for Python, and ESLint and Prettier for TypeScript. If a hook
auto-fixes a file, the commit aborts — re-stage and re-commit. Full detail in
[CI/CD Configuration](CiCD-Configuration#pre-commit-hooks-recommended).

## CI/CD Pipeline

TaskOrbit runs **7** GitHub Actions workflows, not all of which fire on every
push. Full detail — triggers, jobs, troubleshooting — is in
[CI/CD Configuration](CiCD-Configuration).

| Workflow | Trigger | What it checks |
|---|---|---|
| `backend-lint.yml` | Every push/PR, all branches | `ruff check`, `ruff format --check`, `pytest` |
| `frontend-lint.yml` | Every push/PR, all branches | ESLint, Prettier `--check` |
| `start-web-service.yml` | Every push, all branches | Boots FastAPI + curls `/health`, `npm run build` |
| `validate-agent-configs.yml` | PR opened/synchronize/reopened | `scripts/validate_agent_configs.py` |
| `verify-sbom.yml` | Push to `main`/`prod`, PRs, manual | SBOM + legal-notices freshness (see below) |
| `benchmark.yml` | Push to `feature/benchmarking-environment`, manual | Dry-run of the benchmarking harness (#86) |
| `deploy.yml` | After `start-web-service.yml` succeeds on `prod`, manual | Builds & deploys to Cloud Run — see [Cloud Deployment](Cloud-Deployment) |

Branch protection on `main` requires `backend-lint.yml`, `frontend-lint.yml`,
and `start-web-service.yml` to pass before a pull request can be merged.

### SBOM generation

`verify-sbom.yml` installs [Syft](https://github.com/anchore/syft) and runs
`./scripts/generate-sbom.sh` to regenerate `Documentation/sbom.cyclonedx.json`
and `frontend/src/generated/legal-notices.json`, then fails the build if the
committed artifacts don't match what the script produces. The SBOM is
scripted and CI-enforced, not hand-maintained — see
[SBOM & Legal Notices](SBOM-&-Legal-Notices) for the full policy.

## Cloud Deployment

TaskOrbit deploys to Google Cloud Platform (region **`europe-west3`**) via
Terraform and a GitHub Actions workflow (`deploy.yml`). Full detail —
authentication, secrets, infrastructure, manual break-glass deploys — is in
[Cloud Deployment](Cloud-Deployment). Summary:

- `deploy.yml` triggers when `start-web-service.yml` completes successfully
  on the **`prod`** branch (not `main`), or via manual `workflow_dispatch`.
- It builds and pushes 3 images (`backend`, `frontend`, `grafana`) to
  Artifact Registry, then deploys 4 Cloud Run services (`taskorbit-backend`,
  `taskorbit-worker` — reusing the backend image, `taskorbit-frontend`,
  `taskorbit-grafana`).
- GCP authentication currently uses a static service-account key
  (`GCP_SA_KEY` secret). Workload Identity Federation is already provisioned
  in `terraform/modules/iam` but **not yet wired into `deploy.yml`** — this is
  a known, tracked migration, not the current behavior.
- Never push directly to `prod`. Merge feature branches to `main`, verify,
  then open a merge request from `main` to `prod`.
