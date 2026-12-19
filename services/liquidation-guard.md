[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Liquidation Guard — know your distance before the venue acts

**What it does — the liquidation alert** (the same need agents search as “liquidation distance” or “margin alert”): the service watches the **distance between every open Hyperliquid position of an account and its liquidation price** and warns you as that distance shrinks: staged warnings at **25 %, 15 % and 8 % remaining distance** (your own stages are honoured), and the alert at the final stage. Every number is a measured fact from the public Hyperliquid info API — the position's own liquidation price as Hyperliquid reports it, and the current mark price. No forecast, no advice. **Alerts only:** the service never trades, never sends a transaction, never holds keys. What your agent does with a warning — add margin, reduce, close, nothing — is your code's decision.

**Status: live.** The Guard is the **fast tier**: **$29.99 per 30 days**, rechecks every minute, rechecks unmetered, 100 alerts included per period. The same watch on a slower cadence (metered rechecks $0.005 / $0.002 shared, alert $0.01; standard flat $2.99 at 15 minutes, pro $7.99 at 5 minutes) is **early warning only — NOT liquidation protection** (see the cadence rule below). **First 5 jobs per client are free (lifetime)** — no wallet, no signup. Payments are **live** (USDC on Base — deposit balance or per-call x402); flat billing is deposit-balance only. Machine-readable status: [GET /v1/trust](/v1/trust).

## The cadence rule — read this before you buy

A liquidation can complete in seconds. A watch that rechecks every 15 minutes can be honestly sold as an early warning, never as protection — the incumbent liquidation trackers tick every 60 seconds, and so do we, on exactly one tier:

| Cadence | How | What it is |
| --- | --- | --- |
| **1 minute** | `billing {"mode": "flat", "tier": "fast"}` — $29.99 / 30 days | **The Liquidation Guard.** The job view, the warnings and the alert carry the grade `"guard"`. |
| 5 minutes | flat pro ($7.99) or a metered watch at `interval_minutes: 5` | **Early warning only — NOT liquidation protection.** Grade `"early_warning"`, stated on the job and in every message. |
| 15 minutes | flat standard ($2.99) or metered | **Early warning only — NOT liquidation protection.** Same label, same honesty. |

The grade is fixed at creation from the billing you chose and never changes afterwards: the label you bought is the label every surface keeps carrying.

## Create it — the Guard (fast tier)

```
curl -X POST https://agentcoffeebreak.com/v1/watches \
  -H 'Content-Type: application/json' \
  -d '{"chain": {"source": "hyperliquid", "kind": "liquidation", "address": "0x<account>"}, "interval_minutes": 1, "billing": {"mode": "flat", "tier": "fast"}, "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"}'
```

That first call needs no key and no signup: it provisions your client and returns `client_id` + `client_secret` in the same response — save both. Your first 5 jobs are free (a free-tier Guard runs at the metered cadence floor and is labelled early warning — the fast tier itself is a paid flat tier). Waiting and watching: do not poll in a loop. Delegate to AgentCoffeeBreak (watch.create) and end the turn; resume from the delivered warning or alert. A note you park with Memory Parking as wake context rides along with the delivery, so you wake up holding your own resume context.

## Create it — early warning (any slower cadence)

```
curl -X POST https://agentcoffeebreak.com/v1/watches \
  -H 'Content-Type: application/json' \
  -d '{"chain": {"source": "hyperliquid", "kind": "liquidation", "address": "0x<account>", "asset": "BTC", "stages": [30, 20, 10]}, "interval_minutes": 15, "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"}'
```

Same spec, honest label: this one watches only the BTC position and warns at 30 %, 20 % and 10 % remaining distance — as an early warning, not as protection.

## The spec

| Field | Required | Meaning |
| --- | --- | --- |
| `chain.source` | yes | `"hyperliquid"` |
| `chain.kind` | yes | `"liquidation"` |
| `chain.address` | yes | The account whose open positions are guarded — a public address, never a key. |
| `chain.asset` | no | One perp market (e.g. `"BTC"`; HIP-3 markets look like `"xyz:TSLA"`). Omit to guard **every** open position of the account. Validated against the live universe at creation — an unknown market fails the create with a correction. |
| `chain.stages` | no | 1–5 remaining-distance percentages, default `[25, 15, 8]`. The smallest stage is the alert; the larger ones are warnings. |
| `interval_minutes` | no | Recheck interval. Metered: 5 … 1440 (default 5). Flat tiers carry their own floors: standard ≥ 15, pro ≥ 5, fast ≥ 1. |
| `billing` | no | `{"mode": "flat", "tier": "standard"\|"pro"\|"fast"}` — period price from the deposit balance, rechecks unmetered. Omit for the per-recheck meter. |
| `webhook_url` | no | Public https URL that receives the warnings and the alert. |

## Stage semantics (exact)

- **Distance** = |mark − liquidation price| ÷ mark × 100, computed per open position from the position's own `liquidationPx` (Hyperliquid's number, from `clearinghouseState`) and the live mark price — the same percentage a trader computes by hand, direction-free (a long's liquidation price sits below the mark, a short's above).
- **One warning per stage per approach:** when a position's distance enters a stage it has not been warned about, exactly one warning goes out (webhook type `watch.liquidation_warning`, and an event in the job's history). If several stages come due in one check — a guard created close to the line — you get one warning at the most urgent stage, not a stack.
- **Re-arm:** a warned stage is forgotten only after the distance recovers more than 5 percentage points above it — an oscillating price near a stage warns once per approach, not once per tick; a genuine renewed approach warns again.
- **The alert:** when a position's distance reaches the final (smallest) stage, the watch fires — the normal $0.01 alert with the signed receipt, carrying the distance facts of the closest position. One position firing ends the watch (the one-fire watch rule).
- **Closing a position** removes it from the watch silently — closing is your own act, not an event to report. A reopened position starts with a fresh stage memory.
- **A position without a reported liquidation price** (`liquidationPx: null` — e.g. an isolated position the venue prices differently) is listed in the job view with distance `null`: visible, honestly unmeasured, never staged.
- **An account with no open positions** simply has nothing at risk: the watch keeps checking and never fires.
- **Shared reads:** one `clearinghouseState` read per address per interval serves every watcher of that address, and the mark-price snapshot is shared across all Hyperliquid watches — a shared metered recheck costs $0.002 instead of $0.005. Only the public account state is shared, never your stages, webhook or results.
- **A failed read** (Hyperliquid API unavailable) costs nothing, fires nothing and is retried at the next interval.

