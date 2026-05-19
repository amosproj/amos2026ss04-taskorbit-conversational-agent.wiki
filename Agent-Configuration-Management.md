# API Reference

**Base URL (local):** `http://localhost:8000`

**Auto-generated docs (Swagger UI):** http://localhost:8000/docs  
**OpenAPI JSON:** http://localhost:8000/openapi.json

**Frontend dev proxy:** The React app calls `/api/*`, which Vite forwards to the backend (see `frontend/vite.config.ts`). Example: `GET /api/v1/agent-configs` → `GET http://localhost:8000/v1/agent-configs`.

**Database:** Agent configurations require PostgreSQL. Run migrations before using agent-config endpoints:

```bash
docker compose up postgres -d
cd backend && poetry run alembic upgrade head