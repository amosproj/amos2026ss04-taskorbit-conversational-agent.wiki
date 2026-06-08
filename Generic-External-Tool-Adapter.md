# Generic External Tool Adapter

## Overview

This document describes the **Generic External Tool Adapter** implemented for TaskOrbit as part of ticket #66. The adapter lets system admins give an agent the ability to call an external HTTP API (REST endpoint, outbound webhook, CRM lookup, etc.) by writing a JSON configuration block instead of new Python code.

Before #66, every external API the agent could call needed its own `BaseTool` subclass. Adding a new API meant a code change, a PR, a review, and a deploy. The adapter collapses that loop into a single config edit on the agent.

---

## Problem Statement

The platform supported three concrete tool types (`data_extraction`, `agent_transfer`, `end_call`), each implemented as its own Python class. Any new integration the industry partner wanted (weather lookup, CRM record fetch, Slack/Zapier outbound webhook, internal microservice call, etc.) required:

- A new file under `backend/src/taskorbit/tools/`
- A new entry in `ToolType`
- A new row in the dispatch table
- A new FE form variant
- A code review, a deploy, and a release

The IP partner explicitly asked for a **generic** adapter (per the 2026-06-08 IP meeting) rather than per-API connectors, so the design is deliberately not opinionated towards any single vendor.

---

## Architecture

### Pipeline per Tool Call

```
LLM decides to call an external_api tool
    │
    ▼
1. parse_config(tool.parameters)
    │   ├─ malformed → ToolResult{ error_code: CONFIG_INVALID }
    │   └─ ok
    ▼
2. validate args against args_schema
    │   ├─ missing / wrong type → ToolResult{ error_code: ARGS_INVALID }
    │   └─ ok
    ▼
3. substitute templates {{env.X}} + {{args.Y}}
    │   ├─ unwhitelisted env or missing arg → ToolResult{ error_code: TEMPLATE_INVALID }
    │   └─ ok
    ▼
4. httpx.AsyncClient.request(method, url, headers, query, body, timeout)
    │   ├─ TimeoutException → ToolResult{ error_code: TIMEOUT }
    │   ├─ RequestError (DNS/SSL/conn) → ToolResult{ error_code: NETWORK }
    │   └─ ok
    ▼
5. parse response body as JSON
    │   ├─ non-JSON + extract configured → ToolResult{ error_code: INVALID_RESPONSE }
    │   └─ ok
    ▼
6. status check against response.success_when.status_in
    │   ├─ 400-499 → ToolResult{ error_code: HTTP_4XX }
    │   ├─ 500-599 → ToolResult{ error_code: HTTP_5XX }
    │   ├─ other not-success → ToolResult{ error_code: HTTP_UNEXPECTED }
    │   └─ success
    ▼
7. apply response.extract (dot-path walk) → standardised data shape
    ▼
ToolResult{ success: true, data: {status, data, raw, headers} }
```

### Key Components

| Component | File | Role |
|-----------|------|------|
| `GenericApiTool` | `backend/src/taskorbit/tools/generic_api.py` | The single `BaseTool` subclass interpreting the config at runtime |
| `parse_config` | same file | Validates the raw config dict and returns a frozen `GenericApiConfig` |
| `substitute_string` / `substitute_tree` | same file | `{{env.X}}` and `{{args.Y}}` template substitution with env-var whitelist |
| `extract_path` / `extract_response` | same file | Dot-path walk into the upstream JSON body |
| `build_error` | same file | Builds the standardised error envelope `{error_code, error_message, error_detail, status}` |
| `ToolType.EXTERNAL_API` | `backend/src/taskorbit/types.py` | Enum value used by the dispatch table |
| `_dispatch_tool` | `backend/src/taskorbit/orchestration/__init__.py` | Routes `external_api` tools to `GenericApiTool` |
| `ExternalApiTool` | `frontend/src/types/agentConfig.ts` | FE type definition for the new variant |
| `ExternalApiEditor` | `frontend/src/components/agent-config/ToolsSection.tsx` | FE form for authoring external API tools |
| `externalApiTool` (schema) | `schemas/agent-task.schema.json` | JSON Schema validating saved agent configs |

---

## How to Add an External Tool

You edit the tool's `parameters` block directly in the agent config — either through the **Tools** section of the Agent Configuration page (recommended) or by editing the saved JSON.

### Worked Example: Weather Lookup

