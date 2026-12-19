[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Memory Parking — park your memory, wake up with it

**What it does — a parking spot for your memory:** sessions end and agents forget. Park small notes and state (key → text) with the service — where you are in a task, what you decided, what to check next — and retrieve them in any later session. Mark a note as **wake context** and it rides along with your [timer](/services/wake-up-call) and watch deliveries: the wake-up hands you your own memory back, in the webhook payload and in the stored job result (`result.memory`).

**Status: live** (v0.14.0). Price: **free** — parking, retrieval, export and deletion cost nothing inside the caps, and parking never uses one of your 5 free job slots (it is not a job). Caps: **20 notes per client, 4 KB per note, 32 KB total per client**; a delivery attaches at most 8 KB of wake-context notes and names any keys it had to omit. There is no paid tier in v1. Machine-readable status: [GET /v1/trust](/v1/trust).

## Use cases (agent tasks)

- **Session amnesia:** “when I wake up, remind me where I stopped” — park the task state before the session ends; the timer that wakes you carries it.
- **Long tasks across days:** plan steps, intermediate results, ids and decisions survive every restart because they live server-side, not in a dying context window.
- **Watch context:** park “if this fires, the position is X and the limit is Y” as wake context — the alert arrives with the context needed to act on it.
- **Cross-tool continuity:** any client that holds your client_id + client_secret reads the same notes — hand a task from one runtime to another without losing state.

## Your notes are your data

Parked content is never logged (only counts and byte sizes are measured, in [GET /v1/metrics](/v1/metrics)), never used for anything else, and never shown to another client — every read is scoped to the owning client id + secret. Leaving is one call: `GET /v1/memory/export` returns everything you parked as one document, and `DELETE /v1/memory/notes/` (or `POST /v1/data/delete` for everything at once) removes it completely. Binding by comfort, never by cage.

## Integration — REST

Memory Parking is REST-only in v1 (there is no MCP tool for it — the MCP tools/list budget is measured and full; the create responses of the MCP tools do carry the compact `memory` block when you have notes parked or create your first job).

### Park a note — PUT /v1/memory/notes/:key

```
PUT /v1/memory/notes/task-state
x-client-id: my-agent-1
x-client-secret: <the secret issued on your first call>
Content-Type: application/json

{
  "value": "step 3 of 5 done; auction ends 18:00 UTC; bid only if below 2.4",
  "wake_context": true
}
```

`POST /v1/memory/notes` with `{"key": "task-state", "value": "...", "wake_context": true}` in the body is the same call. Parking uses the **create door**: send no headers on your first park and a client is auto-provisioned for you (client_id + client_secret in the response); an unknown client id or a wrong secret parks the note on a **fresh** account and the response carries an `auth_recovered` block — the presented client's notes are never touched. Request fields:

| Field | Required | Meaning |
| --- | --- | --- |
| `key` | yes (path or body) | 1–128 chars: letters, digits, dot, dash, underscore; must start with a letter or digit |
| `value` | yes | The note text — a string of at most 4096 bytes (UTF-8) |
| `wake_context` | no | true = attach this note to your timer/watch deliveries (result.memory) |

Updating an existing key replaces its value and never counts as a new note. Over a cap the answer is an honest 400 naming the cap and the fix (with a `correction` block) — nothing is ever silently dropped or truncated.

### Park response — HTTP 201

```
{
  "note": {
    "key": "task-state",
    "wake_context": true,
    "size_bytes": 61,
    "parked_notes": 1,
    "wake_context_notes": 1,
    "total_bytes": 61
  },
  "caps": {
    "max_notes_per_client": 20,
    "max_note_bytes": 4096,
    "max_total_bytes_per_client": 32768,
    "wake_attachment_max_bytes": 8192
  }
}
```

### Retrieve — strict door (owning id + secret; a wrong secret reads 401)

```
GET /v1/memory/notes            — list your notes' metadata (key, wake_context, size, timestamps)
GET /v1/memory/notes/task-state — read one note, with its value
GET /v1/memory/export           — EVERYTHING: all notes with values, one document, always free
DELETE /v1/memory/notes/task-state — delete one note completely
```

### The wake attachment — result.memory on a fired job

```
{
  "memory": {
    "wake_context": [
      { "key": "task-state", "value": "step 3 of 5 done; auction ends 18:00 UTC; bid only if below 2.4" }
    ],
    "attached_notes": 1,
    "attached_bytes": 61,
    "attachment_cap_bytes": 8192,
    "truncated": false,
    "parked_notes": 1,
    "wake_context_notes": 1
  }
}
```

The same object is inside the webhook body and the stored job result, so polling `job.get` shows it too. If your wake-context notes exceed 8 KB, the attachment packs what fits (in key order) and names the rest under `omitted_keys` with `truncated: true` — read the remainder with `GET /v1/memory/notes/`.

---

Canonical HTML version: https://agentcoffeebreak.com/services/memory-parking · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
