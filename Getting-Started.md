# Getting Started

How to get TaskOrbit running locally from scratch.

---

## Prerequisites

| Tool | Version | Install |
|---|---|---|
| Docker | 24+ | https://docs.docker.com/get-docker |
| Docker Compose | v2 | Included with Docker Desktop |
| Python | 3.11 | https://python.org |
| Poetry | 1.8+ | `curl -sSL https://install.python-poetry.org \| python3 -` |
| Node.js | 20+ | https://nodejs.org |

---

## 1. Clone the repo

```bash
git clone https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent.git
cd amos2026ss04-taskorbit-conversational-agent
```

---

## 2. Start the full stack (Docker)

```bash
docker compose up --build
```

This starts:
- **PostgreSQL** on port `5432`
- **Backend** (FastAPI) on port `8000`
- **Frontend** (Vite) on port `5173`

---

## 3. Run the backend locally (without Docker)

```bash
cd backend
poetry install
poetry run uvicorn taskorbit.api.main:app --reload --port 8000
```

Check it's alive:
```bash
curl http://localhost:8000/health
```

---

## 4. Run the test suite

```bash
cd backend
poetry run pytest tests/ -v
```

Expected output — all tests passing:
```
tests/test_task_loader.py::test_load_valid_task              PASSED
tests/test_task_loader.py::test_load_missing_file            PASSED
tests/test_task_loader.py::test_load_invalid_json            PASSED
tests/test_engine.py::test_first_turn_returns_first_message  PASSED
tests/test_engine.py::test_session_marked_complete           PASSED
... (16 total)
```

---

## 5. Try the pipeline endpoint

The sprint 1 pipeline runs entirely without API keys — it uses a stubbed LLM response.

**First call — starts a new session, returns the agent greeting:**

```bash
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{
    "task_path": "tasks/book_appointment.json"
  }'
```

Response:
```json
{
  "session_id": "a3f2c1d0-...",
  "reply": "Hi, thanks for calling Mueller Plumbing. How can I help you today?",
  "current_step": 1,
  "is_complete": false
}
```

**Subsequent calls — continue the conversation:**

```bash
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{
    "task_path": "tasks/book_appointment.json",
    "session_id": "a3f2c1d0-...",
    "message": "My name is Ana and I need to book a plumbing appointment"
  }'
```

---

## 6. Run the frontend locally

```bash
cd frontend
npm install
npm run dev
```

Frontend available at `http://localhost:5173`.

---

## Environment variables

Create a `backend/.env` file for local development. Required variables:

```env
# Database (used by Docker Compose automatically)
DATABASE_URL=postgresql://taskorbit:taskorbit@localhost:5432/taskorbit

# Sprint 2 — add these when API keys are available
# OPENAI_API_KEY=sk-...
# DEEPGRAM_API_KEY=...
# ELEVENLABS_API_KEY=...
# LIVEKIT_URL=...
# LIVEKIT_API_KEY=...
# LIVEKIT_API_SECRET=...
```

> ⚠️ **Never commit API keys to the repo.** The `.env` file is in `.gitignore`.

---

## Common issues

**`poetry: command not found`**  
Add Poetry to your PATH: `export PATH="$HOME/.local/bin:$PATH"`

**`docker compose up` fails on port 5432**  
A local Postgres may already be running. Stop it: `sudo service postgresql stop`

**Backend starts but `/pipeline/run` returns 404 for task file**  
Make sure the `task_path` value is relative to where the backend process runs. Use `tasks/book_appointment.json` and ensure the file exists under `backend/tasks/`.

---

*See also: [API Reference](API-Reference) · [Agent Task Example](Agent-Task-Example)*
