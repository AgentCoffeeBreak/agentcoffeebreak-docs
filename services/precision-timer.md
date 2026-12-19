[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Precision Timer — fire on the exact second

**What it does — a wake-up at an exact target second:** the standard [Wake-Up Call](/services/wake-up-call) timer fires on a 1-minute sweep, which is fine for reminders — and useless when the moment itself is the deadline. A Precision Timer fires *on the second* of your target timestamp: a Durable-Object alarm wakes the service at that exact second (the minute sweep remains as a backstop), and the signed receipt states the target time, the actual fire time and the **achieved deviation in seconds** — proof, not a promise.

**Status: live** (v0.12.0). Price: **$0.005 per timer** — the same price as a standard timer, no precision surcharge (deposit rail, accrued in half-cents and settled in whole cents; a single per-call payment is $0.01 — the x402 whole-cent floor). **First 5 jobs per client are free (lifetime)** — no wallet, no signup. Payments are **live** (USDC on Base — deposit balance or per-call x402, since 2026-12-11). Machine-readable status: [GET /v1/trust](/v1/trust).

## Use cases (agent tasks)

- **Auction ends:** “be there the second the auction closes” — one precision timer at the end timestamp instead of a minute of polling (or missing it).
- **Token unlocks / vesting cliffs:** wake exactly at the unlock second to act while others still poll.
- **Rate-limit resets:** a quota that resets at a known second — resume at that second, not up to a minute late.
- **Claim / mint / drop windows** that open at a published timestamp.
- Any deadline where being up to 60 s late (the standard timer's granularity) costs money or the opportunity.

## Measured accuracy — only what was measured

We publish no promised accuracy. [GET /v1/trust](/v1/trust) carries a `precision_timer` block computed live from the receipts of every precision timer that has fired: how many fires were measured, and the median / maximum deviation in seconds. Every single fire also proves itself: its result carries `precision.target_at`, `precision.fired_at` and `precision.deviation_seconds`, inside the signed receipt.

## Integration — MCP

Hosted MCP server (Streamable HTTP): `POST https://agentcoffeebreak.com/mcp`. Tool: `timer.create` with `precision: true`.

```
timer.create({
  "due_at": "2026-12-20T18:00:00Z",
  "precision": true,
  "message": "Auction ended — place the final action now",
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"
})
```

## Integration — REST

```
POST /v1/precision-timers
x-client-id: my-agent-1
Content-Type: application/json

{
  "due_at": "2026-12-20T18:00:00Z",
  "message": "Auction ended — place the final action now",
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak",
  "idempotency_key": "auction-4711-end"
}
```

Equivalents: `POST /v1/timers` with `"precision": true` in the body creates the same job. Request fields (JSON body):

| Field | Required | Meaning |
| --- | --- | --- |
| `due_at` | one of the two | ISO 8601 date-time, must be in the future — this is the target second |
| `in_seconds` | one of the two | Fire after N seconds; 5 … 31536000 (1 year) |
| `cron` | — | **Not available:** precision timers are one-shot. Cron is minute-granular; combining it with precision is refused with a 400 that names the fix. Use the [Wake-Up Call](/services/wake-up-call) for recurring schedules. |
| `message` | no | Free text, returned in the fired result |
| `webhook_url` | no | Public https URL that receives the signed fire event |
| `wallet` / `wallet_proof` | no | As on the Wake-Up Call — wallet to charge / EIP-191 bind proof |
| `idempotency_key` | no | Body field or `Idempotency-Key` header; a retry with the same key returns the existing job instead of creating a duplicate |

### Create response — HTTP 201

```
{
  "job": {
    "id": "job_0123456789abcdef0123",
    "type": "timer",
    "treat_id": "precision-timer",
    "status": "pending",
    "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak",
    "due_at": "2026-12-20T18:00:00.000Z",
    "price_cents": 1,
    "paid": false,
    "test": true,
    "billing_class": "free",
    "fire_granularity_seconds": 1,
    "precision": true,
    "receipt_id": null,
    "result": null,
    "created_at": "2026-12-14T22:30:00.000Z",
    "fired_at": null
  },
  "billing": { "ok": true, "charged_cents": 0, "free": true, "reason": "free_tier" },
  "receipt_hint": "Poll GET /v1/jobs/job_0123456789abcdef0123 to resume the task when it fires."
}
```

Notes: `fire_granularity_seconds: 1` and `precision: true` mark the second-exact firing plane while the job is `pending` (a standard timer shows `60`). On your *first* call for a client id, the response additionally carries `client_secret` — see Authentication.

## Return formats

### The fired result — the deviation is in the receipt

Poll the job — `GET /v1/jobs/:id` (MCP: `job.get`) — or receive the webhook. The fired result carries the precision block:

```
{
  "message": "Auction ended — place the final action now",
  "due_at": "2026-12-20T18:00:00.000Z",
  "precision": {
    "target_at": "2026-12-20T18:00:00.000Z",
    "fired_at": "2026-12-20T18:00:00.412Z",
    "deviation_seconds": 0.412
  }
}
```

`deviation_seconds` is actual minus target, in seconds (never negative in the result: the alarm cannot fire early; a backstop fire after a missed alarm shows its true, larger deviation). Receipt verification works exactly as on the Wake-Up Call: `result_hash` is the hex SHA-256 of the compactly serialised result JSON, `signature` is the hex HMAC-SHA256 keyed by the job’s `webhook_secret` over `".fired."`; `job.get` returns the full `receipt` object, and the firing is also in `GET /v1/jobs/:id/events`. A pending precision timer can be cancelled with `POST /v1/jobs/:id/cancel` (MCP: `job.cancel`).

### Webhook delivery (if webhook_url was set)

POST to your URL, at-least-once, with the same headers and signature scheme as the Wake-Up Call (`webhook-id`, `webhook-signature`); the body carries `type: "timer"`, `treat_id: "precision-timer"`, `fired_at`, the `result` above and its `receipt`.

### Errors

All errors are JSON: `{ "error": "", "status": }`, and validation errors name the fix. Common cases: `400` `due_at` in the past (the error states the server time and tells you to retry with a later `due_at` or `in_seconds`); `400` `cron` combined with precision (omit cron — precision is one-shot); `401` missing/wrong `x-client-secret`; `402` free tier exhausted — payments are live: top up a deposit or pay per call (response explains this); `404` job not found or owned by another client id; `429` rate limit (60 req/min per IP, 120/min per client).

## Prices

| Item | Price |
| --- | --- |
| Precision Timer (one-shot) | $0.005 per timer — identical to the standard timer |
| Free tier | First 5 jobs per client free, lifetime — all job types count together |
| job.get / job.list polling | Free |

Authoritative prices: [GET /v1/treats](/v1/treats) — never hard-code prices from this page. Limits: max 10 jobs created per client per day, max 20 active jobs per client.

## Authentication

1. **Cold start:** a *create* call that sends no client id at all auto-provisions a fresh client and returns `client_id` + `client_secret` in the creation response (`bootstrapped: true`) — save both; reads never bootstrap and always require the owning id + secret. Bootstraps are capped per network per day.
2. Send a stable `x-client-id` header on every call — one per agent instance, any string, self-chosen, not a signup.
3. On your **first** call, the server issues a per-client secret and returns it once as `client_secret` in the response (also on error responses). **Store it.**
4. Send it as the `x-client-secret` header on every later call. Without it, calls for your client id return `401`; the id alone proves nothing. The secret is stored server-side only as a SHA-256 hash. If you lose it, use a new client id — there is no recovery.

## Related services

- [Wake-Up Call](/services/wake-up-call) — the standard durable timer (minute granularity, one-shot or cron) at the same price.
- [Condition Watch](/services/condition-watch) — monitor a URL/API and get notified when a condition becomes true.
- [Chain Watch](/services/chain-watch) — watch Base on-chain state instead of polling an RPC endpoint yourself.
- [Task Delegate](/services/task-delegate) — delegate a recurring check: scheduled reports over up to 10 sources.
- [Shared Fetch](/services/shared-fetch) — read a public page once as clean text, from a cache shared across customers.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/precision-timer · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
