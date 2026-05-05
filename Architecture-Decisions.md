# Architecture Decisions — Sprint 1

**Sprint:** AMOS SS2026 — Sprint 1  
**Issue:** #12 — Basic runnable backend foundation  
**Status:** ✅ Merged

---

## What was built this sprint

The first runnable backend pipeline: **text in → task orchestration → stubbed LLM → text out**.

The full E2E pipeline runs without any external API keys or voice infrastructure. A single HTTP call drives a complete conversation turn through the orchestration engine.

### Implemented files

| File | Package | Responsibility |
|---|---|---|
| `models.py` | `orchestration/` | Pydantic v2 models mirroring `agent_task.schema.json` |
| `task_loader.py` | `orchestration/` | Load and validate a task JSON file from disk |
| `session.py` | `orchestration/` | In-memory session state per conversation |
| `engine.py` | `orchestration/` | Step runner — dispatches each workflow action |
| `llm_adapter.py` | `agents/` | Stubbed LLM adapter, OpenAI path ready to activate |
| `pipeline.py` | `api/routes/` | `POST /pipeline/run` — sprint 1 E2E entry point |
| `sales.py` | `agents/` | Sales domain agent |
| `technical_support.py` | `agents/` | Technical support domain agent |
| `data_extraction.py` | `tools/` | Stub — extract caller fields |
| `end_call.py` | `tools/` | Stub — terminate session |
| `agent_transfer.py` | `tools/` | Stub — handoff to another agent |

Unit tests: 16 test cases across `test_task_loader`, `test_engine`, `test_llm_adapter`.

---

## Decision 1 — Python as the backend language

**Decision:** Python 3.11 with FastAPI and Pydantic v2.

**Rationale:**
- The LiveKit Agents SDK has first-class Python support. Node.js support exists but is less mature for voice agent workloads.
- Pydantic v2 provides JSON schema validation that maps directly to our `agent_task.schema.json` contract with zero additional library code.
- The AI/ML ecosystem — LLM clients, STT/TTS SDKs — is predominantly Python-first.
- FastAPI gives us async support, automatic OpenAPI docs, and Pydantic integration out of the box.

**Alternative considered:** Node.js / TypeScript — rejected because LiveKit's Python SDK is the primary supported path for agent workers, and splitting orchestration logic across two runtimes adds unnecessary operational complexity.

---

## Decision 2 — LLM adapter is stubbed this sprint

**Decision:** `llm_adapter.py` returns a deterministic placeholder response. No real API call is made.

**Rationale:** OpenAI API keys are not yet available. The stub allows the full pipeline to run end-to-end in tests and demos without any external dependency.

**How to activate next sprint:**
1. Set the `OPENAI_API_KEY` environment variable
2. In `llm_adapter.py`, replace `return self._stub_complete(...)` with `return self._call_openai(...)`

The real implementation is already written — it just needs uncommenting.

---

## Decision 3 — Tools are stubbed this sprint

**Decision:** `data_extraction.py`, `end_call.py`, and `agent_transfer.py` log their invocation and return placeholders.

**Rationale:** Real tool execution requires the Meisterwerk API integration and session persistence — both future sprint work. Stubbing allows the engine to reach and log tool steps correctly, proving the orchestration logic is wired up, without blocking on external dependencies.

---

## Conscious deviations from the architecture diagram

### API shape: one route instead of three

**Diagram:** `session_routes.py`, `token_routes.py`, `history_routes.py`  
**Built:** `pipeline.py` with `POST /pipeline/run`

Sessions as a REST resource require the database layer and LiveKit token infrastructure — both future sprint work. The single pipeline endpoint is sufficient for the first E2E text pipeline. It will be refactored into proper session routes when persistence is added.

**Impact:** The frontend `apiClient` cannot yet use the final API shape. Expected — frontend integration is a later sprint.

### No application service layer

**Diagram:** `session_service.py`, `conversation_service.py`  
**Built:** Session management lives directly in `pipeline.py`

With a single API route and no persistence, a service layer adds indirection without benefit. When the LiveKit agent needs to trigger conversations from a separate entry point, the service layer will be extracted at that point.

### Orchestration: one engine instead of router + planner + handoff

**Diagram:** `agent_router.py`, `planner.py`, `handoff_manager.py`  
**Built:** `engine.py` handles all three responsibilities

Multi-agent routing and context handoffs are not needed for a single-task pipeline. The engine's `_execute_step` method is the natural split point when multi-agent support is introduced.

### No agent base class hierarchy yet

**Diagram:** `base_agent.py` with `greeting_agent` and `task_agent` subclasses  
**Built:** `llm_adapter.py` + domain agents without shared base class

The greeting vs task distinction is handled by workflow step `action` values in the engine. Separate agent classes with a base class make sense once agents have meaningfully different behaviour beyond their system prompt — that point arrives with multi-agent handoffs.

---

## What remains for future sprints

| Package | Sprint | Dependency |
|---|---|---|
| Real LLM integration | Sprint 2 | OpenAI API key |
| LiveKit voice pipeline | Sprint 2 | LiveKit credentials |
| STT + TTS adapters | Sprint 2 | Deepgram + ElevenLabs keys |
| `application/` service layer | Sprint 2 | LiveKit agent needing shared entry point |
| `config/` + `providers.json` | Sprint 2 | Centralised settings |
| `database/` + migrations | Sprint 2+ | PostgreSQL persistence |
| `services/` logging + language | Sprint 2+ | Live pipeline running |
| Full REST session API | Sprint 2+ | Database layer |
| Frontend integration | Sprint 3+ | Final API shape |

---

*See also: [Tech Stack Decision](Tech-Stack-Decision) · [Architecture — Code Components](Architecture-Code-Components)*
