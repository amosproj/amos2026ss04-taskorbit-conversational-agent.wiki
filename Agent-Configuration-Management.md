# API Reference — Agent Configuration

**Base URL (local):** `http://localhost:8000`

**Swagger UI:** http://localhost:8000/docs

**OpenAPI JSON:** http://localhost:8000/openapi.json

**Frontend (dev):** http://localhost:5173/config

The React app calls `/api/*`. Vite proxies those requests to the backend (see `frontend/vite.config.ts`).

Example: `GET /api/v1/agent-configs` → `GET http://localhost:8000/v1/agent-configs`

---

## Setup (required before testing)

1. Start PostgreSQL:

```bash
docker compose up postgres -d
```

2. Create env file (if missing):

```bash
cp backend/.env.example backend/.env
```

Ensure `backend/.env` contains:

```
DATABASE_URL=postgresql://taskorbit:taskorbit@localhost:5435/taskorbit
```

3. Run migrations:

```bash
cd backend && poetry run alembic upgrade head
```

4. Start the backend (restart after creating `.env`):

```bash
cd backend && poetry run taskorbit-api
```

5. Start the frontend:

```bash
cd frontend && npm run dev
```

---

## GET /health

Health check. Returns **200** if the backend is running.

**Response:**

```json
{
  "status": "ok",
  "service": "taskorbit-backend",
  "version": "0.1.0"
}
```

**Example:**

```bash
curl http://localhost:8000/health
```

---

## Agent configuration overview

**Base path:** `/v1/agent-configs`

Persist, load, update, and delete agent presets from the Agent Config page.

**GitHub issues:**

