# LiveKit Cloud Setup

Developer setup for the LiveKit Cloud integration delivered in [#26](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/26).

---

## What you need

| Variable | Where it lives | Where to get it |
|---|---|---|
| `LIVEKIT_URL` | `backend/.env` + `frontend/.env.local` (as `VITE_LIVEKIT_URL`) | LiveKit Cloud → Settings → Project — looks like `wss://your-project.livekit.cloud` |
| `LIVEKIT_API_KEY` | `backend/.env` only | LiveKit Cloud → Settings → API keys → **Create key** |
| `LIVEKIT_API_SECRET` | `backend/.env` only | Shown once at key creation — copy immediately |

The frontend never sees the API key or secret.

---

## Steps

1. **Sign in** at [cloud.livekit.io](https://cloud.livekit.io) and pick (or create) your project.
2. **Create an API key** — Settings → API keys → Create key. Copy both the key and the secret to a temporary note before closing the modal.
3. **Find the WebSocket URL** — Settings → Project. Format: `wss://<handle>.livekit.cloud`.
4. **Configure backend** — copy `backend/.env.example` to `backend/.env` and fill in `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`.
5. **Configure frontend** — set `VITE_LIVEKIT_URL` in `frontend/.env.local` to the same URL.
6. **Run** — `docker compose up --build` from the repo root.

---

## How the token flow works

```
Browser ──fetch /api/v1/livekit/token──▶ Vite proxy ──▶ Backend
                                                         │
                                                         ├─ reads LIVEKIT_* from .env
                                                         ├─ signs JWT with key + secret
                                                         └─ returns { token, url, room, identity }

Browser ──Room.connect(url, token)──▶ LiveKit Cloud
```

The backend mints **short-lived JWTs (6h TTL)** scoped to a single `(room, identity)` pair. The frontend uses the JWT directly with `livekit-client` — it never touches the API secret.

---

## Where the code lives

| File | Role |
|---|---|
| `backend/src/taskorbit/api/routes/livekit.py` | The `POST /v1/livekit/token` route |
| `backend/src/taskorbit/types.py` | Request / response Pydantic models |
| `backend/src/taskorbit/config.py` | Reads `LIVEKIT_*` from environment |
| `backend/tests/test_livekit_route.py` | Route unit tests |
| `frontend/src/lib/livekitToken.ts` | Frontend's typed token client |

---

## Architecture context

This is the *infrastructure* slice — it terminates at "browser holds a valid token and can join a LiveKit room." Audio publish/subscribe lives in [#14](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/14) (STT) and [#15](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/15) (TTS); the Python agent worker that joins rooms server-side is owned by a downstream ticket.

See also: [System Architecture](System-Architecture).

---

## References

- Ticket [#26 — Setup LiveKit Infrastructure](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/26)
- LiveKit Cloud docs: [docs.livekit.io](https://docs.livekit.io/)
