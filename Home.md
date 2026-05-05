# TaskOrbit Conversational Agent

> A reliable conversational AI system designed to handle complex, multi-step tasks with accuracy and consistency.  
> Built by **AMOS SS2026 Team 04** in collaboration with **Meisterwerk App GmbH**, Berlin.

---

## What is TaskOrbit?

Traditional voice agents fail because they rely on a single giant prompt — leading to instruction drift, slow responses, and unreliable behaviour mid-conversation.

TaskOrbit solves this with **modular JSON-based orchestration**: the agent brain is broken into structured Task Definitions. A lightweight orchestration engine drives the conversation step by step, switching prompts in real-time based on the user's progress.

---

## Wiki Pages

### 🏗 Architecture
| Page | Description |
|---|---|
| [System Architecture](System-Architecture) | Runtime + code component diagrams, tech stack, key decisions |
| [Architecture Decisions — Sprint 1](Architecture-Decisions-Sprint-1) | What was built, conscious deviations from the diagram, rationale |
| [Tech Stack Decision](Tech-Stack-Decision) | Language and framework choices with rationale |

### 🚀 Getting Started
| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Run the project locally — Docker, Poetry, test suite, curl examples |
| [LiveKit Cloud Setup](LiveKit-Cloud-Setup) | Configure LiveKit credentials for voice integration |

### 🤖 Agent Task System
| Page | Description |
|---|---|
| [Agent Task Schema](Agent-Task-Schema) | The JSON contract that defines an agent's behaviour |
| [Agent Task Example](Agent-Task-Example) | Full worked example — Mueller Plumbing receptionist |

### 🔌 API
| Page | Description |
|---|---|
| [API Reference](API-Reference) | Endpoints, request/response shapes, curl examples |

---

## Project Status

| Sprint | Focus | Status |
|---|---|---|
| Sprint 1 | Backend foundation — orchestration core, text E2E pipeline, LiveKit token | ✅ Complete |
| Sprint 2 | Voice pipeline (STT/TTS), real LLM, session persistence | 🔄 Planned |
| Sprint 3+ | Frontend integration, multi-agent handoffs, production deployment | 🔄 Planned |

---

## Repo Structure

```
/
├── backend/          # Python FastAPI backend + orchestration engine
├── frontend/         # React + Vite + TypeScript web app
├── Documentation/    # Architecture diagrams (PNG, PUML, DOCX, PDF)
├── Deliverables/     # Sprint deliverables (feature boards, planning docs)
├── docker-compose.yml
└── README.md
```

---

## Team

| Role | Contact |
|---|---|
| CTO / Industry Partner | Andreas Zink — andi@meisterwerk.app |
| Software Engineer / Industry Partner | Preet Vadaliya — preet@meisterwerk.app |
