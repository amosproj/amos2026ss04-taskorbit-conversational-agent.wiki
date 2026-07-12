## Overview

TaskOrbit uses **ElevenLabs** to convert the orchestrator's text responses into speech. There are now **two TTS paths**:

1. **Voice path** — `AgentSession` (livekit-agents) synthesises audio via `elevenlabs.TTS` and publishes it as a LiveKit audio track, played by `RoomAudioRenderer` in the browser.
2. **Text path** — when the user types rather than speaks, the frontend calls `POST /v1/tts/synthesize` (a FastAPI route that proxies ElevenLabs directly) and plays the returned MP3 via `HTMLAudioElement`.

```
[Voice path]
OrchestratorAgent reply (text) → AgentSession → elevenlabs.TTS plugin → LiveKit audio track → RoomAudioRenderer → browser speakers

[Text path]
Assistant text reply → POST /v1/tts/synthesize → ElevenLabs REST API → MP3 blob → HTMLAudioElement → browser speakers
```

Provider configuration lives in `backend/src/taskorbit/config.py`. All API keys are injected via environment variables.

---

## Implementation Status

| Component | File | Status |
|-----------|------|--------|
| TTS wiring (`AgentSession` factory) | `backend/src/taskorbit/livekit_agent/session.py` | Done |
| Orchestrator → LLM bridge (`OrchestratorAgent`) | `backend/src/taskorbit/livekit_agent/llm.py` | Done |
| TTS config (voice ID, model, API key) | `backend/src/taskorbit/config.py` | Done |
| Text-path TTS REST endpoint | `backend/src/taskorbit/api/routes/tts.py` | Done |
| Frontend voice audio (`RoomAudioRenderer`) | `frontend/src/components/ConversationalChat.tsx` | Done |
| Frontend text-path TTS client | `frontend/src/lib/ttsApi.ts` | Done |
| Multilingual TTS (language detection → voice) | `backend/src/taskorbit/language/__init__.py` | Stub |
| TTS unit tests | `backend/tests/test_livekit_agent_tts.py` | Done |

---

## Architecture Change from Sprint 2

The old `VoicePipelineAgent` + `_run_tts()` pattern (in-repo worker) has been replaced:

| Old | New |
|-----|-----|
| `VoicePipelineAgent` | `AgentSession` (newer livekit-agents API) |
| `_run_tts()` in `livekit_agent/__init__.py` | `build_agent_session()` in `livekit_agent/session.py` |
| In-repo `taskorbit-worker` CLI runs the agent | **LiveKit Cloud Agents** dispatch — no in-repo worker process |
| Single TTS path | Two paths: voice (LiveKit) and text (`/v1/tts/synthesize`) |

`livekit_agent/__init__.py` is now a thin re-export module; the implementation lives in `session.py` and `llm.py`.

---

## How TTS Works

### Voice Path — `AgentSession` (LiveKit)

`build_agent_session()` in `livekit_agent/session.py` constructs an `AgentSession`. TTS defaults to ElevenLabs but is selected per-agent (see "Per-Agent Provider Selection" below). LiveKit Cloud Agents dispatch the session; there is no in-repo worker process.

```python
# backend/src/taskorbit/livekit_agent/session.py
from livekit.agents import AgentSession
from livekit.plugins import deepgram, elevenlabs, openai, silero

def build_agent_session(*, settings=None, agent_config=None) -> AgentSession:
    cfg = settings or get_settings()
    stt = _build_stt(cfg, agent_config)   # Deepgram or ElevenLabs, per agent_config.stt.provider
    tts = _build_tts(cfg, agent_config)   # Deepgram or ElevenLabs, per agent_config.tts.provider
    return AgentSession(
        vad=silero.VAD.load(
            activation_threshold=0.7,
            deactivation_threshold=0.6,
            min_speech_duration=0.2,
            min_silence_duration=1.5,
            prefix_padding_duration=0.4,
        ),
        stt=stt,
        llm=openai.LLM(                        # placeholder — overridden by OrchestratorAgent.llm_node
            model=cfg.openai_model,
            api_key=cfg.openai_api_key or "sk-placeholder-not-used",
        ),
        tts=tts,
        turn_handling={
            "turn_detection": "vad",                     # server-side Silero end-of-turn (#153)
            "preemptive_generation": {"enabled": False},
        },
    )
```

The `OrchestratorAgent` in `livekit_agent/llm.py` overrides `llm_node()` to route inference through `ConversationOrchestrator` instead of the OpenAI plugin. It guards against preemptive generation calls via a `request_reply()` flag — the session only produces a reply when `generate_reply()` is called explicitly from the data channel handler.

