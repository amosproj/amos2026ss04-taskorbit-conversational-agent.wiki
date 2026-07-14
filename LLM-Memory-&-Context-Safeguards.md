

## Overview
As conversational sessions progress, the payload sent to the LLM grows linearly. To prevent token limit exhaustion (context window blowouts), hallucination due to context dilution, and unnecessary latency, TaskOrbit employs robust **Memory & Context Safeguards**.

## Mechanisms

### 1. Cross-Turn Slot Accumulation
One of the most critical safeguards is how the engine handles **Slot Extraction**. In earlier iterations, the orchestrator relied entirely on the LLM to re-derive all previously collected data from the raw chat history on every turn. This was highly prone to dropping variables (e.g., forgetting a user's email address if the conversation pivoted to a new topic).

* **The Fix (#226):** TaskOrbit now tracks and persists filled slots per tool in the database. When a new turn occurs, the extraction engine merges the newly derived slots with the historically persisted slots. A slot filled on an earlier turn **cannot** regress to "missing" just because a full-history re-derivation missed it on turn 15.

### 2. Conversation Truncation & Summarization (Future Scope)
To ensure the LLM stays within bounds, the orchestrator dynamically prunes the `request.messages` array when approaching the provider's token limit, typically by preserving the system prompt, rolling up older context into summary blocks, and keeping the most recent active turns intact.

### 3. Guardrail Enforcement
To ensure the agent does not stray off-topic when its context window fills with varied user prompts, the **Persona Constraints** (`scope` and `refusal_template`) are strictly appended to the active system prompt. If an external API tool fails, the engine injects a strict negative constraint (`"Do NOT invent or fabricate... use this exact error message"`) to force the LLM to remain honest about system failures rather than hallucinating success based on past context.
