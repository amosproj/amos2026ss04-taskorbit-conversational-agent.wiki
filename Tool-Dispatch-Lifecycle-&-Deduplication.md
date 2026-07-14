

## Overview
A common pitfall in autonomous agents is entering an infinite loop of executing the same tool multiple times, or repeatedly asking the user for confirmation for a tool they already approved. TaskOrbit manages a strict **Tool Dispatch Lifecycle** to deduplicate executions and preserve conversation momentum.

## The Deduplication Flow

### 1. The `already_dispatched` Tracker
When a tool (like `external_api` or `data_extraction`) is successfully dispatched and executed, the orchestrator records this event in the database against the specific `conversation_id` and `tool_id`.

* **Duplicate Prevention:** Before dispatching any tool, the orchestrator checks this registry. If the tool has already fired in the current conversation, it is suppressed.
* **Database Row Integrity:** This mechanism (#236) guarantees that identical tool execution rows are not needlessly appended to the database on subsequent conversation turns.

### 2. Pre-LLM Dispatch Architecture
In earlier architectures, the engine would gather slots, dispatch the tool, and then immediately return to the user without telling the LLM what happened. 
* **The Fix (#220):** TaskOrbit now routes the output payload (whether a 200 Success or a 4xx Failure) of a dispatched tool directly into the LLM's system prompt *before* generating the agent's vocal/text response. This ensures the agent is fully aware that the tool fired and can intelligently communicate the outcome to the user.

### 3. Resolving the "Approval Loop"
If a user is asked to confirm a tool (e.g., *"Shall I save your color?"*), and they respond with a slight tangent (*"Actually wait, what is the weather like?"*), the agent routes to a different intent. When the user eventually says *"Okay, go ahead and save my color,"* the deduplication tracker ensures that the LLM doesn't forget the slot data (#226) and doesn't get stuck infinitely re-requesting confirmation for an action that is currently pending or already executed.
