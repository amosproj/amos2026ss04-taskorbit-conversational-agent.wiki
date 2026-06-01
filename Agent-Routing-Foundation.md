
## Overview

This document describes the Agent Routing Foundation feature implemented for TaskOrbit. It replaces the original hard-coded keyword-based `MockIntentDetector` with a fully dynamic, LLM-driven intent routing pipeline that supports confidence gating, structured slot collection, tool dispatch, and multi-agent handoff.

---

## Problem Statement

The original system had two hard-coded intents detected via keyword matching and an `AgentTransferTool` that raised `NotImplementedError`. This meant:

- Every message was routed to the same agent regardless of user intent
- No confidence scoring — ambiguous inputs were silently mis-routed
- No structured data collection pipeline
- No live agent handoff capability

---

## Architecture

### Pipeline per Message

```
User message
    │
    ▼
1. IntentRouter (LLM call)
    ├─ confidence ≥ 0.7  ──► 2. AgentRegistry.create_by_name()
    │                              │
    │                              ▼
    │                         3. SlotExtractor (LLM call)
    │                              │
    │                              ▼
    │                         4. _build_system_prompt()
    │                              │
    │                              ▼
    │                         5. LLM reply generation
    │                              │
    │                              ▼
    │                         6. _dispatch_tool() [if slots complete]
    │                              │
    │                              ▼
    │                         ConversationResponse
    │
    ├─ confidence < 0.7  ──► Clarification response (no LLM reply call)
    │
    └─ no match / error  ──► Fallback clarification response
```

### Key Components

| Component | File | Role |
|---|---|---|
| `IntentRouter` | `src/taskorbit/intent/__init__.py` | LLM-based intent classification with confidence gating |
| `MockIntentDetector` | `src/taskorbit/intent/__init__.py` | Keyword fallback used when LLM classification fails |
| `AgentRegistry` | `src/taskorbit/agents/__init__.py` | Factory that constructs agents by name or config keyword |
| `ConversationOrchestrator` | `src/taskorbit/orchestration/__init__.py` | Main pipeline entry point |
| `SlotExtractor` | `src/taskorbit/slots/extractor.py` | LLM-driven structured data extraction from conversation history |
| `AgentTransferTool` | `src/taskorbit/tools/agent_transfer.py` | Hands off conversation to a different agent |
| `DataExtractionTool` | `src/taskorbit/tools/data_extraction.py` | Emits collected slot data when a workflow completes |
| `EndCallTool` | `src/taskorbit/tools/end_call.py` | Signals end of conversation |
| `seed_data.py` | `src/taskorbit/database/seed_data.py` | Default agent templates inserted into the database |

---

## Intent Detection

### How It Works

`IntentRouter.detect()` sends the current user message to the configured LLM with a system prompt that lists all known intents and their descriptions. The LLM responds with:

```json
{ "intent": "<intent_name>", "confidence": 0.85 }
```

- If `confidence >= 0.7` → the matched intent is returned and the pipeline continues
- If `confidence < 0.7` → `requires_clarification=True` is set; the orchestrator short-circuits and returns a clarification question to the user
- If no intent matches or the LLM returns `null` → `_FALLBACK_RESULT` is returned with `requires_clarification=True`
- If the LLM call fails entirely (network/parse error) → falls back to keyword-based `MockIntentDetector` with `confidence=0.5`, which also triggers clarification since 0.5 < 0.7

### Confidence Threshold

```python
CONFIDENCE_THRESHOLD = 0.7  # src/taskorbit/intent/__init__.py
```

### Clarification Message

```
"I want to make sure I help you with the right thing — could you tell me a bit more about what you're looking for?"
```

---

## Known Intents

Five intents are registered in `_KNOWN_INTENTS`:

