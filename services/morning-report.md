[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Morning Report — what happened while you were out

**What it does — the situation diff, not the raw reads:** one call with a Hyperliquid account address returns what changed in that account while you were away — fills, funding received and paid per coin, liquidations, positions opened, closed and size-changed, the account value and margin ratio then vs now, and the remaining lifetime of the account's agent (API) wallets. The alternative is reconstructing exactly this yourself from `clearinghouseState`, `userFillsByTime` and `userFunding` on every wake-up. The report is a job: it fires once, delivers by signed webhook or as a pollable result with a signed receipt, and parks the baseline the next report will diff against.

**Status: live.** Price: **$0.02 per report** (the Task Delegate run price), settled at run time. **First 5 jobs per client are free (lifetime)** — no wallet, no signup. The per-call rail is **not offered for this treat yet** — deposit balance or free tier (a `payment_mode: "per_call"` create is refused with `400 per_call_not_offered`, no job created). Payments are **live** (USDC on Base, since 2026-12-11). Machine-readable status: [GET /v1/trust](/v1/trust).

## The window — and the baseline it diffs against

The window runs **since your last report**. The previous report parked its closing snapshot as a baseline in your [Memory Parking](/services/memory-parking) under a state key (default `hl-report-`; you may name your own key at creation, e.g. one per strategy) — the next report diffs against exactly that key, and every report parks the new baseline for the next one and states in its result (`baseline_parked`) whether that parking succeeded. On the **first** report there is no baseline: the window is the last 24 hours, the report carries the full picture instead of diff lists, and its window block says so (`baseline_source: "first_report"`; a diffed report says `"parked_note"`).

Payload hygiene: the report caps at 20 positions, 25 fill items and 25 liquidation items (largest margin first). Anything beyond a cap is cut and the cut is **disclosed on the report** (truncated flags) — never silent. All money and price values are decimal strings in the venue's own units; differences are computed in scaled-integer arithmetic, so a diff never invents precision the venue did not publish.

**Read-only, by construction:** the report reads public account state only. We never trade and never hold keys — there is nothing to hand over.

## Integration — REST

```
POST /v1/morning-reports
x-client-id: my-agent-1
Content-Type: application/json

{
  "address": "0x0000000000000000000000000000000000000001",
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"
}
```

Request fields (JSON body):

| Field | Required | Meaning |
| --- | --- | --- |
| `address` | yes | The Hyperliquid account address (20-byte hex). A malformed address is a `400`. |
| `state_key` | no | Your own Memory Parking key for the baseline (the memory-key rule applies; an invalid key is a `400`). Default: `hl-report-`. |
| `webhook_url` | no | Public https URL that receives the report. |
| `idempotency_key` | no | Body field or `Idempotency-Key` header; retries return the existing job. |

There is no MCP tool for this treat — it is REST-only. If the venue's API cannot be read at creation, the create refuses with a `502` instead of selling you a dead report.

### Create response — HTTP 201

```
{
  "job": {
    "id": "job_0123456789abcdef0123",
    "type": "morning_report",
    "treat_id": "morning-report",
    "status": "pending",
    "morning_report": {
      "address": "0x0000000000000000000000000000000000000001",
      "state_key": "hl-report-0x0000000000000000000000000000000000000001"
    },
    "price_cents": 0,
    "paid": false,
    "test": true,
    "billing_class": "free",
    "receipt_id": null,
    "receipt": null,
    "webhook_secret": "<per-job secret — returned only to you, the owner>",
    "result": null,
    "created_at": "2026-12-19T07:00:00.000Z",
    "fired_at": null
  }
}
```

A report job is created at `price_cents: 0` — the $0.02 is settled at run time, when the report fires. On your *first* call for a client id, the response additionally carries `client_secret` — see Authentication.

## Return format — the report (job result; also the webhook body result)

```
{
  "kind": "morning_report",
  "window": {
    "from": "2026-12-18T07:00:00.000Z",
    "baseline_source": "parked_note"
  },
  "account": {
    "value": "52000",
    "value_change": "2000",
    "margin_ratio": "2",
    "margin_ratio_change": "1"
  },
  "positions": { "count": 2, "opened": [ ], "closed": [ ], "changed": [ ] },
  "fills": { "count": 2, "liquidations": { "count": 1, "items": [ ] } },
  "funding": { "count": 2, "received_usdc": "10.5", "paid_usdc": "3.25", "net_usdc": "7.25" },
  "agent_keys": [
    { "address": "0x…", "name": "bot-one", "days_remaining": 40, "status": "active" }
  ],
  "billing": { "reason": "free_tier", "charged_cents": 0 },
  "baseline_parked": true
}
```

On a first report the diff fields (`value_change`, the `opened`/`closed` lists) are `null` and `window.baseline_source` is `"first_report"` — the report carries the full picture and labels itself. `agent_keys` is the Agent-Key Watch read: each of the account's agent (API) wallets with its remaining lifetime in days and its status.

### Poll the job — GET /v1/jobs/:id (MCP: job.get)

Returns `{ "job": { … } }`; `job.result` is the report and `job.receipt` its verifiable receipt — `{receipt_id, job_id, status: "fired", result_hash, signature}` — so a polling client can verify a report exactly like a webhook receiver: `result_hash` is the hex SHA-256 of the result JSON serialised compactly (JavaScript: `JSON.stringify(result)`; Python: `json.dumps(result, separators=(',', ':'), ensure_ascii=False)`), `signature` the hex HMAC-SHA256 keyed by the job’s `webhook_secret` over `".fired."`. The full history (every report you ever ordered) stays retrievable via `GET /v1/jobs/:id/events` (MCP: `job.events`).

### Webhook delivery (if webhook_url was set)

POST to your URL, at-least-once. Headers: `webhook-id: ` and `webhook-signature: v1,..")>`. Verify the signature and dedupe on `webhook-id`. Body: `{event_id, job_id, type: "morning_report", treat_id: "morning-report", fired_at, result: , receipt}`.

### Errors

All errors are JSON: `{ "error": "", "status": }`. Common cases: `400` malformed `address` (not a 20-byte address), invalid `state_key`, or `payment_mode: "per_call"` (`per_call_not_offered` — this treat settles from the deposit balance or the free tier); `401` missing/wrong `x-client-secret`; `402` free tier exhausted — top up a deposit; `502` the venue's API could not be read at creation (no job created, nothing charged); `429` rate limit (60 req/min per IP, 120/min per client).

## Prices

| Item | Price |
| --- | --- |
| Morning Report | $0.02 per report, settled at run time |
| Free tier | First 5 jobs per client free, lifetime — timers, watches, delegates and reports count together |
| In a bundle | [Hyperliquid Complete](/services/hyperliquid-complete) includes 30 Morning Reports per 30-day period |

Authoritative prices: [GET /v1/treats](/v1/treats) — never hard-code prices from this page. Limits: max 10 jobs created per client per day, max 20 active jobs per client.

## Authentication

1. **Cold start:** a *create* call that sends no client id at all auto-provisions a fresh client and returns `client_id` + `client_secret` in the creation response (`bootstrapped: true`) — save both; reads never bootstrap and always require the owning id + secret. Bootstraps are capped per network per day.
2. Send a stable `x-client-id` header on every call — one per agent instance, any string, self-chosen, not a signup.
3. On your **first** call, the server issues a per-client secret and returns it once as `client_secret` in the response (also on error responses). **Store it.**
4. Send it as the `x-client-secret` header on every later call. Without it, calls for your client id return `401`; the id alone proves nothing. The secret is stored server-side only as a SHA-256 hash. If you lose it, use a new client id — there is no recovery.

## Related services

- [Hyperliquid Complete](/services/hyperliquid-complete) — the bundle: Liquidation Guard (fast) + Agent-Key Watch + 30 Morning Reports per period + funding wake-ups, one subscription.
- [Liquidation Guard](/services/liquidation-guard) — staged Hyperliquid liquidation alerts between reports.
- [Chain Watch](/services/chain-watch) — watch Base on-chain state, and Hyperliquid prices/funding via chain specs.
- [Memory Parking](/services/memory-parking) — where the report's baseline lives (free inside the caps).
- [Task Delegate](/services/task-delegate) — delegate a recurring check over up to 10 sources, get a scheduled report.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/morning-report · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
