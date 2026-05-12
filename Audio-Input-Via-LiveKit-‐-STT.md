## Overview

TaskOrbit uses **Deepgram** for speech-to-text, wired into a **livekit-agents** `AgentSession`. Audio flows from the browser microphone through a LiveKit room, gets transcribed, and lands in the orchestrator as a plain-text message. The pipeline is push-to-talk: the backend only processes a turn when the user explicitly presses **Send** along with automatic send if there is a long pause (or silence) lasting greater than ~2 seconds.

---

## Full Pipeline

```
Browser mic
  │
  ▼  (WebRTC audio track published to LiveKit room)
LiveKit Room
  │
  ▼
Voice Activity Detection ─── detects speech start/end for framing
  │
  ▼
Deepgram STT  ─── nova-3 model, multi-language
  │  (WebSocket streaming, interim + final results)
  ▼
AgentSession ChatContext  ─── accumulates user messages
  │
  ▼  (when Send button pressed/long pause → commit_turn data packet)
OrchestratorAgent.llm_node()
  │
  ▼
ConversationOrchestrator.process_message()
  │
  ▼
ElevenLabs TTS  ─── reply audio streamed back
  │
  ▼
lk.transcription topic  ─── received by frontend
```

---

## Turn/Message Commit: Two Modes

### 1. Manual Send (Push-to-Talk)

The user clicks the **Send** button in the UI. The frontend publishes a `{"type": "commit_turn"}` data packet over the LiveKit data channel. The worker receives it and triggers `session.generate_reply()`.

```
User clicks Send
  → frontend: localParticipant.publishData({"type": "commit_turn"})
  → worker: data_received event fires
  → agent.request_reply() + session.generate_reply()
```

### 2. Auto-Send on Silence (2-second pause)

When the user stops speaking for more than **2 seconds** while the mic is active, the frontend automatically commits the turn — no button press needed.

```
User stops speaking
  → Silero VAD detects silence
  → 2 s debounce timer starts in the frontend
  → if no new speech within 2 s: publishData({"type": "commit_turn"})
  → same path as manual Send
```

This is configured via the `silence_threshold_ms` field in the agent config (stored as `AgentConfig.vad.silence_threshold_ms`). The default is **2000 ms**.

Both paths converge at the same `commit_turn` handler in the worker — the backend has no distinction between the two trigger sources.

---

## Backend

### STT Configuration

**File:** `backend/src/taskorbit/config.py`

| Setting | Default | Description |
|---|---|---|
| `DEEPGRAM_API_KEY` | _(required)_ | Deepgram API key |
| `DEEPGRAM_MODEL` | `nova-3` | Most accurate Deepgram model |
| `DEEPGRAM_LANGUAGE` | `multi` | Auto-detect language per utterance |

`.env` example:
```
DEEPGRAM_API_KEY=dg_...
DEEPGRAM_MODEL=nova-3
DEEPGRAM_LANGUAGE=multi
```

---

### AgentSession Wiring

**File:** `backend/src/taskorbit/livekit_agent/session.py`

```python
AgentSession(
    vad=silero.VAD.load(),
    stt=deepgram.STT(
        api_key=cfg.deepgram_api_key,
        model=cfg.deepgram_model,       # "nova-3"
        language=cfg.deepgram_language, # "multi"
    ),
    llm=openai.LLM(...),   # placeholder — overridden by llm_node
    tts=elevenlabs.TTS(...),
    turn_handling={
        "endpointing": {"mode": "manual"},
        "preemptive_generation": {"preemptive_tts": False},
    },
)
```

**Key decisions:**

- **`mode: manual`** — disables VAD-based auto-reply on the backend. The session never calls `llm_node` automatically; it only fires when `session.generate_reply()` is called. The 2-second auto-send is implemented on the **frontend** side and still goes through `generate_reply()`.
- **`preemptive_tts: False`** — prevents the session from pre-warming TTS before a turn is committed, which would call `llm_node` a second time.
- The **OpenAI LLM** is a placeholder — `generate_reply()` requires an LLM to be registered but `OrchestratorAgent.llm_node()` fully overrides it. The OpenAI model is never called or billed.

---

### Push-to-Talk Guard

**File:** `backend/src/taskorbit/livekit_agent/llm.py`

Even with `mode: manual`, livekit-agents can call `llm_node` preemptively. A flag gates it:

