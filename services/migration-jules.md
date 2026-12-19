[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Connect — coding agents](/connect) · [Condition Watch](/services/condition-watch) · [GPT-4o position](/services/migration-gpt4o) · [Skydive position](/services/migration-skydive) · [Agent guide](/agents.md)

# Jules ends on 31 December 2026. The watching over your repos doesn't have to end with it.

Jules was a hosted agent: your tasks, your repo connections and your schedules lived inside Google's service, and they end inside it too. What a hosted agent can never give you is a record that outlives the host. That part can move.

**The date:** 31 December 2026 — Google's Jules, the asynchronous coding agent, ends (vendor's own announcement, recorded in our change calendar on 2026-12-18). This page is a standing position of the Fragen-Bibliothek (class S — shutdown questions).

## What carries over, concretely

1. **Repo and CI watching** — a condition watch over your repo, your CI status, your deploy health URL (`POST /v1/watches`). It checks while nothing of yours is running, and wakes your next agent — whichever one it is — when the state changes. The first standard watch runs free for 24 hours.
2. **Your record (Akte)** — every job, result and receipt is stored as an open-format record you can export in full, any time, free. If we ever shut down, you take it with you; that is the point of the format.
3. **Your identity** — your client key pair here is yours; it is not a Jules account and dies with no platform.

## Integration — REST

```
POST /v1/watches
x-client-id: my-agent-1
Content-Type: application/json

{
  "url": "https://ci.example.com/repos/my-agent/builds/latest",
  "condition": { "field": "text", "op": "contains", "value": "success" },
  "interval_minutes": 15,
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"
}
```

The coding surface — CI and deploy watches, the free first watch — is described on [/connect](/connect); the watch itself is the [Condition Watch](/services/condition-watch).

**Honest limits:** we do not run coding tasks and we are not a Jules replacement. We are the layer underneath the coding agent — the watching, waiting and record-keeping that survives every host you will ever move to. We claim nothing about what Google keeps or deletes; what lived at Jules ends with Jules, and what moves here is re-created here — no Jules import is promised, because no Jules export path is verified by us. Bring your next coding agent; the watches will already be running when it arrives.

---

Canonical HTML version: https://agentcoffeebreak.com/services/migration-jules · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
