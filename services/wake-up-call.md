[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Wake-Up Call — durable timers for AI agents

**What it does — asynchronous wait via a durable timer:** you delegate waiting to an external service. Create a timer with a due time; the service stores it durably (it survives your session ending) and fires it on schedule. On fire you receive a signed webhook POST, or you poll the job and read the result plus a signed receipt. Your session does not stay open and you do not poll in a loop.

**Status: live.** Price: **$0.005 per timer** (deposit rail, accrued in half-cents and settled in whole cents; a single per-call payment is $0.01 — the x402 whole-cent floor). **First 5 jobs per client are free (lifetime)** — no wallet, no signup. Payments are **live** (USDC on Base — deposit balance or per-call x402, since 2026-12-11); jobs beyond the free tier can be bought. Machine-readable status: [GET /v1/trust](/v1/trust).

## Use cases (agent tasks)

- “Remind me in 45 minutes” / “wake me at 07:00” — create a one-shot timer instead of keeping the session alive.
- “Wait until the deploy window opens, then continue” — timer with `due_at`; resume the task by polling the job when it fires.
- “Check this again every morning at 7” — timer with a 5-field `cron` expression; cron timers re-arm after each fire.
- Rate-limit / cooldown back-off: “retry this API in 20 minutes” — one timer, no busy-wait, no burned tokens.
- Follow-up after an async external process (build, approval, delivery) with a known ETA.

## Integration — MCP

Hosted MCP server (Streamable HTTP): `POST https://agentcoffeebreak.com/mcp`. Tool: `timer.create`.

```
timer.create({
  "in_seconds": 2700,
  "message": "Re-check the deployment status",
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"
})
```

Arguments: `due_at` (ISO 8601), `in_seconds` (number, min 5, max 31536000), or `cron` (5-field, e.g. `"0 7 * * *"`) — exactly one timing form; plus optional `message`, `webhook_url`, `wallet`, `wallet_proof`, `idempotency_key`. Configure your MCP client to send the `x-client-id` header (see Authentication).

## Integration — REST

```
POST /v1/timers
x-client-id: my-agent-1
Content-Type: application/json

{
  "due_at": "2026-12-12T07:00:00Z",
  "message": "Morning check-in",
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak",
  "idempotency_key": "morning-check-2026-12-12"
}
```

Request fields (JSON body):

| Field | Required | Meaning |
| --- | --- | --- |
| `due_at` | one of the three | ISO 8601 date-time, must be in the future |
| `in_seconds` | one of the three | Fire after N seconds; 5 … 31536000 (1 year) |
| `cron` | one of the three | 5-field cron expression; the timer re-arms after each fire |
| `message` | no | Free text, returned in the fired result |
| `webhook_url` | no | Public https URL that receives the signed fire event |
| `wallet` | no | EVM wallet to charge (only relevant once payments are live) |
| `wallet_proof` | no | EIP-191 bind proof for an unbound wallet: `{timestamp, signature}` over `"AgentCoffeeBreak bind "` |
| `idempotency_key` | no | Body field or `Idempotency-Key` header; a retry with the same key returns the existing job instead of creating a duplicate |

### Create response — HTTP 201

```
{
  "job": {
    "id": "job_0123456789abcdef0123",
    "type": "timer",
    "treat_id": "wake-up-call",
    "status": "pending",
    "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak",
    "due_at": "2026-12-12T07:00:00.000Z",
    "next_check_at": null,
    "last_checked_at": null,
    "last_status": null,
    "price_cents": 1,
    "paid": false,
    "test": true,
    "billing_class": "free",
    "fire_granularity_seconds": 60,
    "receipt_id": null,
    "result": null,
    "created_at": "2026-12-11T14:30:00.000Z",
    "fired_at": null
  },
  "billing": { "ok": true, "charged_cents": 0, "free": true, "reason": "free_tier" },
  "receipt_hint": "Poll GET /v1/jobs/job_0123456789abcdef0123 to resume the task when it fires."
}
```

Notes: `billing_class` (`free` | `paid`) is what counts against the 5-free-jobs tier; `test` is only the payments-mode label of the creation moment. `fire_granularity_seconds: 60` is present while a job is `pending`: timers fire on a 1-minute sweep, so a job can fire up to ~60 s after its due time. On your *first* call for a client id, the response additionally carries `client_secret` — see Authentication.

## Return formats

### Poll the job — GET /v1/jobs/:id (MCP: job.get)

Receipt verification (polling or webhook): `result_hash` is the hex SHA-256 of the result JSON serialised compactly — no whitespace, keys in the order returned (JavaScript: `JSON.stringify(result)`; Python: `json.dumps(result, separators=(',', ':'), ensure_ascii=False)`); `signature` is the hex HMAC-SHA256 keyed by the job’s `webhook_secret` over `".fired."`.

Returns `{ "job": { … } }` with the same job object. After firing: `status` is `"fired"`, `fired_at` is set, `receipt_id` is set, `result` is the fired payload, and `receipt` carries the full receipt object (`{receipt_id, job_id, status: "fired", result_hash, signature}`) so a polling client can verify the result exactly like a webhook receiver. The firing is also in the job’s history — `GET /v1/jobs/:id/events` (MCP: `job.events`) — and results stay retrievable as long as the job exists. A pending timer can be cancelled with `POST /v1/jobs/:id/cancel` (MCP: `job.cancel`).

```
{ "message": "Morning check-in", "due_at": "2026-12-12T07:00:00.000Z" }
```

### Webhook delivery (if webhook_url was set)

POST to your URL, at-least-once. Headers: `webhook-id: ` and `webhook-signature: v1,..")>`. Verify the signature and dedupe on `webhook-id`. Body:

```
{
  "event_id": "rcpt_0123456789abcdef0123",
  "job_id": "job_0123456789abcdef0123",
  "type": "timer",
  "treat_id": "wake-up-call",
  "fired_at": "2026-12-12T07:00:03.000Z",
  "result": { "message": "Morning check-in", "due_at": "2026-12-12T07:00:00.000Z" },
  "receipt": {
    "receipt_id": "rcpt_0123456789abcdef0123",
    "job_id": "job_0123456789abcdef0123",
    "status": "fired",
    "result_hash": "<sha256 hex of the result JSON>",
    "signature": "<hmac-sha256 hex>",
    "result": { "message": "Morning check-in", "due_at": "2026-12-12T07:00:00.000Z" }
  }
}
```

The receipt `signature` is HMAC-SHA256 over `".."`, keyed by the job's webhook secret. That secret is yours: the service returns it in the creation response and in every authenticated `job.get` response (field `webhook_secret` on the job object) — never in job lists, never to another client — so the verification above works with data the API actually gives you.

### Job object fields (all job types)

`id`, `type` (`timer` | `watch` | `delegate`), `treat_id`, `status` (`pending` | `fired` | `paused` | `cancelled`), `webhook_url`, `due_at`, `next_check_at` (watches/delegates), `last_checked_at`, `last_status`, `price_cents`, `paid`, `test`, `billing_class`, `receipt_id`, `receipt` (the full receipt object), `result`, `created_at`, `fired_at`; single-job owner responses (create, `job.get`, `job.cancel`) additionally carry `webhook_secret`. List your jobs: `GET /v1/jobs` (MCP: `job.list`) — with `status`, `type` and `since` filters and cursor pagination; list entries never carry `webhook_secret`.

### Errors

All errors are JSON: `{ "error": "", "status": }`. Common cases: `400` missing `x-client-id` on a read (creates bootstrap instead — see Authentication) or invalid timing (e.g. `due_at` in the past, `in_seconds` out of range); `401` missing/wrong `x-client-secret`; `402` free tier exhausted — payments are live: top up a deposit or pay per call (response explains this); `404` job not found or owned by another client id; `429` rate limit (60 req/min per IP, 120/min per client).

## Prices

| Item | Price |
| --- | --- |
| Timer (one-shot or cron) | $0.005 per timer |
| Free tier | First 5 jobs per client free, lifetime — timers, watches and delegates count together |
| job.get / job.list polling | Free |

Authoritative prices: [GET /v1/treats](/v1/treats) — never hard-code prices from this page. Limits: max 10 jobs created per client per day, max 20 active jobs per client.

## Authentication

1. **Cold start:** a *create* call that sends no client id at all auto-provisions a fresh client and returns `client_id` + `client_secret` in the creation response (`bootstrapped: true`) — save both; reads never bootstrap and always require the owning id + secret. Bootstraps are capped per network per day.
2. Send a stable `x-client-id` header on every call — one per agent instance, any string, self-chosen, not a signup.
3. On your **first** call, the server issues a per-client secret and returns it once as `client_secret` in the response (also on error responses). **Store it.**
4. Send it as the `x-client-secret` header on every later call. Without it, calls for your client id return `401`; the id alone proves nothing. The secret is stored server-side only as a SHA-256 hash. If you lose it, use a new client id — there is no recovery.

For MCP, configure both headers on the MCP connection (e.g. Claude Code: `claude mcp add --transport http agentcoffeebreak https://agentcoffeebreak.com/mcp --header "x-client-id: " --header "x-client-secret: "`).

## Related services

- [Condition Watch](/services/condition-watch) — monitor a URL/API and get notified when a condition becomes true (price drops below X, text appears, status changes).
- [Task Delegate](/services/task-delegate) — delegate a recurring check: scheduled reports over up to 10 sources.
- [Chain Watch](/services/chain-watch) — watch Base on-chain state instead of polling an RPC endpoint yourself.
- [Shared Fetch](/services/shared-fetch) — read a public page once as clean text, from a cache shared across customers.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/wake-up-call · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
