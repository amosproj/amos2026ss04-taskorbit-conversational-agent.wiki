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

The mission of this project was to deliver an MVP for a Voice AI Agent platform. The team has delivered a fully functional conversational interface supporting configurable single-agent and multi-agent workflows over both voice and chat.
Core functionality includes STT for user input, multi-provider LLM backends for conversational processing and reasoning, conditional multi-agent orchestration with handoff, and TTS for audio output. The result is a reliable, extensible, end-to-end conversational system built from these integrated components.

---

## Project Status — Final Release

TaskOrbit is feature-complete for this project cycle. Delivered capabilities include:

| Area | Delivered capability |
|---|---|
| Conversation core | Text and voice conversation turns (`/v1/conversations/process`, `/v1/conversations/stream`), persisted history, tool execution, and slot extraction |
| Agent orchestration | LLM-driven intent routing with confidence gating (replacing the original keyword-based mock), conditional/branching workflow rules (#71), transitive multi-agent dependency resolution, and agent handoff/transfer with resolvable target-id lookup (#212) |
| Multi-provider LLM | Per-agent LLM provider + model selection across OpenAI, Google Gemini, OpenRouter, and self-hosted Ollama (#135) |
| Voice pipeline | LiveKit-based STT (Deepgram / ElevenLabs) and TTS (ElevenLabs / Deepgram), selectable per agent, with server-side VAD turn detection and frontend barge-in / interruption handling |
| Tools | Data extraction, end call, agent transfer, and a config-driven generic external API adapter (#66) — new integrations need a config block, not new code |
| Agent configuration | Full CRUD (`/v1/agent-configs`) plus a template-aware, copy-on-write save/customize flow (`/v1/user-agents`) and an agent-picker dropdown for transfer targets (#203) |
| Guardrails | Per-agent persona scope and refusal guardrails to keep agents on-topic |
| Benchmarking & observability | Per-stage latency benchmarking harness (#68) and structured logging/metrics (Prometheus, Loki, Grafana) |
| Build & deploy | Full CI/CD (7 GitHub Actions workflows), GCP cloud deployment with automated cost-saving shutdown, and automated SBOM + legal notices generation (#138) |

See the Wiki Pages index below for the page documenting each area in detail.

---

## Wiki Pages

### 🚀 Getting Started
| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Run the project locally — Docker or local dev (Python/Poetry/Node), test suite |
| [LiveKit Cloud Setup](LiveKit-Cloud-Setup) | Configure LiveKit Cloud credentials for voice integration (#26) |
| [LLM Integration](LLM-Integration) | Configure LLM provider credentials; per-agent provider + model selection (#18) |
| [Self-Hosted Inference](Self-Hosted-Inference) | Run Gemma/Qwen via self-hosted Ollama on a GCE GPU VM, selectable per-agent alongside cloud providers |
| [Database Setup](Database-Setup) | PostgreSQL + SQLAlchemy (async) + Alembic migrations |

### 🏗 Architecture (Design)
| Page | Description |
|---|---|
| [System Architecture](System-Architecture) | Runtime + code component diagrams, tech stack, key decisions |
| [Architecture — Runtime Components](Architecture-Runtime) | How the live system flows end-to-end at runtime (voice is the primary production path) |
| [Architecture — Code Components](Architecture-Code-Components) | File/package map of `backend/src/taskorbit` |
| [Architecture Decisions](Architecture-Decisions) | Sprint 1 architecture decisions and rationale (historical record) |
| [Tech Stack Decision](Tech-Stack-Decision) | Language and framework choices with rationale |
| [Design Documentation](Design-Documentation) | System design overview — modular JSON task definitions + orchestration engine |
| [Project Overview](Project-Overview) | The "giant prompt" problem TaskOrbit solves and its architectural approach |

### 🛠 Build & Deploy
| Page | Description |
|---|---|
| [Build and Deploy Documentation](Build-and-Deploy-Documentation) | Developer-facing quick start for running TaskOrbit locally |
| [CI/CD Configuration](CiCD-Configuration) | All 7 GitHub Actions workflows — what each does, how to reproduce/debug locally |
| [Cloud Deployment](Cloud-Deployment) | GCP `prod` environment — CI/CD auth, secrets, automated cost-saving shutdown, local dev auth |

### 🤖 User & Agent Config
| Page | Description |
|---|---|
| [User Documentation](User-Documentation) | End-user guide — concepts, running the stack, using agents, API access |
| [Agent Configuration Management](Agent-Configuration-Management) | `/v1/agent-configs` and `/v1/user-agents` CRUD, copy-on-write, and the #203 transfer dropdown |
| [Agent Task Schema](Agent-Task-Schema) | The `AgentConfig` schema — fields, sub-schemas, tool variants |
| [Agent Task Example](Agent-Task-Example) | Full worked example against the real conversations API |
| [Agent Persona Guardrails](Agent-Persona-Guardrails) | Two-layer defense keeping an agent within its persona scope |
| [Agent Routing Foundation](Agent-Routing-Foundation) | LLM-driven intent routing, confidence gating, slot collection, tool dispatch, and handoff |
| [Basic Agent Runtime](Basic-Agent-Runtime) | Core text pipeline — intent → agent → tool → system prompt → LLM → response |
| [Transitive Workflow Dependencies](Transitive-Workflow-Dependencies) | Multi-agent prerequisite chains resolved transitively at runtime |
| [End Call Tool](End-Call-Tool) | How the agent detects and executes a graceful call end |
| [Generic External Tool Adapter](Generic-External-Tool-Adapter) | Config-driven external HTTP API tool (#66) — new integrations need a config edit, not a code change |
| [API Reference](API-Reference) | Endpoints, request/response shapes, curl examples |

### 🎙 Voice & Audio
| Page | Description |
|---|---|
| [Audio Input via LiveKit — STT](Audio-Input-Via-LiveKit-‐-STT) | Deepgram/ElevenLabs STT pipeline, turn detection, commit-turn flow |
| [Audio Output via LiveKit — TTS](Audio-Output-Via-LiveKit-‐-TTS) | ElevenLabs/Deepgram TTS pipeline, per-agent provider selection (#135) |
| [Voice Interruption for Audio Chat](Voice-Interruption-for-Audio-Chat) | Barge-in — frontend voice-activity detection plus backend interruption handling |
| [Voice Call UI & Audio Pipeline Updates](Voice-Call-UI-&-Audio-Pipeline-Updates) | UI/audio pipeline fixes — mute indicator, mic pre-warm, noise suppression, transcript rendering |

### 📊 Benchmarking & Observability
| Page | Description |
|---|---|
| [Component Benchmarking](Component-Benchmarking) | Per-stage latency benchmarking harness (#68) |
| [Logging & Observability](Logging-and-Observability) | Structured logging and metrics aggregation across components |

### 📦 SBOM & Legal
| Page | Description |
|---|---|
| [SBOM & Legal Notices](SBOM-&-Legal-Notices) | Automated SBOM generation and legal notices UI (#138) |

---

## Repo Structure

```
/
├── backend/          # Python FastAPI backend + orchestration engine
├── frontend/         # React + Vite + TypeScript web app
├── benchmarks/       # Component benchmarking harness (#68)
├── infra/            # Observability stack config (Prometheus, Loki, Grafana, Promtail)
├── terraform/        # GCP infrastructure as code
├── schemas/          # JSON schema definitions
├── scripts/          # Developer/CI helper scripts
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