```jsonc
{
  "type": "external_api",
  "name": "lookup_weather",
  "description": "Use this tool to look up current weather for a city.",
  "parameters": {
    "request": {
      "method": "GET",
      "url": "https://api.weatherapi.com/v1/current.json",
      "headers": {
        "X-API-Key": "{{env.WEATHER_API_KEY}}"
      },
      "query": {
        "q": "{{args.city}}"
      },
      "timeout_seconds": 5
    },
    "response": {
      "extract": {
        "temperature_c": "current.temp_c",
        "condition": "current.condition.text"
      },
      "success_when": {
        "status_in": [200]
      }
    },
    "auth": {
      "allowed_env": ["WEATHER_API_KEY"]
    },
    "error_mapping": {
      "TIMEOUT": "The weather service is slow right now. Try again in a moment.",
      "HTTP_4XX": "I could not find weather data for that location."
    },
    "args_schema": {
      "type": "object",
      "required": ["city"],
      "properties": {
        "city": {
          "type": "string",
          "description": "City name in English."
        }
      }
    }
  }
}
```

When the LLM decides to call this tool with `{"city": "Berlin"}`, the adapter substitutes templates, sends `GET https://api.weatherapi.com/v1/current.json?q=Berlin` with the API key header, and returns:

```json
{
  "status": 200,
  "data": {
    "temperature_c": 18.3,
    "condition": "Cloudy"
  },
  "raw": { /* full upstream payload preserved for debugging */ },
  "headers": { /* response headers */ }
}
```

---

## Config Reference

### `request` (required)

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `method` | string | yes | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| `url` | string | yes | Absolute URL; supports `{{env.X}}` and `{{args.Y}}` |
| `headers` | object | no | String values, substitution supported |
| `query` | object | no | String values, substitution supported |
| `body` | any | no | JSON body (object / array / primitive); substitution walks nested strings |
| `timeout_seconds` | number | no | Default `10`, must be `> 0` |

### `response` (optional)

| Field | Type | Notes |
|-------|------|-------|
| `extract` | object | Maps stable output names to dot-paths in the response body |
| `success_when.status_in` | array | List of integer statuses considered success. Default `[200..299]` |

### `auth` (optional but security-relevant)

| Field | Type | Notes |
|-------|------|-------|
| `allowed_env` | array | Whitelist of env-var names that may appear in `{{env.NAME}}`. **Required when using `env`** |

### `error_mapping` (optional)

Map of `ERROR_CODE -> human-friendly message`. Overrides the default message for that code (see error code list below).

### `args_schema` (optional but strongly recommended)

Minimal JSON-Schema-style description of the args the LLM must supply. Supports `required` and `properties.<name>.type` (`string`, `integer`, `number`, `boolean`, `object`, `array`).

---

## Template Substitution

Two namespaces are recognised:

- `{{args.NAME}}` — runtime arguments supplied by the LLM. Nested keys via dot syntax: `{{args.user.id}}`.
- `{{env.NAME}}` — process environment variables. **`NAME` must be listed in `auth.allowed_env`** or substitution fails with `TEMPLATE_INVALID`. This whitelist prevents a careless or malicious config from exfiltrating secrets like `AWS_SECRET_ACCESS_KEY`.

Substitution applies recursively to strings inside `url`, `headers`, `query`, and `body`. Missing args or unauthorised env vars raise immediately rather than silently sending an incomplete request.

---

## Response Extraction

The `response.extract` map pulls fields out of the upstream JSON and exposes them under stable names. Path syntax is **dot-separated**:

```jsonc
"extract": {
  "temperature": "current.temp_c",
  "humidity": "current.humidity"
}
```

walks `body["current"]["temp_c"]` and `body["current"]["humidity"]`.

| Path syntax | Supported? | Behaviour |
|-------------|-----------|-----------|
| `data.nested.field` | yes | Dot-walk into nested dicts |
| `$.data.nested` | yes | Leading `$.` accepted and stripped |
| `$` alone | yes | Returns the whole body |
| `items[0].name` | **no (v1)** | Array indexing not yet supported |
| `$.items[*].name` | **no (v1)** | Wildcards not yet supported |

When `extract` is configured, the standardised view lives under `data` and the original upstream payload lives under `raw` so operators can still inspect what came back.

Missing segments resolve to `null` rather than raising. A single missing field will not blow up an otherwise-successful response.

---

## Error Codes

Every failure surfaces under a standardised envelope:

```json
{
  "error_code": "HTTP_4XX",
  "error_message": "The CRM could not find that record.",
  "error_detail": "upstream returned HTTP 404",
  "status": 404
}
```

