# Taskorbit Conversational Agent System Architecture

## 1. Runtime Components Overview
<img width="1083" height="1270" alt="Runtime Components Overview" src="https://github.com/user-attachments/assets/86082487-973e-44f8-9e70-a74014a925c4" />

## 2. Code Components Overview
<img width="3970" height="1257" alt="Code Components Overview" src="https://github.com/user-attachments/assets/920d3885-a14c-4726-b2bc-807d94ff5d3f" />


## 3. Technology Stack Summary

| Area | Technology | Role |
|------|------------|------|
| Frontend | React.js + Vite | Web UI and LiveKit client to maintain a conversation between the user and the agent |
| Backend | Python | Main orchestration layer for voice pipeline, agent logic, extraction workflows, LLM integration, API calls, and pipeline control |
| Voice Streaming / Audio Processing | LiveKit + LiveKit Agents | Real-time audio communication between user and the agent. Manages rooms, real-time audio transport, and agent-related media workflows. Agent worker joins LiveKit rooms and runs the voice pipeline with STT, LLM, TTS, interruption handling, and session control |
| Orchestration | JSON Task Definitions | Orchestration engine dynamically selects and executes task-specific prompts (task switching) |
| Agent / LLM | OpenAI or Gemini *(TBD by stakeholders)* | Reasoning and response generation |
| STT (Speech-to-Text) | Deepgram | Converts user voice input into transcripts |
| TTS (Text-to-Speech) | ElevenLabs | Converts generated responses back into spoken output in the user's language |
| Database | PostgreSQL | Persistent storage for conversations, messages, agent traces, tool calls, confirmations, and execution history |
| Cloud | Google Cloud Platform (GCP) | Deployment, scaling, and database access |
| Logging / Monitoring | Pytest, Ruff/Black, Structured Logging, Cypress | Testing, formatting, linting, debugging, reliability tracking, and maintainability support |
| Containerization | Docker | Creates portable containers for each service that can run consistently across environments |

# 4. Textual Explanation and Key Decisions

## 4.1 Architecture Overview

### Speech-to-Text (STT) → Agent (Orchestration Engine) → Text-to-Speech (TTS)

The system is a real-time, voice-enabled AI platform where users interact through a web application connected via LiveKit for low-latency audio streaming and communication.

User audio is captured via the React frontend and streamed using LiveKit. This text is then processed by the backend agent, implemented in Python, which generates a response using an LLM.

User speech is processed in a Python backend runtime, where:

- The system is a real-time, voice-enabled AI platform where users interact through a web application connected via LiveKit for low-latency audio streaming and communication.
- User audio is captured via the React frontend and streamed using LiveKit. This text is then processed by the backend agent, implemented in Python, which generates a response using an LLM. 
- User speech is processed in a Python backend runtime, where:
- - Audio is converted to text using a Speech-to-Text (STT) service (using Deepgram)
- - A central Agent Router / Orchestrator interprets the input using an LLM, plans multi-step workflows, and manages confirmations and control flow
- The orchestrator delegates tasks to a pool of specialized agents (e.g., greeting, data extraction, handoff), enabling modular and concurrent task execution
- For external actions, the system uses a Tool / Integration Layer to call APIs (e.g., Meisterwerk services) and other external systems, returning structured results back to the orchestrator
- The final response is generated, converted into speech using a Text-to-Speech (TTS) service (using ElevenLabs), and streamed back to the user through LiveKit
- The system maintains state and context in a PostgreSQL database, storing chat history, agent traces, tool calls, confirmations, and logs for continuity and traceability
- Logging Service captures runtime events, pipeline activity, and errors (STT, TTS, tool calls), ensuring observability and debugging capabilities


