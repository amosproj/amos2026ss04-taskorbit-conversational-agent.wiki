# Agent Task Schema

This page documents the **`AgentConfig`** Pydantic schema — the strict, validated shape the orchestration engine expects on `ConversationRequest.agent_config` for `POST /v1/conversations/process` and `POST /v1/conversations/stream`.

> **Source of truth:** `backend/src/taskorbit/types.py` (class `AgentConfig` and its sub-models). This module is the single source of truth for every data structure exchanged between the API layer, orchestration engine, agents, and tools, and it mirrors the `AgentConfig` TypeScript type in `frontend/src/types/agentConfig.ts`.

> **This is not the same object as the opaque `config` blob** stored by `POST /v1/agent-configs` or `POST /v1/user-agents`. Those two endpoints persist whatever JSON the frontend sends as `dict[str, Any]`, with no schema enforcement — see [Agent Configuration Management](Agent-Configuration-Management). The frontend adapts that wider shape down to the strict `AgentConfig` below (via `conversationApi.ts`) before calling the conversation endpoints. This page describes only the strict, enforced shape.

There used to be a separate JSON *task file* format (`agent_task.schema.json`, with a `task` block and `agent` block, loaded from disk via `task_path`). **That format and the `/pipeline/run` endpoint that consumed it are gone.** Agent definitions are now plain `AgentConfig` objects sent inline in the request body — there is no file to point at.

---

## Top-level fields

```python
class AgentConfig(BaseModel):
    id: str
    name: str
    persona: str
    greeting: str
    stt: STTConfig
    llm: LLMConfig
    tts: TTSConfig
    tools: list[ToolDefinition] = []
    persona_constraints: PersonaConstraints | None = None
    context_limit: ContextLimitConfig | None = None
    workflow_dependencies: list[str] = []
    workflow_rules: list[WorkflowRule] = []
    allowed_handoffs: list[str] = []
```

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✅ | Unique agent identifier |
| `name` | string | ✅ | Display name |
| `persona` | string | ✅ | System prompt / persona description sent to the LLM |
| `greeting` | string | ✅ | Opening message. Persisted as the first assistant message when a conversation is auto-created |
| `stt` | `STTConfig` | ✅ (has defaults) | Speech-to-text provider config |
| `llm` | `LLMConfig` | ✅ (has defaults) | LLM provider config |
| `tts` | `TTSConfig` | ✅ (has defaults) | Text-to-speech provider config |
| `tools` | array of `ToolDefinition` | — | Tools this agent can invoke |
| `persona_constraints` | `PersonaConstraints` or `null` | — | Optional scope/refusal guardrails |
| `context_limit` | `ContextLimitConfig` or `null` | — | Conversation history truncation policy |
| `workflow_dependencies` | array of string | — | Agent ids (workflow blocks) that must complete unconditionally |
| `workflow_rules` | array of `WorkflowRule` | — | Conditional branches evaluated after intent routing; overrides `workflow_dependencies` for the matched turn when non-empty |
| `allowed_handoffs` | array of string | — | Agent ids this agent is permitted to transfer to |

### ⚠️ Superseded field names — do not use

Older documentation and examples in this wiki used a different, now-incorrect field set. None of these exist on `AgentConfig`:

| Old (wrong) name | Current field |
|---|---|
| `agent_id` | `id` |
| `instructions` | `persona` |
| `first_message` | `greeting` |
| `variables` | *(removed — no equivalent top-level field)* |
| `engine` | *(does not exist)* |
| `vad` | *(does not exist on `AgentConfig`; VAD wiring lives only in the LiveKit voice worker runtime, not the agent schema)* |
| `confirmations` (agent-level list) | confirmation is per-tool: `ToolDefinition.confirmation` (singular) |
| `language` (agent-level) | nested under `stt.language` |

---

## Sub-schemas

### `STTConfig`

```python
class STTConfig(BaseModel):
    provider: STTProvider = STTProvider.DEEPGRAM   # "deepgram" | "elevenlabs"
    language: str = "multi"
    model: str = "nova-3"
```

### `LLMConfig`

```python
class LLMConfig(BaseModel):
    provider: LLMProvider = LLMProvider.OPENAI     # "openai" | "google" | "openrouter" | "ollama"
    model: str = "gpt-4o-mini"
```

### `TTSConfig`

```python
class TTSConfig(BaseModel):
    provider: TTSProvider = TTSProvider.ELEVENLABS  # "elevenlabs" | "deepgram"
    voice_id: str = "21m00Tcm4TlvDq8ikWAM"
    model: str = "eleven_multilingual_v2"
```

### `PersonaConstraints`

Optional operating-scope guardrail. Augments the system prompt so the LLM stays in role on off-topic input; a constraints object with no fields populated is a no-op.

