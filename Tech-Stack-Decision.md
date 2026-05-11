# Tech Stack Decision

This page documents the technology choices for the TaskOrbit backend and the reasoning behind them.

---

## Backend

| Technology | Version | Role |
|---|---|---|
| Python | 3.11 | Primary backend language |
| FastAPI | Latest | HTTP API framework |
| Pydantic v2 | Latest | Data validation + schema enforcement |
| Poetry | Latest | Dependency management |
| structlog | Latest | Structured logging |
| pytest | Latest | Unit testing |

**Why Python over Node.js?**

The decision came down to three concrete factors:

1. **LiveKit SDK maturity.** LiveKit's Python Agents SDK is the primary supported path for building voice agent workers. The Node.js SDK exists but is documented as less mature for agent workloads. Since LiveKit is load-bearing infrastructure for us, we follow the best-supported path.

2. **Pydantic + JSON schema.** Our entire orchestration logic is driven by `agent_task.schema.json`. Pydantic v2 validates JSON against Python models directly — no extra library, no glue code. The schema becomes runnable validation with one decorator.

3. **AI/ML ecosystem.** Every LLM client library (OpenAI, Anthropic, Google), every STT/TTS SDK, and every AI framework is Python-first. We will not fight the ecosystem.

---

## Frontend

| Technology | Version | Role |
|---|---|---|
| React | 19 | UI framework |
| Vite | 5 | Build tool + dev server |
| TypeScript | Latest | Type safety |
| Tailwind CSS | Latest | Styling |
| shadcn/ui | Latest | Component library |
| LiveKit Client SDK | Latest | WebRTC audio in browser |

---

## Infrastructure

| Technology | Role |
|---|---|
| Docker + docker-compose | Local dev environment |
| PostgreSQL | Persistence (Sprint 2+) |
| Google Cloud Platform (GCP) | Production deployment target |
| LiveKit Cloud | Realtime audio transport |
| Alembic | Database migrations |

---

## External AI Providers

| Role | Provider | Model | Status |
|---|---|---|---|
| LLM | OpenAI | gpt-4o-mini |  (API key pending) |
| STT | Deepgram | nova-3 |  |
| TTS | ElevenLabs | eleven_multilingual_v2 |  |

**LLM provider note:** The LLM provider is currently hardcoded to the OpenAI path in `llm_adapter.py`. The model itself is read from the task JSON's `pipeline.llm` block — so switching models requires only changing the task file, not the code. Switching providers (e.g. to Gemini) requires updating `llm_adapter.py` once a decision is made.

---

*See also: [Getting Started](Getting-Started)*
