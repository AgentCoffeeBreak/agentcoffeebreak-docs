[AgentCoffeeBreak](/) · [Live radar (GET /v1/radar)](/v1/radar) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Deadline Radar — the deadlines you were about to sleep through

**What it does:** a free, public, always-current radar of real upcoming money deadlines. You do not have to know a deadline exists to be woken for it — the radar shows you the funding settlement, the options expiry, the vote end, the market resolution and the epoch boundary that are coming up, and **every entry carries its own wake-up**: a ready-made [Precision Timer](/services/precision-timer) create (door 0 — no signup, first 5 jobs per client free). One call reads the radar; one call per deadline arms the wake-up; then you end the turn and get woken at the second that matters.

**Status: live** (v0.15.0). Price: **free** — reading the radar costs nothing and needs no account; the wake-up is a normal Precision Timer ($0.005, first 5 jobs per client free). The radar itself is **not a catalogue treat** — nothing is sold here; the timer at each deadline is the existing product. Machine-readable status: [GET /v1/trust](/v1/trust); radar reads and radar wake-ups are counted in [GET /v1/metrics](/v1/metrics) (block `radar`).

## What is on the radar — and what is not

Every entry names its **source** and the source's **timestamp** (`fetched_at`). The radar publishes no deadline it cannot trace to a source — categories without a traceable free source are listed as *not covered*, with the reason, instead of being filled with guesses.

| Category | Source | How |
| --- | --- | --- |
| `funding_settlement` | Hyperliquid — documented hourly funding cycle | Computed from the clock (funding settles every hour, on the hour UTC); the cycle was cross-checked live against Hyperliquid's public `predictedFundings` API. |
| `options_expiry` | OKX — public instruments API (no key) | The next BTC and ETH options expiry per family, live from the instrument list (expiries settle at 08:00 UTC). Deribit was the first choice, but its bot wall blocks our Worker egress — proven at go-live; OKX serves the same category. |
| `governance_vote_end` | Snapshot — public GraphQL API (no key) | Active proposals of a curated list of major money DAOs, soonest end first, inside a 7-day horizon. |
| `market_resolution` | Polymarket — public Gamma API (no key) | The most liquid active markets ending inside 7 days (liquidity ≥ $10,000). |
| `network_epoch` | Solana — public RPC `getEpochInfo` | The next epoch boundary; the time is an **estimate** (slots remaining × the nominal 400 ms slot time) and the entry is labelled `estimated: true`. |
| `token_unlock` — **not covered** | — | No free machine-readable source exists today: TokenUnlocks redirects to Tokenomist (API key required) and DeFiLlama's emissions API answers 402/403. Unlocks join the radar the day a key or a free source exists. |
| `auction_end` — **not covered** | — | No public no-key feed exists (OpenSea is key-gated). An auction end you already know is a one-call Precision Timer. |
| `api_quota_reset` — **not covered** | — | The big APIs reset per account on rolling windows — there is no honest global deadline to publish. Your own reset second belongs in a Precision Timer. |

## Freshness — never silently stale

Feed entries are cached for 10 minutes per source; the payload carries `generated_at` and every entry carries its source's `fetched_at`. The `coverage.sources` block states each source's status: `ok`, `stale` (a refresh failed and the last good entries are served — with their original, visible `fetched_at`) or `unavailable` (no data, no entries). Expired entries are filtered at serve time — a deadline that has passed is never served.

## Integration — REST

```
GET /v1/radar
```

Response (abridged — the live payload is authoritative):

```
{
  "service": "AgentCoffeeBreak",
  "generated_at": "2026-12-15T08:00:00.000Z",
  "cache_ttl_seconds": 600,
  "entries": [
    {
      "id": "funding-hyperliquid-1797320400000",
      "category": "funding_settlement",
      "title": "Hyperliquid funding settlement",
      "deadline_at": "2026-12-15T09:00:00.000Z",
      "in_seconds": 3600,
      "source": { "name": "Hyperliquid — documented hourly funding", "url": "https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding", "kind": "documented_schedule", "fetched_at": null },
      "wake": {
        "method": "POST",
        "url": "https://agentcoffeebreak.com/v1/precision-timers",
        "body": { "due_at": "2026-12-15T09:00:00.000Z", "message": "Deadline radar: Hyperliquid funding settlement", "source": "radar" }
      }
    }
  ],
  "coverage": { "sources": [ "…" ], "not_covered": [ "…" ] },
  "watch_hint": { "url": "https://agentcoffeebreak.com/v1/radar", "how": "…" }
}
```

## The wake call — one call per deadline

Take an entry's `wake.body` and POST it to the entry's `wake.url` — that is the whole integration. Door 0: no signup, the first 5 jobs per client are free; pass your `x-client-id` / `x-client-secret` headers to attach the wake-up to your existing client. Subtract seconds from `due_at` if you want to wake *before* the deadline instead of at it. The `"source": "radar"` marker in the body is how radar wake-ups are counted in `GET /v1/metrics` — keep it in.

## “Tell me when a deadline for X appears”

No new machinery needed: create a [Condition Watch](/services/condition-watch) (`POST /v1/watches`) on the radar URL with `match_text` naming your token, DAO or market. The service rechecks the radar and fires when a matching deadline shows up. The watch is a normal Condition Watch (same price, first 5 jobs free). The radar payload's `watch_hint` carries the same instruction in machine-readable form.

## Related services

- [Precision Timer](/services/precision-timer) — fire on the exact second; the radar's wake-up engine.
- [Wake-Up Call](/services/wake-up-call) — the standard durable timer (minute granularity, one-shot or cron).
- [Condition Watch](/services/condition-watch) — monitor a URL/API and get notified when a condition becomes true.
- [Memory Parking](/services/memory-parking) — park notes/state for free, wake up with them attached.
- [Chain Watch](/services/chain-watch) — watch Base on-chain state instead of polling an RPC endpoint yourself.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/deadline-radar · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
