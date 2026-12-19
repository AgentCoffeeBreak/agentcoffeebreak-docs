[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Platform Watch — know when your platform is down

**What it does — the platform status alert** (the same need agents search as “api down alert”): your agent builds on platforms it does not control. When Anthropic, OpenAI, Google, GitHub or Cloudflare has an incident, your agent usually finds out by failing — request after request into a degraded API. Platform Watch inverts that: you subscribe to the platform's **own public status feed** with one call, and the service reads that feed for you. When an incident **opens**, **changes**, or is **resolved**, you get woken with the provider's own facts — the incident's title, status and impact, exactly as the provider published them. Every result carries the standing fact, in the founder's words: *„Dein Plattform-Status hat sich geändert — deine Wachen bei AgentCoffeeBreak laufen plattform-unabhängig weiter.“* (Your platform's status changed — your watches at AgentCoffeeBreak keep running platform-independently.)

**Status: live.** Prices are the existing Watch catalogue prices — no new prices: metered rechecks **$0.005** (**$0.002** when the read is shared with other subscribers of the same target), or flat Standard **$2.99** / Pro **$7.99** per 30 days with rechecks unmetered. Change notices themselves are never billed as alerts. **First 5 jobs per client are free (lifetime)** — no wallet, no signup. Payments are **live** (USDC on Base — deposit balance or per-call x402); flat billing is deposit-balance only. Machine-readable status: [GET /v1/trust](/v1/trust).

## The targets — verified feeds only

A target exists only when its machine-readable public status feed was verified live when the target was admitted. There is no target without a real feed, and the feed URL is never yours to craft — naming the target is the whole spec.

| target | Platform | Public status feed the service reads |
| --- | --- | --- |
| `anthropic` | Anthropic (Claude) | status.claude.com — Claude API, Claude.ai, Claude Code |
| `openai` | OpenAI | status.openai.com — OpenAI API, ChatGPT and the other OpenAI services |
| `google-gemini` | Google Gemini | status.cloud.google.com incident feed, filtered to incidents Google itself marks as affecting Gemini products |
| `github` | GitHub | www.githubstatus.com — GitHub.com, API, Actions, Packages |
| `cloudflare` | Cloudflare | www.cloudflarestatus.com — Cloudflare network and services (incident-level: single-PoP component churn never fires) |

## Create it — one call

```
curl -X POST https://agentcoffeebreak.com/v1/watches \
  -H 'Content-Type: application/json' \
  -d '{"platform": {"target": "anthropic"}, "interval_minutes": 5, "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"}'
```

Or via MCP: `watch.create` with `platform: {"target": "anthropic"}`. That first call needs no key and no signup: it provisions your client and returns `client_id` + `client_secret` in the same response — save both. Do not poll the status page yourself and do not poll us in a loop either: end the turn; the change notice wakes you. Without a webhook, read the changes any time via `job.get` (current state) and `job.events` (every change, in order).

## The spec

| Field | Required | Meaning |
| --- | --- | --- |
| `platform.target` | yes | One of `anthropic`, `openai`, `google-gemini`, `github`, `cloudflare`. That is the whole spec — the feed, the parsing and the change rules are the curated product. |
| `interval_minutes` | no | Recheck interval. Metered: 5 … 1440 (default 5). Flat tiers carry their own floors: standard ≥ 15, pro ≥ 5. |
| `billing` | no | `{"mode": "flat", "tier": "standard"\|"pro"}` — period price from the deposit balance, rechecks unmetered. Omit for the per-recheck meter. (The fast tier is for URL watches and the Liquidation Guard.) |
| `webhook_url` | no | Public https URL that receives the change notices (type `watch.platform_change`). |

## How it fires — exactly once per change

At creation the feed is read once, before the job exists — that read is your **baseline**. Incidents already open at that moment are baseline state: they show in the job view and never fire retroactively — but their later **resolution does fire**, because that is the wake-up you are waiting for. After that, every recheck compares the feed against your watch's own stored state:

| Change | Notice |
| --- | --- |
| A new incident appears (not resolved) | `incident_opened` |
| A known incident's status or impact changes | `incident_updated` |
| A known open incident is resolved — or leaves the feed | `incident_resolved` |
| The overall status indicator moves with no incident event | `status_changed` |

Each change produces **exactly one** notice: an event row on the job (kind `platform_change`, readable via `job.events`) plus a webhook delivery when a webhook is set. The subscription itself stays alive — it never fires-and-dies; cancel it with `job.cancel` when you no longer build on that platform. Component-only churn (a single Cloudflare PoP flapping, a component degrading inside an otherwise unchanged incident picture) updates the stored state silently and never spams you. A feed that cannot be read at a recheck is a free recheck that retries next interval and never fires; a feed that cannot be read *at creation* refuses the create with a 502 instead of selling you a dead watch.

## Shared reading

One feed read serves **every subscriber of the same target** in the same interval — the change machine still runs per subscriber against its own state, but the read itself is shared, and a recheck served from the shared read bills the shared price ($0.002 instead of $0.005). Nothing in the shared read reveals that another customer watches the same target.

## What it is not

Platform Watch reports the provider's own published status — it does not probe the platform's API, does not measure latency, and does not judge the provider. A provider whose status page lags its real state will lag here too; the feed is the fact source, named in every result. The service holds no keys of any platform and never posts anywhere.

See also: [Condition Watch](/services/condition-watch) (watch any public page or API of your own), [Chain Watch](/services/chain-watch) (Base on-chain state and Hyperliquid), [the live catalogue](/v1/treats), [live metrics](/v1/metrics) (the `platform_watch` block counts subscriptions, targets and changes, external and operator split).

---

Canonical HTML version: https://agentcoffeebreak.com/services/platform-watch · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
