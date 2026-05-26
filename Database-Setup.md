# Database Setup

## Overview
TaskOrbit uses PostgreSQL as its database, managed via SQLAlchemy (async) and Alembic for migrations.

## Technology
- **Database:** PostgreSQL 16
- **ORM:** SQLAlchemy (async)
- **Migrations:** Alembic
- **Driver:** psycopg (async)
- **Test Driver:** aiosqlite (in-memory SQLite for tests)

## Local Development Setup

### Prerequisites
- Docker Desktop running

### Start the database
```bash
docker compose up -d postgres
```

### Run migrations
```bash
cd backend
poetry run alembic upgrade head
```

## Conversation Persistence (Auto-create on first message)

### Behaviour
When `POST /v1/conversations/process` is called, the backend automatically
creates a `Conversation` row if one does not exist for the given
`conversation_id`. Both the user message and assistant reply are then
persisted to `conversation_messages`. This logic lives in
`ConversationOrchestrator._persist_messages()` so it benefits both the
REST route and the voice path (LiveKit worker).

### Voice Path
The LiveKit worker opens a per-call `AsyncSession` and passes it to
`build_default_agent(db=session, conversation_id=conversation_id)`.
The `conversation_id` is generated client-side by the frontend and
forwarded through the LiveKit JWT metadata so voice calls persist under
the same id the History page uses to load messages.

### Frontend Wiring
- On page load, `ConversationalChat.tsx` calls `GET /v1/conversations` and
  displays a count of previous conversations.
- The History page (`HistoryPage.tsx`) calls `GET /v1/conversations` to list
  past conversations and `GET /v1/conversations/{id}/messages` to display
  messages for a selected conversation.

### SBOM Impact
No new dependencies added in this feature.

## API Endpoints

### Conversations
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /v1/conversations | Create a new conversation with a generated UUID |
| GET | /v1/conversations | Get all conversations (used by frontend on page load) |
| GET | /v1/conversations/{conversation_id}/messages | Get all messages for a conversation |
| POST | /v1/conversations/process | Process a message, auto-create conversation if needed, persist messages |

### Example — Get all conversations
```bash
curl http://localhost:8000/v1/conversations
```
Response:
```json
{"conversations": [{"id": "...", "agent_name": "TaskOrbit", "started_at": "..."}]}
```

## Schema

### users
| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| username | String | Unique username |
| email | String | Unique email |
| hashed_password | String | Hashed password |
| is_active | Boolean | Account status |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |

### conversations
| Column | Type | Description |
|--------|------|-------------|
| id | String | Primary key (UUID, generated client-side or by POST /v1/conversations) |
| agent_id | String | Agent identifier (from request agent_config) |
| agent_name | String | Agent display name (from request agent_config) |
| started_at | DateTime | Conversation start |
| ended_at | DateTime | Conversation end (nullable) |

### conversation_messages (canonical message store)
| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| conversation_id | String | Foreign key to conversations |
| user_id | Integer | Foreign key to users (nullable) |
| role | String | Message role (user/assistant) |
| content | String | Message content |
| created_at | DateTime | Message timestamp |

### tool_executions
| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| conversation_id | String | Foreign key to conversations |
| tool_id | String | Tool identifier |
| tool_type | String | Type of tool |
| confirmed | Boolean | Whether execution was confirmed |
| executed_at | DateTime | Execution timestamp |
| result | JSON | Tool execution result (nullable) |

## Canonical Message Store
`conversation_messages` is the single source of truth for chat messages. It links to both conversations and users. The `chat_histories` table has been removed and replaced by extending `conversation_messages` with a `user_id` column.

## Environment Variables
Copy `.env.example` to `.env` and fill in your credentials:
```bash
cp .env.example .env
```

## Running Tests
```bash
cd backend
poetry run pytest tests/test_crud.py -v
poetry run pytest tests/test_conversations_route.py -v
```
Expected output: 11 passed (crud), 9 passed (conversations route)