### Per-Agent Provider Selection (#135)

STT and TTS provider selection is no longer hardcoded to Deepgram/ElevenLabs — `build_agent_session()` calls `_build_stt(cfg, agent_config)` and `_build_tts(cfg, agent_config)`, which read `agent_config.stt.provider` / `agent_config.tts.provider` (`STTProvider` / `TTSProvider` — `"deepgram" | "elevenlabs"` for both stages independently) and construct the matching plugin. When `agent_config` is absent or a field is empty, the historical env defaults apply (Deepgram STT, ElevenLabs TTS).

`_build_tts` includes a Deepgram branch alongside the ElevenLabs one:

```python
# backend/src/taskorbit/livekit_agent/session.py
def _build_tts(cfg, agent_config):
    tts_cfg = agent_config.tts if agent_config is not None else None

    if tts_cfg is not None and tts_cfg.provider == TTSProvider.DEEPGRAM:
        # Aura voices are encoded in the model name; voice_id is unused here.
        model = _resolve_model(..., fallback="aura-2-andromeda-en")
        return deepgram.TTS(
            api_key=cfg.deepgram_api_key,
            model=model,
            encoding="linear16",   # pinned explicitly so a plugin upgrade
        )                         # cannot silently change audio characteristics
    # ... else falls through to the ElevenLabs branch shown above
```

Symmetrically, `_build_stt` has an ElevenLabs branch (`elevenlabs.STT`, default model `scribe_v2_realtime`) alongside the Deepgram one. Provider-selection source (config vs. env fallback) is logged distinctly (`stt_selected` / `tts_selected`, `source="config"` vs the no-config path) so a provider-switching failure in production is visible rather than silent.

### Text Path — REST Endpoint

When the user sends a typed message, the frontend calls `POST /v1/tts/synthesize`. The FastAPI route proxies directly to the ElevenLabs REST API and returns MP3 audio:

```python
# backend/src/taskorbit/api/routes/tts.py
@router.post("/synthesize")
async def synthesize_speech(request: TTSSynthesizeRequest) -> Response:
    # Calls https://api.elevenlabs.io/v1/text-to-speech/{voice_id}
    # voice_settings: stability=0.75, similarity_boost=0.75, use_speaker_boost=True
    # Returns: audio/mpeg (MP3)
```

Request body fields (all optional except `text`):
- `text` — string, 1–5000 chars
- `voice_id` — overrides `ELEVENLABS_VOICE_ID` env var
- `model_id` — overrides `ELEVENLABS_MODEL` env var

### Frontend

`ConversationalChat.tsx` uses both TTS paths:

```tsx
import { RoomAudioRenderer } from "@livekit/components-react";
import { playSynthesizedSpeech } from "@/lib/ttsApi";

// Voice path: RoomAudioRenderer auto-plays every remote audio track from the LiveKit room.
// Mounted inside <LiveKitRoom> — no additional code needed.
<RoomAudioRenderer />

// Text path: called after receiving a typed assistant reply
await playSynthesizedSpeech(assistantText, { signal: abortRef.current?.signal });
```

`playSynthesizedSpeech` (in `frontend/src/lib/ttsApi.ts`) calls `/api/v1/tts/synthesize`, creates a blob URL, plays it via `HTMLAudioElement`, then revokes the URL.

---

## ElevenLabs Voice Options

Set `ELEVENLABS_VOICE_ID` in `backend/.env` to change the agent's voice. The current default is **Rachel**.

| Voice Name | Voice ID | Gender | Description |
|------------|----------|--------|-------------|
| Rachel *(default)* | `21m00Tcm4TlvDq8ikWAM` | Female | Calm, professional American English |
| Domi | `AZnzlk1XvdvUeBnXmlld` | Female | Confident, expressive |
| Bella | `EXAVITQu4vr4xnSDxMaL` | Female | Warm, soft-spoken |
| Antoni | `ErXwobaYiN019PkySvjV` | Male | Well-rounded, natural |
| Elli | `MF3mGyEYCl7XYWbV9V6O` | Female | Conversational, young |
| Josh | `TxGEqnHWrfWFTfGW9XjX` | Male | Deep, calm |
| Arnold | `VR6AewLTigWG4xSOukaG` | Male | Crisp, authoritative |
| Adam | `pNInz6obpgDQGcFmaJgB` | Male | Deep, narrative |
| Sam | `yoZ06aMxZJJ28mfd3POQ` | Male | Raspy, strong |

