# API Reference

**Base URL (local):** `http://localhost:8000`

**Auto-generated docs (Swagger UI):** http://localhost:8000/docs  
**OpenAPI JSON:** http://localhost:8000/openapi.json

**Frontend dev proxy:** The React app calls `/api/*`, which Vite forwards to the backend (see `frontend/vite.config.ts`). Example: `GET /api/v1/agent-configs` → `GET http://localhost:8000/v1/agent-configs`.

**Database:** Agent configurations require PostgreSQL. Run migrations before using agent-config endpoints:

```bash
docker compose up postgres -d
cd backend && poetry run alembic upgrade head



---

## Block 1 — `GET /health`

```markdown
## GET /health

Health check. Returns **200** if the backend is running.

**GitHub:** General infrastructure (not tied to #47/#51/#52)

### Response

```json
{
  "status": "ok",
  "service": "taskorbit-backend",
  "version": "0.1.0"
}




---

## Block 2 — Agent configuration section header

```markdown
---

## Agent configuration (`/v1/agent-configs`)

Persist, load, update, and delete agent presets from the **Agent Config** page (`/config`).

| GitHub issue | User story |
|--------------|------------|
| [#47](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/47) | Save agent configuration |
| [#51](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/51) | Load agent configuration |
| [#52](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/52) | Manage agent configuration (update / delete) |

**Storage:** PostgreSQL table `agent_configurations`  
**Config payload:** Opaque JSON (`config` object) matching the frontend `AgentConfig` shape (identity, instructions, pipeline, tools, etc.).

### Shared response shapes

**Summary** (list responses — no `config` blob):

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Database UUID (hex, no dashes) |
| `name` | string | Display name / save label |
| `created_at` | string (ISO 8601) | Creation timestamp |
| `updated_at` | string \| null | Last update timestamp |

**Detail** (single resource — includes full config):

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Database id |
| `name` | string | Display name |
| `config` | object | Full agent configuration JSON |
| `created_at` | string (ISO 8601) | Creation timestamp |
| `updated_at` | string \| null | Last update timestamp |


### GET /v1/agent-configs

List all saved agent configurations (summaries only, no `config` body).

**Used by:** Load agent dropdown (#51)

**Response:** `200 OK` — JSON array of summaries (newest first)

```json
[
  {
    "id": "accd7ed5c06e4462a302772f30de3616",
    "name": "John Doe",
    "created_at": "2026-05-19T04:11:09.592904Z",
    "updated_at": null
  }
]