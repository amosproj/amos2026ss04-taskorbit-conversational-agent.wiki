

The `end_call` tool lets the agent gracefully hang up when the user explicitly
requests it. This page covers how to enable it, which phrases trigger it, and
how the detection works.

---

## Enabling the tool

In the agent configuration editor, open the **Tools** section and add an
**End call** tool. The tool name must be `end_call`. The description field is
optional — a default is used if left blank.

Once saved, every new voice or text session started for that agent will have
end-call detection active.

---

## How detection works

Detection runs **before** intent routing on every user turn. The backend checks
whether the user's message contains any of the trigger phrases below
(case-insensitive, substring match). If it does, the LLM generates a short
farewell and the session ends immediately — no slot collection, no agent
transfer.

**Negation guard:** if a trigger phrase is immediately preceded by a negation
word (`don't`, `do not`, `won't`, `cannot`, `not`, `never`, etc.), the match is
skipped. For example, *"please don't end the call"* does **not** trigger
end-call.

---

## Trigger phrases

### Unambiguous farewells
| Phrase |
|--------|
| goodbye |
| good bye |
| bye bye |

### Explicit end-call requests
| Phrase |
|--------|
| end the call |
| end this call |
| end call |
| end the conversation |
| end this conversation |
| close the call |
| terminate the call |
| hang up |
| hangup |
| i want to hang up |
| i want to end the call |
| i want to end this call |
| please end the call |
| please hang up |

### Clearly finished
| Phrase |
|--------|
| that's all i needed |
| that is all i needed |
| that's everything i needed |
| that is everything i needed |
| no more questions |
| i have no more questions |
| i'm done for now |
| im done for now |
| we're done here |
| were done here |
| i'm ready to end |
| im ready to end |

### Wrap-up with call reference
| Phrase |
|--------|
| wrap up the call |
| let's end the call |
| lets end the call |

### Done for the day / session
| Phrase |
|--------|
| done for the day |
| done for today |
| i'm done for the day |
| im done for the day |
| i am done for the day |
| am done for the day |
| i think i'm done |
| i think im done |
| i think am done |
| i think i am done |
| i think that's all |
| i think thats all |
| i think that's everything |
| i think thats everything |
| i think we're done |
| i think were done |
| i guess that's all |
| i guess thats all |
| that's it for today |
| thats it for today |

---

## Negation examples

| User message | Triggers end-call? |
|---|---|
| "goodbye" | Yes |
| "can you please end the call?" | Yes (contains *end the call*) |
| "okay, goodbye then" | Yes (contains *goodbye*) |
| "please don't end the call" | **No** (negation guard) |
| "don't hang up" | **No** (negation guard) |
| "do not end the conversation" | **No** (negation guard) |

---

## Farewell message

When end-call fires, the LLM generates a one-sentence farewell in the agent's
persona. If the LLM is unavailable or times out, the session still ends with a
hardcoded fallback: *"Goodbye! Take care."*

---

## Adding new phrases

Trigger phrases are defined in `_END_CALL_SIGNALS` inside
`backend/src/taskorbit/orchestration/__init__.py`. Add the lowercase phrase to
the frozenset. Negation words are defined in the adjacent `_NEGATION_PREFIXES`
frozenset.

New phrases should be covered by the parametrized tests in
`backend/tests/test_orchestration.py` (`test_user_requested_end_call_matches_signals`).
