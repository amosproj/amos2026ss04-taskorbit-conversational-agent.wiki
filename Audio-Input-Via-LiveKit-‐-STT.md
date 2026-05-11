# Audio Input Via LiveKit - STT

## Overview

TaskOrbit uses **Deepgram** for speech-to-text, wired into a **livekit-agents** `AgentSession`. Audio flows from the browser microphone through a LiveKit room, gets transcribed, and lands in the orchestrator as a plain-text message. The pipeline is push-to-talk: the backend only processes a turn when the user explicitly presses **Send**.

---

## Full Pipeline

```
Browser mic
  │
  ▼  (WebRTC audio track published to LiveKit room)
LiveKit Room
  │
  ▼
Silero VAD  ─── detects speech start/end for framing
  │
  ▼
Deepgram STT  ─── nova-3 model, multi-language
  │  (WebSocket streaming, interim + final results)
  ▼
AgentSession ChatContext  ─── accumulates user messages
  │
  ▼  (only when Send button pressed → commit_turn data packet)
OrchestratorAgent.llm_node()
  │
  ▼
ConversationOrchestrator.process_message()
  │
  ▼
ElevenLabs TTS  ─── reply audio streamed back
  │
  ▼
TranscriptSynchronizer  ─── word-by-word transcript timed to audio
  │
  ▼
lk.transcription topic  ─── received by frontend
```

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

- **`mode: manual`** — disables VAD-based auto-reply. The session never calls `llm_node` automatically on silence; it only fires when `session.generate_reply()` is called explicitly.
- **`preemptive_tts: False`** — prevents the session from pre-warming TTS before Send is pressed, which would call `llm_node` a second time.
- The **OpenAI LLM** is declared as a placeholder because `generate_reply()` requires an LLM to be registered. `OrchestratorAgent.llm_node()` fully overrides it — the OpenAI model is never called or billed.

---

### Push-to-Talk Guard

**File:** `backend/src/taskorbit/livekit_agent/llm.py`

Even with `mode: manual`, livekit-agents can call `llm_node` for preemptive generation. A flag prevents spurious replies:

```python
class OrchestratorAgent(Agent):
    def __init__(self, ...):
        self._reply_requested: bool = False

    def request_reply(self) -> None:
        self._reply_requested = True

    async def llm_node(self, chat_ctx, tools, model_settings):
        if not self._reply_requested:
            return          # preemptive call — silently drop
        self._reply_requested = False
        # ... process and yield reply
```

---

### Worker Entrypoint

**File:** `backend/src/taskorbit/worker.py`

The worker:
1. Joins the LiveKit room
2. Listens for `{"type": "commit_turn"}` data packets (sent by the frontend Send button)
3. Sets the guard flag, then calls `session.generate_reply()`

```python
@ctx.room.on("data_received")
def _on_data(packet: rtc.DataPacket) -> None:
    msg = json.loads(packet.data.decode("utf-8"))
    if msg.get("type") == "commit_turn":
        agent.request_reply()           # arm the guard
        session.generate_reply()        # trigger llm_node
```

Run locally:
```bash
poetry run taskorbit-worker dev
```

Or via Docker Compose (runs automatically):
```bash
docker compose up worker
```

---

### Chat Context → Orchestrator

**File:** `backend/src/taskorbit/livekit_agent/llm.py`

`llm_node` receives the full `ChatContext` from livekit-agents. `_convert_chat_ctx_to_messages()` translates it into the orchestrator's `Message` list, keeping only `user`, `assistant`, and `system` entries with plain-text content.

The orchestrator (`orchestration/__init__.py`) then uses only the **current turn's user messages** — everything after the last assistant message — to build its reply. This resets the input buffer after each Send:

```python
current_turn: list[Message] = []
for m in reversed(request.messages):
    if m.role == MessageRole.ASSISTANT:
        break
    if m.role == MessageRole.USER:
        current_turn.insert(0, m)
```

**Deepgram overlap deduplication:** Deepgram sometimes sends the final word(s) as a trailing segment that duplicates the end of the previous result. The join step skips any message whose content is already a suffix of the accumulated text:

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

Subscribes to the `lk.transcription` LiveKit topic. Both user STT and agent TTS-aligned transcripts arrive here, distinguished by participant identity.

Uses the `TextStreamReader` async iterator — each yield is the **cumulative text** of that stream so far. This gives word-by-word updates as the `TranscriptSynchronizer` paces delivery:

```typescript
for await (const chunk of reader) {
  text = chunk;
  onSegment({ id: segmentId, role, text, isFinal: false });
}
// stream closed — mark final
if (text) onSegment({ id: segmentId, role, text, isFinal: true });
```

