# API Reference

Base URL (local): `http://localhost:8000`
Auto-generated docs (Swagger UI): `http://localhost:8000/docs`
OpenAPI JSON: `http://localhost:8000/openapi.json`

All routes below are mounted with a `/v1` prefix except `/health`. There is no `/pipeline/run` and no `/sessions` router in the current backend — both were removed; conversations are addressed by `conversation_id`, not a `session_id`.

---

## Endpoint summary

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness probe |
| `POST` | `/v1/conversations/process` | **Main endpoint.** One conversation turn, full JSON response |
| `POST` | `/v1/conversations/stream` | One conversation turn, Server-Sent Events token stream |
| `POST` | `/v1/conversations` | Create a bare conversation, returns a new `conversation_id` |
| `GET` | `/v1/conversations` | List all conversations |
| `GET` | `/v1/conversations/{id}/history` | Full history: messages, tool executions, slot extractions |
| `GET` | `/v1/conversations/{id}/messages` | Messages only |
| `DELETE` | `/v1/conversations/{id}` | Permanently delete a conversation |
| `GET` | `/v1/agent-configs` | List saved agent configuration summaries |
| `POST` | `/v1/agent-configs` | Save a new agent configuration |
| `GET` | `/v1/agent-configs/{id}` | Load one configuration, full detail |
| `PUT` | `/v1/agent-configs/{id}` | Update a configuration in place |
| `DELETE` | `/v1/agent-configs/{id}` | Delete a configuration |
| `GET` | `/v1/user-agents` | Merged list — user's customized copies + untouched templates |
| `GET` | `/v1/user-agents/templates` | Raw default templates only |
| `POST` | `/v1/user-agents` | "Save as new" — always inserts a fresh agent |
| `PUT` | `/v1/user-agents/{id}` | Update-or-clone (copy-on-write against a template) |
| `DELETE` | `/v1/user-agents/{id}` | Delete the user's copy; agent reverts to template view |
| `POST` | `/v1/livekit/token` | Mint a signed LiveKit room access token |
| `POST` | `/v1/tts/synthesize` | Text → MP3 audio (ElevenLabs) |
| `POST` | `/v1/tts/synthesize-with-timestamps` | Text → MP3 + word-level timestamps |

For the full request/response schema of agent configuration persistence (`/v1/agent-configs`), see [Agent Configuration Management](Agent-Configuration-Management). For the `AgentConfig` object shape used in conversation requests, see [Agent Task Schema](Agent-Task-Schema).

---

### `GET /health`

Liveness probe used by Docker, the frontend, and tests.

**Response**
```json
{ "status": "ok", "service": "taskorbit-backend", "version": "0.1.0" }
```

---

### `POST /v1/conversations/process` — main endpoint

Process one turn of a conversation through the orchestration engine and persist the messages, tool execution, and any extracted slots. If `conversation_id` is omitted or unknown, the backend auto-creates a conversation and returns the new id — the frontend never has to call `POST /v1/conversations` first. If the agent config's `greeting` is set, it is persisted as the opening assistant message on that first call.

**Request body** — `ConversationRequest`

| Field | Type | Required | Description |
|---|---|---|---|
| `conversation_id` | string | — | Omit on the first turn; the server assigns and returns one |
| `agent_config` | [`AgentConfig`](Agent-Task-Schema) | ✅ | The full agent definition for this conversation |
| `messages` | array of `{role, content, timestamp?}` | ✅ | Conversation history including the newest user message |
| `current_intent_name` | string | — | Currently locked intent, if any |
| `selected_agent` | string | — | Currently routed agent, if any |
| `active_tool_id` | string | — | Tool awaiting completion, if any |
| `confirmation_id` | string | — | Echo of a pending `confirmation.confirmation_id` |
| `decision` | `"confirm"` \| `"reject"` | — | User's answer to a pending confirmation |
| `completed_workflow_steps` | array of string | — | Workflow blocks already completed |
| `dependency_configs` | object (agent id → `AgentConfig`) | — | Full configs for workflow dependency resolution |
| `manual_transfer` | `{target_agent_id?, target_agent_name?}` | — | UI-initiated handoff that bypasses intent detection |

**Response body** — `ConversationResponse`

| Field | Type | Description |
|---|---|---|
| `conversation_id` | string | Id for this conversation — pass back on every subsequent turn |
| `reply` | `{role, content, timestamp?}` | The agent's message for this turn |
| `tool_invoked` | object or `null` | The `ToolDefinition` that fired this turn, if any |
| `confirmation` | `{confirmation_id, action, description}` or `null` | Present when a tool requires user confirmation before running |
| `selected_intent` | string | Detected intent name |
| `selected_agent` | string | Agent that handled this turn |
| `intent_confidence` | float | Confidence score for `selected_intent` |
| `status` | enum | See status values below |
| `error` | string | Technical error detail (empty on success) |
| `extracted_slots` | object | Slot values extracted so far |
| `missing_slots` | array of string | Required slots not yet filled |
| `locked_intent_name` | string or `null` | Intent locked for the remainder of the conversation |
| `next_active_tool_id` | string or `null` | Tool expected to run next |
| `completed_workflow_steps` | array of string | Workflow blocks completed so far |
| `latency_ms` | object or `null` | Per-stage timings: `stt_processing, llm_call, llm_api, tool_call, tts_synthesis, total, voice_turn` (each nullable — unmeasured stages on the text path are `null`) |

