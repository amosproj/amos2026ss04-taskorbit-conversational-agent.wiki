# Project Overview

## The Problem — The "Giant Prompt" Trap

As you add more features to a voice agent, the system instructions get longer and harder to manage. Giant prompts lead to **instruction drift** — the AI forgets its role or gets confused mid-conversation. The result is a slow, unreliable experience that feels "lost" during real-time speech.

Traditional voice agents fail due to three compounding issues:

- **Giant Prompt Trap** — unmanageable monolithic instructions
- **Scaling Chaos** — no clean way to add new tasks without breaking existing ones
- **Latency & Reliability** — a bloated prompt slows every single LLM call

---

## The Solution — Modular Orchestration

TaskOrbit replaces the single giant prompt with a **clean, modular framework**. The agent's "brain" is broken into structured **Task Definitions** — JSON files that describe exactly what an agent should do, in what order, with what tools.

Three core principles:

**JSON-Based Orchestration** — structured Task Definitions replace messy prompts. Each task defines its own workflow steps, required inputs, agent persona, and tool calls.

**Dynamic Task Switching** — a flexible orchestration engine manages conversation flow, activating the right prompt at the right moment based on the user's progress.

**Reliable Execution** — by enforcing strict boundaries and "flight paths", the agent stays grounded, completes tasks in sequence (Step A → Step B → Step C), and triggers tools with precision.

---

## The Pipeline

At runtime, a TaskOrbit conversation flows through three stages:

```
User Voice
    ↓
[1] STT (Deepgram) — voice → text
    ↓
[2] TaskOrbit Orchestration Engine — intercepts text, determines next step, calls LLM
    ↓
[3] TTS (ElevenLabs) — text → voice
    ↓
User hears response
```

The orchestration engine is the only stateful component. Everything else — STT, LLM, TTS — is stateless and interchangeable.

---

## Key Concepts

| Term | Meaning |
|---|---|
| **Task Definition** | A JSON file describing one complete agent workflow (e.g. "book an appointment") |
| **Workflow Step** | A single action within a task (e.g. "greet", "collect data", "confirm", "end call") |
| **Agent** | A configured identity — persona, instruction, pipeline config, tools — defined in the JSON |
| **Session** | One conversation run, holding the current step index and collected data |
| **Orchestration Engine** | The Python component that reads the task JSON and drives the conversation forward step by step |
| **Tool** | A callable action the agent can trigger (e.g. extract data, end call, transfer to another agent) |

---

## Team

Built by **AMOS SS2026 Team 04** in collaboration with **Meisterwerk App GmbH**, Berlin.

| Role | Contact |
|---|---|
| CTO / Industry Partner | Andreas Zink — andi@meisterwerk.app |
| Software Engineer / Industry Partner | Preet Vadaliya — preet@meisterwerk.app |

---

*See also: [Architecture — Runtime](Architecture-Runtime) · [Agent Task Schema](Agent-Task-Schema)*
