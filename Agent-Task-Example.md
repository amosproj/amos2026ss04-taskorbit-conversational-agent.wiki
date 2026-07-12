# Agent Task Example

A full worked example against the real, current API: a booking assistant that collects restaurant reservation details, using the `AgentConfig` schema described in [Agent Task Schema](Agent-Task-Schema) and the `POST /v1/conversations/process` endpoint described in [API Reference](API-Reference).

> There is no `backend/tasks/book_appointment.json` file anymore — it was deleted along with the `/pipeline/run` endpoint that loaded it. Agent definitions are sent inline as `AgentConfig` objects; there is nothing to load from disk.

---

## What this agent does

1. Greets the caller with a fixed `greeting` (no LLM call needed for this turn).
2. Collects reservation details — `date`, `time`, `party_size` — via a `data_extraction` tool.
3. Because that tool has `confirmation.required: true`, the conversation pauses and asks the user to confirm before the booking is considered final.
4. The frontend answers back with `confirmation_id` + `decision: "confirm"` on the next turn.

---

## The `AgentConfig`

```json
{
  "id": "booking_agent",
  "name": "Booking Assistant",
  "persona": "You help users book restaurant reservations.",
  "greeting": "Hi! I can help you book a table. What day works for you?",
  "stt": { "provider": "deepgram", "language": "multi", "model": "nova-3" },
  "llm": { "provider": "openai", "model": "gpt-4o-mini" },
  "tts": { "provider": "elevenlabs", "voice_id": "21m00Tcm4TlvDq8ikWAM", "model": "eleven_multilingual_v2" },
  "tools": [
    {
      "id": "book_table",
      "name": "book_table",
      "type": "data_extraction",
      "description": "Collect reservation details",
      "confirmation": {
        "required": true,
        "prompt": "Confirm booking for {party_size} on {date}?"
      },
      "parameters": { "date": null, "time": null, "party_size": null }
    }
  ],
  "workflow_dependencies": [],
  "allowed_handoffs": []
}
```

Every field here maps directly to the schema in [Agent Task Schema](Agent-Task-Schema) — `persona` (not `instructions`), `greeting` (not `first_message`), no `variables`, no `engine`, no `vad`. The tool's `confirmation` block is singular and lives on the tool itself, not on the agent.

---

## Turn 1 — request

```json
{
  "agent_config": { "...": "the AgentConfig object above" },
  "messages": [
    { "role": "user", "content": "Table for 4 tomorrow at 7pm" }
  ]
}
```

`conversation_id` is omitted — this is the first turn, so the backend auto-creates a conversation and returns its id. Because `greeting` is non-empty, the backend also persists it as the opening assistant message before processing this turn.

## Turn 1 — response

```json
{
  "conversation_id": "3f2a1c9e-7b41-4d6e-9a10-8c2b5e0d7f61",
  "reply": {
    "role": "assistant",
    "content": "Great, booking a table for 4 tomorrow at 7pm — shall I confirm?"
  },
  "tool_invoked": {
    "id": "book_table",
    "name": "book_table",
    "type": "data_extraction",
    "description": "Collect reservation details",
    "confirmation": { "required": true, "prompt": "Confirm booking for {party_size} on {date}?" },
    "parameters": { "date": "tomorrow", "time": "19:00", "party_size": 4 }
  },
  "confirmation": {
    "confirmation_id": "conf_abc123",
    "action": "book_table",
    "description": "Book table for 4 tomorrow at 7pm"
  },
  "selected_intent": "book_reservation",
  "selected_agent": "booking_agent",
  "intent_confidence": 0.94,
  "status": "confirmation_required",
  "error": "",
  "extracted_slots": { "date": "tomorrow", "time": "19:00", "party_size": 4 },
  "missing_slots": [],
  "locked_intent_name": "book_reservation",
  "next_active_tool_id": "book_table",
  "completed_workflow_steps": [],
  "latency_ms": {
    "stt_processing": null,
    "llm_call": 812.4,
    "llm_api": 790.1,
    "tool_call": 2.1,
    "tts_synthesis": null,
    "total": 815.0,
    "voice_turn": null
  }
}
```

Note `status: "confirmation_required"` — the tool has all slots filled (`missing_slots` is empty) but will not actually run until the user confirms, because `book_table.confirmation.required` is `true`. `latency_ms.stt_processing` and `.tts_synthesis` are `null` because this was a text-path call through `/v1/conversations/process`, which never touches audio.

---

## Turn 2 — answering the confirmation

The next request carries the `conversation_id` from turn 1, the growing `messages` array, and the confirmation fields defined on `ConversationRequest`:

```json
{
  "conversation_id": "3f2a1c9e-7b41-4d6e-9a10-8c2b5e0d7f61",
  "agent_config": { "...": "same AgentConfig as turn 1" },
  "messages": [
    { "role": "user", "content": "Table for 4 tomorrow at 7pm" },
    { "role": "assistant", "content": "Great, booking a table for 4 tomorrow at 7pm — shall I confirm?" },
    { "role": "user", "content": "Yes, that's correct" }
  ],
  "confirmation_id": "conf_abc123",
  "decision": "confirm"
}
```

`decision` is either `"confirm"` or `"reject"` per the `ConversationRequest` schema — see [API Reference](API-Reference) for the full field table. The exact reply text and resulting `status` on this second turn depend on the orchestration engine's confirmation-handling logic; only the request shape above is guaranteed by the schema.

---

## Try it yourself

```bash
curl -X POST http://localhost:8000/v1/conversations/process \
  -H "Content-Type: application/json" \
  -d '{
    "agent_config": {
      "id": "booking_agent",
      "name": "Booking Assistant",
      "persona": "You help users book restaurant reservations.",
      "greeting": "Hi! I can help you book a table. What day works for you?",
      "stt": {"provider": "deepgram", "language": "multi", "model": "nova-3"},
      "llm": {"provider": "openai", "model": "gpt-4o-mini"},
      "tts": {"provider": "elevenlabs", "voice_id": "21m00Tcm4TlvDq8ikWAM", "model": "eleven_multilingual_v2"},
      "tools": [
        {
          "id": "book_table",
          "name": "book_table",
          "type": "data_extraction",
          "description": "Collect reservation details",
          "confirmation": {"required": true, "prompt": "Confirm booking for {party_size} on {date}?"},
          "parameters": {"date": null, "time": null, "party_size": null}
        }
      ],
      "workflow_dependencies": [],
      "allowed_handoffs": []
    },
    "messages": [
      {"role": "user", "content": "Table for 4 tomorrow at 7pm"}
    ]
  }'
```

Copy `conversation_id` from the response into the next call's `"conversation_id"` field to continue the same conversation.

---

*See also: [Agent Task Schema](Agent-Task-Schema) · [API Reference](API-Reference) · [Agent Configuration Management](Agent-Configuration-Management)*