Only streams with `lk.transcribed_track_id` attribute are processed (others are ignored).

---

### Word Accumulator (Typewriter Effect)

**File:** `frontend/src/components/ConversationalChat.tsx`

The `TranscriptSynchronizer` sends each word as a **separate stream** with its own `segmentId`. Without accumulation, every word would create a new transcript bubble.

The accumulator folds words into one stable bubble per speaking turn:

```typescript
const agentTurnRef = useRef<{ id: string; text: string } | null>(null);
const agentTurnTimerRef = useRef<ReturnType<typeof setTimeout> | null>(null);

// in handleSegment:
if (segment.role === "assistant") {
  if (segment.isFinal) return;  // word-stream close signal — ignore

  if (!agentTurnRef.current) {
    agentTurnRef.current = { id: `agent-turn-${Date.now()}`, text: "" };
  }
  agentTurnRef.current.text += (text ? " " : "") + segment.text.trim();
  call.upsertTurnById(agentTurnRef.current.id, "assistant", agentTurnRef.current.text, false);

  // 1.5 s after last word → finalize bubble, reset for next turn
  clearTimeout(agentTurnTimerRef.current);
  agentTurnTimerRef.current = setTimeout(() => {
    call.upsertTurnById(agentTurnRef.current.id, "assistant", agentTurnRef.current.text, true);
    agentTurnRef.current = null;
  }, 1500);
}
```

**Why `isFinal` is ignored for assistant segments:** every word-stream closure fires `isFinal: true`, not just the last word of the sentence. The 1.5 s debounce is the actual sentence-end detector.

---

### Blinking Cursor

**File:** `frontend/src/components/history/TranscriptBubble.tsx`

While a turn has `isFinal === false`, a blinking cursor is rendered at the end of the text:

```tsx
{isStreaming && (
  <span className="animate-blink ml-0.5 inline-block w-[2px] rounded-full bg-current align-middle"
        style={{ height: "1em" }} aria-hidden />
)}
```

The `animate-blink` class is defined in `index.css`:

```css
@keyframes blink {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0; }
}
@theme {
  --animate-blink: blink 1s step-start infinite;
}
```

---

## State Flow (Per Turn)

```
User taps mic → mic published → Deepgram transcribes (streaming)
  → interim STT segments update user bubble in real time
  → user taps Send → frontend publishes {"type": "commit_turn"}
  → worker receives packet → agent.request_reply() + session.generate_reply()
  → llm_node fires → orchestrator echoes current-turn text
  → ElevenLabs TTS generates audio
  → TranscriptSynchronizer delivers words one-by-one timed to audio
  → frontend accumulates words into one assistant bubble (typewriter)
  → 1.5 s silence → bubble finalized, cursor disappears
```

---

## Critical Files

| File | Role |
|---|---|
| `backend/src/taskorbit/config.py` | Deepgram env vars (`DEEPGRAM_MODEL`, `DEEPGRAM_LANGUAGE`) |
| `backend/src/taskorbit/livekit_agent/session.py` | STT + VAD wiring, push-to-talk config |
| `backend/src/taskorbit/livekit_agent/llm.py` | `OrchestratorAgent`, push-to-talk guard, ChatContext → Message conversion |
| `backend/src/taskorbit/worker.py` | Worker entrypoint, `commit_turn` handler |
| `backend/src/taskorbit/orchestration/__init__.py` | Current-turn extraction, overlap deduplication |
| `frontend/src/hooks/useAgentTranscription.ts` | LiveKit transcription stream subscription |
| `frontend/src/components/ConversationalChat.tsx` | Word accumulator, typewriter debounce |
| `frontend/src/components/history/TranscriptBubble.tsx` | Blinking cursor while streaming |
| `frontend/src/index.css` | `blink` keyframe + `animate-blink` theme token |

---

## Verification Steps

1. Start the stack: `docker compose up --build`
2. Open `http://localhost:5173` → click **Start Session**
3. Click the mic button and speak a sentence
4. Click **Send** — the user bubble should show the transcribed text
5. The agent bubble should appear word-by-word in sync with the TTS audio, with a blinking cursor
6. After the agent finishes speaking, the cursor disappears
7. Worker logs should show `[STT] <your sentence>` once per Send press (not twice)

---

## Known Limitations

| Gap | Notes |
|---|---|
| Language detection per-agent | `deepgram_language` is global; no per-session override yet. `language/__init__.py` stubs raise `NotImplementedError`. |
| Real LLM | Orchestrator currently echoes input. LLM wiring is a future sprint. |
| Greeting TTS sync | `session.say(greeting)` speaks the greeting but the transcript synchronizer may deliver it before the frontend is fully ready. |
