# Agent Configuration Management

## Overview
The Agent Configuration object dictates the entire runtime behaviour of a conversational session. Recent updates have significantly expanded the schema to support dynamic confirmation gates, conditional routing, and granular tool UI feedback.

## Key Schema Additions

### 1. Critical Action Confirmations
Agents can now be configured to halt and require explicit UI approval before executing a tool.

```json
"confirmations": {
  "required": true,
  "tools": [
    "end_call",
    "initiate_refund"
  ]
}
```
* The backend strictly respects this array. If a tool ID exists in the `tools` array, the dispatch is intercepted and an Approve/Deny card is surfaced to the client.

### 2. Conditional Prerequisites
To support non-linear conversations, the `workflow_dependencies` (static sequence) is augmented by `conditional_prerequisites`.

```json
"conditional_prerequisites": [
  {
    "when": "User asks for account deletion",
    "then": ["ask_deletion_reason", "delete_account_api"]
  }
]
```
* When rules exist, static workflows are ignored. The orchestrator uses intent detection to match the user's speech against the `when` clauses.

### 3. External API Config Polish
The UI now provides granular feedback when configuring external tools (e.g. `feature/229-external-api-config-polish`). Parameters are strictly typed, and the orchestrator now uses targeted prompt injection (`guidance`) to prevent the LLM from hallucinating arguments.
