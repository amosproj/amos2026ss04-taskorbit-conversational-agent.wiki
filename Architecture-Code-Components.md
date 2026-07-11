# Architecture — Code Components

**Issue:** [#74 Documentation](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/74)

This page maps the file and package structure of `backend/src/taskorbit`. It
replaces an earlier draft written against an early sprint plan; a number of the
files and packages it described (`orchestration/models.py`, `engine.py`,
`agents/llm_adapter.py`, `application/`, `services/`, `config/settings.py`,
among others) were never built or were superseded during implementation. Every
path below is verified against the current code. See
[System-Architecture](System-Architecture) for the authoritative pipeline
overview and cross-cutting systems (LLM providers, STT/TTS, key issues).

> **Diagram file:** `Documentation/Code Components Overview.png` — **stale,
> pending regeneration.** It was drawn against the structure this page used to
> describe and references files (`orchestration/models.py`,
> `orchestration/handoff_manager.py`, `api/routes/session_routes.py`, ...) that
> don't exist. Do not treat it as accurate until it's regenerated from the tree
> below.

---

## Backend Package Structure

```
backend/
└── src/
    └── taskorbit/
        ├── config.py                    — Settings(BaseSettings), flat, not config/settings.py
        ├── constants.py                 — shared constants (e.g. DEV_USER_EMAIL)
        ├── types.py                     — AgentConfig, ConversationRequest/Response, provider enums
        ├── worker.py                    — LiveKit worker entrypoint
        ├── workflow_rules.py            — conditional workflow rule evaluation (#71)
        ├── agent_config_util.py         — agent configuration helpers
        ├── cli.py                       — CLI entrypoints
        ├── agents/
        │   └── __init__.py              — BaseAgent, concrete agents, AgentRegistry
        ├── orchestration/
        │   └── __init__.py              — ConversationOrchestrator (single class)
        ├── api/
        │   └── routes/
        │       ├── agent_configs.py
        │       ├── conversations.py
        │       ├── livekit.py
        │       ├── tts.py
        │       └── user_agents.py
        ├── integrations/
        │   └── llm/
        │       ├── factory.py           — get_llm_client(), provider/model guard (#99)
        │       ├── base.py              — LLMClient protocol
        │       ├── errors.py            — LLMConfigError, LLMError, LLMTimeoutError
        │       ├── messages.py
        │       ├── prompts.py
        │       ├── scope_check.py       — is_message_in_scope (#168)
        │       ├── openai_client.py
        │       ├── gemini_client.py
        │       ├── openrouter_client.py
        │       └── ollama_client.py
        ├── tools/
        │   ├── data_extraction.py
        │   ├── end_call.py
        │   ├── agent_transfer.py        — resolve_transfer_target() (#212)
        │   └── generic_api.py           — config-driven external API adapter (#66)
        ├── livekit_agent/
        │   ├── llm.py                   — OrchestratorAgent bridge
        │   └── session.py               — AgentSession: STT/TTS/VAD wiring
        ├── database/
        │   ├── crud.py
        │   ├── models.py
        │   └── seed_data.py
        ├── logging/
        │   └── setup.py
        ├── observability/
        │   ├── metrics.py
        │   ├── middleware.py
        │   └── tracing.py
        ├── intent/                      — LLM-driven intent routing
        ├── language/                    — language/locale handling
        └── slots/
            ├── extractor.py
            └── models.py
```

---

## Components — Detail

### `orchestration/__init__.py` — `ConversationOrchestrator`

The core of TaskOrbit and the sole entry point for processing a user message,
via `process_message()` (text/non-streaming) and `process_message_stream()`
(streaming). One class handles, in order: manual-transfer short-circuit,
end-call detection, scope refusal checks (#168), intent detection, agent
selection (including turn-1 entry-agent locking and `allowed_handoffs` gating,
#71), workflow dependency resolution (`workflow_rules.py`, #71), slot
extraction, system prompt construction, the LLM call, and tool dispatch
(including handoff target resolution via `tools/agent_transfer.py`, #212).

**Correction:** earlier drafts of this page described a multi-file
`orchestration/` package — `models.py`, `task_loader.py`, `session.py`,
`engine.py`, `agent_router.py`, `planner.py`, `handoff_manager.py`. None of
these exist. The orchestration logic lives entirely in `__init__.py`.

### `agents/__init__.py`

Holds `BaseAgent` (abstract: `handle_message()` + `get_task_definitions()`),
the concrete agents — `SalesAgent`, `TechnicalSupportAgent`,
`GeneralInquiryAgent`, `AppointmentManagementAgent`, and others — and
`AgentRegistry`, the single constructor used everywhere an agent instance is
needed (`AgentRegistry.create()`, `AgentRegistry.create_by_name()`).

**Correction:** there is no `agents/llm_adapter.py`, `base_agent.py`,
`greeting_agent.py`, or `task_agent.py`. `BaseAgent` and all concrete agents
live together in `agents/__init__.py`.

### `integrations/llm/factory.py`

`get_llm_client()` returns the concrete client for whichever of the **four**
providers (`OpenAI`, `Google`/Gemini, `OpenRouter`, `Ollama`) is set on a given
`AgentConfig.llm`. Each concrete client is lazy-imported and validated against
its required API key/URL in `Settings`. `_guard_provider_model_match` (#99)
rejects a model name that belongs to a different provider before it reaches
the client.

**Correction:** there is no `integrations/llm_client.py`, and the provider set
is not "OpenAI, hardcoded" — see [System-Architecture §3](System-Architecture#3-llm-provider-layer)
for the full breakdown.

### `tools/agent_transfer.py`

Owns `resolve_transfer_target()` (#212), which replaced a fragile regex-based
target normalizer in the orchestrator. Given a raw target value from tool
config (a UUID, a slug like `inquiry-agent`, or a display name), it resolves
the real target agent reliably across both the text and voice paths.

### `tools/generic_api.py`

`GenericApiTool` (#66) — a single config-driven adapter for external HTTP
APIs (CRM lookups, webhooks, etc.), rather than one hand-written client per
external service. Config carries the URL template, `{{env.X}}` / `{{args.Y}}`
substitution with an env-var allowlist, and a dot-path response extractor so
the LLM always sees a stable response shape. See
[Generic External Tool Adapter](Generic-External-Tool-Adapter) for the
developer flow.

### `livekit_agent/session.py` + `livekit_agent/llm.py`

`session.py` builds the LiveKit `AgentSession`, wiring Silero VAD, the
selected STT/TTS providers (Deepgram and ElevenLabs are both dual-capable,
selected per agent — #135), and `llm.py`'s `OrchestratorAgent`, which bridges
each voice turn into `ConversationOrchestrator`.

### `api/routes/`

`conversations.py` is the text-path entry point into `ConversationOrchestrator`.
`livekit.py` issues scoped, short-lived LiveKit room tokens
(`POST /v1/livekit/token`). `agent_configs.py` and `user_agents.py` manage
saved agent configurations. `tts.py` exposes standalone text-to-speech.

**Correction:** there is no `api/routes/pipeline.py`, `session_routes.py`,
`token_routes.py`, or `history_routes.py`.

---

## Corrections From Earlier Draft

The following files/packages appeared in a previous version of this page and
**do not exist** in the codebase. They described an early sprint plan that was
restructured before or during implementation:

`orchestration/models.py`, `orchestration/task_loader.py`,
`orchestration/session.py`, `orchestration/engine.py`,
`orchestration/agent_router.py`, `orchestration/planner.py`,
`orchestration/handoff_manager.py`, `agents/llm_adapter.py`,
`agents/base_agent.py`, `agents/greeting_agent.py`, `agents/task_agent.py`,
`application/` (`session_service.py`, `conversation_service.py`),
`services/` (`language_service.py`, `logging_service.py`,
`log_records_service.py`), `integrations/livekit_client.py`,
`integrations/deepgram_client.py`, `integrations/llm_client.py`,
`integrations/elevenlabs_client.py`, `database/repositories.py`,
`database/log_records_repository.py`, `database/migrations/`,
`config/settings.py`, `config/providers.json`, `api/routes/pipeline.py`,
`api/routes/session_routes.py`, `api/routes/token_routes.py`,
`api/routes/history_routes.py`.

---

## Package Responsibilities

| Package | Role |
|---|---|
| `agents/` | Domain agent implementations + registry |
| `orchestration/` | Single-class conversation orchestrator — the core pipeline |
| `api/routes/` | FastAPI route handlers (text conversations, LiveKit tokens, agent config CRUD, TTS) |
| `integrations/llm/` | Four-provider LLM client factory |
| `tools/` | Tool implementations dispatched by the orchestrator (data extraction, end call, agent transfer, generic external API) |
| `livekit_agent/` | Voice pipeline: `AgentSession` wiring + orchestrator bridge |
| `database/` | SQLAlchemy models, CRUD helpers, seed data |
| `logging/` | Structured logging setup |
| `observability/` | Metrics, middleware, tracing |
| `intent/` | LLM-driven intent routing |
| `language/` | Language/locale handling |
| `slots/` | Slot extraction for data-collection tasks |

---

*See also: [System Architecture](System-Architecture) · [Architecture — Runtime](Architecture-Runtime)*