```python
class PersonaConstraints(BaseModel):
    scope: str | None = None
    out_of_scope: list[str] = []
    refusal_template: str | None = None
```

### `ContextLimitConfig`

Controls how many messages the agent remembers before the oldest are FIFO-truncated. The system prompt is always protected and never truncated. Only `message_count` truncation is currently supported.

```python
class ContextLimitConfig(BaseModel):
    type: Literal["message_count"] = "message_count"
    value: int = 50   # 2-499
```

### `WorkflowRule`

One conditional branch, evaluated after intent routing.

```python
class WorkflowRuleWhen(BaseModel):
    intent: str | None = None        # match when detected intent equals this
    agent_name: str | None = None    # match when routed agent_name equals this
    else_branch: bool = False        # JSON key: "else" — matches if no prior rule matched

class WorkflowRule(BaseModel):
    when: WorkflowRuleWhen
    dependencies: list[str] = []     # agent ids (workflow blocks) to run when matched
```

Validation rule enforced on `AgentConfig`: at most one rule may set `"else": true`, and if present it must be the **last** entry in `workflow_rules`.

---

## `ToolDefinition`

```python
class ConfirmationConfig(BaseModel):
    required: bool = False
    prompt: str = ""

class ToolDefinition(BaseModel):
    id: str
    name: str
    type: ToolType        # "data_extraction" | "agent_transfer" | "end_call" | "external_api"
    description: str = ""
    confirmation: ConfirmationConfig = ConfirmationConfig()
    parameters: dict[str, Any] = {}
```

`confirmation.required = true` causes the conversation to pause with `status: "confirmation_required"` (see [API Reference](API-Reference)) before the tool actually executes; the caller answers via `ConversationRequest.confirmation_id` + `decision`.

The shape of `parameters` depends on `type`:

### `data_extraction`

`parameters` is a flat dict of slot name → value. A tool call is considered complete once every value is non-`null`.

```json
{ "date": null, "time": null, "party_size": null }
```

### `end_call`

No parameters required — `parameters` may be `{}`. Signals that the conversation should end; the frontend/worker performs the actual session teardown after seeing `status: "ended"`.

### `agent_transfer`

```json
{ "target_agent_id": "technical_support", "conversation_history": [] }
```

| Field | Type | Description |
|---|---|---|
| `target_agent_id` | string | A built-in agent name, or the UUID hex id of a saved custom agent configuration |
| `conversation_history` | array of message objects | Full message list passed through so the receiving agent has complete context |

### `external_api`

The richest tool type — its entire behavior is driven by configuration rather than code, so new external integrations (CRM lookups, weather APIs, outbound webhooks) can be added without a code change.

```json
{
  "request": {
    "method": "GET",
    "url": "https://api.example.com/orders/{{args.order_id}}",
    "headers": { "Authorization": "Bearer {{env.EXAMPLE_API_KEY}}" },
    "query": {},
    "body": null,
    "timeout_seconds": 10
  },
  "response": {
    "extract": { "status": "order.status" },
    "success_when": { "status_in": [200, 201] }
  },
  "auth": { "allowed_env": ["EXAMPLE_API_KEY"] },
  "error_mapping": { "HTTP_4XX": "That order number wasn't found." },
  "args_schema": {
    "required": ["order_id"],
    "properties": { "order_id": { "type": "string" } }
  },
  "args": { "order_id": "12345" }
}
```

Key behaviors:

- `{{env.X}}` and `{{args.Y}}` templating is substituted into `url`, `headers`, `query`, and `body`. `env` references are gated by `auth.allowed_env` — referencing an env var not on that whitelist fails the call rather than silently leaking it.
- `response.extract` maps output field name → dot-path into the upstream JSON response, so the LLM always sees a stable shape regardless of the vendor's payload.
- Failures return a standardized error envelope with one of these codes: `CONFIG_INVALID`, `ARGS_INVALID`, `TEMPLATE_INVALID`, `TIMEOUT`, `NETWORK`, `HTTP_4XX`, `HTTP_5XX`, `HTTP_UNEXPECTED`, `INVALID_RESPONSE`. `error_mapping` lets an admin override the human-readable message per code.
- `args_schema` is checked against the LLM-supplied `args` before the call is made (a minimal `required` + `properties.<name>.type` subset, not full JSON Schema).

---

## Validation

`AgentConfig` (and everything nested under it) is a Pydantic model validated by FastAPI on every `/v1/conversations/process` and `/v1/conversations/stream` request. A body that fails validation returns `422 Unprocessable Entity` with a field-level error message before the orchestration engine runs.

---

*See also: [Agent Task Example](Agent-Task-Example) · [API Reference](API-Reference) · [Agent Configuration Management](Agent-Configuration-Management) · [Architecture — Code Components](Architecture-Code-Components)*