| Key Decision | Description |
|-------------|-------------|
| **Task-Based Orchestration** | Instead of relying on large system prompts, the system uses JSON-based task definitions. Each task defines a specific goal, required inputs, and completion conditions. The orchestration engine dynamically selects tasks, manages workflow progression, and routes conversations to appropriate agents. All actions require explicit user confirmation, and external interactions are handled through centralized adapters. |
| **Configurable AI Pipeline** | A JSON configuration layer defines the providers used for STT (Deepgram), LLM (e.g., OpenAI or Gemini), and TTS (ElevenLabs). This abstraction allows easy switching of models and supports experimentation without changing core logic. |
| **Real-Time Voice and Extensibility** | LiveKit and LiveKit Agents provide real-time audio streaming. The system supports multi-agent workflows, agent handoffs, and features such as greeting, data extraction, and workflow execution. It also supports multilingual interaction (e.g., English/German), ensuring responses match the user's language. |
| **LiveKit Token Issuance** | The backend exposes `POST /v1/livekit/token` returning a signed JWT scoped to a single `(room, identity)` pair with a 6-hour TTL. The frontend calls this endpoint via the Vite proxy before invoking `Room.connect()` against LiveKit Cloud — the API secret stays server-side, and the browser only ever holds short-lived tokens. See the [LiveKit Cloud Setup](LiveKit-Cloud-Setup) page for the developer flow. |

---

## 5. Sprint 1 Implementation Status

> Added: Sprint 1 — Backend Foundation (#12)

The diagrams above show the **full planned architecture**. The table below tracks what is implemented versus planned as of Sprint 1.

### Backend components

| Component | File(s) | Status |
|---|---|---|
| Orchestration models | `orchestration/models.py` | ✅ Sprint 1 |
| Task loader | `orchestration/task_loader.py` | ✅ Sprint 1 |
| Session state | `orchestration/session.py` | ✅ Sprint 1 |
| Orchestration engine | `orchestration/engine.py` | ✅ Sprint 1 |
| LLM adapter | `agents/llm_adapter.py` | ✅ Sprint 1 (stubbed — OpenAI path ready) |
| Domain agents | `agents/sales.py`, `agents/technical_support.py` | ✅ Sprint 1 |
| Tools | `tools/data_extraction.py`, `tools/end_call.py`, `tools/agent_transfer.py` | ✅ Sprint 1 (stubbed) |
| Pipeline API endpoint | `api/routes/pipeline.py` — `POST /pipeline/run` | ✅ Sprint 1 |
| LiveKit token endpoint | `api/routes/livekit.py` — `POST /v1/livekit/token` | ✅ Sprint 1 |
| Agent router / planner / handoff | `orchestration/agent_router.py` etc. | 🔄 Sprint 2 |
| LiveKit agent worker | `livekit_agent/worker.py` | 🔄 Sprint 2 |
| STT adapter (Deepgram) | `integrations/deepgram_client.py` | 🔄 Sprint 2 |
| TTS adapter (ElevenLabs) | `integrations/elevenlabs_client.py` | 🔄 Sprint 2 |
| Real LLM integration | `integrations/llm_client.py` | 🔄 Sprint 2 (API key needed) |
| Session persistence | `database/` | 🔄 Sprint 2 |
| Application service layer | `application/` | 🔄 Sprint 2 |
| Logging service | `services/logging_service.py` | 🔄 Sprint 2 |

### Sprint 1 E2E pipeline (text-only, no voice)

```
POST /pipeline/run
    → task_loader.py   (load + validate task JSON)
    → engine.py        (step runner)
    → llm_adapter.py   (stubbed response)
    → session.py       (advance state)
    ← JSON response    { session_id, reply, current_step, is_complete }
```

### Updated architecture diagrams (Architecture v2)

The PlantUML source files reflecting the sprint 1 state — with built components marked green and planned components unmarked — are available in `Documentation/`:

- `runtime_components_v2.puml` — Runtime Components Overview v2
- `code_components_v2.puml` — Code Components Overview v2

---

## 6. Further Reading

| Page | What's inside |
|---|---|
| [Architecture Decisions — Sprint 1](Architecture-Decisions-Sprint-1) | Detailed rationale for every conscious deviation from this diagram |
| [Tech Stack Decision](Tech-Stack-Decision) | Full language and framework decision log |
| [Agent Task Schema](Agent-Task-Schema) | The JSON contract driving the orchestration engine |
| [Agent Task Example](Agent-Task-Example) | Full worked example with step-by-step walkthrough |
| [API Reference](API-Reference) | All current and planned endpoints |
| [Getting Started](Getting-Started) | Run the project locally |
| [LiveKit Cloud Setup](LiveKit-Cloud-Setup) | Configure LiveKit credentials |