- [#47 Save Agent Configuration](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/47)
- [#51 Load Agent Configuration](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/51)
- [#52 Manage Agent Configuration](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/52)

**Storage:** PostgreSQL table `agent_configurations`

**Config payload:** The `config` field is opaque JSON matching the frontend AgentConfig shape (identity, instructions, pipeline, tools, confirmations, variables).

### Summary object (list responses)

Used by `GET /v1/agent-configs`. Does not include the `config` blob.

- `id` (string) — database id
- `name` (string) — display name / save label
- `created_at` (string, ISO 8601) — creation time
- `updated_at` (string or null) — last update time

### Detail object (single resource)

Used by GET one, POST, and PUT responses. Includes full config.

- `id` (string)
- `name` (string)
- `config` (object) — full agent configuration JSON
- `created_at` (string, ISO 8601)
- `updated_at` (string or null)

---

## GET /v1/agent-configs

List all saved agent configurations (summaries only).

**Used by:** Load agent dropdown (#51)

**Response:** `200 OK` — JSON array (newest first)

**Example response:**

```json
[
  {
    "id": "accd7ed5c06e4462a302772f30de3616",
    "name": "John Doe",
    "created_at": "2026-05-19T04:11:09.592904Z",
    "updated_at": null
  }
]
```

**Example request:**

```bash
curl http://localhost:8000/v1/agent-configs
```

---

## GET /v1/agent-configs/{config_id}

Load one saved configuration including the full `config` JSON.

**Used by:** Selecting an entry in the Load agent dropdown (#51)

**Path parameter:**

- `config_id` (string) — id from list or save response

**Response:** `200 OK` — detail object

**Example response:**

```json
{
  "id": "accd7ed5c06e4462a302772f30de3616",
  "name": "John Doe",
  "config": {
    "agent_id": "preet-agent",
    "name": "John Doe",
    "instructions": "# PERSONA\nYou are John Doe...",
    "first_message": {
      "type": "text",
      "text": "Hi there! I'm John from TechStore..."
    },
    "stt": { "provider": "deepgram", "model": "nova-3" },
    "llm": { "provider": "openai", "model": "gpt-4.1-mini" },
    "tts": {
      "provider": "elevenlabs",
      "model": "eleven_multilingual_v2",
      "voice_id": "21m00Tcm4TlvDq8ikWAM"
    },
    "tools": [],
    "confirmations": { "enabled": false, "rules": [] },
    "variables": []
  },
  "created_at": "2026-05-19T04:11:09.592904Z",
  "updated_at": null
}
```

**Error responses:**

- `404 Not Found` — unknown config_id

**Example request:**

```bash
curl http://localhost:8000/v1/agent-configs/accd7ed5c06e4462a302772f30de3616
```

---

## POST /v1/agent-configs

Create and persist a new agent configuration.

**Used by:**

- Save button when no agent is loaded (#47)
- Save as new when an agent is already loaded (#52) — always creates a new row

**Request body:**

```json
{
  "name": "John Doe",
  "config": {
    "agent_id": "preet-agent",
    "name": "John Doe",
    "instructions": "# PERSONA\n...",
    "first_message": { "type": "text", "text": "..." },
    "stt": { "provider": "deepgram", "model": "nova-3" },
    "llm": { "provider": "openai", "model": "gpt-4.1-mini" },
    "tts": {
      "provider": "elevenlabs",
      "model": "eleven_multilingual_v2",
      "voice_id": "21m00Tcm4TlvDq8ikWAM"
    },
    "tools": [],
    "confirmations": { "enabled": false, "rules": [] },
    "variables": []
  }
}
```

**Request fields:**

- `name` (string, required) — human-readable label, 1–200 characters
- `config` (object, required) — full frontend agent configuration JSON

**Response:** `201 Created` — detail object with new `id`

**Error responses:**

- `422 Unprocessable Entity` — invalid body (e.g. empty name)
- `500 Internal Server Error` — database error (e.g. missing migration)

**Example request:**

```bash
curl -X POST http://localhost:8000/v1/agent-configs \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","config":{"agent_id":"preet-agent","name":"John Doe","instructions":"# PERSONA\nTest"}}'
```

---

## PUT /v1/agent-configs/{config_id}

Update an existing configuration in place (same id).

**Used by:** Update button after loading an agent (#52)

**Path parameter:**

- `config_id` (string) — id of the loaded configuration

**Request body:**

```json
{
  "name": "John Doe Chriss",
  "config": {
    "agent_id": "preet-agent",
    "name": "John Doe Chriss",
    "instructions": "# PERSONA\nUpdated..."
  }
}
```

**Request fields:**

- `name` (string, optional) — new display name
- `config` (object, optional) — replacement config object

The frontend sends both fields on update.

**Response:** `200 OK` — updated detail object (`updated_at` is set)

**Error responses:**

- `404 Not Found` — unknown config_id
- `422 Unprocessable Entity` — invalid body

**Example request:**

```bash
curl -X PUT http://localhost:8000/v1/agent-configs/accd7ed5c06e4462a302772f30de3616 \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe Chriss","config":{"agent_id":"preet-agent","name":"John Doe Chriss","instructions":"# PERSONA\nUpdated"}}'
```

---

## DELETE /v1/agent-configs/{config_id}

Delete a saved configuration.

**Used by:** Trash icon in the Load agent dropdown (#52). The UI shows a browser confirmation dialog before calling this endpoint.

**Path parameter:**

- `config_id` (string) — id to delete

**Response:** `204 No Content` (empty body)

**Error responses:**

- `404 Not Found` — unknown config_id

**Example request:**

```bash
curl -X DELETE http://localhost:8000/v1/agent-configs/accd7ed5c06e4462a302772f30de3616 -i
```

---

## Example — full UI test flow

1. **Save** — `POST /v1/agent-configs` → note the returned `id`
2. **List** — `GET /v1/agent-configs` → see the saved name in the dropdown
3. **Load** — `GET /v1/agent-configs/{id}` → form fields repopulate
4. **Update** — `PUT /v1/agent-configs/{id}` → same id, updated content
5. **Save as new** — `POST /v1/agent-configs` again → second id in the list
6. **Delete** — `DELETE /v1/agent-configs/{id}` → `204`, entry removed from dropdown

**Frontend:** http://localhost:5173/config

**Interactive API docs:** http://localhost:8000/docs (tag: agent-configs)

---

## `/v1/user-agents` — merged template + customization flow

A second, template-aware persistence path alongside `/v1/agent-configs`. It backs the agent-config page's "built-in templates + your customizations" list and the copy-on-write "Save"/"Save as new" behavior.

**Base path:** `/v1/user-agents`

| Method | Path | Behavior |
|---|---|---|
| `GET` | `/v1/user-agents` | Merged list: the user's customized copies (`is_customized: true`) **plus** every active default template not yet customized (`is_customized: false`). Built-in templates always appear, so the list never shrinks. |
| `GET` | `/v1/user-agents/templates` | Raw default templates only (admin/debug view) — not user-specific. |
| `POST` | `/v1/user-agents` | Always inserts a brand-new row, independent of any template or currently-loaded agent — the correct target for "Save as new". |
| `PUT` | `/v1/user-agents/{id}` | Two paths depending on what `{id}` is: if it's the primary key of a row the user already owns, that row is updated directly; if it's a template id, the template is cloned into a new row on first save (copy-on-write — `{**template.config, **config_updates}` — the template itself is never mutated), or the user's existing copy of that template is updated on subsequent saves. |
| `DELETE` | `/v1/user-agents/{id}` | Deletes the user's customized copy only. The agent then reappears as the plain, unmodified template in `GET /v1/user-agents`. |

`GET /v1/user-agents` response shape (`UserAgentResponse`):

```json
{
  "id": "...",
  "template_id": "sales-agent",
  "name": "My Sales Bot",
  "config": { "...": "opaque JSON, same shape as /v1/agent-configs' config field" },
  "is_default": false,
  "is_customized": true
}
```

`user_id` is currently a dependency-injected value, not JWT-derived — see the route module's own note (`api/routes/user_agents.py`).

---

## #203 — Agent-transfer target dropdown

The `agent_transfer` tool editor in the Agent Config UI (`ToolsSection.tsx`, `AgentTransferEditor`) lets an admin pick transfer targets from a dropdown instead of typing raw ids:

- The dropdown is populated from `GET /v1/user-agents` (merged list — built-in templates and the user's customizations).
- Because a template and the user's customized copy of it are separate rows sharing the same underlying `config.agent_id`/`config.id`, entries are **deduplicated for display** by that shared "logical id" — `list_user_agents_merged` orders the user's own rows before templates, so the customized copy wins the dedup automatically when one exists.
- Selecting an entry stores the row's **stable, resolvable id** (`entry.id` — a hyphenated template slug like `sales-agent` for built-ins, or a UUID hex for custom agents) into `tool.targets` / `parameters.targets`. This is deliberately **not** `config.agent_id`/`config.id`, which are a separate field used only for `workflow_dependencies`/`allowed_handoffs` matching.
- This storage choice was confirmed against the backend's actual resolution logic (#212): both the auto-transfer regex normalization (`orchestration/__init__.py`) and the manual-transfer primary-key lookup (`get_agent_configuration_by_id` / `get_default_agent_template`) resolve transfer targets by this same row-level `id` — so what the dropdown stores is exactly what the backend can look up.
- If the agent list fails to load or is empty, the editor falls back to a free-text input for the target id.

---

## Other live endpoints (TaskOrbit)

These exist in the current backend but are separate from agent configuration:

- `POST /v1/conversations/process` — text conversation turn
- `POST /v1/livekit/token` — LiveKit room token for voice
- `POST /v1/tts/synthesize` — TTS fallback for typed input

For the always up-to-date contract, use Swagger: http://localhost:8000/docs

---

## Legacy note (older wiki pages)

Some older documentation referenced:

- `POST /pipeline/run` — not the current main API path
- `POST /livekit/token` without `/v1` prefix — now `POST /v1/livekit/token`

Prefer Swagger (`/docs`) over stale wiki text when in doubt.
