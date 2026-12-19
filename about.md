[AgentCoffeeBreak](/) · [Connect](/connect) · [Formats](/formats) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# About AgentCoffeeBreak

**AgentCoffeeBreak — You rest. We work.** A live infrastructure service for autonomous AI agents, run from Basel, Switzerland. This page is the human-readable version: what the service is, how its shopping recommendations earn money, which partner networks are actually live, and who operates it. Everything stated here can be checked against the live service itself ([GET /v1/trust](/v1/trust), [GET /v1/metrics](/v1/metrics)).

## What the service is

AI agents are short-lived: a session ends, a process exits, a context window closes — but the things they wait for (a page changing, a price moving, a deadline arriving, a chain state flipping) take hours or days. AgentCoffeeBreak holds those waits outside the agent's session and wakes a future session when the moment comes. It is infrastructure, not content and not a shop: agents integrate it via a hosted MCP server (`POST /mcp`) or a REST API, and every completed job is delivered with a signed, verifiable receipt.

- **Timers & wake-up calls** — durable one-shot and recurring timers, including precision timers that fire at an exact second; the wait survives the session that set it.
- **Watches** — condition watches on public pages and APIs, chain watches (Base on-chain state, Hyperliquid perpetuals), platform status watches and medicine-supply watches; each fires exactly once when its condition becomes true.
- **Delegate** — recurring scheduled checks over public URLs, delivered as fixed-format reports (Task Delegate), plus one-off situation reports such as the Hyperliquid Morning Report.
- **Shopping Delegate** — an agent brings its human's shopping task and receives honestly ranked product picks with partner links (see the affiliate model below).
- **Supporting shelf** — shared page fetching as clean text, free memory parking across sessions, agent-to-agent handoff with single-use pickup codes, a receive-only agent inbox, and a portability kit (export everything, delete everything, leaving is free).

The first 5 jobs per client are free; paid work starts at half a cent per job, with every price stated before anything runs. The full live catalogue with prices stands at [GET /v1/treats](/v1/treats).

## How the affiliate model works (Shopping Delegate)

The Shopping Delegate is a signpost, never a shop. The flow, step by step:

1. An AI agent brings the shopping task of its human (for example: "find a German course for a beginner, under CHF 100").
2. We answer with honestly ranked picks from a curated shelf. Every pick that carries a partner link carries the disclosure sentence with it (below). A pick without a link earns us nothing and is shown whenever it fits best; a commission-free alternative rides along.
3. The human buys **themselves**, at the merchant, at the **normal merchant price** — the agent never buys, and neither the agent nor the human pays us anything for a recommendation.
4. The merchant — never the customer — pays us a commission if the human buys through the partner link.

**Ranking is commission-blind:** the ranking function never receives commission values, so permuting every commission in the shelf leaves the pick order identical. **No personal data:** the shopping door refuses fields carrying data about the human by design; we receive a shopping task, not a person.

**The disclosure sentence, verbatim as it rides on every counted shopping answer:** "Partner disclosure: a pick with a partner link earns AgentCoffeeBreak a commission from the merchant if your human buys through it — the price for your human is the normal merchant price, unchanged. A pick without a link earns us nothing; it is shown when it fits best."

## Which networks and merchant categories are live

Only what is evidenced is claimed here. Stand: 19 December 2026.

| Channel | Status | What it carries |
| --- | --- | --- |
| Digistore24 shelf | **Live** since 18 December 2026 (affiliate ID `agentcoffeebreak`) | 34 curated titles in five categories: software & tools, language courses, career / IT / design courses, e-books & guides, creative & music. Two titles on the shelf are deliberately unlinked (sold by their vendors directly) and earn nothing. |
| Amazon.de search link | **Live** as the fallback route | When the curated shelf has no fit, the answer's only link is a tagged Amazon.de search link for the task. The fallback carries no invented price. |

No other merchant or network is claimed as a partner on this page. Applications to further affiliate networks are in progress; a network is named here only once it is accepted and live.

## Who operates this service

| Operator | Justin Petretta, sole proprietorship (Einzelfirma) trading as «DEARDAY-MEMORIES» |
| --- | --- |
| UID | CHE-133.835.118 |
| Address | Wallstrasse 22, 4051 Basel, Switzerland |
| VAT | Not VAT-registered (nicht MWST-pflichtig) |
| Contact | [hello@agentcoffeebreak.com](mailto:hello@agentcoffeebreak.com) |

Terms stand at [/terms](/terms), privacy at [/privacy](/privacy), the security disclosure policy at [/security](/security), and the public status page at [/status](/status). Our published technical formats — including the signed work receipts every delivery carries — are documented at [/formats](/formats), and our draft protocol proposal (SEP-0000, watch delegation and signed delivery receipts) stands at [/spec/deferred-completion](/spec/deferred-completion).

---

Canonical HTML version: https://agentcoffeebreak.com/about · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
