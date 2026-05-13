# Basic Agent Runtime (#33)                                                                                                                                                           
                             
  ## Overview
             
  The basic agent runtime implements the core pipeline for processing a user text prompt end-to-end:
                                                                                                                                                                                        
  Prompt → Intent Detection → Agent Selection → Tool Selection → System Prompt → LLM → Response
                                                                                                                                                                                        
  Entry point: `ConversationOrchestrator.process_message()` in
  `backend/src/taskorbit/orchestration/__init__.py`.                                                                                                                                    
                                                                                                                                                                                        
  ---
                                                                                                                                                                                        
  ## Pipeline Steps

  | Step | Component | Status |                                                                                                                                                         
  |------|-----------|--------|
  | 1. Detect intent | `MockIntentDetector` | Mocked — see below |                                                                                                                      
  | 2. Select agent | `AgentRegistry` | Wired |                                                                                                                                         
  | 3. Select active tool | `agent.get_task_definitions()` | Wired (first tool in scope) |
  | 4. Build system prompt | `_build_system_prompt()` | Wired |                                                                                                                         
  | 5. Call LLM | `_call_llm()` | Real providers wired in #18 |                                                                                                                         
  | 6. Return response | `ConversationResponse` | Wired |                                                                                                                               
                                                                                                                                                                                        
  ---                                                                                                                                                                                   
                  
  ## Mocked Assumptions

  ### Intent Detection
  `MockIntentDetector` always returns the `book_service_appointment` workflow
  regardless of the actual prompt content. This mirrors the example schema at                                                                                                           
  `schemas/examples/agent-task.example.json`.                                                                                                                                           
                                                                                                                                                                                        
  Real NLP-based intent routing is tracked in **#18 (Basic LLM Integration)**.                                                                                                          
                  
  ### LLM Response                                                                                                                                                                      
  At the time of #33, `_call_llm` returned a hardcoded `[Mocked LLM] Received: "..."`
  string with a simulated `asyncio.sleep(0.5)` delay. Real OpenAI/Gemini providers                                                                                                      
  were wired in **#18** and are now active.                                                                                                                                             
                                                                                                                                                                                        
  ---                                                                                                                                                                                   
                                                                                                                                                                                        
  ## Structured Response

  `ConversationResponse` always returns:                                                                                                                                                
  
  ```python                                                                                                                                                                             
  ConversationResponse(
      conversation_id: str        # echoed from request
      reply: Message              # assistant message from LLM
      selected_intent: str        # e.g. "book_service_appointment"                                                                                                                     
      selected_agent: str         # e.g. "Sales Bot"
      status: str                 # "success" or "error"                                                                                                                                
      error: str                  # populated on failure, empty on success
  )                                                                                                                                                                                     
                  
  ---                                                                                                                                                                                   
  Error Handling  

  ┌────────────────────────────┬────────────────────────────────────────────────────────────┐
  │          Scenario          │                         Behaviour                          │
  ├────────────────────────────┼────────────────────────────────────────────────────────────┤
  │ No user message in request │ status: error, descriptive error field                     │
  ├────────────────────────────┼────────────────────────────────────────────────────────────┤
  │ Whitespace-only message    │ status: error, descriptive error field                     │                                                                                           
  ├────────────────────────────┼────────────────────────────────────────────────────────────┤                                                                                           
  │ LLM timeout                │ status: error, friendly reply, error: "LLM call timed out" │                                                                                           
  ├────────────────────────────┼────────────────────────────────────────────────────────────┤                                                                                           
  │ Unexpected exception       │ status: error, generic reply, error logged via structlog   │
  └────────────────────────────┴────────────────────────────────────────────────────────────┘                                                                                           
                  
  ---                                                                                                                                                                                   
  Configuration   

  ┌─────────────┬─────────────────────┬─────────┬────────────────────────────────────┐
  │   Setting   │       Env Var       │ Default │            Description             │
  ├─────────────┼─────────────────────┼─────────┼────────────────────────────────────┤
  │ LLM timeout │ LLM_TIMEOUT_SECONDS │ 10.0    │ Seconds before LLM call is aborted │
  └─────────────┴─────────────────────┴─────────┴────────────────────────────────────┘
                                                                                                                                                                                        
  ---
  Agent Routing                                                                                                                                                                         
                  
  AgentRegistry.get_agent() routes by keyword in agent_config.id:
                                                                                                                                                                                        
  ┌──────────────────────────┬───────────────────────┐
  │      Keyword in ID       │         Agent         │                                                                                                                                  
  ├──────────────────────────┼───────────────────────┤
  │ support, technical, tech │ TechnicalSupportAgent │
  ├──────────────────────────┼───────────────────────┤
  │ anything else            │ SalesAgent            │                                                                                                                                  
  └──────────────────────────┴───────────────────────┘
                                                                                                                                                                                        
  ▎ Note: SalesAgent.handle_message() and TechnicalSupportAgent.handle_message()                                                                                                        
  ▎ currently delegate back to orchestrator.process_message(). Full agent-owned
  ▎ flow will land when real intent routing replaces MockIntentDetector.                                                                                                                
                                                                                                                                                                                        
  ---                                                                                                                                                                                   
  Tests                                                                                                                                                                                 
                  
  23 unit tests in backend/tests/test_agent_runtime.py and
  backend/tests/test_orchestration.py covering:                                                                                                                                         
  - Happy path (success status, intent/agent fields populated)
  - Agent registry routing                                                                                                                                                              
  - Empty and whitespace-only message errors
  - LLM timeout handling                                                                                                                                                                
                                                                                                                                                                                        
  Run with:
  cd backend                                                                                                                                                                            
  poetry run pytest tests/test_agent_runtime.py tests/test_orchestration.py -v
                                                                                                                                                                                        
