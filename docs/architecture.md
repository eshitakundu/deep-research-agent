# Architecture Deep Dive

## Problem Statement

Research is a parallel activity. When a human researcher tackles a complex topic, they simultaneously browse the web, check documents, and reason about patterns — they don't do these serially.

Most LLM-based research tools work serially:
1. Send query to LLM
2. LLM calls search tool
3. LLM reads results
4. LLM calls search tool again
5. LLM writes answer

This creates two problems:
- **Latency:** Each tool call adds round-trip time sequentially
- **Context pollution:** All search results, reasoning steps, and intermediate outputs accumulate in one context window, degrading output quality

## The Parallel Sub-Agent Solution

This workflow uses a **fan-out** pattern:

```
          ┌─── Web Research Agent ──┐
          │    (Tavily + OR/free)   │
Input ────┼─── Document Analyst ───┼──→ Outputs
          │    (Tavily + fetch_url) │
          └─── Trend Analyst ───────┘
               (NVIDIA NIM)
```

Each sub-agent runs concurrently in Heym's parallel execution engine. Total latency:

```
max(web_time, doc_time, analyst_time)
```

instead of:

```
web_time + doc_time + analyst_time
```

For typical queries this is 2–3× faster.

## Context Isolation

Each sub-agent receives only what it needs:
- Web Research: research topic + skill instructions
- Document Analyst: research topic + skill instructions
- Trend Analyst: research topic + skill instructions

None of them see each other's outputs. This keeps each model's context small and focused.

## Orchestrator Mode

Heym's orchestrator mode allows one agent to fan out to named sub-agents. The orchestrator:
1. Receives user input
2. Produces a structured task decomposition
3. Dispatches all sub-agents simultaneously
4. Sub-agents execute and return results

The orchestrator runs a single LLM pass before sub-agents execute. It does not run a second synthesis pass after — sub-agent outputs are the final deliverables. This is a platform constraint of Heym's current orchestrator implementation.

## Skill Composition

Skills package agent instructions as portable `.md` files, separate from workflow configuration:

```
synthesis-skill.md          ← Orchestrator
├── Task decomposition format

web-research-skill.md       ← Web Research
├── Query decomposition
├── Source evaluation rubric
└── Structured JSON output spec

rag-analyst-skill.md        ← Document Analyst
├── Fetch strategy
├── Insight extraction
└── Confidence scoring
```

Separating skills from the canvas means they can be versioned, tested independently, and reused across workflows.

## Multi-Provider Model Routing

| Agent | Provider | Model | Reason |
|-------|----------|-------|--------|
| Orchestrator | OpenRouter | free tier | Decomposition only — no tool use |
| Web Research | OpenRouter | free tier | Tool calling + structured output |
| Document Analyst | OpenRouter | free tier | Tool calling + structured output |
| Trend Analyst | NVIDIA NIM | mistral-nemotron | Agentic reasoning model |

`mistralai/mistral-nemotron` is fine-tuned for agentic workflows. It handles structured analytical output consistently without tool calling, which is exactly what the trend analyst role requires.

## Python Tool Execution

Heym runs Python tools as sandboxed subprocesses via `python_tool_executor.py`. The sandbox uses a module allowlist — network modules (`requests`, `urllib`, `http`) are blocked by default.

To enable HTTP calls in Python tools:

```bash
# Remove network modules from blacklist
sed -i '/"requests",/d' /app/backend/app/services/python_tool_executor.py
sed -i '/"urllib",/d' /app/backend/app/services/python_tool_executor.py
sed -i '/"http",/d'   /app/backend/app/services/python_tool_executor.py
pip install requests
```

An alternative approach is MCP (Heym supports SSE-based MCP servers). MCP was tested during development using `supergateway` to proxy `tavily-mcp` as an SSE endpoint. However, free-tier models showed inconsistent tool-calling behavior with MCP — some produced tool calls as plain text rather than executing them. Python tools with direct HTTP calls proved more reliable.

## Error Handling

```
[Sub-agent] ──→ success ──→ result collected
           └──→ error   ──→ retry (up to 3x with backoff)
                              │
                              └──→ graceful fallback output
```

Heym handles retries automatically when `retryEnabled: true`. On a 429 rate limit, it backs off and retries. Sub-agents that fail after retries return a partial result rather than stopping the workflow.

## Expression DSL

Heym's Expression DSL references upstream node outputs:

```js
$userInput.body.text        // Input node field
$input.text                 // Immediate upstream output
$nodeName.field             // Any upstream node by label
```

Sub-agents use `$input.text` to receive the orchestrator's decomposition output.

## Observability

Heym logs a full trace for every agent call:
- Input prompt (with expressions resolved)
- Model response
- Tool calls made and results returned
- Per-call latency
- Skill file used

Parallel execution is visible in the traces: all three sub-agents share the same `started_at_ms` timestamp, confirming simultaneous dispatch.