| Code | When it fires |
|------|---------------|
| `CONFIG_INVALID` | Config does not match the schema (unsupported method, missing URL, etc.) |
| `ARGS_INVALID` | LLM args violate `args_schema` (missing required key, wrong type) |
| `TEMPLATE_INVALID` | `{{env.X}}` reference not in `auth.allowed_env`, or `{{args.Y}}` key not supplied |
| `TIMEOUT` | HTTP request exceeded `request.timeout_seconds` |
| `NETWORK` | Connection refused, DNS failure, SSL error — anything below the response layer |
| `HTTP_4XX` | Response status 400-499 and not in `success_when.status_in` |
| `HTTP_5XX` | Response status 500-599 and not in `success_when.status_in` |
| `HTTP_UNEXPECTED` | Status is neither success nor 4xx/5xx (e.g. 3xx, or 201 when only 200 was allowed) |
| `INVALID_RESPONSE` | `extract` is configured but the response body is not parseable JSON |

`error_mapping` overrides the human-readable `error_message` per code. `error_detail` always carries the technical reason for logs and debugging, regardless of mapping.

---

## Security Model

The adapter is config-driven, which means a tool config is effectively code. Two safety mechanisms keep the blast radius contained:

1. **Env-var whitelist** (`auth.allowed_env`). A `{{env.X}}` template reference fails with `TEMPLATE_INVALID` if `X` is not on the list, so a typo or a malicious config cannot leak unrelated secrets.
2. **Loud failures on missing data.** Missing args or unset env vars raise before the HTTP request fires, so the agent does not accidentally call an external service with an `Authorization: Bearer ` header and an empty key.

API keys themselves still live in the process environment, never in the config. The config only references their names.

---

## Webhooks

Confirmed scope per the 2026-06-08 IP meeting + Discord confirmation:

| Direction | Supported? | Notes |
|-----------|-----------|-------|
| **Outbound** (we call a webhook URL, e.g. Slack incoming, Zapier catch hook) | Yes | Just `POST` + URL + body template, no new architecture |
| **Inbound** (an external service POSTs events to us) | **No** | Needs its own ticket (public endpoint, signature verification, event routing into active sessions) |

---

## Testing

### Running Tests

```bash
cd backend

# Unit tests
poetry run pytest tests/test_generic_api_tool.py -v

# Schema tests
# Run from the host with the full repo checked out, or via CI. Do not run
# inside `docker compose exec backend` because the `schemas/` directory lives
# at the project root and is not mounted into the backend container.
poetry run pytest tests/test_agent_task_schema.py -v

# Integration tests against real httpbin.org (requires internet)
poetry run pytest -m integration
```

### Test Coverage

| File | What It Covers |
|------|----------------|
| `tests/test_generic_api_tool.py` | parse_config, template substitution, env-var whitelist, args validation, httpx execution (mocked), response extraction, full error taxonomy |
| `tests/test_agent_task_schema.py` | JSON Schema validates the new `external_api` variant, rejects bad methods, enforces additionalProperties=false |
| `tests/test_generic_api_integration.py` | Real HTTP round-trip against httpbin.org/anything and httpbin.org/status/404 |

### Integration Testing Manually

1. Start the backend: `docker compose up backend`
2. Open the Agent Configuration page (`http://localhost:5173/config`)
3. Pick "External API" from the tool type dropdown, click Add tool
4. Paste the weather example above (or any other config)
5. Save the agent, switch to chat, send a message that should trigger the tool
6. Check the worker log for `generic_api_request` and `generic_api_response` events

---

## Known Limitations / Future Work

These were intentionally not built in #66 so the first version stays focused. Open a new ticket if a real config needs any of them.

| Item | Notes |
|------|-------|
| OAuth2 / refresh tokens | Auth is API-key / static header only |
| File upload / multipart bodies | JSON body only |
| Streaming responses | Single request → single response only |
| Retry-with-backoff | No transient-failure retry; tool returns the error directly |
| Per-tool rate limiting | None |
| Full JSONPath in extraction | Dot-path + `$.` prefix only; no `[*]`, no filters |
| Inbound webhooks | Adapter handles outbound for free; inbound needs its own ticket (public endpoint, signature verification, event routing into active sessions) |
| Mid-call agent / tool hot reload on voice | Voice worker still loads the agent config once at room start; new tools added mid-call are not picked up until reconnect |

---

## See Also

- `Documentation/external-api-tools.md` in the main repo — same content lives in-tree for discoverability from the codebase
- [[Agent Routing Foundation]] — how the orchestrator decides which tool to dispatch
- [[Agent Task Schema]] — the JSON contract this tool variant extends
- [[Agent Configuration Management]] — how saved agent configs round-trip through the FE