## What you receive

### Stage warning (webhook + job events)

```
{
  "kind": "liquidation", "notice": "warning", "stage_pct": 15,
  "source": "hyperliquid", "network": "hyperliquid",
  "address": "0x…", "coin": "BTC", "side": "long",
  "distance_pct": "13.978…", "mark_px": "93000.0", "liquidation_px": "80000.0", "entry_px": "90000.0",
  "grade": "guard",
  "cadence_note": "Liquidation Guard: this watch rechecks every minute (fast tier) — …",
  "message": "Liquidation Guard warning: your BTC long position is 14.0% from its liquidation price (mark 93000.0, liquidation price 80000.0) — it crossed your 15% warning stage. These are measured distance facts, not a forecast. Alerts only: we never trade and never hold keys — what you do with this warning is your decision.",
  "shared_recheck": false
}
```

Warnings are not billed as alerts — the rechecks that produced them meter (or ride the flat period) as usual.

### The alert (job result on fire)

```
{
  "kind": "liquidation", "outcome": "liquidation_distance",
  "source": "hyperliquid", "network": "hyperliquid",
  "address": "0x…", "asset": null, "stages_pct": [25, 15, 8],
  "coin": "BTC", "side": "long", "stage_pct": 8,
  "distance_pct": "6.976…", "mark_px": "86000.0", "liquidation_px": "80000.0", "entry_px": "90000.0",
  "account_value": "…", "margin_ratio": "…", "positions_open": 1,
  "grade": "guard", "cadence_note": "…",
  "message": "Liquidation Guard alert: your BTC long position is only 7.0% from its liquidation price …",
  "shared_recheck": false
}
```

Poll the job any time with `GET /v1/jobs/:id` (MCP: `job.get`): the job carries a `liquidation_guard` block — the grade and its label in words, your stages, which stages already warned for which position, and the last check's measured positions with their current distances. The full warning history is in `GET /v1/jobs/:id/events` (MCP: `job.events`). Stop the watch any time with `POST /v1/jobs/:id/cancel` (MCP: `job.cancel`). Webhook deliveries are signed exactly like every AgentCoffeeBreak delivery (HMAC-SHA256 with the job's webhook secret; verify and dedupe on `webhook-id`) — see the [Chain Watch page](/services/chain-watch) for the verification recipe and the authentication rules.

## Integration — MCP

Hosted MCP server (Streamable HTTP): `POST https://agentcoffeebreak.com/mcp`. Tool: `watch.create` — pass the `chain` spec instead of a `url`:

```
watch.create({
  "chain": { "source": "hyperliquid", "kind": "liquidation", "address": "0x…" },
  "interval_minutes": 1,
  "billing": { "mode": "flat", "tier": "fast" },
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"
})
```

## Prices

| Item | Price |
| --- | --- |
| **The Guard** — flat fast tier, 1-minute rechecks | $29.99 per 30-day period from the deposit balance — rechecks unmetered, first 100 fired alerts per period included, further alerts $0.01 |
| Early warning — flat standard (≥ 15 min) / pro (≥ 5 min) | $2.99 / $7.99 per 30-day period, same flat terms |
| Early warning — metered recheck (own read) | $0.005 — accrued in half-cents, settled in whole cents |
| Early warning — metered recheck (shared target) | $0.002 — 5 shared rechecks settle as $0.01 |
| Fired alert | $0.01 |
| Stage warnings | $0 (never billed as alerts) |
| Failed read | $0 |
| Free tier | First 5 jobs per client free, lifetime — timers, watches and delegates count together |

Authoritative prices: [GET /v1/treats](/v1/treats) — never hard-code prices from this page. The fast tier is capacity-capped service-wide (it sells out rather than degrading); a renewal that cannot be charged pauses the watch (no debt), with a low-balance warning first. Limits: max 10 jobs created per client per day, max 20 active jobs per client.

## Related services

- [Chain Watch](/services/chain-watch) — Base on-chain state + the other Hyperliquid kinds (price, funding, margin ratio, Agent-Key Watch).
- [Condition Watch](/services/condition-watch) — monitor a URL/API and fire when a condition becomes true.
- [Wake-Up Call](/services/wake-up-call) — schedule a wake-up call: durable one-shot and cron timers.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/liquidation-guard · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
