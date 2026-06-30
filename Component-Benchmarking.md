**Issue:** [#68 Component Benchmarking](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/68)  
**Branch:** `Feature-Component-Benchmarking-68`  
**PR:** [#184](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/pull/184)  
**Status:** Harness complete — GPC standardized run + results table pending

---

## Overview

Component benchmarking compares **STT / LLM / TTS** pipeline configurations on:

- **Latency** — per-stage and end-to-end (`llm_call`, `tool_call`, `total`) via real `/v1/conversations/process` API calls
- **Tool-call reliability** — correct tool selected; for `data_extraction`, whether extracted values appear in the reply

Unlike the general LLM harness ([#86](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/86), `run_benchmark.py`), this matrix drives full agent conversations with tools attached.

**Current scope:** **text path only** (voice path removed from standard config).

> Voice E2E (mic → agent audio) is **out of scope** for this release. The text path measures LLM + tool latency via the conversation API. STT/TTS providers remain in the config matrix for pipeline comparison consistency; per-stage STT/TTS timing on the text path is not measured.

---

## User story

> As a developer, I want to run latency-focused benchmark tests across different STT, LLM and TTS pipeline configurations, so that I can identify which configuration provides the fastest end-to-end response time while still supporting reliable tool calls.

---

## Implementation status

| Area | Status |
|------|--------|
| Benchmark harness (`run_component_benchmark.py`) | Done |
| 4 prompt categories (short/long, ± tools) | Done |
| 2 pipeline configs in YAML | Done |
| Per-stage `latency_ms` on API | Done |
| Tool reliability layer (`reliability.py`) | Done |
| Aggregation + `index.csv` (`aggregate.py`) | Done |
| Default config recommendation (`recommendation.py`) | Done |
| GPC run script (`run-gpc-benchmark.sh`) | Done |
| **GPC standardized run (5 reps)** | **Pending** |
| **GPC results table below** | **Pending** |
| Merge to `main` + PO sign-off | Pending |

---

## Prompt categories

Defined in `benchmarks/prompts/component_prompts.json`:

| Category | Turns | Tool expected | Example |
|----------|-------|---------------|---------|
| `short_no_tool` | 1 | none | Business hours, services inquiry |
| `short_with_tool` | 1 | `agent_transfer`, `end_call` | Transfer to tech support; end call |
| `long_no_tool` | 3 | none | Multi-turn tech troubleshooting |
| `long_with_tool` | 5 | `data_extraction` (final turn only) | Appointment booking (name, email, phone, date) |

Each prompt uses a real agent template in `benchmarks/runner/prompts.py` with the appropriate tools configured.

---

## Pipeline configurations

At least **two** provider combinations are compared (`benchmarks/configs/component-benchmark.yaml`):

| Label | STT | LLM | TTS |
|-------|-----|-----|-----|
| `cloud-openai-deepgram-elevenlabs` | Deepgram nova-3 | OpenAI gpt-4o-mini | ElevenLabs multilingual_v2 |
| `oss-ollama-deepgram-deepgram` | Deepgram nova-2 | Ollama gemma4:26b (GCE VM) | Deepgram aura-2-andromeda |

**Note:** OSS config uses self-hosted Ollama (`OLLAMA_BASE_URL` on the backend, e.g. `http://35.231.129.211:11434/`). OpenRouter is not required for the standard matrix.

---

## How to run

### Prerequisites

- Backend running at `BENCHMARK_API_URL` (default `http://localhost:8000`)
- `BENCHMARK_API_TOKEN` only if auth is enabled (optional in local dev)
- Backend `.env`: `OPENAI_API_KEY`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL` for the two configs

### Dry run (no backend, ~5 seconds)

```bash
cd benchmarks
pip install -r requirements.txt
export PYTHONPATH=runner

python runner/run_component_benchmark.py \
  --config configs/component-benchmark.yaml \
  --dry-run
```

### Live run (text path)

```bash
export BENCHMARK_API_URL=http://localhost:8000
export PYTHONPATH=runner

python runner/run_component_benchmark.py \
  --config configs/component-benchmark.yaml
```

### Local smoke (1 repetition)

```bash
export BENCHMARK_API_URL=http://localhost:8000
export PYTHONPATH=runner

python runner/run_component_benchmark.py \
  --config configs/component-benchmark-smoke.yaml
```

### GPC standardized run

```bash
export BENCHMARK_API_URL=http://localhost:8000
export BENCHMARK_API_TOKEN=<jwt-if-needed>

./benchmarks/scripts/run-gpc-benchmark.sh
```

**Recommended:** 5 repetitions per config (set in `component-benchmark.yaml`).

### Aggregate results

```bash
export PYTHONPATH=runner

python runner/aggregate.py \
  --results-dir benchmarks/results/gpc-YYYYMMDD \
  --report \
  --write-report benchmarks/results/gpc-YYYYMMDD/component-benchmark-report.txt
```

---

## Output format

### JSONL (`benchmarks/results/component/<timestamp>_component_benchmark.jsonl`)

Each row includes:

- `config` / `config_label` — STT, LLM, TTS providers and models
- `prompt` — category, id, text, `expects_tool`, `expected_tool_type`, `expected_status`
- `path` — `"text"`
- `latency_ms` — `llm_call`, `tool_call`, `total`, `cumulative_total` (multi-turn)
- `tool_reliability` — invocation, correct tool, result incorporated
- `turn_index` / `turn_count`
- `status` / `error`

### Index (`benchmarks/results/index.csv`)

One row per `(run_id, config_label, path)` with latency stats and success rate.

---

## Tool reliability

Authoritative evaluation in `benchmarks/runner/reliability.py`:

| Check | Rule |
|-------|------|
| No-tool prompts | No tool must fire |
| With-tool prompts | Correct `invoked_tool_type` must match `expected_tool_type` |
| `data_extraction` | Extracted slot values must appear in reply text (fails reliability if not) |
| `agent_transfer` / `end_call` | Result incorporation N/A (immediate hand-off) |

Multi-turn prompts only expect a tool on the **final turn** (`tool_on_final_turn_only`).

---

## Default configuration recommendation

Computed automatically by `aggregate.py` / `recommendation.py`:

1. **Primary:** lowest average `latency_ms.total` across all categories  
2. **Secondary:** highest tool reliability when latencies are within **10%**

---

## Benchmark results

### GPC standardized run (final — pending)

> **Fill this section after the standardized GPC run.**  
> Copy numbers from `component-benchmark-report.txt` → **Default Configuration Recommendation** section.

**Environment:** GPC _(date: ______)_  
**Repetitions:** 5  
**Path:** text

| Config | Avg total latency (ms) | Tool reliability rate | Notes |
|--------|------------------------|----------------------|-------|
| `cloud-openai-deepgram-elevenlabs` | — | — | |
| `oss-ollama-deepgram-deepgram` | — | — | |

**Recommended default:** _TBD after GPC run_

**Reason:** _TBD (from `aggregate.py --report`)_

#### Per-stage averages (text path, GPC)

| Config | llm_call (ms) | tool_call (ms) | total (ms) |
|--------|---------------|----------------|------------|
| `cloud-openai-deepgram-elevenlabs` | — | — | — |
| `oss-ollama-deepgram-deepgram` | — | — | — |

#### Reliability by category (GPC)

| Category | cloud-openai | oss-ollama |
|----------|--------------|------------|
| `short_no_tool` | — | — |
| `short_with_tool` | — | — |
| `long_no_tool` | — | — |
| `long_with_tool` | — | — |

---

### Local smoke run (draft — NOT GPC)

**Date:** 2026-06-30  
**Environment:** Local Docker (`localhost:8000`)  
**Repetitions:** 1 (`component-benchmark-smoke.yaml`)  
**Path:** text  
**Results file:** `benchmarks/results/local-20260630T204656/`

> **Not used for final recommendation.** OpenAI was rate-limited (HTTP 429); Ollama hit 10s LLM timeouts on several multi-turn turns. Success rate was low (6/24 rows). Re-run on GPC with stable API access.

| Config | Avg total latency (ms) | Tool reliability | Success rate (rows) |
|--------|------------------------|------------------|---------------------|
| `cloud-openai-deepgram-elevenlabs` | N/A (429 errors) | 83.3% | 1/12 |
| `oss-ollama-deepgram-deepgram` | 22,100.4 | 91.7% | 5/12 |

**Per-stage (Ollama only, successful rows):** llm_call ~5,404 ms · tool_call ~2.3 ms · total ~22,100 ms

**Draft recommendation (invalid — do not use):** `oss-ollama-deepgram-deepgram` was auto-selected only because cloud config had no usable latency data.

**Final recommendation:** _Pending standardized GPC run (5 reps) with stable API access._

---

## Repo map

| Path | Purpose |
|------|---------|
| `benchmarks/runner/run_component_benchmark.py` | CLI entry point |
| `benchmarks/runner/component_runner.py` | Multi-turn API driver |
| `benchmarks/runner/turn_expectations.py` | Per-turn tool/status expectations |
| `benchmarks/runner/reliability.py` | Authoritative reliability verdicts |
| `benchmarks/runner/aggregate.py` | JSONL → `index.csv` + report |
| `benchmarks/runner/recommendation.py` | Default config picker |
| `benchmarks/configs/component-benchmark.yaml` | Standard 5-rep matrix |
| `benchmarks/configs/component-benchmark-smoke.yaml` | 1-rep local smoke |
| `benchmarks/scripts/run-gpc-benchmark.sh` | GPC one-shot script |
| `Documentation/component-benchmarking.md` | In-repo technical doc |

---

## Related

- [#68 Component Benchmarking](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/68) — this feature
- [#86 Benchmarking Environment](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/86) — general LLM harness (`run_benchmark.py`)
- [Self-hosted Ollama inference](Self-Hosted-Inference) — OSS LLM VM setup (see also `Documentation/self-hosted-inference.md` in repo)

---

## Changelog

| Date | Change |
|------|--------|
| 2026-06-30 | Wiki page created; text-only matrix; OSS config switched to Ollama; per-turn reliability fixes |
| 2026-06-30 | Local smoke run (draft results); GPC access requested from infra team |
| _GPC run date_ | GPC results table filled after standardized benchmark |
