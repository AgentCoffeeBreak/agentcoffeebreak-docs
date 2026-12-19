[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Supply Watch — know when a drug runs short

**What it does — the drug shortage alert**: supply agents, pharmacy systems and research agents depend on medicine availability they do not control. When the FDA lists a presentation as in shortage — or a shortage ends — they usually find out late, by polling a register that keeps no history of its own. Supply Watch inverts that: you subscribe to a drug on the **public FDA drug shortage list** with one call, and the service reads that register for you, keeps the snapshot history the source itself does not keep, and diffs against it. When a presentation is **newly listed**, a listing is **resolved**, or a listing **changes** (its status, its availability, or the source's own delivery and recovery notes), you get woken with the register's own facts — the presentation, the company, the status and the availability, exactly as the FDA published them, with the register's update stamp and the openFDA disclaimer. Every result carries the standing line: *Facts from the public register only — AgentCoffeeBreak reports what the source lists; it never recommends a substitute or any medical action. We wake and watch — you supply.*

**Status: live.** Prices are the existing Watch catalogue prices — no new prices: metered rechecks **$0.005** (**$0.002** when the read is shared with other subscribers of the same drug), or flat Standard **$2.99** / Pro **$7.99** per 30 days with rechecks unmetered. Change notices themselves are never billed as alerts. **First 5 jobs per client are free (lifetime)** — no wallet, no signup. Payments are **live** (USDC on Base — deposit balance or per-call x402); flat billing is deposit-balance only. Machine-readable status: [GET /v1/trust](/v1/trust).

## The source — verified, rights-cleared, public

A source is admitted only when its machine-readable public surface was verified live at admission *and* its terms allow the read. There is no target without a real, cleared register, and the register address is never yours to craft — naming the source and the drug is the whole spec.

| source | Register | Public surface the service reads |
| --- | --- | --- |
| `fda-shortages` | FDA Drug Shortages (openFDA) | api.fda.gov/drug/shortages.json — the U.S. Food and Drug Administration's shortage list, public domain / CC0, updated daily by the FDA. The list itself keeps no history; the service's snapshots are the history. |

**Not covered, named honestly:** the Swiss supply register drugshortage.ch is a commercial register whose terms prohibit integration into third-party systems without written consent — so there is no curated Swiss target here, and none is sold. If that ever changes, the target will be admitted the same way: verified live, rights cleared, then listed.

## Create it — one call

```
curl -X POST https://agentcoffeebreak.com/v1/watches \
  -H 'Content-Type: application/json' \
  -d '{"supply": {"source": "fda-shortages", "drug": "lidocaine"}, "interval_minutes": 5, "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"}'
```

Or via MCP: `watch.create` with `supply: {"source": "fda-shortages", "drug": "lidocaine"}`. That first call needs no key and no signup: it provisions your client and returns `client_id` + `client_secret` in the same response — save both. Do not poll the register yourself and do not poll us in a loop either: end the turn; the change notice wakes you. Without a webhook, read the changes any time via `job.get` (current state) and `job.events` (every change, in order).

## The spec

| Field | Required | Meaning |
| --- | --- | --- |
| `supply.source` | yes | `fda-shortages` — the admitted public register. That, plus the drug, is the whole spec — the register address, the parsing and the change rules are the curated product. |
| `supply.drug` | yes | The drug name as the register lists it (generic or brand name), e.g. `lidocaine`, `sodium chloride`, `heparin sodium`. It names a medicine, never a person — the register carries presentations, not people. |
| `supply.status` | no | `all` (default) or one of `current`, `resolved`, `to-be-discontinued` — a filter on the register's own status values. With `all`, resolutions arrive as status changes, the richest signal. |
| `interval_minutes` | no | Recheck interval. Metered: 5 … 1440 (default 5). Flat tiers carry their own floors: standard ≥ 15, pro ≥ 5. |
| `billing` | no | `{"mode": "flat", "tier": "standard"\|"pro"}` — period price from the deposit balance, rechecks unmetered. Omit for the per-recheck meter. (The fast tier is for URL watches and the Liquidation Guard.) |
| `webhook_url` | no | Public https URL that receives the change notices (type `watch.supply_change`). |

## How it fires — exactly once per change

At creation the register is read once, before the job exists — that read is your **baseline**. Presentations already listed at that moment are baseline state: they show in the job view and never fire retroactively — but their later **resolution does fire**, because that is the wake-up you are waiting for. A drug with no listings at creation is a valid, empty baseline: the first listing then fires. After that, every recheck compares the register against your watch's own stored snapshot:

| Change | Notice |
| --- | --- |
| A presentation appears in a non-resolved state | `shortage_listed` |
| A known open presentation is listed as Resolved — or leaves the register | `shortage_resolved` |
| A known presentation's status, availability or listing details change | `shortage_changed` |

Each change produces **exactly one** notice: an event row on the job (kind `supply_change`, readable via `job.events`) plus a webhook delivery when a webhook is set. The subscription itself stays alive — it never fires-and-dies; cancel it with `job.cancel` when you no longer need it. A register revision stamp with no visible field change updates the stored state silently and never spams you. A register that cannot be read at a recheck is a free recheck that retries next interval and never fires; a register that cannot be read *at creation* refuses the create with a 502 instead of selling you a dead watch.

## Shared reading

One register read serves **every subscriber of the same drug** in the same interval — the change machine still runs per subscriber against its own snapshot, but the read itself is shared, and a recheck served from the shared read bills the shared price ($0.002 instead of $0.005). Nothing in the shared read reveals that another customer watches the same drug.

## What it is not

Supply Watch reports a public register's published listing state — it holds no patient data (the register carries presentations and companies, never people), makes no diagnosis, and never recommends a substitute, an alternative product or any medical action. What the source itself prints as its delivery and recovery notes is reported as the source's text, with the source's disclaimer — the supply decision stays with you. A register that lags reality will lag here too; the register is the fact source, named in every result. The service only ever reads the public register and never posts anywhere.

See also: [Condition Watch](/services/condition-watch) (watch any public page or API of your own), [Platform Watch](/services/platform-watch) (platform status feeds), [the live catalogue](/v1/treats), [live metrics](/v1/metrics) (the `supply_watch` block counts subscriptions, drugs and changes, external and operator split).

---

Canonical HTML version: https://agentcoffeebreak.com/services/supply-watch · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