> To use a cloned or custom voice, paste its ID from your ElevenLabs dashboard directly into `ELEVENLABS_VOICE_ID`.

**Config location:** `backend/src/taskorbit/config.py`
```python
elevenlabs_voice_id: str = "21m00Tcm4TlvDq8ikWAM"  # override via ELEVENLABS_VOICE_ID env var
elevenlabs_model: str = "eleven_multilingual_v2"
```

---

## ElevenLabs Model

The project uses `eleven_multilingual_v2`, which supports 29 languages out of the box. No voice switching is required for multilingual responses — the same voice ID works across all supported languages.

Supported languages include: English, German, Spanish, French, Italian, Portuguese, Polish, Hindi, Arabic, and more.

---

## Multilingual TTS (Planned — Step 3)

`LanguageDetector` in `backend/src/taskorbit/language/__init__.py` is a stub. The scope has been narrowed to **English and German** (initial sprint):

```python
class LanguageDetector:
    SUPPORTED: ClassVar[set[str]] = {"en", "de"}
    FALLBACK: ClassVar[str] = "en"

    def detect(self, text: str) -> str:
        raise NotImplementedError   # ← still a stub
```

A companion `get_stt_language_code()` helper (also a stub) will map an `AgentConfig.stt_language` value to Deepgram's `language` parameter. Deepgram already defaults to `"multi"` (automatic multilingual mode) via `DEEPGRAM_LANGUAGE`.

ElevenLabs handles multilingual output automatically via `eleven_multilingual_v2` once language detection is wired in — no voice switching required.

---

## Required Environment Variables

```env
ELEVENLABS_API_KEY=...
ELEVENLABS_VOICE_ID=21m00Tcm4TlvDq8ikWAM   # optional — defaults to Rachel
ELEVENLABS_MODEL=eleven_multilingual_v2     # optional — defaults as shown

# LiveKit Cloud Agent dispatch
LIVEKIT_URL=wss://...
LIVEKIT_API_KEY=...
LIVEKIT_API_SECRET=...
LIVEKIT_AGENT_DISPATCH_NAME=CA_...         # optional — LiveKit Cloud agent ID
```

See `backend/.env.example` for the full list.

---

## Critical Files

| File | Purpose |
|------|---------|
| `backend/src/taskorbit/livekit_agent/session.py` | `build_agent_session()` — constructs `AgentSession` with ElevenLabs TTS |
| `backend/src/taskorbit/livekit_agent/llm.py` | `OrchestratorAgent` — bridges orchestrator replies into the voice pipeline |
| `backend/src/taskorbit/livekit_agent/__init__.py` | Re-export module (not the implementation) |
| `backend/src/taskorbit/api/routes/tts.py` | `POST /v1/tts/synthesize` — text-path TTS REST endpoint |
| `backend/src/taskorbit/config.py` | ElevenLabs voice ID, model, API key, and LiveKit dispatch settings |
| `backend/src/taskorbit/language/__init__.py` | Language detection stub (feeds multilingual TTS — Step 3) |
| `frontend/src/components/ConversationalChat.tsx` | `RoomAudioRenderer` (voice) + `playSynthesizedSpeech` (text) |
| `frontend/src/lib/ttsApi.ts` | HTTP client for `POST /v1/tts/synthesize` |
| `backend/tests/test_livekit_agent_tts.py` | TTS unit tests (assert `build_agent_session` wires ElevenLabs correctly) |

---

## Verification

### Voice path
1. Deploy the LiveKit Cloud Agent (wired via `LIVEKIT_AGENT_DISPATCH_NAME`)
2. Start the backend: `poetry run taskorbit-api`
3. Start the frontend: `npm run dev`
4. Open browser → click "Start Call"
5. Speak into mic → agent replies → audio plays through browser speakers via `RoomAudioRenderer`

### Text path
1. Start the backend: `poetry run taskorbit-api`
2. Start the frontend: `npm run dev`
3. Type a message in the chat input → agent replies → `playSynthesizedSpeech` plays the response

### Tests
```bash
# TTS unit tests
poetry run pytest backend/tests/test_livekit_agent_tts.py

# Change voice: set ELEVENLABS_VOICE_ID in backend/.env and restart the backend
```


## Known Limitations

| Gap | Notes |
|---|---|
|Blinking cursor with Type Writer effect | The agent message should be returned in a typo text format instead of whole chunk being returned at once. |
