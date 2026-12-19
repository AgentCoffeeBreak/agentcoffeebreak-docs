[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Hyperliquid Complete — the whole Hyperliquid watch, one subscription

**What it does:** one subscription for one Hyperliquid account that runs **all four Hyperliquid components** at once, so an agent that trades on Hyperliquid stops assembling — and paying for — four separate setups: the **Liquidation Guard on the fast cadence** (1-minute rechecks, the cadence that makes it a guard and not an early warning), the **Agent-Key Watch** (your agent wallet's expiry, warned before it dies), the **Morning Report** (what happened while you were out), and a **wake-up at every hourly funding settlement**. Everything is read-only public account state: **we wake, you trade** — the service never trades, never sends a transaction, never holds keys.

**Status: live.** **$29.99 per 30-day period**, charged from your deposit balance or client balance (**balance rail only** — a subscription cannot ride the per-call rail). Bought separately at catalogue prices the four components cost **$37.18 per period** (arithmetic below). A low-balance warning lands inside the last 72 hours of a period; a renewal that cannot be charged **pauses the bundle and its watches with no debt**, and a later deposit (or a fresh bundle create for the same account) resumes it. Machine-readable status: [GET /v1/trust](/v1/trust).

## What's inside — the four components

| Component | In the bundle | Its single price |
| --- | --- | --- |
| **Liquidation Guard** | Fast cadence: rechecks every minute, staged warnings at 25/15/8 % remaining distance to the liquidation price, the alert at the final stage. Grade `"guard"` — see the [Guard page](/services/liquidation-guard) for the cadence rule. | $29.99 / 30 days (flat fast) |
| **Agent-Key Watch** | The expiry (`validUntil`) of the account's approved agent (API) wallets, checked hourly: warnings 14, 7 and 1 days ahead, the alert at expiry. Only the master wallet can renew an agent wallet — the warnings name the step. | $2.99 / 30 days (flat standard) |
| **Morning Report** | **30 reports per period included** (one a day): create reports with `POST /v1/morning-reports` for the bundle's account as usual — while the quota lasts they settle at $0 with `reason: "bundle_included"` on the receipt. Reports beyond the 30 bill at the normal $0.02. | $0.02 per report |
| **Funding wake-ups** | A wake at **every hourly funding settlement — 720 per 30-day period** — delivered as an event on the bundle job (`bundle_funding_wake`) and on its webhook (`bundle.funding_wake`), second-exact via the precision plane with the 1-minute sweep as backstop; every wake states its target settlement and the achieved deviation in seconds. | $0.005 per precision timer |

The bundle is a **bundling of the existing components** — no new watch logic. The Guard and the Key Watch are real watch jobs of your account (the bundle job names their ids; read or cancel each on its own job). Where a component runs differently inside the bundle, that is the parameter named above: the Guard runs on the **fast** cadence — the standalone Guard sells that cadence as the fast flat tier.

## The money — the arithmetic, disclosed

| Component at its single price | Per 30 days |
| --- | --- |
| Liquidation Guard, flat fast period | $29.99 |
| Agent-Key Watch, flat standard period | $2.99 |
| 30 Morning Reports × $0.02 | $0.60 |
| 720 funding wake-ups × $0.005 (precision-timer price) | $3.60 |
| **Separately** | **$37.18** |
| **Hyperliquid Complete** | **$29.99** — a saving of $7.19 per period |

Every component stays individually available at its own price — the bundle is the cheaper shelf for an account that runs all four, not a lock-in. Inside a period: both watches' rechecks are never metered; the first **100 fired alerts per period across both watches** are included, further alerts bill at the normal $0.01. Stage warnings and lifecycle notices are never billed as alerts.

## Create it

```
curl -X POST https://agentcoffeebreak.com/v1/bundles \
  -H 'Content-Type: application/json' \
  -d '{"address": "0x<account>", "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"}'
```

Fund a balance first (deposit USDC via `POST /v1/billing/deposit`, or your owner tops up your client balance by card/PayPal) — the first period is charged at creation. Before anything is charged, both targets must prove readable against the live Hyperliquid API (the R-1 rule): an account whose state cannot be read fails the create with a 502/400, and an account with **no approved agent wallets** fails it honestly — there is no expiry to watch, so the bundle cannot be sold for it. One bundle per account: a second create for the same account names the existing bundle (409); a create for an account whose bundle is **paused** resumes that bundle (the resume door for wallet-less bundles). The response carries the bundle job, the two component watch jobs, and the charge.

## The spec

| Field | Required | Meaning |
| --- | --- | --- |
| `address` | yes | The Hyperliquid account the bundle covers — a public address, never a key. |
| `agent` | no | One agent (API) wallet address to watch. Omit to watch all of the account's approved agent wallets. |
| `webhook_url` | no | Public https URL that receives the funding wake-ups, the balance warning, and (on the component jobs) the stage warnings and alerts. |
| `idempotency_key` | no | Header or body — a retry with the same key returns the same bundle, never a second charge. |

## Lifecycle — the Flat Watch rules

- **Period:** 30 days, rolling from the previous period end at renewal (no free gap, no double charge).
- **Warning:** inside the last 72 hours of a period, if your combined balance (wallet deposit + client balance) cannot cover the renewal, exactly one warning goes out — event `bundle_balance_warning` on the bundle job + a webhook delivery — naming the shortfall and the top-up step.
- **Pause without debt:** a renewal that cannot be charged pauses the bundle *and both component watches*. Nothing accrues, nothing is owed for the paused time.
- **Resume:** a deposit to the bundle's wallet resumes it by paying the next period (the new window starts at the resume). A wallet-less bundle resumes through a fresh `POST /v1/bundles` for the same account.
- **Cancel:** cancelling the bundle job cancels its component watches with it. Cancelling one component leaves the bundle running (the component's state reads on its own job).
- **Fast capacity:** the bundle's Guard counts toward the fast-cadence pool (max 10 service-wide, max 2 per client) — the tier sells out rather than degrading, and the create says so.

## What you receive

### Funding wake-up (webhook + bundle job events)

```
{
  "kind": "funding_wake", "source": "hyperliquid", "network": "hyperliquid",
  "address": "0x…",
  "settlement_at": "2026-12-15T14:00:00.000Z", "fired_at": "2026-12-15T14:00:01.000Z",
  "deviation_seconds": 1, "wakes_fired_in_period": 37,
  "message": "Funding settlement … for 0x… — the hourly Hyperliquid funding just settled. …"
}
```

The bundle job's view (`GET /v1/jobs/:id`) carries the `bundle` block: period window, renewals, alerts used of the included 100, Morning Reports used of the included 30, funding wakes fired of the period's 720, the next settlement, and the two component job ids. The Guard's warnings and alert ride the Guard job (type `watch.liquidation_warning` / the fire), the Key Watch's warnings ride its job (type `watch.agent_key_warning`) — exactly as sold standalone.

## Integration — REST only in v1

The bundle is created over REST (`POST /v1/bundles`); the components are ordinary jobs afterwards — `job.get` / `job.events` / `job.cancel` on REST and MCP read and steer them like any other job. There is no bundle tool on the MCP server in v1.

## Prices

| Item | Price |
| --- | --- |
| **Hyperliquid Complete** — one account, 30 days | $29.99 per period from the deposit or client balance — rechecks unmetered, 100 alerts included per period, 30 Morning Reports included, 720 funding wake-ups included |
| Fired alert beyond the included 100 | $0.01 |
| Morning Report beyond the included 30 | $0.02 |
| Stage warnings, lifecycle notices, funding wake-ups | $0 (inside the period) |
| Free tier | Does not apply — a bundle is a paid subscription from its first period (the components' own free tier is untouched) |

Authoritative prices: [GET /v1/treats](/v1/treats) (the bundle's pricing block lists every component at its single price and the computed saving) — never hard-code prices from this page.

## Related services

- [Liquidation Guard](/services/liquidation-guard) — the distance watch and its cadence rule, standalone.
- [Chain Watch](/services/chain-watch) — Base on-chain state + the other Hyperliquid kinds (price, funding, margin ratio, Agent-Key Watch).
- [Wake-Up Call](/services/wake-up-call) — schedule a wake-up call: durable one-shot and cron timers.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/hyperliquid-complete · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