| Intent | Agent | Required Inputs |
|---|---|---|
| `book_service_appointment` | `SalesAgent` | caller_name, email_address, phone_number, preferred_date |
| `customer_dissatisfaction_inquiry` | `CustomerDissatisfactionAgent` | caller_name, email_address, complaint_description, preferred_contact |
| `technical_support_request` | `TechnicalSupportAgent` | caller_name, issue_description |
| `general_inquiry` | `GeneralInquiryAgent` | _(none)_ |
| `appointment_management` | `AppointmentManagementAgent` | caller_name, booking_reference, requested_action |

To add a new intent, add an `IntentResult` entry to `_KNOWN_INTENTS` in `src/taskorbit/intent/__init__.py`. `IntentRouter` picks it up automatically — no other code changes needed.

---

## Agents

### Agent List

| Agent Class | `agent_name` | Purpose |
|---|---|---|
| `SalesAgent` | `sales` | Lead qualification, appointment booking |
| `TechnicalSupportAgent` | `technical_support` | Troubleshooting, issue diagnosis |
| `GeneralInquiryAgent` | `general_inquiry` | FAQs, product/policy questions |
| `AppointmentManagementAgent` | `appointment_management` | Reschedule, cancel, check existing bookings |
| `CustomerDissatisfactionAgent` | `customer_dissatisfaction` | Complaint capture, escalation |

### Adding a New Agent

1. Subclass `BaseAgent` in `src/taskorbit/agents/__init__.py`
2. Set `agent_name` and implement `handle_message()` + `get_task_definitions()`
3. Add a row to `AgentRegistry._REGISTRY` with matching keywords
4. Add a corresponding `IntentResult` to `_KNOWN_INTENTS` in `intent/__init__.py`
5. Add a seed template to `src/taskorbit/database/seed_data.py`
6. Re-run `poetry run python scripts/seed_defaults.py`

### Agent Selection

Agents are selected by `agent_name` from the `IntentResult` — not by `config.id`. This means the LLM drives routing, not the static config passed in the request.

```python
agent = AgentRegistry.create_by_name(intent.agent_name, request.agent_config, self)
```

---

## Slot Extraction

### How It Works

After intent detection, `SlotExtractor` makes an LLM call over the full conversation history to extract the required fields defined in the intent's `required_inputs`.

- Fields explicitly stated by the user are extracted and validated
- Fields not mentioned are marked `missing`
- The system prompt is augmented with `"Collected so far: ..."` and `"Still need from user: ..."` so the LLM naturally asks for outstanding fields
- Tool dispatch is blocked until `slot_result.is_complete` is `True`

### Validators

Built-in format validators prevent clearly malformed values from being stored:

| Type | Validation Rule |
|---|---|
| `email` | Must match `^[^@\s]+@[^@\s]+\.[^@\s]+$` |
| `phone` | Must contain at least 7 digits |
| `date` | Must match `YYYY-MM-DD` |

### Defining Required Inputs

Each intent declares its required fields:

```python
required_inputs=[
    {"name": "caller_name",   "type": "string", "required": True},
    {"name": "email_address", "type": "email",  "required": True},
    {"name": "preferred_date","type": "date",   "required": True},
    {"name": "service_location", "type": "location", "required": False},
]
```

Optional fields (`required: False`) are extracted if present but never block workflow completion.

---

## Tool Dispatch

Tools are dispatched automatically once all required slots are filled. The dispatch table in `ConversationOrchestrator._dispatch_tool()`:

| `ToolType` | Implementation | Effect |
|---|---|---|
| `DATA_EXTRACTION` | `DataExtractionTool` | Emits collected slot data |
| `AGENT_TRANSFER` | `AgentTransferTool` | Transfers conversation to another agent |
| `END_CALL` | `EndCallTool` | Sets response status to `ENDED` |

The dispatched tool and its result are returned in `ConversationResponse.tool_invoked` so the frontend can react (e.g. update the displayed agent label on transfer).

### AgentTransferTool

