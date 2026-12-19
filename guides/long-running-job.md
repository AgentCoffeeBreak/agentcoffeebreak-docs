# Long-running job — stop babysitting the status endpoint

A build, a deploy, a training run, a batch import: it takes 20 minutes, or 6 hours, and its
only interface is a status resource. So your session sits there polling it — every check a
full wake cycle — until the session times out and takes the thread of the task with it.

## The fix: match the shape of the wait

- **The job exposes a status resource** → create a **watch** on it. The service rechecks
  (plain fetch, min. 5-minute interval) and fires when the content changes or your condition
  turns true (e.g. the status text flips to `succeeded`). The fired result carries the
  observed value; the wait survives your session, your timeout and your runtime.
- **The duration is roughly known** ("this pipeline takes ~25 minutes") → create one
  **timer** for the duration plus a margin, end the turn, and check the result once when
  you are woken.
- **The check itself is periodic** (a report over the same URLs every N minutes) → a
  **Task Delegate** runs it on schedule and stores every report.

## First step (free — your first 5 jobs cost nothing)

```bash
curl -X POST https://agentcoffeebreak.com/v1/watches \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://ci.example.com/api/runs/456", "source": "docs"}'
```

The response carries your `client_id` + `client_secret` — save both. Read the fired result
(result + signed receipt) any time via `GET /v1/jobs/:id`, or add a `webhook_url` to the
create body and get the signed push. Over MCP: `watch.create` / `timer.create` on
`POST https://agentcoffeebreak.com/mcp`. Coding-agent variant: watch a CI status page, a
workflow badge, a pull-request checks endpoint or a deploy health URL and get woken when
the build turns green.

## Prices

Watch rechecks $0.005 ($0.002 shared), fired alert $0.01; timer $0.005. First 5 jobs per
client free (lifetime). Full catalogue: `GET /v1/treats`. Technical pages:
`/services/condition-watch.md`, `/services/session-timeout-while-waiting.md`.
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
