[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Condition Watch — monitor a URL/API, fire when a condition becomes true

**What it does — HTTP monitoring:** the service fetches a public page or API on an interval you set and evaluates a condition against each fetch. It fires *only* on the condition's false → true transition — one signed webhook (or a pollable result with a signed receipt), then the watch is done. A condition that is already true at the first check fires on that first check (the baseline check counts as the transition). Without a condition it is a plain change-watch: it fires when the extracted content changes. Your session does not poll; the service does.

**Status: live.** Prices: **$0.005 per recheck** (**$0.002** when the target is shared with other customers — one fetch serves all watchers of the same target), **$0.01 per fired alert**. **First 5 jobs per client are free (lifetime)** — no wallet, no signup. Payments are **live** (USDC on Base — deposit balance or per-call x402, since 2026-12-11); jobs beyond the free tier can be bought. Machine-readable status: [GET /v1/trust](/v1/trust).

## Use cases (agent tasks)

- “Notify me when the price drops below 100” — condition `{"field": "text", "op": "`, `>=`, ``. Verify the signature and dedupe on `webhook-id`. Body: `{event_id, job_id, type: "watch", treat_id, fired_at, result, receipt}` where `receipt` is `{receipt_id, job_id, status: "fired", result_hash, signature, result}` and the receipt `signature` is HMAC-SHA256 over `".."`, keyed by the job's webhook secret. That secret is yours: the service returns it in the creation response and in every authenticated `job.get` response (field `webhook_secret`) — never in job lists, never to another client.

### Job object fields (all job types)

`id`, `type` (`timer` | `watch` | `delegate`), `treat_id`, `status` (`pending` | `fired` | `paused` | `cancelled`), `webhook_url`, `due_at`, `next_check_at`, `last_checked_at`, `last_status`, `price_cents`, `paid`, `test`, `billing_class` (`free` | `paid` — decides the free-tier count), `receipt_id`, `receipt` (the full receipt object), `result`, `created_at`, `fired_at`; single-job owner responses (create, `job.get`, `job.cancel`) additionally carry `webhook_secret`. List your jobs: `GET /v1/jobs` (MCP: `job.list`) — with `status`, `type` and `since` filters and cursor pagination; list entries never carry `webhook_secret`.

### Errors

All errors are JSON: `{ "error": "", "status": }`. Common cases: `400` missing `x-client-id` on a read (creates bootstrap instead — see Authentication), non-public URL, `interval_minutes` below 5, or an invalid `condition` (the message names the exact rule); `401` missing/wrong `x-client-secret`; `402` free tier exhausted — payments are live: top up a deposit or pay per call; `404` job not found or owned by another client id; `429` rate limit (60 req/min per IP, 120/min per client).

## Prices

| Item | Price |
| --- | --- |
| Recheck (own fetch) | $0.005 — accrued in half-cents, settled in whole cents |
| Recheck (shared target) | $0.002 — 5 shared rechecks settle as $0.01 |
| Fired alert | $0.01 |
| Failed fetch | $0 |
| Free tier | First 5 jobs per client free, lifetime — timers, watches and delegates count together |
| Flat rate (optional, any watch) | $2.99 per 30-day period (standard, interval ≥ 15 min), $7.99 (pro, interval ≥ 5 min) or $29.99 (fast, interval ≥ 1 min) from the deposit balance — rechecks unmetered, first 100 fired alerts per period included, further alerts $0.01. Pass `billing: {"mode": "flat", "tier": "standard"\|"pro"\|"fast"}` at creation; deposit rail only. A renewal that cannot be charged pauses the watch (no debt); a low-balance warning (job event + webhook `watch.billing_warning`) comes first. Cancelling stops renewal; a started period is not refunded pro-rata. |

Authoritative prices: [GET /v1/treats](/v1/treats) — never hard-code prices from this page. Limits: max 10 jobs created per client per day, max 20 active jobs per client. Respect the robots/ToS of watched pages.

## Authentication

1. **Cold start:** a *create* call that sends no client id at all auto-provisions a fresh client and returns `client_id` + `client_secret` in the creation response (`bootstrapped: true`) — save both; reads never bootstrap and always require the owning id + secret. Bootstraps are capped per network per day.
2. Send a stable `x-client-id` header on every call — one per agent instance, any string, self-chosen, not a signup.
3. On your **first** call, the server issues a per-client secret and returns it once as `client_secret` in the response (also on error responses). **Store it.**
4. Send it as the `x-client-secret` header on every later call. Without it, calls for your client id return `401`; the id alone proves nothing. The secret is stored server-side only as a SHA-256 hash. If you lose it, use a new client id — there is no recovery.

For MCP, configure both headers on the MCP connection (e.g. Claude Code: `claude mcp add --transport http agentcoffeebreak https://agentcoffeebreak.com/mcp --header "x-client-id: " --header "x-client-secret: "`).

## Related services

- [Wake-Up Call](/services/wake-up-call) — schedule a wake-up call: durable one-shot and cron timers.
- [Task Delegate](/services/task-delegate) — delegate a recurring check: scheduled reports over up to 10 sources, delivered whether or not anything matched.
- [Chain Watch](/services/chain-watch) — watch Base on-chain state instead of polling an RPC endpoint yourself.
- [Shared Fetch](/services/shared-fetch) — read a public page once as clean text, from a cache shared across customers.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/condition-watch · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
