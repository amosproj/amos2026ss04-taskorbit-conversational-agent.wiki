# TaskOrbit Conversational Agent

> A reliable conversational AI system designed to handle complex, multi-step tasks with accuracy and consistency.  
> Built by **AMOS SS2026 Team 04** in collaboration with **Meisterwerk App GmbH**, Berlin.

---

## What is TaskOrbit?

Traditional voice agents fail because they rely on a single giant prompt — leading to instruction drift, slow responses, and unreliable behaviour mid-conversation.

TaskOrbit solves this with **modular JSON-based orchestration**: the agent brain is broken into structured Task Definitions. A lightweight orchestration engine drives the conversation step by step, switching prompts in real-time based on the user's progress.

### Product Vision

Product Vision: TaskOrbit provides a domain-independent framework for building reliable conversational AI agents through declarative workflows and structured agent orchestration. The platform enables organizations to create configurable voice and chat agents that integrate STT, LLMs, TTS, and external APIs into unified conversational workflows.
By standardizing conversational automation across different business domains, TaskOrbit helps companies reduce manual effort, streamline internal and external processes, and deploy scalable AI-driven assistants without building custom infrastructure from scratch.

### Project Mission

The mission of this project is to create an MVP for a Voice AI Agent platform. Within the given project time-frame, the team is committed to delivering a fully functional conversational interface supporting configurable single-agent and multi-agent workflows. 
Core functionality will include the integration of STT for user input, a LLM backend for conversational processing and reasoning, agent orchestration capabilities, and TTS for audio output. The primary objective of this project is to provide a reliable and extensible end-to-end conversational system through the integration of these core components.

---

## Wiki Pages

### 🏗 Architecture
| Page | Description |
|---|---|
| [System Architecture](System-Architecture) | Runtime + code component diagrams, tech stack, key decisions |
| [Tech Stack Decision](Tech-Stack-Decision) | Language and framework choices with rationale |

### 🚀 Getting Started
| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Run the project locally — Docker, Poetry, test suite, curl examples |
| [LiveKit Cloud Setup](LiveKit-Cloud-Setup) | Configure LiveKit credentials for voice integration |
| [LLM Integration](LLM-Integration) | Configure OpenAI / Gemini credentials and per-task provider routing |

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
