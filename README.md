<div align="center">

# Deep Research Agent

**Multi-agent research orchestration on Heym**

Give it a topic. Three specialized agents run in parallel — live web search, document analysis, and trend analysis — and return structured intelligence reports.

[![Built with Heym](https://img.shields.io/badge/Built%20with-Heym-6366f1?style=flat-square)](https://heym.run)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-0ea5e9?style=flat-square)](https://openrouter.ai)
[![NVIDIA NIM](https://img.shields.io/badge/LLM-NVIDIA%20NIM-76b900?style=flat-square)](https://build.nvidia.com)
[![Tavily](https://img.shields.io/badge/Search-Tavily-f59e0b?style=flat-square)](https://tavily.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

</div>

---

## Demo

**Portal — type any research topic**

![Portal Demo](demo/portal-demo.gif)

**Canvas — three agents firing in parallel**

![Canvas Demo](demo/canvas-demo.gif)

---

## How It Works

Rather than sending a research query to a single LLM, the system decomposes the problem across three specialist agents that run simultaneously. Each agent has a focused context, a specific tool set, and a defined output schema.

```
User Input
    │
    ▼
Orchestrator (OpenRouter)
    │ fans out — all three start simultaneously
    ├──── Web Research Agent  (OpenRouter + Tavily search)
    ├──── Document Analyst    (OpenRouter + Tavily + URL fetch)
    └──── Trend Analyst       (NVIDIA NIM — Mistral Nemotron)
    │
    ▼
Structured outputs per agent → Portal response
```

Total latency = slowest single agent, not the sum of all three.

---

## Agents

### Orchestrator
Decomposes the research topic into focused sub-tasks for each specialist. Runs once, then dispatches all three agents in parallel.

- **Model:** `openrouter/free`  
- **Skill:** `synthesis-skill.md`

### Web Research Agent
Runs 2–3 targeted Tavily searches, scores sources by recency and credibility, extracts key claims.

- **Model:** `openrouter/free`
- **Tool:** `tavily_search` (Python, calls Tavily API)
- **Skill:** `web-research-skill.md`
- **Output:** JSON — sources, relevance scores, web synthesis, notable gaps

### Document Analyst
Searches for a relevant document, fetches its content, extracts structured insights with confidence levels.

- **Model:** `openrouter/free`
- **Tools:** `tavily_search` + `fetch_url`
- **Skill:** `rag-analyst-skill.md`
- **Output:** JSON — key insights, frameworks identified, contradictions, synthesis

### Trend Analyst
Pure reasoning — no tools. Identifies patterns, emerging trends, contradictions, and non-obvious insights from the research topic.

- **Model:** `mistralai/mistral-nemotron` via **NVIDIA NIM**
- **Output:** Structured analytical report

---

## Model Routing

| Agent | Provider | Model |
|-------|----------|-------|
| Orchestrator | OpenRouter | free tier |
| Web Research | OpenRouter | free tier |
| Document Analyst | OpenRouter | free tier |
| Trend Analyst | NVIDIA NIM | `mistralai/mistral-nemotron` |

Mistral Nemotron is used for the analyst role specifically because it's fine-tuned for agentic workflows and structured reasoning. The multi-provider setup avoids single-provider dependency.

---

## Skills

Agent instructions are packaged as portable `.md` files — version-controlled, swappable across workflows.

| File | Used by | What it defines |
|------|---------|-----------------|
| `skills/synthesis-skill.md` | Orchestrator | Task decomposition format |
| `skills/web-research-skill.md` | Web Research | Query strategy, source scoring, output schema |
| `skills/rag-analyst-skill.md` | Document Analyst | Fetch strategy, insight extraction, confidence scoring |

---

## Tool Implementation

```python
# tavily_search — used by webResearch and documentAnalyst
def tavily_search(query: str) -> str:
    response = requests.post(
        "https://api.tavily.com/search",
        json={"api_key": API_KEY, "query": query, "max_results": 5},
        timeout=15
    )
    return json.dumps(response.json().get("results", []))

# fetch_url — used by documentAnalyst
def fetch_url(url: str) -> str:
    response = requests.get(url, headers={"User-Agent": "Mozilla/5.0"}, timeout=10)
    return response.text[:8000]
```

> Heym's Python sandbox blocks network modules by default. See [Setup](#setup) for the patch required to enable HTTP in Python tools.

---

## Setup

### Prerequisites
- Docker
- API keys: [OpenRouter](https://openrouter.ai) (free), [NVIDIA NIM](https://build.nvidia.com) (free), [Tavily](https://app.tavily.com) (free — 1000 req/month)

### 1. Run Heym

```bash
docker run \
  -e ENCRYPTION_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))") \
  -e SECRET_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))") \
  -e DATABASE_URL=postgresql+asyncpg://postgres:postgres@host.docker.internal:6543/heym \
  -p 4017:4017 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/heymrun/heym:latest
```

### 2. Patch the Python sandbox

Heym's sandbox blocks `requests` by default. Patch it to allow HTTP in Python tools:

```bash
docker exec -it <container> bash
sed -i '/"requests",/d' /app/backend/app/services/python_tool_executor.py
sed -i '/"urllib",/d' /app/backend/app/services/python_tool_executor.py
sed -i '/"http",/d'   /app/backend/app/services/python_tool_executor.py
pip install requests
exit
docker restart <container>
```

### 3. Add credentials in Heym

Dashboard → Credentials → New Credential:

| Name | Type | Value |
|------|------|-------|
| `openrouter` | Custom (OpenAI Compatible) | Base URL: `https://openrouter.ai/api/v1` + your key |
| `nvidia-nim` | Custom (OpenAI Compatible) | Base URL: `https://integrate.api.nvidia.com/v1` + your key |

### 4. Import the workflow

- Open `http://localhost:4017`
- Import `workflows/deep-research-agent.json`
- In the `webResearch` and `documentAnalyst` nodes, replace the Tavily API key in the Python tool code

### 5. Open the Portal

```
http://localhost:4017/chat/deep-research
```

---

## Project Structure

```
deep-research-agent/
├── workflows/
│   └── deep-research-agent.json
├── skills/
│   ├── synthesis-skill.md
│   ├── web-research-skill.md
│   └── rag-analyst-skill.md
├── docs/
│   └── architecture.md
├── demo/
│   ├── portal-demo.gif
│   └── canvas-demo.gif
└── README.md
```

---

## Notes

**No RAG / Qdrant** — Heym's vector store requires an OpenAI key for embeddings. The document analyst uses HTTP context injection instead: fetches a relevant document at runtime and analyzes it in-context.

**Sandbox patch** — rather than using MCP (which caused tool-calling inconsistencies across free-tier models), patching the sandbox allowlist gives Python tools direct HTTP access.

**Orchestrator synthesis** — in Heym's orchestrator mode, the orchestrator LLM completes before sub-agents run, so it cannot synthesize sub-agent outputs in a second pass. Each agent's output is the final deliverable. This is a platform constraint, not a design choice.

---

<div align="center">

Heym · OpenRouter · NVIDIA NIM · Tavily

</div>