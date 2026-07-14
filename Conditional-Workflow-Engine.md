

## Overview
Traditional conversational agents often follow a rigid, linear state machine (Step A -> Step B -> Step C). TaskOrbit introduces a **Conditional Workflow Engine** (#71) that allows agent creators to define branching, prerequisite-driven flows that dynamically route users based on real-time intent detection.

## Architecture

### 1. Intent Detection
When a user speaks, the `intent.py` router analyzes the conversation history against the agent's allowed intents and conditional rules. If the user's speech maps strongly to a different objective (e.g., *"I want to transfer to a human"*, or *"Let's fill out the loan application"*), the router overrides the currently active tool.

### 2. Static vs. Conditional Prerequisites
Agent configurations support both static prerequisites and conditional branching logic (`WorkflowRuleWhen`).

#### Static Prerequisites
```json
"workflow_dependencies": [
  {"id": "collect_name"},
  {"id": "collect_email"}
]
```
If intent routing is ambiguous, the orchestrator defaults to a linear fallback, sequentially walking down the `workflow_dependencies` array until it finds a tool that hasn't fired yet.

#### Conditional Rules
```json
"conditional_prerequisites": [
  {
    "when": "user asks for tech support",
    "then": ["ask_device_type", "transfer_to_tech_agent"]
  },
  {
    "when": "user wants to return an item",
    "then": ["ask_order_number", "initiate_refund_api"]
  }
]
```
When these rules are present, static prerequisites are ignored. The `_select_active_tool` logic in the orchestrator queries the LLM to classify the user's intent against the `when` clauses. The engine then dynamically injects the `then` toolchain into the active session queue.

## Cross-Agent Handoffs (#212)
The conditional engine seamlessly supports multi-agent transfers. If a conditional branch resolves to a `ToolType.AGENT_TRANSFER`, the orchestrator automatically halts the current session, spins up a new worker for the target agent (maintaining the same LiveKit room), and injects the extracted context into the new agent's memory.
