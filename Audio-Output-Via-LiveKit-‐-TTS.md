# Audio Output Via LiveKit - TTS Pipeline

## Overview

TaskOrbit uses **ElevenLabs** to convert the orchestrator's text responses into speech, which is then streamed back to the user through a LiveKit room.

```
Orchestrator response (text) → ElevenLabs TTS → audio track → LiveKit room → browser
```

Provider configuration lives in `backend/src/taskorbit/config.py`. All API keys are injected via environment variables.

---

## Implementation Status

| Component | File | Status |
|-----------|------|--------|
| TTS synthesis (ElevenLabs) | `backend/src/taskorbit/livekit_agent/__init__.py` | Done |
| TTS config (voice ID, model, API key) | `backend/src/taskorbit/config.py` | Done |
| Frontend audio playback (`RoomAudioRenderer`) | `frontend/src/components/ConversationalChat.tsx` | Done |
| Multilingual TTS (language detection → voice) | `backend/src/taskorbit/language/__init__.py` | Stub |
| TTS unit tests | `backend/tests/test_livekit_agent_tts.py` | Done |

---

## How TTS Works

### Backend — synthesizing speech

`_run_tts()` in `livekit_agent/__init__.py` initialises an `elevenlabs.TTS` instance and passes it to `VoicePipelineAgent`. The agent calls ElevenLabs automatically whenever the LLM produces a response:

```python
from livekit.plugins import elevenlabs

tts = elevenlabs.TTS(
    voice_id=settings.elevenlabs_voice_id,   # default: Rachel
    model=settings.elevenlabs_model,         # "eleven_multilingual_v2"
    api_key=settings.elevenlabs_api_key,
)

agent = VoicePipelineAgent(..., tts=tts)
agent.start(ctx.room)
await agent.say("Hello, I'm your TaskOrbit assistant. How can I help you today?")
```

### Frontend — playing the audio

`RoomAudioRenderer` in `ConversationalChat.tsx` auto-plays every remote audio track published into the LiveKit room. No additional code is needed to receive TTS audio — mounting this component is sufficient:

```tsx
import { RoomAudioRenderer } from "@livekit/components-react";

// Inside <LiveKitRoom ...>
<RoomAudioRenderer />
```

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

Once `LanguageDetector.detect()` is implemented in `backend/src/taskorbit/language/__init__.py`, the detected language will be passed through the pipeline. ElevenLabs handles the multilingual output automatically via `eleven_multilingual_v2`:

```python
from langdetect import detect as _detect

class LanguageDetector:
    def detect(self, text: str) -> str:
        try:
            return _detect(text)
        except Exception:
            return "en"
```

Add `langdetect` to `pyproject.toml` when implementing.

---

## Required Environment Variables

```env
ELEVENLABS_API_KEY=...
ELEVENLABS_VOICE_ID=21m00Tcm4TlvDq8ikWAM   # optional — defaults to Rachel
```

See `backend/.env.example` for the full list.

---

## Critical Files

| File | Purpose |
|------|---------|
| `backend/src/taskorbit/livekit_agent/__init__.py` | TTS synthesis — `_run_tts()` and `VoicePipelineAgent` wiring |
| `backend/src/taskorbit/config.py` | ElevenLabs voice ID, model, and API key settings |
| `backend/src/taskorbit/language/__init__.py` | Language detection stub (feeds multilingual TTS) |
| `frontend/src/components/ConversationalChat.tsx` | `RoomAudioRenderer` — plays TTS audio in browser |
| `backend/tests/test_livekit_agent_tts.py` | TTS unit tests |

---

## Verification

1. Start the worker: `poetry run taskorbit-worker`
2. Start the frontend: `npm run dev`
3. Open browser → click "Start Call"
4. Trigger a response → agent speaks back through the browser speakers
5. Run TTS tests: `poetry run pytest backend/tests/test_livekit_agent_tts.py`
6. To test a different voice: set `ELEVENLABS_VOICE_ID` in `backend/.env` and restart the worker


## Known Limitations

| Gap | Notes |
|---|---|
|Blinking cursor with Type Writer effect | The agent message should be returned in a typo text format instead of whole chunk being returned at once. |
