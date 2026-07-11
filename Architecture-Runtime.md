# Architecture — Runtime Components

**Issue:** [#74 Documentation](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/74)

This page describes how the live TaskOrbit system flows end-to-end at runtime.
It replaces an earlier draft written when voice was a "Sprint 2+" future
feature and the text pipeline was a stubbed placeholder — both are now live,
and the voice path is the primary production path. See
[System-Architecture](System-Architecture) for the pipeline overview and
[Architecture — Code Components](Architecture-Code-Components) for the file
structure referenced below.

> **Diagram file:** `Documentation/Runtime Components Overview.png` — **stale,
> pending regeneration.** It reflects the structure this page used to
> describe. Do not treat it as accurate until it's regenerated from the
> component map below.

---

## Component Map

### Client + Realtime Layer

| Component | Technology | Responsibility |
|---|---|---|
| Web App | React + Vite | Starts a voice or text session, shows transcript, confirmations, and handoff state |
| Realtime Layer | LiveKit Cloud | WebRTC audio transport between browser and the backend worker |

### Python Backend Runtime

| Component | File(s) | Responsibility |
|---|---|---|
| LiveKit Agent Worker | `worker.py` | Joins a LiveKit room per session, dispatches the voice pipeline |
| Voice Session Builder | `livekit_agent/session.py` | Wires Silero VAD, STT, TTS, and the orchestrator bridge into a LiveKit `AgentSession` |
| Orchestrator Bridge | `livekit_agent/llm.py` (`OrchestratorAgent`) | Hands each voice turn to `ConversationOrchestrator` |
| Text API entry point | `api/routes/conversations.py` | Calls `ConversationOrchestrator` directly for text conversations |
| Conversation Orchestrator | `orchestration/__init__.py` (`ConversationOrchestrator`) | Single stateful core: intent detection, agent selection, workflow dependency resolution, handoff enforcement, slot extraction, LLM call, tool dispatch |
| Agent Pool | `agents/__init__.py` | Domain agent implementations (sales, technical support, general inquiry, appointment management, ...) via `AgentRegistry` |
| Tool Layer | `tools/` | `data_extraction`, `end_call`, `agent_transfer` (handoff resolution, #212), `generic_api` (config-driven external calls, #66) |
| LLM Provider Factory | `integrations/llm/factory.py` | Selects one of four providers per agent — see below |
| Logging / Observability | `logging/setup.py`, `observability/` | Structured logging, metrics, tracing |

### External Providers

| Component | Providers | Notes |
|---|---|---|
| LLM | OpenAI, Google (Gemini), OpenRouter, Ollama | Selected **per agent** via `AgentConfig.llm.provider`; not hardcoded to a single provider. `_guard_provider_model_match` (#99) rejects mismatched provider/model pairs before the call. |
| STT / TTS | Deepgram, ElevenLabs | Both are dual-capable — either provider can serve STT or TTS, selected independently per agent (#135). |
| Database | PostgreSQL | Conversation state, agent configs, seed data (`database/`) |

---

## Live Data Flow

Both the voice and text paths converge on the same `ConversationOrchestrator`;
only the audio I/O differs.

### Voice path (primary production path)

```
User microphone
    ↓
LiveKit Cloud (WebRTC)
    ↓
worker.py — LiveKit Agent Worker joins the room
    ↓
livekit_agent/session.py — AgentSession (Silero VAD → STT)
    ↓
livekit_agent/llm.py — OrchestratorAgent bridges the turn
    ↓
orchestration/__init__.py — ConversationOrchestrator.process_message[_stream]
    ↓
livekit_agent/session.py — TTS (Deepgram or ElevenLabs, per-agent)
    ↓
LiveKit Cloud → browser → user hears the response
```

### Text path

```
HTTP request
    ↓
api/routes/conversations.py
    ↓
orchestration/__init__.py — ConversationOrchestrator.process_message[_stream]
    ↓
JSON response — ConversationResponse (reply, intent, agent, slots, status, latency_ms)
```

`ConversationOrchestrator.process_message` covers, per turn: manual-transfer
short-circuit → end-call detection → scope refusal checks (#168, three
stages) → intent detection → agent selection (turn-1 entry-agent lock +
`allowed_handoffs` gating, #71) → workflow dependency resolution
(`workflow_rules.py`, #71) → slot extraction → system prompt construction →
LLM call → tool dispatch, including handoff target resolution via
`resolve_transfer_target()` (#212).

---

## Key Systems in the Runtime Path

| Issue | System | Runtime effect |
|---|---|---|
| [#71](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/71) | Conditional workflow engine | Decides **whether** the current turn is allowed to hand off — turn-1 locking, `workflow_rules` prerequisite branching, `allowed_handoffs` gating |
| [#212](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/212) | Agent handoff resolution | Once a handoff is allowed, resolves its **target** reliably on both voice and text via `resolve_transfer_target()` |
| [#68](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/68) | Component benchmarking | `_build_pipeline_latency_ms()` stamps `latency_ms` (`llm_call` / `tool_call` / `total`) onto every `ConversationResponse`, on both paths ([PR #184](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/pull/184)) |
| #168 | Persona constraints | `default_persona_constraints()` enforced at `pre_intent`, `pre_extraction`, and `pre_llm` — refuses off-topic turns before they reach the LLM |

---

## Key Design Principle

`ConversationOrchestrator` is the **only stateful component** driving a turn —
STT, the LLM call, and TTS are stateless operations invoked by it. This means:

- STT/TTS providers can be swapped per agent (Deepgram ↔ ElevenLabs) without touching the orchestrator
- The LLM provider can be swapped per agent (OpenAI, Gemini, OpenRouter, Ollama) via `AgentConfig.llm.provider`, without touching orchestration code
- Voice and text conversations share one code path, so a fix or feature in the orchestrator applies to both automatically

---

*See also: [System Architecture](System-Architecture) · [Architecture — Code Components](Architecture-Code-Components) · [Component Benchmarking](Component-Benchmarking)*
