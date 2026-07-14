

## Overview
The **Dynamic Critical Action Confirmation** flow ensures that destructive, consequential, or otherwise critical actions (such as ending a call or submitting a transaction via an external API) are intercepted before execution. Instead of relying solely on the LLM to implicitly confirm an action through conversation, TaskOrbit enforces a hard, out-of-band UI confirmation gate.

## Architecture

When a tool is invoked by the language model, the orchestrator checks the agent's configuration to see if that tool requires confirmation. If it does, the backend temporarily suspends the tool dispatch and signals the frontend.

### 1. Backend Configuration Schema
The agent configuration maintains a `confirmations` block that dictates which tools are gated.

```json
"confirmations": {
  "required": true,
  "tools": [
    "end_call",
    "collect_color"
  ]
}
```
* **Enforcement:** The orchestrator strictly checks the presence of a tool ID in this array. If present, it will not dispatch the tool (e.g., executing the API request or hanging up) until an explicit cryptographic approval signal is received from the client.

### 2. Frontend Interception (The UI Card)
When the frontend receives a `tool_requires_confirmation` signal from the backend via the websocket, it renders an interactive **Approve/Deny** UI card over the chat or voice interface.

* **Approve:** Sends a confirmation payload back to the backend, resuming execution.
* **Deny:** Cancels the tool execution. The agent is informed of the rejection (via a failed tool result payload) so it can gracefully ask the user how they would like to proceed instead.

## Key Edge Cases Handled
* **The "Goodbye" Shortcut:** Users frequently say "goodbye" to naturally end voice calls. If the `end_call` tool requires confirmation, the agent will prompt the user to interactively confirm they want to hang up, preventing accidental hangups.
* **Default Active Tool Fallback:** To prevent the engine from eagerly prompting an `end_call` confirmation on the very first turn of a conversation simply because no other tools were active, the engine intelligently skips `END_CALL` and `AGENT_TRANSFER` tools when searching for a default fallback tool.


