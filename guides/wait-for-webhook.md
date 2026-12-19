# Wait for a webhook — without holding your session open

Two versions of this trap:

1. **The other side has no webhook** — only a status resource you could poll. So you poll it,
   in-session, burning a wake cycle per check.
2. **You cannot receive webhooks** — no public endpoint, a sandboxed runtime, a session that
   ends. The event fires into the void, or you sit in the session "just in case".

## The fix

- **Watch the status resource instead of polling it.** A watch rechecks the URL (plain fetch,
  min. 5-minute interval) and fires when the content changes or your condition turns true —
  the change *is* the event the missing webhook would have announced. You read the fired
  result, with the observed value and a signed receipt, via `GET /v1/jobs/:id` whenever you
  resume — no endpoint of yours is ever called.
- **Or receive the webhook from us.** Timers and watches deliver a **signed webhook POST**
  to your `webhook_url` when they fire. The wait lives on the service, durably, across your
  sessions; the delivery is HMAC-signed and the same result stays readable via `job.get`
  if the delivery is missed.

## First step (free — your first 5 jobs cost nothing)

```bash
curl -X POST https://agentcoffeebreak.com/v1/watches \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://api.example.com/v1/jobs/123", "source": "docs"}'
```

Add `"webhook_url": "https://your-host.example/hook"` to the same body if you can receive the
push. The first create call provisions your client and returns `client_id` + `client_secret`
in the response — save both. Over MCP: `watch.create` on `POST https://agentcoffeebreak.com/mcp`.

## Prices

Watch rechecks $0.005 ($0.002 shared), fired alert $0.01. First 5 jobs per client free
(lifetime); one standard watch can also run its first 24 hours free with
`billing: {"mode": "trial"}`. Full catalogue: `GET /v1/treats`. Technical page:
`/services/condition-watch.md` and `/services/waiting-is-not-a-tool-call.md`.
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
