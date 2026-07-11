# Taskorbit Conversational Agent System Architecture

**Issue:** [#74 Documentation](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/74)

This page describes the real, current architecture of TaskOrbit as implemented in
`backend/src/taskorbit`. It replaces the earlier draft, which had unresolved merge
markers and described components that were never built or have since been
restructured. Every claim below is verified against the code.

---

## 1. Overview

TaskOrbit is a modular, real-time conversational agent platform that supports
both **voice** and **text** conversations through the same core pipeline.

**Voice path** (`livekit_agent/session.py`):

```
user audio ──► Silero VAD ──► STT ──► OrchestratorAgent (llm_node) ──► TTS ──► audio out
```

The LiveKit worker (`worker.py`) joins a LiveKit room, and `livekit_agent/session.py`
builds an `AgentSession` wired with VAD, STT, TTS, and `livekit_agent/llm.py`'s
`OrchestratorAgent` — a thin bridge that hands each user turn to the same
`ConversationOrchestrator` used by the text path.

**Text path**: the API (`api/routes/conversations.py`) calls
`ConversationOrchestrator` directly — no LiveKit round trip. Voice and text
conversations are therefore driven by identical orchestration logic; only the
audio I/O differs.

---

## 2. Backend Structure

The diagrams referenced in earlier drafts of this page do not match the current
code (see [§7 Diagrams](#7-diagrams)). The structure below is the source of truth.

### Flat top-level modules

| Module | Role |
|---|---|
| `config.py` | Centralised configuration — a single Pydantic `Settings(BaseSettings)` class. **Not** `config/settings.py`. |
| `constants.py` | Shared constants (e.g. `DEV_USER_EMAIL`). |
| `types.py` | Core dataclasses/enums shared across the backend (`AgentConfig`, `ConversationRequest`, `ConversationResponse`, `LLMProvider`, `STTProvider`, `TTSProvider`, etc.). |
| `worker.py` | LiveKit worker entrypoint (`poetry run taskorbit-worker dev`) — connects to LiveKit, dispatches a session per room. |
| `workflow_rules.py` | Conditional workflow rule evaluation (#71). |
| `agent_config_util.py` | Agent configuration helpers. |
| `cli.py` | CLI entrypoints. |

### Packages

| Package | Contents |
|---|---|
| `agents/` | `BaseAgent` and concrete agents (`SalesAgent`, `TechnicalSupportAgent`, `GeneralInquiryAgent`, `AppointmentManagementAgent`, ...) plus `AgentRegistry`, the single constructor for all agent types. |
| `orchestration/` | **A single `ConversationOrchestrator` class in `__init__.py`.** This is the core of TaskOrbit — the sole entry point for processing a user message (`process_message` / `process_message_stream`), covering intent detection, agent selection, workflow dependency resolution, handoff enforcement, slot extraction, system prompt construction, and the LLM call. There is no `models.py`, `engine.py`, `task_loader.py`, `agent_router.py`, `planner.py`, or `handoff_manager.py` — earlier docs describing a multi-file orchestration package were aspirational and never built; this correction supersedes them. |
| `api/routes/` | `agent_configs.py`, `conversations.py`, `livekit.py`, `tts.py`, `user_agents.py`. |
| `integrations/llm/` | `factory.py`, `base.py`, `errors.py`, `messages.py`, `prompts.py`, `scope_check.py`, plus four provider clients — see [§3](#3-llm-provider-layer). |
| `tools/` | `data_extraction.py`, `end_call.py`, `agent_transfer.py`, `generic_api.py`. |
| `livekit_agent/` | `llm.py` (`OrchestratorAgent`, the bridge into `ConversationOrchestrator`), `session.py` (builds the `AgentSession` with STT/TTS/VAD wiring). |
| `database/` | `crud.py`, `models.py`, `seed_data.py`. |
| `logging/` | Structured logging setup (`setup.py`). |
| `observability/` | `metrics.py`, `middleware.py`, `tracing.py`. |
| `intent/` | LLM-driven intent routing. |
| `language/` | Language/locale handling. |
| `slots/` | `extractor.py`, `models.py` — slot extraction for data-collection tasks. |

---

## 3. LLM Provider Layer

TaskOrbit supports **four** LLM providers, not two. The provider set is defined by
the `LLMProvider` enum (`types.py`) and routed through
`integrations/llm/factory.py`:

| Provider | Client | Selected via |
|---|---|---|
| OpenAI | `integrations/llm/openai_client.py` | `LLMProvider.OPENAI` |
| Google (Gemini) | `integrations/llm/gemini_client.py` | `LLMProvider.GOOGLE` |
| OpenRouter | `integrations/llm/openrouter_client.py` | `LLMProvider.OPENROUTER` |
| Ollama (self-hosted) | `integrations/llm/ollama_client.py` | `LLMProvider.OLLAMA` |

`get_llm_client()` returns the concrete client for the provider named in a given
`AgentConfig.llm`, so the provider is selected **per-agent**, not globally. Each
client is lazy-imported (an `ImportError` becomes a clear `LLMConfigError` rather
than a crash at module load), and a required API key/URL is validated up front
per provider.

A settings-driven guard, `_guard_provider_model_match` (#99), rejects a
mismatched provider/model pair before it reaches the concrete client — e.g. a
`gemini-*` model name selected under the `openai` provider fails fast with a
clear error instead of returning a 404 mid conversation. OpenRouter model names
are exempt from this check since they're free-form namespaced strings (e.g.
`qwen/qwen-2.5-7b-instruct:free`) that don't collide with the other providers'
prefixes.

---

## 4. STT / TTS

Deepgram and ElevenLabs are both **dual-capable**: either provider can serve as
STT or TTS, selected independently per agent (#135, `STTProvider` / `TTSProvider`
enums in `types.py`). This corrects the earlier fixed assumption of
Deepgram-for-STT / ElevenLabs-for-TTS — that pairing is only the default when no
per-agent configuration is present.

`livekit_agent/session.py` also pins provider-native fallback models
(`scribe_v2_realtime` for ElevenLabs STT, `aura-2-andromeda-en` for Deepgram TTS)
so a saved config referencing a model name from the "wrong" provider can't crash
the voice pipeline at runtime.

---

## 5. Key Systems

| Issue | System | What it does | Status |
|---|---|---|---|
| [#71](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/71) | Conditional workflow engine | Turn-1 entry-agent locking, `workflow_rules`-driven prerequisite branching (`workflow_rules.py`), and `allowed_handoffs` gating. Decides **whether** a handoff is allowed. | Live on `main` |
| [#212](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/212) | Agent handoff resolution | `resolve_transfer_target()` (`tools/agent_transfer.py`) replaces fragile regex-based target normalization, so an approved handoff's **target** resolves reliably across both text and voice paths. | In-flight on `fix/212-agent-handoff-resolution`; documented here as part of the final release |
| [#68](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/68) | Component benchmarking | `_build_pipeline_latency_ms()` stamps `latency_ms` (`llm_call` / `tool_call` / `total`) onto every `ConversationResponse`. ([PR #184](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/pull/184)) | Live on `main` |
| #168 | Persona constraints | `default_persona_constraints()` (`types.py`) is the baseline guardrail applied to any agent without its own constraints, enforced at three pipeline stages: `pre_intent`, `pre_extraction`, and `pre_llm`. | Live on `main` |

In short: **#71** decides whether an agent is allowed to hand a conversation off;
**#212** makes sure that once a handoff is allowed, it lands on the correct
target agent, reliably, on both text and voice.

---

## 6. Configuration

All configuration is centralised in the flat `taskorbit/config.py`, a single
Pydantic `Settings(BaseSettings)` class loaded once from environment variables
/ `.env` and accessed everywhere via `get_settings()`.

| Area | Fields |
|---|---|
| Application | `app_env`, `log_level`, `api_host`, `api_port`, `cors_allow_origins` |
| Database | `database_url` |
| LiveKit | `livekit_url`, `livekit_api_key`, `livekit_api_secret`, `livekit_agent_dispatch_name`, `livekit_agent_name` |
| Deepgram | `deepgram_api_key`, `deepgram_model`, `deepgram_language` |
| ElevenLabs | `elevenlabs_api_key`, `elevenlabs_voice_id`, `elevenlabs_model` |
| LLM providers | `openai_api_key`, `google_api_key`, `openrouter_api_key`, `ollama_base_url` (plus per-provider default model fields) |
| LLM behaviour | `llm_timeout_seconds`, `enable_scope_shortcircuit` (feature flag gating the pre-LLM out-of-scope check; prompt-only guardrails remain on regardless) |
| Observability | `metrics_enabled`, `otel_enabled`, `otel_exporter_otlp_endpoint`, `log_json` |

---

## 7. Diagrams

> **⚠️ TODO — pending regeneration.** The two diagrams below are stale: they (and
> the wiki pages describing them) reference files that no longer exist, e.g.
> `orchestration/models.py`, `orchestration/handoff_manager.py`,
> `api/routes/session_routes.py`. They are kept here as placeholders only and
> must **not** be treated as accurate until regenerated from the real structure
> documented in [§2](#2-backend-structure). Do not cite them as current in other
> docs until this note is removed.

### Runtime Components Overview *(stale — pending regeneration)*

<img alt="Runtime Components Overview" src="https://github.com/user-attachments/assets/9402e656-37a1-4f4b-bd5c-cb1fe10f5346" />

### Code Components Overview *(stale — pending regeneration)*

<img alt="Code Components Overview" src="https://github.com/user-attachments/assets/04828f7c-0979-43c5-8705-c470f001e340" />

---

## 8. Further Reading

| Page | What's inside |
|---|---|
| [LLM Integration](LLM-Integration) | Developer flow for the provider factory |
| [Agent Routing Foundation](Agent-Routing-Foundation) | Intent routing pipeline details |
| [Agent Persona Guardrails](Agent-Persona-Guardrails) | Persona constraint enforcement |
| [Component Benchmarking](Component-Benchmarking) | #68 latency/reliability benchmarking |
| [LiveKit Cloud Setup](LiveKit-Cloud-Setup) | Configure LiveKit credentials |
| [API Reference](API-Reference) | All current endpoints |
| [Getting Started](Getting-Started) | Run the project locally |
