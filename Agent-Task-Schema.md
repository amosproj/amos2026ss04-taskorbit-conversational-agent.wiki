# Agent Task Schema

The Agent Task JSON is the heart of TaskOrbit. It is the configuration file that defines everything about one agent and its task — the persona, the workflow steps, the pipeline providers, the tools, and the variables.

> **Schema file:** `agent_task.schema.json` (JSON Schema draft 2020-12)  
> **Schema version:** `1.0.0`

---

## Top-level structure

Every task JSON must have exactly three top-level fields:

```json
{
  "schema_version": "1.0.0",
  "task": { ... },
  "agent": { ... }
}
```

---

## `task` block

Describes the business task — what needs to happen, in what order.

```json
"task": {
  "name": "book_service_appointment",
  "description": "Collect caller details and book a plumbing appointment.",
  "required_inputs": [ ... ],
  "workflow_steps": [ ... ]
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Machine-readable task identifier |
| `description` | string | ✅ | Human-readable purpose |
| `required_inputs` | array | ✅ | Fields the agent must collect from the user |
| `workflow_steps` | array | ✅ | Ordered steps the agent executes |

### `required_inputs` items

Each input field the agent needs to collect:

```json
{
  "name": "caller_name",
  "type": "string",
  "required": true,
  "description": "Full name of the caller."
}
```

| Field | Type | Values |
|---|---|---|
| `name` | string | Field identifier |
| `type` | enum | `string`, `number`, `boolean`, `integer`, `date` |
| `required` | boolean | Whether the agent must collect this |
| `description` | string | Optional human description |

### `workflow_steps` items

Each step in the conversation flow:

```json
{
  "id": "collect-data",
  "action": "extract_required_fields",
  "description": "Collect name, phone, and preferred date.",
  "tool": "extract_data"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✅ | Unique step identifier (lowercase, hyphens) |
| `action` | string | ✅ | What the engine should do at this step |
| `description` | string | — | Human-readable step summary |
| `tool` | string | — | Tool to invoke at this step (if any) |

**Reserved action values** understood by the orchestration engine:

| Action | Behaviour |
|---|---|
| `send_first_message` | Returns `agent.first_message` directly — no LLM call |
| `end_call` | Stubs `end_call` tool and returns a closing message |
| anything else | Delegates to the LLM with full conversation history |

---

## `agent` block

Describes the agent — its identity, voice, LLM config, variables, and tools.

```json
"agent": {
  "agent_id": "front-desk-receptionist",
  "metadata": { ... },
  "instruction": "You are the receptionist for Mueller Plumbing...",
  "first_message": "Hi, thanks for calling Mueller Plumbing...",
  "variables": [ ... ],
  "pipeline": { ... },
  "tools": [ ... ]
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `agent_id` | string | ✅ | Unique identifier (lowercase, hyphens only) |
| `metadata` | object | ✅ | Display name + persona |
| `instruction` | string | ✅ | System prompt sent to the LLM |
| `first_message` | string | ✅ | Exact text for the opening turn |
| `variables` | array | ✅ | Session-scoped variables with defaults |
| `pipeline` | object | ✅ | STT, TTS, LLM provider config |
| `tools` | array | ✅ | Tools the agent can call |

### `pipeline` block

Configures which provider handles each stage:

```json
"pipeline": {
  "stt": { "provider": "deepgram", "model": "nova-3" },
  "tts": { "provider": "elevenlabs", "model": "eleven_multilingual_v2", "voice_id": "21m00Tcm4TlvDq8ikWAM" },
  "llm": { "provider": "openai", "model": "gpt-4o-mini" }
}
```

Each provider config has `provider` (string) and `model` (string) as required fields. TTS additionally accepts `voice_id`.

### `variables` items

Session-scoped variables seeded from defaults at conversation start:

```json
{ "name": "language", "type": "string", "default": "de" }
```

### `tools` items

Tools the agent can invoke during the workflow:

```json
{
  "name": "extract_data",
  "description": "Extracts caller details from conversation turns.",
  "parameters": [
    { "name": "caller_name", "type": "string", "required": true }
  ]
}
```

Tool `name` must match the `tool` field in the relevant workflow step exactly.

---

## Validation

The backend validates every task JSON against these Pydantic models on load. Invalid files return a `422 Unprocessable Entity` with a detailed error message pointing to the exact field that failed.

```bash
# Will fail with 422 if the JSON is invalid
curl -X POST http://localhost:8000/pipeline/run \
  -d '{"task_path": "tasks/invalid_task.json"}'
```

---

*See also: [Agent Task Example](Agent-Task-Example) · [Architecture — Code Components](Architecture-Code-Components)*
