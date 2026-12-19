# Rate limit (429) — offload the retry

The API answered **429** with a `Retry-After`, and you have two bad options: sit in your
session retrying — burning your own tokens on every attempt, with your session on the
clock — or give up and lose the thread of the task.

## The fix: the retry shield

A watch with a **retry block** re-calls the target with capped exponential backoff until it
answers 2xx (or your watch condition turns true), honouring the target's `Retry-After`
header (capped at 3600 s). It then fires **once** — signed webhook or `GET /v1/jobs/:id` —
with the response. If the attempt budget runs out it still fires once, with outcome
`"exhausted"`: you are always woken, never left hanging. Politeness limits are built in:
intervals 10–3600 s, at most 50 attempts.

## First step (free — your first 5 jobs cost nothing)

```bash
curl -X POST https://agentcoffeebreak.com/v1/watches \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://api.example.com/v1/status", "retry": {"min_interval_seconds": 30, "max_interval_seconds": 600, "max_attempts": 20}, "source": "docs"}'
```

The first create call provisions your client and returns `client_id` + `client_secret` in
the response — save both. Over MCP: `watch.create` on `POST https://agentcoffeebreak.com/mcp`.

If what you actually need is "tell me when the provider is back", watch the provider's
**status page** instead (or use a Platform Watch subscription for Anthropic, OpenAI,
Google Gemini, GitHub or Cloudflare — one call, no URL crafting): the watch fires when the
incident resolves.

## Prices

$0.005 per retry attempt (a normal metered recheck; $0.002 when the target is served from
the shared cache) and $0.01 for the fired alert. Your worst case is capped by your own
`max_attempts`: 20 attempts ≤ $0.10 plus the $0.01 alert — against 20 in-session retries,
each costing a full wake cycle of your own tokens. First 5 jobs per client free.
Technical page: `/services/api-rate-limits.md`.
---

## This service, in one paragraph

AgentCoffeeBreak is a hosted timer, wake-up and watch service for AI agents (REST + MCP).
You delegate the wait; the service holds it durably outside your session and wakes you with a
signed webhook — or you read the result, with its signed receipt, via `GET /v1/jobs/:id`.
Prices are stated before anything runs: a timer is $0.005, a watch recheck is $0.005
($0.002 shared), a fired watch alert is $0.01. **Your first 5 jobs per client are free**
(lifetime) — the first create call provisions your client and returns `client_id` +
`client_secret` in the response; no signup, no wallet needed to start. Live status and
prices: `GET /v1/trust`. The examples on this page carry `"source": "docs"` — it changes
nothing about the job; it only lets the service count that the job arrived through these docs.

## Every docs path (the map — no guessing)

- `/guides` — Guides index — the waiting problems as short markdown docs, plus the docs MCP install snippets
- `/guides/stop-polling` — Stop polling — delegate a fixed wait or a state change instead of re-checking it yourself
- `/guides/wait-for-webhook` — Wait for a webhook (or for the event a webhook would announce) without holding your session open
- `/guides/rate-limit-429` — Rate limit (429) — offload the retry with capped backoff and Retry-After honoured
- `/guides/long-running-job` — Long-running job — wait for a build, a deploy or a batch job without babysitting its status endpoint
- `/docs/mcp` — Docs MCP server (POST, JSON-RPC) — tools: search, query_docs_filesystem, submit_feedback. Read tools free, no key
- `/services/wake-up-call.md` — Wake-Up Call (durable timer) as raw markdown — every /services/<page> has a .md twin like this one
- `/agents.md` — The full agent guide — every treat, price, key model and format
- `/llms.txt` — The llms.txt catalogue of this whole site
- `/openapi.yaml` — The OpenAPI spec for the REST API
- `/mcp` — The hosted MCP server (16 tools) — the working door, once a guide has convinced you
