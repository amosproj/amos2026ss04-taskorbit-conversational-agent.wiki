## User Story

> As a user, I want the voice agent to stop speaking immediately when I start talking, so that I can provide new information or corrections without having to wait for the agent to finish its response.

---

## Overview

The barge-in feature allows a user to interrupt the agent mid-speech. When sustained voice activity is detected from the user while the agent is playing audio, the agent's TTS output is cut immediately, any ongoing LLM generation or TTS tasks are cancelled, and the system transitions into a new recording turn.

The implementation is split across two layers:

- **Frontend** — detects voice activity using the Web Audio API and fires an explicit interrupt signal.
- **Backend** — LiveKit AgentSession is configured to honour interruptions and cancel in-flight TTS/LLM work.

---

## Implementation

### Frontend

#### `frontend/src/hooks/useVoiceActivityMonitor.ts`

A dedicated hook that opens a separate, unpublished `getUserMedia` stream purely for amplitude analysis. It does not publish audio to LiveKit — no network cost, no track visible to the agent. `echoCancellation: true` filters the agent's own TTS audio from the speakers, preventing the agent's voice from triggering a false self-interruption.

**Detection logic:**

| Parameter | Value | Rationale |
|---|---|---|
| `SPEECH_THRESHOLD` | `55` (0–255) | Rejects typical ambient noise (~10–25) and brief background sounds (~30–45). Clear speech reads ~60–120. |
| `SPEECH_SUSTAIN_MS` | `500 ms` | Rejects coughs, clicks, and short background bursts (<300 ms) while still feeling responsive for intentional speech. |
| `POLL_MS` | `50 ms` | Gives ≤350 ms total detection latency (sustain + 1 poll). |
| Frequency bins | `2–40` (~300 Hz – 3 kHz) | Covers speech fundamentals and formants; ignores low rumble and ultrasonic noise. |

When amplitude exceeds the threshold for the full sustain window, `onSpeech()` fires exactly once. The hook then tears down the stream — it will not fire again until it is re-activated.

The hook is active only when `status === "speaking" && !greetingInProgress`. It is explicitly disabled during the agent's opening greeting to prevent ambient noise from cutting it off.

#### `frontend/src/components/chat/InCallControls.tsx` — `handleInterruptAndSpeak()`

Called by `useVoiceActivityMonitor` when speech is detected:

```
1. mic.sendInterrupt()   — fires a LiveKit data message telling the backend to stop TTS
2. mic.enable()          — publishes the mic track so recording begins immediately
3. onPhase("recording")  — updates the call state machine
```

`sendInterrupt()` is not awaited before `enable()` — both fire concurrently to minimise the gap between the agent going silent and the user's audio being captured.

#### Mic Pre-Warm

To avoid losing the user's first words, the mic is pre-warmed as soon as the agent enters the `speaking` phase (when continuous mode is active). The LiveKit track is published and Deepgram begins receiving audio before the user decides to interrupt. This eliminates the 300–500 ms OS hardware cold-start latency that would otherwise swallow the first syllable.

```typescript
useEffect(() => {
  if (!continuousMode) return;
  if (greetingInProgress) return;
  if (status !== "speaking") return;
  void mic.enable();
}, [status, continuousMode, greetingInProgress, mic]);
```

---

### Backend

#### `backend/src/taskorbit/livekit_agent/session.py` — `AgentSession` configuration

**Current state:** `allow_interruptions` and `min_interruption_duration` are **not** passed as explicit `AgentSession` kwargs — both are left at the LiveKit 1.6.0 framework defaults:

```python
AgentSession(
    ...
    # No explicit allow_interruptions / min_interruption_duration here.
    # Framework defaults apply: min_duration=0.5s, resume_false_interruption=True.
    ...
)
```

| Setting | Effective value | Effect |
|---|---|---|
| `allow_interruptions` | `True` (LiveKit default) | Enables livekit-agents to stop TTS and cancel in-flight LLM/synthesis tasks when an interruption signal arrives. |
| `min_interruption_duration` | `0.5 s` (LiveKit default) | Ignores interruption signals shorter than 500 ms. |

A more aggressive override (`min_duration=0.2`, `resume_false_interruption=False`) was tried for snappier barge-in, but it tripped on ambient noise/echo mid-reply and cancelled the agent's own answers — so it was **reverted**. Tuning barge-in more aggressively needs the echo path (headphones / proper AEC) sorted first.

#### Silero VAD — Noise Filtering

The VAD model running in the backend provides a second independent noise gate before any speech is forwarded to Deepgram STT or triggers agent logic.

```python
silero.VAD.load(
    activation_threshold=0.7,       # High confidence required to declare speech started
    deactivation_threshold=0.6,     # Raised 0.45→0.6 (#153): steady ambient noise (e.g. a
                                     # fan) parked speech probability in the hysteresis band,
                                     # holding the turn open so end-of-speech never fired
    min_speech_duration=0.2,        # Ignore sub-200 ms bursts (clicks, pops)
    min_silence_duration=1.5,       # Held at 1.5s by the #102 regression guard — shorter
                                     # risks a mid-sentence pause splitting one utterance
                                     # into multiple transcript bubbles
    prefix_padding_duration=0.4,    # Prepend 400 ms of audio to avoid cutting off word starts
)
```

---

## Acceptance Criteria — Mapping

| Criterion | How it is met |
|---|---|
| Detect user voice activity while agent is playing audio | `useVoiceActivityMonitor` actively polls mic amplitude via Web Audio API during `status === "speaking"` |
| Interrupt agent audio with minimal delay | Frontend fires `sendInterrupt()` concurrently with `mic.enable()`; mic pre-warm eliminates hardware cold-start latency |
| Cancel ongoing LLM / TTS tasks | `allow_interruptions=True` in `AgentSession` — livekit-agents cancels in-flight synthesis and generation on interrupt signal |
| Background noises must not trigger interruption | Three-layer defense: frontend amplitude threshold (55) + sustain window (500 ms), backend `min_interruption_duration` (0.5 s, LiveKit default), Silero VAD confidence threshold (0.7) |

---

## Files Changed

| File | Change |
|---|---|
| `frontend/src/hooks/useVoiceActivityMonitor.ts` | Amplitude threshold raised to 55; sustain window raised to 500 ms |
| `frontend/src/components/chat/InCallControls.tsx` | `handleInterruptAndSpeak()`, mic pre-warm effect, `greetingInProgress` guard on barge-in monitor |
| `backend/src/taskorbit/livekit_agent/session.py` | Originally added explicit `allow_interruptions=True` / `min_interruption_duration=0.8` plus Silero VAD params and `encoding="mp3_44100_128"`. The explicit interruption overrides were later **reverted** (#153, ambient noise/echo false-triggers) — current code leaves interruption handling at LiveKit defaults; Silero VAD params were retuned (`deactivation_threshold` 0.45→0.6, `min_silence_duration` 0.55→1.5) and remain explicit. |
| `backend/tests/test_livekit_agent.py` | Assertions updated to match the Silero VAD params and interruption behavior current at the time of each change |