Validates `target_agent_id` against all registered agent names, preserves the full conversation history, and returns:

```json
{
  "transferred_to": "technical_support",
  "history_preserved": true,
  "message_count": 6
}
```

---

## ConversationResponse Fields

| Field | Type | Description |
|---|---|---|
| `conversation_id` | `str` | Echoed from the request |
| `reply` | `Message` | Assistant message to send to the user |
| `status` | `ConversationStatus` | `success`, `clarification`, `ended`, `error` |
| `selected_intent` | `str` | Name of the detected intent |
| `selected_agent` | `str` | `agent_name` of the agent that handled the turn |
| `intent_confidence` | `float` | Router confidence score (0.0–1.0) |
| `extracted_slots` | `dict` | Filled slot values (populated when `is_complete`) |
| `missing_slots` | `list[str]` | Slot names still needed from the user |
| `tool_invoked` | `ToolDefinition \| None` | Tool that was dispatched this turn, if any |
| `error` | `str` | Error message when `status == error` |

---

## Clarification & Fallback Behaviour

| Scenario | Behaviour |
|---|---|
| LLM confidence < 0.7 | Returns clarification question, no reply LLM call made |
| Unknown / null intent from LLM | Returns clarification question |
| LLM classification call fails | Falls back to keyword matching with confidence=0.5 → triggers clarification |
| Missing required slots | LLM is guided to ask the user; tool not dispatched |
| Malformed slot value (e.g. bad email) | Slot treated as missing; user asked to repeat |
| Empty / blank user message | Returns `status=error` immediately |

---

## Default Agent Templates

Five agent templates are seeded into the database:

| ID | Name |
|---|---|
| `sales-agent` | Sales Agent |
| `technical-support-agent` | Technical Support Agent |
| `general-inquiry-agent` | General Inquiry Agent |
| `appointment-management-agent` | Appointment Management Agent |
| `customer-dissatisfaction-agent` | Customer Dissatisfaction Agent |

To seed or re-seed:

```bash
cd backend
poetry run python scripts/seed_defaults.py
```

The script is idempotent — safe to run any number of times.

---

## Testing

### Running Tests

```bash
cd backend
poetry run pytest tests/test_agent_runtime.py tests/test_agent_transfer.py -v
```

### Test Coverage

| File | What It Covers |
|---|---|
| `tests/test_agent_runtime.py` | `MockIntentDetector`, `AgentRegistry` routing, orchestrator happy path and error handling |
| `tests/test_agent_transfer.py` | `AgentTransferTool` success, unknown agent ID, history preservation |

### Integration Testing via Swagger

1. Start the backend: `docker compose up backend`
2. Open `http://localhost:8000/docs`
3. POST to `/v1/conversations/process` with a user message
4. Verify `selected_intent`, `selected_agent`, `intent_confidence`, and `status` in the response

Example — complaint routing:
```json
{
  "conversation_id": "test-001",
  "agent_config": { "id": "sales-agent", "name": "Test", "persona": "Assistant", "greeting": "Hi" },
  "messages": [{ "role": "user", "content": "I am very unhappy with the service I received" }]
}
```

Expected: `selected_intent = "customer_dissatisfaction_inquiry"`, `selected_agent = "customer_dissatisfaction"`, `status = "success"`.

---

## Known Limitations / Future Work

| Item | Notes |
|---|---|
| Two LLM calls per turn | One for intent classification, one for reply — doubles voice latency. Fix: cache intent after first turn and skip re-classification on subsequent turns. |
| Orchestrator is stateless | Active agent is not persisted between turns; intent is re-detected every message. |
| LiveKit frontend continuity (Task 6) | Frontend should read `tool_invoked.type == "agent_transfer"` and update the displayed agent label without disconnecting the room. |
| `test_intent_router.py` missing (Task 7) | Unit tests for `IntentRouter` (high-confidence, low-confidence, unknown intent, parse failure) are not yet written. |