**`status` values:** `success`, `clarification`, `confirmation_required`, `workflow_confirmation_required`, `handoff_blocked`, `rejected`, `ended`, `error`

**Example** — see [Agent Task Example](Agent-Task-Example) for a full worked request/response using a real `booking_agent` config.

**Error responses**

| Status | When |
|---|---|
| `422 Unprocessable Entity` | Request body fails `ConversationRequest` validation |
| `500 Internal Server Error` | Conversation could not be created, or a message failed to persist |
| `501 Not Implemented` | Orchestration engine raised `NotImplementedError` for this path |

---

### `POST /v1/conversations/stream`

Identical inputs to `/process`, but streams the reply token-by-token over Server-Sent Events instead of waiting for the full response. The user message is persisted immediately so it survives client disconnects; the assistant reply is persisted once the stream completes.

**Event schema**

```
data: {"type": "chunk", "text": "<token>"}
data: {"type": "done", "intent": "...", "status": "...", "selected_agent": "...",
        "slots": {...}, "missing_slots": [...], "conversation_id": "...",
        "locked_intent_name": "...", "next_active_tool_id": "...",
        "tool_invoked": {...} | null, "completed_workflow_steps": [...],
        "confirmation": {...} | null, "reply": "..."}
data: {"type": "error", "message": "<technical>", "reply": "<polite user-facing text>"}
```

On short-circuit paths (clarification, a confirmation prompt, a handoff block, or a manual transfer) no chunks are streamed — the full reply text is emitted as a single `chunk` event immediately before `done`.

---

### `POST /v1/conversations`

Create a bare conversation ahead of the first turn. Most callers don't need this — `/process` and `/stream` auto-create one when `conversation_id` is omitted.

**Response** (`201 Created`)
```json
{ "conversation_id": "3f2a1c9e-...", "started_at": "2026-07-12T10:00:00+00:00" }
```

---

### `GET /v1/conversations`

List all conversations, most recent first.

```json
{ "conversations": [ { "id": "...", "agent_name": "...", "started_at": "...", "ended_at": null } ] }
```

---

### `GET /v1/conversations/{id}/history`

Full history for one conversation: messages, tool executions, and slot extractions. `404` if the conversation doesn't exist.

### `GET /v1/conversations/{id}/messages`

Messages only, in order.

### `DELETE /v1/conversations/{id}`

Permanently deletes the conversation and all associated messages, tool executions, and slot extractions. Returns `204 No Content`; `404` if the conversation doesn't exist.

---

### `POST /v1/livekit/token`

Mint a signed LiveKit room-access JWT for the voice UI. Requires `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET` to be configured server-side (`503` if not). Accepts `identity`, `room`, optional `metadata` (capped at 4096 bytes serialized), and optional `agent_dispatch_name` to target a specific LiveKit Cloud agent.

### `POST /v1/tts/synthesize`

Returns raw MP3 audio (`audio/mpeg`) for `{text, voice_id?, model_id?}` via ElevenLabs. `503` if no ElevenLabs API key is configured; `502` if ElevenLabs itself errors.

### `POST /v1/tts/synthesize-with-timestamps`

Same as above but returns `{audio_base64, word_timestamps: [{word, start_time, end_time}]}` so a UI can highlight words as they're spoken.

---

## Agent configuration endpoints

See [Agent Configuration Management](Agent-Configuration-Management) for the full `/v1/agent-configs` contract (request/response bodies, error codes, worked curl examples).

`/v1/user-agents` is a separate, template-aware router:

- `GET /v1/user-agents` returns every agent visible to a user: their customized copies (`is_customized: true`) plus every active default template the user hasn't touched (`is_customized: false`). The list never shrinks as templates are added.
- `GET /v1/user-agents/templates` returns the raw default templates only (admin/debug view).
- `POST /v1/user-agents` always inserts a brand-new row ("Save as new") — it never modifies an existing agent.
- `PUT /v1/user-agents/{id}` does one of two things depending on what `{id}` is:
  - if it's the primary key of a row the user already owns, that row is updated directly;
  - if it's a template id, the template is cloned into a new row for that user on first save (copy-on-write; the template itself is never mutated), or the user's existing copy of that template is updated on subsequent saves.
- `DELETE /v1/user-agents/{id}` removes the user's customized copy only; the agent then reappears as the plain template in `GET /v1/user-agents`.

Both `agent-configs` and `user-agents` store the `config` field as an **opaque JSON blob** (`dict[str, Any]`) — it is not validated against the strict `AgentConfig` schema described in [Agent Task Schema](Agent-Task-Schema). That strict schema is the orchestrator's wire type, enforced only on `ConversationRequest.agent_config` in `/v1/conversations/process` and `/v1/conversations/stream`.

---

*See also: [Getting Started](Getting-Started) · [Agent Task Schema](Agent-Task-Schema) · [Agent Task Example](Agent-Task-Example) · [Agent Configuration Management](Agent-Configuration-Management) · [System Architecture](System-Architecture)*
