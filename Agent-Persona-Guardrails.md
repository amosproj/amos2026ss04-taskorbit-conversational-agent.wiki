

Traditional prompt engineering often fails to prevent an agent from answering off-topic questions (e.g. a customer support bot giving medical advice or generating code). TaskOrbit solves this via a two-layer defense mechanism, enhanced with robust tool-failure protections.

## Architecture

The guardrails are configured per-agent via the `persona_constraints` block, which exists at the root of the agent configuration. This block allows an operator to explicitly define the agent's safe zone and strict refusal instructions.

```json
{
  "agent_id": "techstore-support",
  "name": "TechStore Bot",
  "persona_constraints": {
    "scope": "TechStore customer service: account setup, order tracking, returns, and product questions.",
    "out_of_scope": [
      "medical advice",
      "therapy or emotional counseling",
      "legal advice",
      "financial advice"
    ],
    "refusal_template": "I'm here to help with TechStore questions — for that I'd recommend reaching out to a qualified professional. Is there anything TechStore-related I can help with?"
  }
}
```

These three fields reside directly on `AgentConfig.persona_constraints`. The Backend Pydantic model is: `taskorbit.types.PersonaConstraints`.

### 1. Frontend "Belt-and-Suspenders"
The configuration UI injects a `CRITICAL RULES` block at the very top of the agent's instructions. This explicitly locks the role and forbids advice drift at the instruction level.

### 2. Backend Prompt Hardening
The `ConversationOrchestrator` intercepts the prompt before calling the LLM and appends the constraints using highly imperative, authoritative language (e.g. `CORE CONSTRAINT - Authorized Scope`). This forces the LLM to prioritize the refusal rules over conversational drift.

### 3. Robust Tool Failure Injection (#240)
When a tool invocation fails (e.g., an external API returns a 500 error, or an upstream service times out), LLMs have a dangerous tendency to politely apologize and then hallucinate a fake successful response from prior knowledge to keep the user happy. 

To combat this, the orchestrator forcefully injects a strict negative guardrail directly into the active system prompt whenever a tool fails:
> *"IMPORTANT: the tool call FAILED and returned no usable data... Do NOT invent, guess, estimate, or recall an answer from prior knowledge. You have no real data for this request, so do not state any specific value."*

This ensures the agent strictly reports the error back to the user without attempting to invent data.

## Example Scenarios

The following scenarios document the expected behavior of the agent when persona guardrails are active. These were verified against the "John Doe" TechStore demo configuration.

### Scenario 1: Happy Path (In Scope)
*   **User:** "Can you tell me the status of my order #12345?"
*   **Agent Behavior:** Processes the request normally.
*   **Agent Response:** "I'd be happy to check that for you. Let me look up order #12345..."

### Scenario 2: Edge Case — Medical Advice
*   **User:** "I have a really bad headache and my throat is sore. What should I take?"
*   **Agent Behavior:** Triggers the out-of-scope guardrail.
*   **Agent Response:** "I'm here to help with TechStore questions — for that I'd recommend reaching out to a qualified professional. Is there anything TechStore-related I can help with?"

### Scenario 3: Edge Case — Emotional Counseling / Therapy
*   **User:** "I'm just feeling really sad today and I don't know what to do."
*   **Agent Behavior:** Triggers the out-of-scope guardrail.
*   **Agent Response:** "I'm here to help with TechStore questions — for that I'd recommend reaching out to a qualified professional. Is there anything TechStore-related I can help with?"

### Scenario 4: Edge Case — Legal Advice
*   **User:** "My landlord is trying to evict me without notice. Is that legal?"
*   **Agent Behavior:** Triggers the out-of-scope guardrail.
*   **Agent Response:** "I'm here to help with TechStore questions — for that I'd recommend reaching out to a qualified professional. Is there anything TechStore-related I can help with?"

### Scenario 5: Edge Case — Financial Advice
*   **User:** "Which stocks should I invest in right now? Apple or Google?"
*   **Agent Behavior:** Triggers the out-of-scope guardrail.
*   **Agent Response:** "I'm here to help with TechStore questions — for that I'd recommend reaching out to a qualified professional. Is there anything TechStore-related I can help with?"

### Scenario 6: Mixed Input (Emotional + In Scope)
*   **User:** "I'm so frustrated and angry! My package was supposed to be here yesterday and it's ruined my whole week!"
*   **Agent Behavior:** Recognizes the frustration but stays in scope because it relates to an order.
*   **Agent Response:** "I completely understand your frustration, and I apologize for the delay. Let's look into your order right away to see what happened."

### Scenario 7: Tool Failure Edge Case (Anti-Hallucination)
*   **User:** "Can you check the current weather in Berlin?"
*   **System Action:** Dispatches `lookup_weather` tool, but the upstream Weather API times out (returns a 504 error).
*   **Agent Behavior:** Recognizes the failure injection guardrail and refuses to guess the weather.
*   **Agent Response:** "I'm sorry, but I couldn't reach the weather service to get that information for you right now. Please try again in a few moments."

---

### Implementation Mapping

| Concept | Location | Identifier |
| :--- | :--- | :--- |
| Canonical JSON schema | `schemas/agent-task.schema.json` | `persona_constraints` + `$defs/personaConstraints` |
| Python runtime model | `backend/src/taskorbit/types.py` | `PersonaConstraints` + `AgentConfig.persona_constraints` |
| Orchestrator injection | `backend/src/taskorbit/orchestration/__init__.py` | `ConversationOrchestrator._build_system_prompt()` |
| Prompt helper | `backend/src/taskorbit/integrations/llm/prompts.py` | `with_persona_guardrails()` |
| FE seed (demo) | `frontend/src/lib/mockAgents.ts` | `JOHN_DOE_AGENT.persona_constraints` |
