# Database Setup

## Overview
TaskOrbit uses PostgreSQL as its database, managed via SQLAlchemy (async) and Alembic for migrations.

## Technology
- **Database:** PostgreSQL 16
- **ORM:** SQLAlchemy (async)
- **Migrations:** Alembic
- **Driver:** psycopg (async)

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

## Schema

### users
| Column | Type | Description |
|---|---|---|
| id | Integer | Primary key |
| username | String | Unique username |
| email | String | Unique email |
| hashed_password | String | Hashed password |
| is_active | Boolean | Account status |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |

### chat_histories
| Column | Type | Description |
|---|---|---|
| id | Integer | Primary key |
| user_id | Integer | Foreign key to users |
| conversation_id | String | Foreign key to conversations |
| role | String | Message role (user/assistant) |
| message | Text | Message content |
| timestamp | DateTime | Message timestamp |

## Environment Variables
All credentials are managed in `.env`:

## Running Tests
```bash
poetry run pytest tests/test_crud.py -v
```