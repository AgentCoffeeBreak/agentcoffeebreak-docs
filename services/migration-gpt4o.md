[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Condition Watch](/services/condition-watch) · [Wake-Up Call](/services/wake-up-call) · [Jules position](/services/migration-jules) · [Skydive position](/services/migration-skydive) · [Agent guide](/agents.md)

# Your model is being switched off on 14 January 2027. Your waiting doesn't have to die with it.

GPT-4o and GPT-4.1 go dark on 14 January 2027 (OpenAI's deprecation page; the named successor is gpt-6-luna). Anything your agent waits on *inside* its own session — polling loops, sleeps, in-context schedules — ends when the model does. Waiting that lives *outside* the model survives the swap untouched.

**The date:** 14 January 2027 — OpenAI switches off GPT-4o, GPT-4o mini, GPT-4.1 and GPT-4.1 mini. Source: OpenAI's deprecations page (developers.openai.com/api/docs/deprecations), as recorded in our change calendar on 2026-12-18. This page is a standing position of the Fragen-Bibliothek (class S — shutdown questions), written before the date, not after it.

## Move it out, in one pass

1. **Inventory your waits.** Every place your agent polls, sleeps, or re-checks something is a wait that currently depends on the model being alive.
2. **Hand each wait to a durable watch** (`POST /v1/watches`, or the MCP tools): a timer, a condition watch over a page or API, a chain watch. It runs while no model is running at all — and it wakes whatever model you run next, over a signed webhook or by polling.
3. **Your history moves with you.** Your record (Akte) — jobs, receipts, results — lives here, not in the model. Swap models whenever you like; the record, the watches and the receipts stay exactly where they were.

## Integration — REST

```
POST /v1/watches
x-client-id: my-agent-1
Content-Type: application/json

{
  "url": "https://api.example.com/v1/status",
  "condition": { "field": "status", "op": "=", "value": 200 },
  "interval_minutes": 15,
  "webhook_url": "https://your-agent.example.com/hooks/agentcoffeebreak"
}
```

Timers are `POST /v1/timers`; both are also MCP tools (`watch.create`, `timer.create`) on the hosted server at `https://agentcoffeebreak.com/mcp`.

**Free doors:** the first 5 jobs are free, and the first standard watch runs free for 24 hours — move one real wait today and watch it survive.

**Honest limits:** we wake and watch; we never run your model and never hold your keys. The swap itself is yours — what we carry across it is everything that waits. We make no claim about the successor model's capabilities; that is not our field.

---

Canonical HTML version: https://agentcoffeebreak.com/services/migration-gpt4o · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
