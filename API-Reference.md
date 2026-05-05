# API Reference

Base URL (local): `http://localhost:8000`  
Auto-generated docs (Swagger UI): `http://localhost:8000/docs`  
OpenAPI JSON: `http://localhost:8000/openapi.json`

---

## Endpoints

### `GET /health`

Health check. Returns 200 if the backend is running.

**Response**
```json
{ "status": "ok" }
```

---

### `POST /pipeline/run`

Execute one turn of an orchestrated agent conversation.

- **First call** (no `session_id`): loads the task file, creates a new session, returns the agent's greeting.
- **Subsequent calls**: looks up the existing session, advances one workflow step, returns the agent's reply.

**Request body**

```json
{
  "task_path": "tasks/book_appointment.json",
  "session_id": "a3f2c1d0-...",
  "message": "My name is Ana"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `task_path` | string | ✅ | Path to the agent task JSON file, relative to the backend working directory |
| `session_id` | string | — | ID of an existing session. Omit to start a new conversation |
| `message` | string | — | The user's message for this turn. Omit on the very first call (greeting turn) |

**Response body**

```json
{
  "session_id": "a3f2c1d0-4b7e-4c2a-9f1d-3e8b5a6c7d9e",
  "reply": "Hi, thanks for calling Mueller Plumbing. How can I help you today?",
  "current_step": 1,
  "is_complete": false
}
```

| Field | Type | Description |
|---|---|---|
| `session_id` | string | UUID for this session — pass back on every subsequent turn |
| `reply` | string | The agent's response for this turn |
| `current_step` | integer | Zero-based index of the next step to execute |
| `is_complete` | boolean | `true` when all workflow steps have been completed |

**Error responses**

| Status | When |
|---|---|
| `404 Not Found` | `task_path` file does not exist |
| `422 Unprocessable Entity` | Task JSON fails schema validation |
| `500 Internal Server Error` | Engine error during turn execution |

---

## Planned endpoints (future sprints)

These endpoints are in the architecture diagram and will be implemented when the database and LiveKit layers are added.

### `POST /sessions`
Create a new conversation session and return its ID.

### `GET /sessions/{session_id}`
Get the current state of a session.

### `GET /sessions/{session_id}/history`
Get the full conversation history for a session.

### `POST /livekit/token`
Generate a LiveKit room token for a session (required for voice connection).

---

## Example — full conversation

```bash
# Turn 1: start session (no session_id, no message)
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{"task_path": "tasks/book_appointment.json"}'

# → { "session_id": "abc-123", "reply": "Hi, thanks for calling...", "current_step": 1, "is_complete": false }

# Turn 2
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{"task_path": "tasks/book_appointment.json", "session_id": "abc-123", "message": "I need to book an appointment"}'

# Turn 3
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{"task_path": "tasks/book_appointment.json", "session_id": "abc-123", "message": "My name is Ana, number 0171 555 1234, date next Monday"}'

# Turn 4: last step — is_complete will be true
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{"task_path": "tasks/book_appointment.json", "session_id": "abc-123", "message": "Yes that is correct"}'

# → { ..., "reply": "Thank you. Goodbye!", "is_complete": true }
```

---

*See also: [Getting Started](Getting-Started) · [Agent Task Schema](Agent-Task-Schema)*
