# Database Setup

## Overview
TaskOrbit uses PostgreSQL as its database, managed via SQLAlchemy and Alembic for migrations.

## Technology
- Database: PostgreSQL 16
- ORM: SQLAlchemy
- Migrations: Alembic
- Driver: psycopg

## Local Development Setup

### Prerequisites
- Docker Desktop running

### Start the database
docker compose up -d postgres

### Run migrations
cd backend
poetry run alembic upgrade head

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
| id | String | Primary key |
| agent_id | String | Agent identifier |
| agent_name | String | Agent display name |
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
conversation_messages is the single source of truth for chat messages. It links to both conversations and users. The chat_histories table has been removed and replaced by extending conversation_messages with a user_id column.

## Environment Variables
All credentials are managed in .env:
DATABASE_URL=postgresql://taskorbit:taskorbit@localhost:5435/taskorbit

## Running Tests
cd backend
poetry run pytest tests/test_crud.py -v
Expected output: 11 passed