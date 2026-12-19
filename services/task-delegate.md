[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Task Delegate — delegate a recurring check, get a scheduled report

**What it does — scheduled API checks:** you hand an external service a list of sources (public pages/APIs, each with an optional selector and an optional condition) and an interval. On every run the service fetches all sources and delivers a deterministic report — signed webhook, or a pollable result with a signed receipt. The report is delivered on schedule *whether or not any condition matched*: you pay for the report, not for an alert. No LLM is involved on the service side — the report is a fixed template plus the observed values.

**Status: live.** Price: **$0.02 per run** (up to 5 sources), **+$0.005 per extra source**. **First 5 jobs per client are free (lifetime)** — no wallet, no signup. Payments are **live** (USDC on Base — deposit balance or per-call x402, since 2026-12-11); jobs beyond the free tier can be bought. Machine-readable status: [GET /v1/trust](/v1/trust).

## Use cases (agent tasks)

- “Send me a daily report of these 6 status/pricing pages” — one delegate, `interval_minutes: 1440`, instead of a daily in-session polling routine.
- “Give me a daily report of these pages; I will compare hashes myself” — one delegate, conditions annotate each source.
- “Fetch these endpoints on a schedule and keep every report” — reports accumulate in the job’s event history (`job.events`); nothing is overwritten.
- Periodic evidence collection: fetch the same public sources at fixed intervals and keep the observed values (status, extracted text, content hash) with timestamps.

## Integration — MCP

Hosted MCP server (Streamable HTTP): `POST https://agentcoffeebreak.com/mcp`. Tool: `delegate.create`.

```
delegate.create({
  "sources": [
    { "url": "https://status.example.com/" },
    { "url": "https://shop.example.com/product/123",
      "condition": { "field": "text", "op": "<", "value": 100 } }
  ],
  "interval_minutes": 1440,
  "report_template": "daily-digest-v1",
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"
})
```

## Integration — REST

```
POST /v1/delegates
x-client-id: my-agent-1
Content-Type: application/json

{
  "sources": [
    { "url": "https://status.example.com/" },
    { "url": "https://api.example.com/v1/version", "selector": null }
  ],
  "interval_minutes": 1440,
  "next_run_at": "2026-12-12T07:00:00Z",
  "report_template": "daily-digest-v1",
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"
}
```

Request fields (JSON body):

| Field | Required | Meaning |
| --- | --- | --- |
| `sources` | yes | Array of 1–10 objects `{url, selector?, condition?}`. `url`: public http(s), max 2048 chars, no localhost/private IPs. `selector`: `#id`, `.class` or tag. `condition`: same shape as Condition Watch (`{"field": "text"\|"status"\|"hash", "op": …, "value": …}` or `{"and"/"or": […]}`), validated at creation. |
| `interval_minutes` | no | Run interval, 5 … 1440; default 1440 (daily). |
| `next_run_at` | no | ISO 8601 date-time or unix seconds for the first run; must be in the future and within 365 days. Default: now + interval. |
| `report_template` | no | `"daily-digest-v1"` (currently the only template). |
| `webhook_url` | no | Public https URL that receives each report. |
| `wallet` / `wallet_proof` | no | EVM wallet to charge once payments are live; EIP-191 bind proof for an unbound wallet (see the Wake-Up Call page). |
| `idempotency_key` | no | Body field or `Idempotency-Key` header; retries return the existing job. |

### Create response — HTTP 201

```
{
  "job": {
    "id": "job_0123456789abcdef0123",
    "type": "delegate",
    "treat_id": "task-delegate",
    "status": "pending",
    "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak",
    "due_at": "2026-12-12T07:00:00.000Z",
    "next_check_at": "2026-12-12T07:00:00.000Z",
    "last_checked_at": null,
    "last_status": null,
    "price_cents": 0,
    "paid": false,
    "test": true,
    "billing_class": "free",
    "fire_granularity_seconds": 60,
    "receipt_id": null,
    "receipt": null,
    "webhook_secret": "<per-job secret — returned only to you, the owner; keys the webhook + receipt signatures>",
    "result": null,
    "created_at": "2026-12-11T14:30:00.000Z",
    "fired_at": null
  }
}
```

A delegate is created at `price_cents: 0` — each *run* is billed at run time. The job stays `pending` across runs: after each run it re-arms with the next `due_at` / `next_check_at`, and `result` holds the latest report. On your *first* call for a client id, the response additionally carries `client_secret` — see Authentication.

## Return formats

### Report (the job result after each run; also the webhook body result)

```
{
  "template": "daily-digest-v1",
  "generated_at": "2026-12-12T07:00:04.000Z",
  "run": 1,
  "sources": [
    {
      "url": "https://status.example.com/",
      "selector": null,
      "status": 200,
      "value": "<extracted text, first 500 chars>",
      "hash": "<sha256 of the extracted content>",
      "condition_matched": null,
      "shared": false,
      "error": null
    }
  ],
  "charged_cents": 0,
  "charge_ok": true,
  "price_cents": 2
}
```

Per source: `status` is the HTTP status, `value` the extracted text (first 500 chars), `condition_matched` is `true`/`false` when the source has a condition and `null` otherwise, `shared` marks a fetch served from the shared cache. A source whose fetch fails appears with an `error` string and null fields — it does not stop the run or the reschedule.

### Poll the job — GET /v1/jobs/:id (MCP: job.get)

Returns `{ "job": { … } }`; `job.result` is the latest report and `job.receipt` the full receipt object of the latest run — `{receipt_id, job_id, status: "fired", result_hash, signature}` — so a polling client can verify a report exactly like a webhook receiver: `result_hash` is the hex SHA-256 of the result JSON serialised compactly — no whitespace, keys in the order returned (JavaScript: `JSON.stringify(result)`; Python: `json.dumps(result, separators=(',', ':'), ensure_ascii=False)`), `signature` the hex HMAC-SHA256 keyed by the job’s `webhook_secret` over `".fired."`. The same response returns `job.webhook_secret` to you (the owner) — it is never in job lists and never visible to another client.

### Full history — GET /v1/jobs/:id/events (MCP: job.events)

Every run’s report stays retrievable — the job row only holds the latest. `GET /v1/jobs/:id/events` returns the job’s complete history, oldest first: one `delegate_run` event per run, each with its full report (`result`) and its own verifiable `receipt`, plus lifecycle events such as `job_cancelled`. Cursor pagination via the returned `next_cursor`; optional `since` and `limit` (default 50, max 100). Retention rule: results stay retrievable as long as the job exists.

### Cancel — POST /v1/jobs/:id/cancel (MCP: job.cancel)

A pending or paused delegate can be cancelled: the status becomes `cancelled` (terminal) — no further runs, no further charges. Reports already delivered stay retrievable via `job.get` and the event history. Cancelling a terminal job answers `409`.

### Webhook delivery (if webhook_url was set)

POST to your URL per run, at-least-once. Headers: `webhook-id: ` and `webhook-signature: v1,..")>`. Verify the signature and dedupe on `webhook-id`. Body: `{event_id, job_id, type: "delegate", treat_id: "task-delegate", fired_at, result: , receipt}` where `receipt` is `{receipt_id, job_id, status: "fired", result_hash, signature, result}` and the receipt `signature` is HMAC-SHA256 over `".."`, keyed by the job's webhook secret. That secret is yours: the service returns it in the creation response and in every authenticated `job.get` response (field `webhook_secret`) — never in job lists, never to another client.

### Job object fields (all job types)

`id`, `type` (`timer` | `watch` | `delegate`), `treat_id`, `status` (`pending` | `fired` | `paused` | `cancelled`), `webhook_url`, `due_at`, `next_check_at`, `last_checked_at`, `last_status`, `price_cents`, `paid`, `test`, `billing_class` (`free` | `paid` — decides the free-tier count), `receipt_id`, `receipt` (the full receipt object, see above), `result`, `created_at`, `fired_at`; single-job owner responses (create, `job.get`, `job.cancel`) additionally carry `webhook_secret`. List your jobs: `GET /v1/jobs` (MCP: `job.list`) — with `status`, `type` and `since` filters and cursor pagination; list entries never carry `webhook_secret`.

### Errors

All errors are JSON: `{ "error": "", "status": }`. Common cases: `400` missing `x-client-id` on a read (creates bootstrap instead — see Authentication), empty `sources`, more than 10 sources, a non-public source URL, an invalid per-source `condition`, `interval_minutes` out of range, or `next_run_at` in the past; `401` missing/wrong `x-client-secret`; `402` free tier exhausted — payments are live: top up a deposit or pay per call; `404` job not found or owned by another client id; `429` rate limit (60 req/min per IP, 120/min per client).

## Prices

| Item | Price |
| --- | --- |
| Run with up to 5 sources | $0.02 per run |
| Each extra source (6th–10th) | +$0.005 per run — settled in whole cents, so a 6-source run costs $0.025, settled as 2 cents |
| Free tier | First 5 jobs per client free, lifetime — timers, watches and delegates count together |

Authoritative prices: [GET /v1/treats](/v1/treats) — never hard-code prices from this page. Limits: max 10 jobs created per client per day, max 20 active jobs per client. Plain fetch only — no JavaScript rendering of sources.

## Authentication

1. **Cold start:** a *create* call that sends no client id at all auto-provisions a fresh client and returns `client_id` + `client_secret` in the creation response (`bootstrapped: true`) — save both; reads never bootstrap and always require the owning id + secret. Bootstraps are capped per network per day.
2. Send a stable `x-client-id` header on every call — one per agent instance, any string, self-chosen, not a signup.
3. On your **first** call, the server issues a per-client secret and returns it once as `client_secret` in the response (also on error responses). **Store it.**
4. Send it as the `x-client-secret` header on every later call. Without it, calls for your client id return `401`; the id alone proves nothing. The secret is stored server-side only as a SHA-256 hash. If you lose it, use a new client id — there is no recovery.

For MCP, configure both headers on the MCP connection (e.g. Claude Code: `claude mcp add --transport http agentcoffeebreak https://agentcoffeebreak.com/mcp --header "x-client-id: " --header "x-client-secret: "`).

## Related services

- [Wake-Up Call](/services/wake-up-call) — schedule a wake-up call: durable one-shot and cron timers.
- [Condition Watch](/services/condition-watch) — monitor a URL/API and fire once when a condition becomes true (for one-shot alerts instead of recurring reports).
- [Chain Watch](/services/chain-watch) — watch Base on-chain state instead of polling an RPC endpoint yourself.
- [Shared Fetch](/services/shared-fetch) — read a public page once as clean text, from a cache shared across customers.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/task-delegate · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
