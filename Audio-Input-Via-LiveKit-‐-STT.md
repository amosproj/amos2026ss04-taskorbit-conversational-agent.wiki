## Overview

TaskOrbit uses **Deepgram** for speech-to-text, wired into a **livekit-agents** `AgentSession`. Audio flows from the browser microphone through a LiveKit room, gets transcribed, and lands in the orchestrator as a plain-text message. The pipeline is push-to-talk: the backend only produces a reply when the frontend explicitly commits the turn — either the user presses **Send**, or the frontend's own silence detection auto-commits after ~1.5 seconds of quiet. A server-side Silero VAD backstop nudges the frontend to commit early if background noise is preventing its own detection from firing (see "Two Modes" below).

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

### 2. Auto-Send on Silence (~1.5-second pause)

When the user stops speaking, the frontend automatically commits the turn — no button press needed. This runs on amplitude, not the backend's Silero VAD:

```
User stops speaking
  → frontend useSilenceDetection.ts polls mic amplitude (Web Audio API, every 100 ms)
  → amplitude stays below SILENCE_THRESHOLD (26 of 255) for SILENCE_DURATION_MS (1500 ms)
  → publishData({"type": "commit_turn"})
  → same path as manual Send
```

**Backstop:** the backend's Silero VAD independently detects end-of-speech server-side (`turn_handling.turn_detection = "vad"`). On that transition it publishes a `force_commit` nudge over the `taskorbit.force_commit` LiveKit data topic — this rescues the case where ambient noise holds the browser's amplitude analyser above its threshold so the frontend's own detection never fires. The frontend ignores the nudge if it has already committed.

The `1500 ms` figure and the `26`/`30` thresholds are hardcoded constants in `frontend/src/hooks/useSilenceDetection.ts` (tuned for #153, down from 2000 ms / up from 20). They are **not** currently read from any per-agent config field — see Known Limitations below.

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
    vad=silero.VAD.load(
        activation_threshold=0.7,
        deactivation_threshold=0.6,   # raised 0.45→0.6 for #153 (ambient noise)
        min_speech_duration=0.2,
        min_silence_duration=1.5,     # held at 1.5s by the #102 regression guard
        prefix_padding_duration=0.4,
    ),
    stt=deepgram.STT(
        api_key=cfg.deepgram_api_key,
        model=cfg.deepgram_model,       # "nova-3"
        language=cfg.deepgram_language, # "multi"
    ),
    llm=openai.LLM(...),   # placeholder — overridden by llm_node
    tts=elevenlabs.TTS(...),
    turn_handling={
        "turn_detection": "vad",
        "preemptive_generation": {"enabled": False},
    },
)
```

**Key decisions:**

- **`turn_detection: "vad"`** — Silero detects end-of-speech server-side and the framework commits its own turn boundary; this is more noise-robust than the browser's amplitude check alone (#153). It powers the `force_commit` backstop described above, but it does **not** by itself trigger a reply.
- **Reply generation stays explicitly gated regardless of `turn_detection`.** `OrchestratorAgent.llm_node()` only produces output when `request_reply()` has previously been called (i.e. a `commit_turn` data message was received); the framework's own automatic VAD end-of-turn call into `llm_node` is detected and silently dropped so it can't double-fire a reply.
- **`preemptive_generation: {"enabled": False}`** — the framework's default is `enabled=True`; disabling it stops the framework from invoking `llm_node` early on a partial/pre-flush transcript, so the worker's commit-driven reply (which reads the live finalized transcript) is the single reply path.
- The **OpenAI LLM** is a placeholder — `generate_reply()` requires an LLM to be registered but `OrchestratorAgent.llm_node()` fully overrides it. The OpenAI model is never called or billed.

---

### Push-to-Talk Guard

**File:** `backend/src/taskorbit/livekit_agent/llm.py`

Even with `turn_detection: "vad"`, livekit-agents can call `llm_node` preemptively on its own end-of-turn detection. A flag gates it:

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

The worker handles `commit_turn` regardless of whether it came from a manual Send or the ~1.5-second auto-send — the packet is identical:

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
  └─ User pauses for ~1.5 seconds (auto-send, same packet) ─────────┘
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
| `backend/src/taskorbit/livekit_agent/session.py` | STT + VAD wiring, `turn_detection: "vad"` |
| `backend/src/taskorbit/livekit_agent/llm.py` | Push-to-talk guard (`request_reply`/`_reply_requested`), ChatContext → Message conversion |
| `backend/src/taskorbit/worker.py` | `commit_turn` handler (shared by manual + auto-send); publishes `force_commit` backstop on server-side VAD end-of-speech |
| `backend/src/taskorbit/orchestration/__init__.py` | Current-turn extraction, overlap deduplication |
| `frontend/src/hooks/useAgentTranscription.ts` | LiveKit transcription stream subscription |
| `frontend/src/hooks/useSilenceDetection.ts` | Amplitude-based silence detection driving the ~1.5 s auto-send |
| `frontend/src/components/ConversationalChat.tsx` | Word accumulator; wires up auto-send via `useSilenceDetection` |
| `frontend/src/types/agentConfig.ts` | `vad.silence_threshold_ms` field (unwired placeholder — see Known Limitations) |

---

## Verification Steps

1. Start the stack: `docker compose up --build`
2. Open `http://localhost:5173` → click **Start Session**
3. **Manual send**: speak a sentence, click Send → echo appears word-by-word with blinking cursor
4. **Auto-send**: speak a sentence, stop talking — after ~1.5 seconds the turn commits automatically without clicking Send
5. Worker logs should show `[STT] <your sentence>` exactly once per committed turn

---

## Known Limitations

| Gap | Notes |
|---|---|
| Language detection per-agent | `deepgram_language` is global; no per-session override. `language/__init__.py` raises `NotImplementedError`. |
| Real LLM | Orchestrator currently echoes input. LLM wiring is a future sprint. |
| `silence_threshold_ms` not wired | This field only exists on the frontend's wider, forward-looking `AgentConfig.vad` type (`frontend/src/types/agentConfig.ts`) — it is not part of the backend's strict orchestrator `AgentConfig` (see [Agent Task Schema](Agent-Task-Schema)) and is never read at runtime. The real ~1.5 s timing is two independent hardcoded values: `SILENCE_DURATION_MS = 1500` in `useSilenceDetection.ts` (frontend) and `min_silence_duration = 1.5` in the backend's Silero VAD config. |

