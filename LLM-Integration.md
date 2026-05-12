# LLM Integration

Developer setup for the LLM provider integration delivered in [#18](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/18).

TaskOrbit supports **two LLM providers out of the box** — OpenAI and Google Gemini. Provider selection is **per-task**, not global: each agent task definition picks its own provider and model via `AgentConfig.llm`. This means a single deployment can run different tasks on different providers.

---

## What you need

| Variable | Where it lives | Where to get it |
|---|---|---|
| `OPENAI_API_KEY` | `backend/.env` only | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| `OPENAI_MODEL` | `backend/.env` only | Default `gpt-4o-mini`. Used only when an agent config does not specify a model. |
| `GOOGLE_API_KEY` | `backend/.env` only | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| `GOOGLE_MODEL` | `backend/.env` only | Default `gemini-2.5-flash`. Used only when an agent config does not specify a model. |

You only need a key for the providers you actually use. If an agent config requests a provider whose key is unset, the factory raises `LLMConfigError` at request time.

The frontend never sees any LLM API key.

---

## Steps

1. **Get the keys** from the dashboards above.
2. **Configure backend** — copy `backend/.env.example` to `backend/.env` and fill in `OPENAI_API_KEY` and/or `GOOGLE_API_KEY`.
3. **Restart backend** — if running in Docker, use `docker compose up -d --force-recreate backend`. A plain `restart` does **not** re-read `env_file`.
4. **Verify** — see the smoke-test section below.

---

## How per-task routing works

Each agent task definition carries its own `llm` block:

```ts
// frontend/src/lib/mockAgents.ts
export const JOHN_DOE_AGENT: AgentConfig = {
  name: "John Doe",
  persona: "...",
  llm: {
    provider: "openai",     // or "google"
    model: "gpt-4.1-mini",  // any model the provider supports
  },
  // ...
};
```

When the frontend sends a `ConversationRequest`, it includes the full `agent_config`. The orchestrator's `_call_llm` reads `agent_config.llm` and dispatches to the matching concrete client via the factory:

```
ConversationRequest
        │
        ▼
ConversationOrchestrator._call_llm(system_prompt, messages, llm_config)
        │
        ├─ with_same_language_instruction(system_prompt)   # appends multilingual directive
        ├─ get_llm_client(llm_config, settings)            # factory picks OpenAIClient or GeminiClient
        └─ await client.generate(prompt, messages, llm_config)
        │
        ▼
       str
```

The factory is the single switch point. Adding a third provider means writing one new client and adding one branch to the factory — no orchestration changes.

---

## Error types

All LLM errors derive from `LLMError`. The hierarchy lets callers handle classes of failure without depending on SDK-specific exception types:

| Error | When it's raised |
|---|---|
| `LLMConfigError` | Provider key missing, model field empty, or unsupported provider in agent config |
| `LLMAuthError` | Provider rejects the API key (401/403) |
| `LLMRateLimitError` | Provider returns rate-limit response (429) |
| `LLMTimeoutError` | Provider times out (408 on Google, `APITimeoutError` on OpenAI) |
| `LLMAPIError` | Any other provider failure, including empty/blocked responses |

`LLMAuthError`, `LLMRateLimitError`, and `LLMTimeoutError` all inherit from `LLMAPIError`, so a single `except LLMAPIError` block catches all provider-side failures while still letting callers handle specific cases first.

---

## Multilingual behavior

`with_same_language_instruction()` (in `prompts.py`) appends a directive to every system prompt instructing the LLM to **respond in the same language the user wrote in**. This is applied uniformly across providers in `_call_llm`, so no per-client work is needed.

---

## Smoke test

After setting keys and restarting the backend, you can exercise `_call_llm` directly:

```bash
docker compose exec -T backend python -c "
import asyncio
from taskorbit.orchestration import ConversationOrchestrator
from taskorbit.types import LLMConfig, LLMProvider, Message, MessageRole

async def main():
    orch = ConversationOrchestrator()
    result = await orch._call_llm(
        'You are a helpful assistant.',
        [Message(role=MessageRole.USER, content='What is 2+2?')],
        LLMConfig(provider=LLMProvider.OPENAI, model='gpt-4o-mini'),
    )
    print('RESULT:', result)

asyncio.run(main())
"
```

Swap `LLMProvider.OPENAI` / `gpt-4o-mini` for `LLMProvider.GOOGLE` / `gemini-2.5-flash` to smoke Gemini.

---

## Where the code lives

| File | Role |
|---|---|
| `backend/src/taskorbit/integrations/llm/base.py` | `LLMClient` Protocol — the contract both clients satisfy |
| `backend/src/taskorbit/integrations/llm/factory.py` | `get_llm_client(llm_config, settings)` — picks the right concrete client |
| `backend/src/taskorbit/integrations/llm/errors.py` | Typed error hierarchy |
| `backend/src/taskorbit/integrations/llm/prompts.py` | `with_same_language_instruction()` helper |
| `backend/src/taskorbit/integrations/llm/messages.py` | `Message` → SDK wire-format translation |
| `backend/src/taskorbit/integrations/llm/openai_client.py` | OpenAI concrete client (uses `openai.AsyncOpenAI`) |
| `backend/src/taskorbit/integrations/llm/gemini_client.py` | Gemini concrete client (uses `google.genai`) |
| `backend/src/taskorbit/orchestration/__init__.py` | `_call_llm` — the single call site that wires it all up |
| `backend/src/taskorbit/config.py` | Reads `OPENAI_*` and `GOOGLE_*` from environment |
| `backend/tests/test_llm_factory.py` | Factory tests (provider routing + config validation) |
| `backend/tests/test_llm_prompts.py` | Same-language helper tests |
| `backend/tests/test_messages_helper.py` | Message-translation tests |
| `backend/tests/test_openai_client.py` | OpenAI client unit tests (mocked SDK) |
| `backend/tests/test_gemini_client.py` | Gemini client unit tests (mocked SDK) |
| `backend/tests/test_call_llm_wiring.py` | Integration test for `_call_llm` wiring |

---

## Architecture context

This is the **provider-integration slice** — it terminates at "given a system prompt + message history + LLM config, return assistant text." It does not handle tool calls, streaming, or memory across sessions; those are downstream tickets.

The wrapper layer is deliberately thin: SDK imports are confined to `openai_client.py` and `gemini_client.py`, so swapping or adding providers never touches orchestration code. See [System Architecture](System-Architecture) for the broader runtime picture.

---

## References

- Ticket [#18 — Basic LLM Integration](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/18)
- OpenAI Python SDK: [github.com/openai/openai-python](https://github.com/openai/openai-python)
- Google GenAI Python SDK: [googleapis.github.io/python-genai](https://googleapis.github.io/python-genai/)
