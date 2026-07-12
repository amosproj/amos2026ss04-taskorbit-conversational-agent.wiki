
## 1. Unified Audio Pipeline for Greeting and Agent Voice

**Problem:** The greeting message sounded different from the agent's voice during the call — different pitch, bitrate, and perceived quality.

**Root cause:** The greeting was played via a REST TTS call (`/v1/tts/synthesize`) returning `mp3_44100_128`, while the agent's responses came through the ElevenLabs LiveKit plugin defaulting to `mp3_22050_32`.

**Fix:**
- Routed the greeting through `session.say()` in `worker.py` so it travels the same WebRTC path as all agent turns.
- Set `encoding="mp3_44100_128"` explicitly on the `elevenlabs.TTS()` plugin so both paths use the same audio quality.
- Removed all frontend TTS overrides — the backend `.env` is now the single source of truth for voice config.

**Files:** `backend/src/taskorbit/worker.py`, `backend/src/taskorbit/livekit_agent/session.py`

---

## 2. Muted Status Indicator

**Problem:** When the mic was off mid-call (`idle_in_call`), nothing in the UI communicated that — it looked identical to an error state.

**Fix:** `CallStatusIndicator` now renders a `MicOff` icon with the label **"Muted"** when `status === "idle_in_call"`. The speaking label was also updated from "Responding…" to "Speaking…" for clarity.

**Files:** `frontend/src/components/chat/CallStatusIndicator.tsx`

---

## 3. Voice Button Mute/Unmute Toggle

**Problem:** Clicking the listening button while active did not physically stop the mic — it only changed visual state.

**Fix:** `handleVoiceBtnClick` in `InCallControls` now:
- Always calls `mic.disable()` when turning continuous mode off.
- Calls `mic.sendInterrupt()` if the agent is currently speaking, to immediately cut the TTS output.
- Sets the phase back to `idle_in_call`.

**Files:** `frontend/src/components/chat/InCallControls.tsx`

---

## 4. Mic Lock During Greeting

**Problem:** The mic could be open while the agent's greeting was playing, causing the user's voice (or ambient noise) to interrupt the greeting or be picked up prematurely.

**Fix:**
- A dedicated effect in `InCallControls` calls `mic.disable()` for the entire duration `greetingInProgress === true`.
- `useVoiceActivityMonitor` (barge-in detection) is gated on `!greetingInProgress`.
- The voice button is visually disabled during the greeting.

**Files:** `frontend/src/components/chat/InCallControls.tsx`

---

## 5. Automatic Continuous Mode After Greeting

**Problem:** After the greeting finished, the user had to manually press the mic button to start speaking.

**Fix:** When the greeting ends (first `speaking → idle_in_call` transition), `InCallControls` automatically enters continuous mode. A 15-second fallback in `ConversationalChat` releases the mic lock if the greeting never arrives (network delay, no greeting configured).

**Files:** `frontend/src/components/ConversationalChat.tsx`, `frontend/src/components/chat/InCallControls.tsx`

---

## 6. No-Speech Timeout (10 seconds)

**Problem:** If the agent was waiting for a response and the user said nothing, the mic stayed open in the listening state indefinitely.

**Fix:** A polling effect in `InCallControls` checks mic amplitude every 100 ms while `status === "recording"`. If the amplitude never crosses the speech floor (`45` out of 255) for 10 continuous seconds, the mic is disabled, continuous mode is exited, and the phase returns to `idle_in_call`.

This is distinct from silence detection (which fires ~2 seconds after the user *starts* speaking and then pauses).

**Files:** `frontend/src/components/chat/InCallControls.tsx`

---

## 7. Noise Suppression — Three-Layer Defense

**Problem:** Background noises (keyboard clicks, ambient sounds) were triggering barge-in interruptions and false utterance sends.

**Fix applied at three layers:**

| Layer | Setting | Value |
|---|---|---|
| Frontend barge-in (`useVoiceActivityMonitor`) | `SPEECH_THRESHOLD` | `55` (up from `35`) |
| Frontend barge-in (`useVoiceActivityMonitor`) | `SPEECH_SUSTAIN_MS` | `500 ms` (up from `300 ms`) |
| Backend Silero VAD | `activation_threshold` | `0.7` |
| Backend Silero VAD | `deactivation_threshold` | `0.6` (raised again, 0.45→0.6, for #153 — ambient fan noise held the turn open) |
| Backend Silero VAD | `min_speech_duration` | `0.2 s` |
| Backend Silero VAD | `min_silence_duration` | `1.5 s` (raised again, 0.55→1.5, held by the #102 regression guard) |
| Backend Silero VAD | `prefix_padding_duration` | `0.4 s` |
| Backend LiveKit | `min_interruption_duration` | Later **reverted** to the `0.5 s` LiveKit default — a more aggressive `0.2 s`/`resume_false_interruption=False` override was tried but caused ambient noise/echo to cancel the agent's own answers (#153) |

**Files:** `frontend/src/hooks/useVoiceActivityMonitor.ts`, `backend/src/taskorbit/livekit_agent/session.py`

---

## 8. Post-Call Transcript — No Typing Animations

**Problem:** After ending a call, the transcript re-mounted fresh instances of `TranscriptBubble`. These new mounts saw `isFinal=true` turns and triggered a word-by-word reveal timer, causing text to type out letter-by-letter on the summary screen.

**Fix:** Added a `history` prop to `TranscriptBubble`. When `history=true`, the component bypasses all timer logic and renders the full text immediately. The post-call view passes `history` to every bubble.

**Files:** `frontend/src/components/history/TranscriptBubble.tsx`, `frontend/src/components/ConversationalChat.tsx`

---

## 9. Barge-in Mic Pre-Warm

**Problem:** When the user decided to interrupt the agent mid-speech, the first 300–500 ms of their words were always missed because enabling the mic cold-starts OS audio hardware.

**Fix:** When `status === "speaking"` and continuous mode is active, `InCallControls` pre-warms the mic via `mic.enable()`. The mic is now already publishing audio when the user decides to speak, so no words are lost. The backend's `allow_interruptions=True` handles the actual TTS cutoff.

**Files:** `frontend/src/components/chat/InCallControls.tsx`

---

## 10. Word-by-Word Streaming Transcript (Planned — Not Yet Deployed)

**Status:** Architecture designed and plan written; requires Docker rebuild to activate.

**Goal:** Agent transcript bubbles show words appearing one-by-one in sync with audio playback, rather than the full reply appearing all at once.

**Approach:**
- Backend: remove `sync_transcription=False` from `worker.py` so livekit-agents streams words progressively as TTS plays.
- Frontend: replace `reader.readAll()` with `for await` on the `TextStreamReader` in `useAgentTranscription.ts`.
- UI: add a blinking `▋` cursor to the last active assistant bubble, driven by stream state (no timers).

**Files (pending):** `backend/src/taskorbit/worker.py`, `frontend/src/hooks/useAgentTranscription.ts`, `frontend/src/components/history/TranscriptBubble.tsx`, `frontend/src/components/ConversationalChat.tsx`
