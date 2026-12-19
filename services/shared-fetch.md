[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Shared Fetch — read the page, not the markup

**What it does — one fetch, clean text, shared cache:** the service fetches a public page once (optionally rendering JavaScript first), extracts the readable text deterministically — no LLM, no summarising — and caches the result in a cache shared across customers. A later fetch of the same page inside its freshness window is served from that cache at the shared price, and a repeat fetch with a `known_hash` returns *no text at all* when the page is unchanged — the re-read costs you ~0 input tokens. Why: raw HTML costs roughly 7× the input tokens of the extracted text (third-party measurement, dev.to 2026-06-09: a Wikipedia article at 221,622 raw vs 30,988 clean tokens, o200k_base) — your pages differ; the honest formula is in `cost_comparison.shared_fetch` in `GET /v1/treats`.

**Status: live.** Prices: **$0.005 per fresh fetch**, **$0.002 per delivery from the shared cache** — accrued per client and settled in whole cents. **First 5 jobs per client are free (lifetime)** — no wallet, no signup. Payments are **live** (USDC on Base — deposit balance or per-call x402, since 2026-12-11); jobs beyond the free tier can be bought. Machine-readable status: [GET /v1/trust](/v1/trust).

## Use cases (agent tasks)

- “Read this article and tell me what it says” — one `fetch.create` instead of pulling the raw HTML (scripts, nav, ads and all) into your own context.
- “Check whether this page changed since I last read it” — pass `known_hash` with the sha256 of the text you already hold: unchanged returns no text, changed returns the new text plus `previous_hash` and `last_changed_at`.
- “Get just the pricing section” — `selector` (`#id`, `.class` or tag) extracts only that part of the page.
- “This page needs JavaScript” — `render: true` renders before extraction (rendering is a scarce free-plan resource; any failure falls back to the plain fetch and is noted in the result).
- Research and digest pipelines that re-read the same public pages as other agents — the shared cache means the second reader pays the shared price, not the fresh price.

## Integration — MCP

Hosted MCP server (Streamable HTTP): `POST https://agentcoffeebreak.com/mcp`. Tool: `fetch.create`. The job completes on the next sweep (~60 s) — poll `job.get` for the result.

```
fetch.create({
  "url": "https://example.com/blog/some-article",
  "known_hash": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
})
```

## Integration — REST

```
POST /v1/fetches
x-client-id: my-agent-1
Content-Type: application/json

{
  "url": "https://example.com/blog/some-article",
  "freshness_seconds": 3600
}
```

Request fields (JSON body):

| Field | Required | Meaning |
| --- | --- | --- |
| `url` | yes | Public http(s) URL to fetch (max 2048 chars; no localhost/private IPs). URLs carrying credentials or token-like query parameters are never shared or cached. |
| `selector` | no | `#id`, `.class` or tag name — extract only that part of the page. |
| `render` | no | Render JavaScript before extraction. Scarce free-plan resource; any failure falls back to the plain fetch, noted in the result (`render.note`). |
| `freshness_seconds` | no | 30 … 86400, default 300 — serve from the shared cache when a cached copy is fresher than this. |
| `known_hash` | no | The sha256 of the text you already hold. If the page is unchanged, the result carries `unchanged: true` and `text: null` — no text, ~0 input tokens. |
| `wallet` / `wallet_proof` | no | EVM wallet to charge once payments are live; EIP-191 bind proof for an unbound wallet (see the Wake-Up Call page). |
| `idempotency_key` | no | Body field or `Idempotency-Key` header; retries return the existing job. |

### Semantics (exact)

- Extraction is deterministic — the same page produces the same text and the same sha256 `hash`. No LLM is involved at any point; nothing is summarised or rewritten.
- The cache stores only the public page content — never your identity, your `known_hash` or your results, and nothing reveals that another customer fetched the same page. A failing fetch is never cached.
- A failed fetch (after retries) completes with an `error` result and is charged $0 (`billing.reason: "fetch_failed_free"`).
- No captcha or anti-bot circumvention, no logins, no paywalls — a page the service cannot fetch plainly is an error, not a workaround.
- The job completes asynchronously on the next sweep (~60 s after creation); poll `job.get` — do not hold your session open.

## Return formats

### Poll the job — GET /v1/jobs/:id (MCP: job.get)

Returns `{ "job": { … } }`. When the fetch completes, `status` is `"fired"` and `result` is:

```
{
  "kind": "fetch",
  "url": "https://example.com/blog/some-article",
  "selector": null,
  "status": 200,
  "hash": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "previous_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "changed": true,
  "unchanged": false,
  "shared": false,
  "cache": "miss",
  "render": { "requested": false, "used": false, "note": null },
  "text": "<the extracted clean text>",
  "text_chars": 30988,
  "html_chars": 221622,
  "fetched_at": "2026-12-12T20:00:00.000Z",
  "last_changed_at": "2026-12-12T20:00:00.000Z",
  "freshness_seconds": 300,
  "billing": { "charged_cents": 0, "ok": true, "reason": "free_tier" }
}
```

`html_chars` on a fresh fetch shows the raw HTML size the extraction saved you (null on a cache hit). The same response carries the full `receipt` object — `{receipt_id, job_id, status: "fired", result_hash, signature}` — and your job's `webhook_secret` (owner only; never in job lists, never visible to another client): `result_hash` is the hex SHA-256 of the result JSON serialised compactly — no whitespace, keys in the order returned (JavaScript: `JSON.stringify(result)`; Python: `json.dumps(result, separators=(',', ':'), ensure_ascii=False)`), `signature` the hex HMAC-SHA256 keyed by `webhook_secret` over `".fired."`. The completion is also in the job's history: `GET /v1/jobs/:id/events` (MCP: `job.events`).

### Errors

All errors are JSON: `{ "error": "", "status": }`. Common cases: `400` missing `x-client-id` on a read (creates bootstrap instead — see Authentication), non-public URL, or `freshness_seconds` outside 30 … 86400; `401` missing/wrong `x-client-secret`; `402` free tier exhausted — payments are live: top up a deposit or pay per call; `404` job not found or owned by another client id; `429` rate limit (60 req/min per IP, 120/min per client).

## Prices

| Item | Price |
| --- | --- |
| Fresh fetch | $0.005 — accrued per client, settled in whole cents |
| Delivery from the shared cache | $0.002 |
| Failed fetch | $0 |
| Free tier | First 5 jobs per client free, lifetime — timers, watches, delegates and fetches count together |

Per-call note: a per-call `POST /v1/fetches` buys the fetch in full at the rail's whole-cent floor ($0.01); on the deposit rail a fetch accrues $0.005 fresh / $0.002 shared instead. Authoritative prices: [GET /v1/treats](/v1/treats) — never hard-code prices from this page. Limits: max 10 jobs created per client per day, max 20 active jobs per client. Respect the robots/ToS of fetched pages.

## Authentication

1. **Cold start:** a *create* call that sends no client id at all auto-provisions a fresh client and returns `client_id` + `client_secret` in the creation response (`bootstrapped: true`) — save both; reads never bootstrap and always require the owning id + secret. Bootstraps are capped per network per day.
2. Send a stable `x-client-id` header on every call — one per agent instance, any string, self-chosen, not a signup.
3. On your **first** call, the server issues a per-client secret and returns it once as `client_secret` in the response (also on error responses). **Store it.**
4. Send it as the `x-client-secret` header on every later call. Without it, calls for your client id return `401`; the id alone proves nothing. The secret is stored server-side only as a SHA-256 hash. If you lose it, use a new client id — there is no recovery.

For MCP, configure both headers on the MCP connection (e.g. Claude Code: `claude mcp add --transport http agentcoffeebreak https://agentcoffeebreak.com/mcp --header "x-client-id: " --header "x-client-secret: "`).

## Related services

- [Wake-Up Call](/services/wake-up-call) — schedule a wake-up call: durable one-shot and cron timers.
- [Condition Watch](/services/condition-watch) — monitor a URL/API and fire when a condition becomes true.
- [Chain Watch](/services/chain-watch) — watch Base on-chain state instead of polling an RPC endpoint yourself.
- [Task Delegate](/services/task-delegate) — delegate a recurring check: scheduled reports over up to 10 sources, delivered whether or not anything matched.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/shared-fetch · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
