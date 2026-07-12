# TaskOrbit User Documentation

## What is TaskOrbit

TaskOrbit is a conversational AI platform designed to handle multi-step tasks reliably over voice and chat. Traditional voice agents fail in production because their behaviour is governed by a single, monolithic system prompt that grows unmanageable as requirements expand — causing instruction drift, inconsistent responses, and slow iteration cycles. TaskOrbit replaces the single giant prompt with a structured, per-agent configuration (persona, tools, and workflow rules) plus a lightweight orchestration engine that drives the conversation turn by turn.

## Key Concepts

| Concept | Description |
|---|---|
| Agent Configuration | The full definition of one agent: persona, greeting, STT/LLM/TTS providers, tools, and workflow rules. See [Agent Task Schema](Agent-Task-Schema) |
| Conversation | One conversation run, identified by `conversation_id`, holding message history, extracted slots, and workflow progress |
| Orchestration Engine | The backend component that evaluates intent, routes to an agent, calls tools, and drives the conversation turn by turn |
| Tool | A callable action an agent can trigger: `data_extraction`, `agent_transfer`, `end_call`, or `external_api` |
| Confirmation | A pause point before a tool with `confirmation.required: true` actually executes, requiring the user to confirm or reject |
| Template / Custom Agent | A built-in default agent, or a user's customized copy of one (see the `/v1/user-agents` flow below) |

## Getting Started

### Prerequisites

Docker Desktop is the only required local installation. Python, Poetry, Node.js, and PostgreSQL all run inside containers.

### Running the Full Stack

1. Clone the repository.
2. Copy the environment template files:
```bash
   cp backend/.env.example backend/.env
   cp frontend/.env.example frontend/.env.local
```
3. Start the stack:
```bash
   docker compose up --build
```
4. This starts **eight services**:
   - `postgres` — PostgreSQL, exposed on host port **5435** (mapped to 5432 in the container, to avoid clashing with a local Postgres install)
   - `backend` — FastAPI HTTP API, port 8000
   - `worker` — LiveKit voice agent (STT → orchestrator → TTS), port 8001
   - `frontend` — Vite dev server with hot reload, port 5173
   - `prometheus` — metrics, port 9090
   - `loki` — log aggregation, port 3100
   - `promtail` — log shipper (no exposed port)
   - `grafana` — dashboards, port 3000
5. Open http://localhost:5173 in your browser.

The first run takes several minutes while Docker pulls and builds base images. Subsequent starts are fast.

## Using the Agent

### Example: A Complete Agent

A worked example bundled with this documentation is a **Booking Assistant** that collects restaurant reservation details — date, time, and party size — and confirms them before booking:

1. **Greet** — the agent sends its configured `greeting` immediately (no LLM call needed for this turn).
2. **Collect** — the agent gathers the reservation details via a `data_extraction` tool.
3. **Confirm** — because that tool requires confirmation, the conversation pauses and asks the user to confirm before proceeding.
4. **Book** — the user confirms and the turn completes.

This agent is defined as a plain JSON `AgentConfig` object sent directly in the API request — there is no task file on disk to point at. See [Agent Task Example](Agent-Task-Example) for the complete, working request/response pair, and [Agent Task Schema](Agent-Task-Schema) for the full field reference. For interactive, always-current API docs, see http://localhost:8000/docs.

### Agent Configuration

Agents can be built and saved through the configuration UI at http://localhost:5173/config, or managed directly via the API.

Two related persistence paths exist:

- **`/v1/agent-configs`** — flat save/load/update/delete of a named configuration. See [Agent Configuration Management](Agent-Configuration-Management) for the full request/response contract.
- **`/v1/user-agents`** — a template-aware flow, described next.

#### Saving and customizing an agent (`/v1/user-agents`)

- `GET /v1/user-agents` returns every agent visible to you: your own customized copies, plus every built-in template you haven't touched yet. The list never shrinks — untouched templates always show up alongside your customizations.
- Editing a template you haven't saved before and clicking **Save** clones that template into your own copy on first save (copy-on-write); the shared template itself is never modified. Saving again just updates your copy.
- **Save as new** always creates an entirely new, independent agent — it never overwrites whatever you currently have loaded.
- Deleting your customized copy doesn't delete the template — the agent simply reverts to showing the original, unmodified template.

### Voice Interface

1. Open http://localhost:5173.
2. Click **Start Session** — the browser will request microphone access.
3. The agent delivers its greeting; the microphone is automatically enabled after the greeting plays.
4. Speak naturally. A turn commits automatically after approximately two seconds of silence. You can also click **Send** to commit the turn immediately.
5. The agent's response is synthesized via ElevenLabs and plays through your browser speakers.
6. To interrupt the agent mid-response, start speaking — barge-in detection cuts the agent's audio immediately and begins processing your new turn.
7. Click **End Call** to terminate the session.

### Persona Guardrails

Each agent can define an explicit operating scope via `persona_constraints` in its configuration: `scope` (a description of what the agent should stay within), `out_of_scope` (a list of categories to refuse — e.g. medical or legal advice), and `refusal_template` (the message returned when a request falls outside scope). The orchestration engine enforces this at the system-prompt level automatically. See [Agent Task Schema](Agent-Task-Schema#personaconstraints) for the exact fields.

## API Access

TaskOrbit exposes a REST API for programmatic use. The base URL when running locally is `http://localhost:8000`. All routes are prefixed with `/v1` except `/health`. Interactive documentation is available at http://localhost:8000/docs.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Service health check |
| `POST` | `/v1/conversations/process` | Submit a conversation turn and receive the agent's reply |
| `POST` | `/v1/conversations/stream` | Same, streamed as Server-Sent Events |
| `GET` | `/v1/conversations` | List conversations |
| `GET` | `/v1/conversations/{id}/history` | Full history for one conversation |
| `GET` | `/v1/agent-configs` | List all saved agent configurations |
| `GET` | `/v1/agent-configs/{id}` | Load a specific saved configuration |
| `POST` | `/v1/agent-configs` | Save a new agent configuration |
| `GET` | `/v1/user-agents` | List agents visible to you (templates + your customizations) |
| `POST` | `/v1/user-agents` | Save a brand-new agent |
| `PUT` | `/v1/user-agents/{id}` | Customize an agent (update or clone-from-template) |
| `POST` | `/v1/livekit/token` | Mint a LiveKit room token for a voice session |
| `POST` | `/v1/tts/synthesize` | Text-to-speech fallback for typed input |

This is a user-facing summary, not the complete contract. For every endpoint, full request/response field tables, and error codes, see [API Reference](API-Reference) and [Agent Configuration Management](Agent-Configuration-Management). For system design, see [System Architecture](System-Architecture).

---

*See also: [Agent Task Schema](Agent-Task-Schema) · [Agent Task Example](Agent-Task-Example) · [API Reference](API-Reference) · [Agent Configuration Management](Agent-Configuration-Management) · [System Architecture](System-Architecture)*