```python
class OrchestratorAgent(Agent):
    def __init__(self, ...):
        self._reply_requested: bool = False

    def request_reply(self) -> None:
        self._reply_requested = True   # called before generate_reply()

    async def llm_node(self, chat_ctx, tools, model_settings):
        if not self._reply_requested:
            return          # preemptive call — silently drop
        self._reply_requested = False
        # ... process and yield reply
```

---

### Worker Entrypoint

**File:** `backend/src/taskorbit/worker.py`

The worker handles `commit_turn` regardless of whether it came from a manual Send or the 2-second auto-send — the packet is identical:

```python
@ctx.room.on("data_received")
def _on_data(packet: rtc.DataPacket) -> None:
    msg = json.loads(packet.data.decode("utf-8"))
    if msg.get("type") == "commit_turn":
        agent.request_reply()
        session.generate_reply()
```

---

### Chat Context → Orchestrator

**File:** `backend/src/taskorbit/orchestration/__init__.py`

Uses only the **current turn's user messages** — everything after the last assistant message. This resets the buffer after each commit, whether manual or auto:

```python
current_turn: list[Message] = []
for m in reversed(request.messages):
    if m.role == MessageRole.ASSISTANT:
        break
    if m.role == MessageRole.USER:
        current_turn.insert(0, m)
```

**Deepgram overlap deduplication:** Deepgram sometimes sends the final word(s) as a trailing segment that duplicates the end of the full result. The join step skips any message already appearing as a suffix:

```python
combined = ""
for m in current_turn:
    content = m.content.strip()
    if not combined:
        combined = content
    elif not combined.endswith(content):
        combined = combined + " " + content
```

---

## Frontend

### Transcription Hook

**File:** `frontend/src/hooks/useAgentTranscription.ts`

Subscribes to the `lk.transcription` LiveKit topic. Uses `TextStreamReader` async iteration — each yield is the cumulative text so far, giving word-by-word updates:

```typescript
for await (const chunk of reader) {
  text = chunk;
  onSegment({ id: segmentId, role, text, isFinal: false });
}
if (text) onSegment({ id: segmentId, role, text, isFinal: true });
```



---

## State Flow (Per Turn)

```
User taps mic → mic published → Silero VAD gates audio → Deepgram transcribes
  → interim STT segments update user bubble in real time

  ┌─ User clicks Send ──────────────────────────────────────────────┐
  │                                                                  │
  └─ User pauses for > 2 seconds (auto-send, same packet) ──────────┘
                              │
                              ▼
              frontend: publishData({"type": "commit_turn"})
                              │
                              ▼
              worker: agent.request_reply() + session.generate_reply()
                              │
                              ▼
              llm_node → orchestrator echoes current-turn text
                              │
                              ▼
              ElevenLabs TTS generates audio
                              │
                              ▼
              Agent text appears in chat simultaneously
```

---

## Critical Files

| File | Role |
|---|---|
| `backend/src/taskorbit/config.py` | Deepgram env vars |
| `backend/src/taskorbit/livekit_agent/session.py` | STT + VAD wiring, manual endpointing |
| `backend/src/taskorbit/livekit_agent/llm.py` | Push-to-talk guard, ChatContext → Message conversion |
| `backend/src/taskorbit/worker.py` | `commit_turn` handler (shared by manual + auto-send) |
| `backend/src/taskorbit/orchestration/__init__.py` | Current-turn extraction, overlap deduplication |
| `frontend/src/hooks/useAgentTranscription.ts` | LiveKit transcription stream subscription |
| `frontend/src/components/ConversationalChat.tsx` | Word accumulator, 2 s auto-send debounce |
| `frontend/src/types/agentConfig.ts` | `silence_threshold_ms` config field |

---

## Verification Steps

1. Start the stack: `docker compose up --build`
2. Open `http://localhost:5173` → click **Start Session**
3. **Manual send**: speak a sentence, click Send → echo appears word-by-word with blinking cursor
4. **Auto-send**: speak a sentence, stop talking — after 2 seconds the turn commits automatically without clicking Send
5. Worker logs should show `[STT] <your sentence>` exactly once per committed turn

---

## Known Limitations

| Gap | Notes |
|---|---|
| Language detection per-agent | `deepgram_language` is global; no per-session override. `language/__init__.py` raises `NotImplementedError`. |
| Real LLM | Orchestrator currently echoes input. LLM wiring is a future sprint. |
| `silence_threshold_ms` not yet wired to backend | The config field exists in the schema; the 2 s value is currently hardcoded in the frontend debounce. |
|Blinking cursor with Type Writer effect | The agent message should be returned in a typo text format instead of whole chunk being returned at once. |
