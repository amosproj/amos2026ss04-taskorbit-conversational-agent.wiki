# Agent Task Example

A full worked example of an agent task definition — a front-desk receptionist for Mueller Plumbing that books service appointments over voice.

> **File location:** `backend/tasks/book_appointment.json`

---

## What this agent does

1. Greets the caller
2. Collects three pieces of information: full name, phone number, preferred appointment date
3. Confirms the details back to the caller
4. Ends the call

---

## Full JSON

```json
{
  "schema_version": "1.0.0",
  "task": {
    "name": "book_service_appointment",
    "description": "Collect caller details and request a preferred appointment date for a plumbing service.",
    "required_inputs": [
      {
        "name": "caller_name",
        "type": "string",
        "required": true,
        "description": "Full name of the caller."
      },
      {
        "name": "phone_number",
        "type": "string",
        "required": true,
        "description": "Callback number."
      },
      {
        "name": "preferred_date",
        "type": "date",
        "required": true,
        "description": "Preferred appointment date."
      }
    ],
    "workflow_steps": [
      {
        "id": "greet",
        "action": "send_first_message",
        "description": "Send greeting and explain the service flow."
      },
      {
        "id": "collect-data",
        "action": "extract_required_fields",
        "description": "Collect name, phone, and preferred date.",
        "tool": "extract_data"
      },
      {
        "id": "confirm",
        "action": "confirm_booking_details",
        "description": "Read back details and ask for confirmation."
      },
      {
        "id": "end",
        "action": "end_call",
        "description": "Close call after confirmation.",
        "tool": "end_call"
      }
    ]
  },
  "agent": {
    "agent_id": "front-desk-receptionist",
    "metadata": {
      "display_name": "Front Desk Receptionist",
      "persona": "Friendly, concise, and professional service receptionist",
      "description": "Handles appointment booking and hand-off for urgent support."
    },
    "instruction": "You are the receptionist for Mueller Plumbing. Gather required details, confirm them clearly, and keep responses short.",
    "first_message": "Hi, thanks for calling Mueller Plumbing. How can I help you today?",
    "variables": [
      {
        "name": "language",
        "type": "string",
        "default": "de",
        "description": "Current conversation language."
      },
      {
        "name": "is_urgent",
        "type": "boolean",
        "default": false,
        "description": "Whether caller requests urgent help."
      }
    ],
    "pipeline": {
      "stt": {
        "provider": "deepgram",
        "model": "nova-3"
      },
      "tts": {
        "provider": "elevenlabs",
        "model": "eleven_multilingual_v2",
        "voice_id": "21m00Tcm4TlvDq8ikWAM"
      },
      "llm": {
        "provider": "openai",
        "model": "gpt-4o-mini"
      }
    },
    "tools": [
      {
        "name": "extract_data",
        "description": "Extracts caller details from conversation turns.",
        "parameters": [
          { "name": "caller_name", "type": "string", "required": true },
          { "name": "phone_number", "type": "string", "required": true },
          { "name": "preferred_date", "type": "string", "required": true }
        ]
      },
      {
        "name": "end_call",
        "description": "Ends the active voice call session.",
        "parameters": []
      }
    ]
  }
}
```

---

## Step-by-step walkthrough

### Step 1 — `greet` (`send_first_message`)

The engine recognises `send_first_message` and returns `agent.first_message` directly — **no LLM call**. This keeps the greeting instant and deterministic.

```
Agent: "Hi, thanks for calling Mueller Plumbing. How can I help you today?"
```

### Step 2 — `collect-data` (`extract_required_fields` + `tool: extract_data`)

The engine passes the conversation to the LLM with the agent's `instruction` as the system prompt. The `extract_data` tool is stubbed this sprint — it logs the invocation and the LLM handles the conversational extraction.

```
User:  "I'd like to book an appointment. My name is Ana Müller."
Agent: [LLM response asking for phone and date]
```

### Step 3 — `confirm` (`confirm_booking_details`)

A pure LLM step — no tool. The LLM reads back the collected details and asks for confirmation.

```
Agent: [LLM reads back: name, phone, date — asks "Is that correct?"]
```

### Step 4 — `end` (`end_call` + `tool: end_call`)

The engine stubs the `end_call` tool and returns a closing message. Session is marked `is_complete: true`.

```
Agent: "Thank you. Goodbye!"
```

---

## Try it yourself

```bash
# Turn 1 — greeting
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{"task_path": "tasks/book_appointment.json"}'

# Turn 2 — user provides name (use session_id from turn 1)
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{
    "task_path": "tasks/book_appointment.json",
    "session_id": "<id from turn 1>",
    "message": "My name is Ana Müller, my number is 0171 555 1234"
  }'
```

---

*See also: [Agent Task Schema](Agent-Task-Schema) · [API Reference](API-Reference)*
