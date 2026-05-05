# Architecture — Runtime Components

This page describes how the live TaskOrbit system flows end-to-end at runtime.

> **Diagram file:** `Documentation/Runtime Components Overview.png`  
> **PlantUML source:** `Documentation/runtime_components_v2.puml` *(Architecture v2, Sprint 1)*

---

## Component Map

### Client + Realtime Layer

| Component | Technology | Responsibility |
|---|---|---|
| Web App | React + Vite | Start voice session, show transcript and confirmations |
| Realtime Layer | LiveKit Cloud | WebRTC audio transport between browser and backend worker |

### Python Backend Runtime

| Component | Status | Responsibility |
|---|---|---|
| FastAPI Backend `POST /pipeline/run` | Text-in → text-out entry point (current E2E path) |
| LiveKit Agent Worker | Joins LiveKit room, handles voice turns and interruptions |
| Deepgram STT Adapter | Converts incoming audio stream to text |
| Orchestration Engine | Drives conversation through workflow steps, holds session state |
| Agent Pool | Domain-specific agent implementations (sales, support) |
| Tool / Integration Layer | data_extraction, end_call, agent_transfer |
| ElevenLabs TTS Adapter  | Converts LLM text response back to audio |
| Logging Service | structlog + LiveKit logs + key event logging |

### External Providers

| Component | Status | Notes |
|---|---|---|
| LLM Provider | OpenAI hardcoded path ready; API key needed |
| Meisterwerk APIs| REST integration for tool calls |
| PostgreSQL | Chat history, agent traces, tool call logs |

---

## Sprint 1 Data Flow (Text Pipeline)

The current live path — no voice, no external API keys required:

```
HTTP POST /pipeline/run
    ↓
task_loader.py         — loads + validates task JSON from disk
    ↓
engine.py              — reads current workflow step, dispatches action
    ↓
llm_adapter.py         — [STUBBED] returns placeholder response
    ↓
session.py             — advances step pointer, updates history
    ↓
JSON response          — { session_id, reply, current_step, is_complete }
```

---

## Future Full Voice Flow (Sprint 2+)

```
User microphone
    ↓
LiveKit Cloud (WebRTC)
    ↓
Python LiveKit Agent Worker
    ↓
Deepgram STT → transcript text
    ↓
Orchestration Engine → LLM (OpenAI) → response text
    ↓
ElevenLabs TTS → audio
    ↓
LiveKit Cloud → browser → user hears response
```

---

## Key Design Principle

The orchestration engine is the **only stateful component** in the entire pipeline. Every other component — STT, LLM, TTS — is stateless. This means:

- You can swap Deepgram for another STT provider without touching the engine
- You can swap OpenAI for Gemini by changing one field in the task JSON
- Session recovery is possible because all state lives in one place

---

*See also: [Architecture — Code Components](Architecture-Code-Components) · [Architecture Decisions — Sprint 1](Architecture-Decisions-Sprint-1)*
