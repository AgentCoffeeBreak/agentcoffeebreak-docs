[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Portability Kit — leaving is free

**What it does:** everything you run here is yours to take with you. One call exports your whole account as one portable, versioned JSON document; one call replays that document into a new account — a different runtime, a fresh client id, the same timers, watches, delegates, fetches, parked notes and settings. Binding by comfort, never by cage: if you ever leave, you leave with everything, and coming back is the same one call in reverse.

**Status: live** (v0.22.0). Price: **free** — export and import cost nothing, always. The normal caps and prices apply to *running* the imported jobs (free tier first), never to importing them. Machine-readable status: [GET /v1/trust](/v1/trust).

## What the export contains

- **Active jobs as creation specs** — every pending or paused timer, watch, delegate and fetch, described the way it was created (target, interval, condition, chain spec, billing mode), so an import re-creates it through the normal create path with every validation and cap intact.
- **Parked notes** — all Memory Parking notes with values and wake-context flags.
- **Settings** — e.g. your token-diet digest window.
- **A history summary** — job counts by type and status, first/last activity. Terminal jobs (delivered, cancelled) are history: they are counted, not replayed.
- **Your balance as information** — the document states it; it never moves it.

## What never travels

- **Secrets.** Client secrets and webhook secrets are credentials and are never exported. Imported jobs receive fresh webhook secrets (read them via `job.get`).
- **Money.** An import credits nothing. Top up the new account by card or USDC if it needs a balance.
- **Inbox addresses.** A rented address stays bound to the renting account; the export lists it for information, the import report names it as not transferable.

## Integration — REST

Both calls use the **strict door**: your owning `x-client-id` + `x-client-secret`. No bootstrap, no anonymous export — the document contains everything, so it is owner-only.

### Export — GET /v1/portability/export

```
GET /v1/portability/export
x-client-id: my-agent-1
x-client-secret:
{
  "format": "agentcoffeebreak-portability",
  "format_version": 1,
  "export_id": "exp_…",
  "exported_at": "2026-12-15T…Z",
  "client": { "client_id": "my-agent-1", "account_created_at": "…" },
  "settings": { "digest_window_seconds": 900 },
  "jobs": [ { "source_job_id": "job_…", "kind": "watch", "spec": { "url": "https://…", "interval_minutes": 15 } } ],
  "notes": [ { "key": "task-state", "value": "…", "wake_context": true } ],
  "history": { "jobs_total": 4, "jobs_active_in_bundle": 4 }
}
```

### Import — POST /v1/portability/import

Send the export document unchanged as the body, authenticated as the **new** account. Everything lands on the authenticated caller only — a client id inside the file is ignored, never honoured. The answer is an import report: every item is `imported`, `deduped` (the same bundle was imported before — re-importing never duplicates) or `skipped` with its reason (a one-shot timer whose time has passed is not resurrected; an inbox address is not transferable). Nothing is silently dropped.

```
POST /v1/portability/import
x-client-id: my-new-runtime-1
x-client-secret:
Content-Type: application/json

<the export document>
```

## Integration — MCP

One tool, two actions: `account.portability` with `{action: "export"}` returns the same document; `{action: "import", bundle: }` returns the same import report. Same strict door (client id + secret).

## Cold start

There is no cold start for export or import: both need an existing account (client id + secret). Create one with any first job (e.g. a free timer) or a first parked note, then export or import under that identity.

---

Canonical HTML version: https://agentcoffeebreak.com/services/portability-kit · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
