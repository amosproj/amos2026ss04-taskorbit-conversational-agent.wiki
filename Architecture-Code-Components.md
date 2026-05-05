# Architecture — Code Components

This page describes the file and package structure of the backend.

> **Diagram file:** `Documentation/Code Components Overview.png`  
> **PlantUML source:** `Documentation/code_components_v2.puml` *(Architecture v2, )*

---

## Backend Package Structure

```
backend/
└── src/
    └── taskorbit/
        ├── api/
        │   └── routes/
        │       ├── pipeline.py          
        │       ├── session_routes.py    
        │       ├── token_routes.py      
        │       └── history_routes.py    
        ├── orchestration/
        │   ├── models.py                 
        │   ├── task_loader.py            
        │   ├── session.py                
        │   ├── engine.py                
        │   ├── agent_router.py         
        │   ├── planner.py                
        │   └── handoff_manager.py        
        ├── agents/
        │   ├── llm_adapter.py           
        │   ├── sales.py                 
        │   ├── technical_support.py     
        │   ├── base_agent.py            
        │   ├── greeting_agent.py        
        │   └── task_agent.py            
        ├── tools/
        │   ├── data_extraction.py         
        │   ├── end_call.py                
        │   └── agent_transfer.py          
        ├── application/
        │   ├── session_service.py       
        │   └── conversation_service.py  
        ├── livekit_agent/
        │   ├── worker.py                 
        │   └── voice_pipeline.py         
        ├── services/
        │   ├── language_service.py      
        │   ├── logging_service.py       
        │   └── log_records_service.py   
        ├── integrations/
        │   ├── livekit_client.py        
        │   ├── deepgram_client.py       
        │   ├── llm_client.py            
        │   └── elevenlabs_client.py     
        ├── database/
        │   ├── models.py                
        │   ├── repositories.py          
        │   ├── log_records_repository.py 
        │   └── migrations/              
        ├── config/
        │   ├── settings.py             
        │   └── providers.json          
        ├── config.py                   
        └── types.py                    
```

---

##  Components — Detail

### `orchestration/models.py`
Pydantic v2 models that mirror `agent_task.schema.json` exactly. Every field, every constraint. This is the single source of truth for the data shape across the entire backend. Any code that touches a task JSON goes through these models.

### `orchestration/task_loader.py`
Reads a task JSON file from disk, parses it, and validates it through the Pydantic models. Raises typed exceptions (`FileNotFoundError`, `TaskValidationError`) so callers can return clean HTTP responses.

### `orchestration/session.py`
A dataclass holding all mutable state for one conversation: current step index, collected fields, session variables, conversation history, and a completion flag. Nothing else in the system holds state — this is the single source of truth for a running conversation.

### `orchestration/engine.py`
The step runner. On each turn it reads the active workflow step's `action` field and dispatches:
- `send_first_message` → returns `agent.first_message` directly, no LLM call
- `end_call` → stubs the tool, returns goodbye
- any step with a `tool` field → logs `[TOOL STUB]` then calls LLM
- all other steps → delegates to `llm_adapter`

After each turn it advances the step pointer and marks the session complete when all steps are exhausted.

### `agents/llm_adapter.py`
Thin wrapper around the LLM provider. Currently returns a stub response. The real `_call_openai()` method is already written and commented in — activate next sprint by setting `OPENAI_API_KEY` and uncommenting one line in `complete()`. Provider and model are read from the task JSON's `pipeline.llm` block — nothing is hardcoded.

### `agents/sales.py` + `agents/technical_support.py`
Domain-specific agent implementations for the two initial use cases. Will inherit from `base_agent.py` once that class is introduced in a  sprint.

### `tools/data_extraction.py` + `tools/end_call.py` + `tools/agent_transfer.py`
Stub implementations of the three tools defined in the example task JSON. Currently log their invocation and return placeholders. Real implementations come when the Meisterwerk API integration is built.

### `api/routes/pipeline.py`
`POST /pipeline/run` — the  entry point. Manages in-memory sessions keyed by UUID. Creates a session on first call (no `session_id`), resumes on subsequent calls. Returns `session_id`, `reply`, `current_step`, and `is_complete`.

---

## Connection Map ()

```
pipeline.py
    → task_loader.py  → models.py
    → engine.py       → models.py
                      → session.py
                      → llm_adapter.py
                      → tools/ (stubbed)
```

---

##  Package Responsibilities

| Package | When needed | Why |
|---|---|---|
| `application/` | Sprint 2 | Service layer between API and engine — needed when LiveKit agent also needs to trigger conversations |
| `livekit_agent/` | Sprint 2 | Voice pipeline bootstrap — joins LiveKit room, pipes STT and TTS |
| `integrations/` | Sprint 2 | Real provider clients — Deepgram, ElevenLabs, OpenAI, LiveKit |
| `services/` | Sprint 2+ | Language detection, structured logging, log record persistence |
| `database/` | Sprint 2+ | SQLAlchemy models, Alembic migrations, repositories |
| `config/` | Sprint 2 | Centralised settings loaded from env vars + providers.json |

---

*See also: [Architecture — Runtime](Architecture-Runtime) · [Architecture Decisions — ](Architecture-Decisions-Sprint-1)*
