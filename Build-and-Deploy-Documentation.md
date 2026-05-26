# TaskOrbit Build & Deploy Documentation

## Prerequisites

The following tools are required depending on which path you take.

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

**Step 3. Start the stack.**
```bash
docker compose up --build
```

This starts four services: PostgreSQL (port 5432), FastAPI backend (port 8000), React frontend (port 5173), and the LiveKit voice worker.

**Step 4. Verify the backend.**
```bash
curl http://localhost:8000/health
```
Expected response: `{"status": "ok", "service": "taskorbit-backend", "version": "0.1.0"}`

**Step 5.** Open http://localhost:5173 to access the frontend.

To stop: `docker compose down`

### Running the Backend Locally (Outside Docker)

```bash
docker compose up -d postgres
cd backend
poetry install
poetry run uvicorn taskorbit.api.main:app --reload --port 8000
```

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
| `DATABASE_URL` | PostgreSQL connection string. Default: `postgresql://taskorbit:taskorbit@localhost:5432/taskorbit` |
| `OPENAI_API_KEY` | OpenAI API key. Required when using the OpenAI provider. |
| `OPENAI_MODEL` | OpenAI model name. Default: `gpt-4o-mini` |
| `GOOGLE_API_KEY` | Google Gemini API key. Required when using the Gemini provider. |
| `GOOGLE_MODEL` | Gemini model name. Default: `gemini-2.5-flash` |
| `DEEPGRAM_API_KEY` | Deepgram speech-to-text key. |
| `DEEPGRAM_MODEL` | Deepgram model. Default: `nova-3` |
| `DEEPGRAM_LANGUAGE` | Language setting. Default: `multi` (auto-detect) |
| `ELEVENLABS_API_KEY` | ElevenLabs text-to-speech key. |
| `ELEVENLABS_VOICE_ID` | Voice ID. Default: `21m00Tcm4TlvDq8ikWAM` (Rachel) |
| `ELEVENLABS_MODEL` | TTS model. Default: `eleven_multilingual_v2` |
| `LIVEKIT_URL` | LiveKit server WebSocket URL (`wss://...`) |
| `LIVEKIT_API_KEY` | LiveKit API key. |
| `LIVEKIT_API_SECRET` | LiveKit API secret. |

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

The database schema includes: `conversations`, `conversation_messages`, `tool_executions`, `users`, `agent_configurations`.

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

Every commit automatically runs trailing whitespace checks, ruff lint and format for Python, and ESLint and Prettier for TypeScript. If a hook auto-fixes a file, the commit aborts — re-stage and re-commit.

## CI/CD Pipeline

Three GitHub Actions workflows run in parallel on every push and pull request.

| Workflow | File | What it checks |
|---|---|---|
| Backend Linting | `backend-lint.yml` | Python install, `ruff check`, `ruff format --check`, `pytest` |
| Frontend Linting | `frontend-lint.yml` | Node install, ESLint, Prettier `--check` |
| Start Web Service | `start-web-service.yml` | Boots FastAPI, curls `/health`, runs `npm run build` |

Branch protection on `main` requires all three pipelines to pass before a pull request can be merged.

## Cloud Deployment

TaskOrbit deploys to Google Cloud Platform via Terraform and GitHub Actions.

### Infrastructure

Provisioned by Terraform in the `terraform/` directory:
- **Cloud Run** — backend, frontend, and voice worker services
- **Cloud SQL** — PostgreSQL 16, private IP, regional HA, point-in-time recovery
- **Artifact Registry** — Docker image storage
- **Secret Manager** — all API keys stored as versioned secrets, never in container images
- **Cloud Scheduler** — stops Cloud SQL at 22:00 CET, restarts at 07:00 Monday-Friday

### Deployment Pipeline

Pushing to the `prod` branch triggers deployment:
1. GitHub Actions authenticates to GCP via Workload Identity Federation — no stored service account keys.
2. Docker images built with `--target prod` and pushed to Artifact Registry.
3. Cloud Run services updated to new image revisions.

Never push directly to `prod`. Merge feature branches to `main`, verify, then open a merge request from `main` to `prod`.

### Secrets

All sensitive values in GCP Secret Manager under prefix `taskorbit-`. To update a secret:
```bash
echo -n "new-value" | gcloud secrets versions add taskorbit-openai-api-key --data-file=-
```

### Manual Deployment (Break-glass)

```bash
gcloud auth login
gcloud auth configure-docker europe-west1-docker.pkg.dev
docker build --target prod \
  -t europe-west1-docker.pkg.dev/PROJECT/taskorbit/backend:manual ./backend
docker push europe-west1-docker.pkg.dev/PROJECT/taskorbit/backend:manual
gcloud run deploy taskorbit-backend \
  --image europe-west1-docker.pkg.dev/PROJECT/taskorbit/backend:manual \
  --region europe-west1
```

## LiveKit Cloud Setup

1. Sign in at cloud.livekit.io and create or select a project.
2. Go to **Settings → API Keys → Create key**. Copy the key and secret immediately — shown only once.
3. Find the WebSocket URL under **Settings → Project** (format: `wss://your-project.livekit.cloud`).
4. Add to `backend/.env`: