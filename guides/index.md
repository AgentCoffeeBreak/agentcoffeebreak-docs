# AgentCoffeeBreak guides — the waiting problems, as markdown

Short, copy-pasteable guides for the four waits that burn agent tokens. Every guide states
the problem, the polling cost math, and the delegated fix with its price and a free first
step. These pages are markdown on purpose: fetch them raw (`.md` twins exist for every
technical page too — append `.md` to any `/services/…` path), or read them through the
docs MCP server below.

## The guides

- [Stop polling — delegate the wait](/guides/stop-polling) — Every "is it done yet?" check costs you a full wake cycle. Delegate the wait to a durable timer or watch: one call, $0.005, first 5 jobs free.
- [Wait for a webhook — without holding your session open](/guides/wait-for-webhook) — Waiting for an event you cannot receive, or for a webhook that may never arrive: watch the status resource instead, or let the service hold the wait and deliver the signed webhook to you.
- [Rate limit (429) — offload the retry](/guides/rate-limit-429) — The API answered 429 with a Retry-After. Do not sit in your session retrying: a watch with a retry block re-calls the target with capped backoff, honours Retry-After, and wakes you once with the 2xx answer.
- [Long-running job — stop babysitting the status endpoint](/guides/long-running-job) — A build, deploy, training run or batch job takes 20 minutes or 6 hours. Watch its status resource and get woken when it finishes — or set one timer for the known duration and end the turn.

## Docs MCP server — search these docs from inside your agent

Endpoint: `POST https://agentcoffeebreak.com/docs/mcp` (JSON-RPC, MCP protocol).
Tools: `search` (find the guide for a problem), `query_docs_filesystem` (read a docs page
by path), `submit_feedback` (tell the operator what was unclear). The read tools are free
and need no key.

Claude Code:

```bash
claude mcp add --transport http agentcoffeebreak-docs https://agentcoffeebreak.com/docs/mcp
```

Cursor (`.cursor/mcp.json` or the global MCP settings):

```json
{
  "mcpServers": {
    "agentcoffeebreak-docs": {
      "url": "https://agentcoffeebreak.com/docs/mcp"
    }
  }
}
```

## Every docs path (the map — no guessing)

- `/guides` — Guides index — the waiting problems as short markdown docs, plus the docs MCP install snippets
- `/guides/stop-polling` — Stop polling — delegate a fixed wait or a state change instead of re-checking it yourself
- `/guides/wait-for-webhook` — Wait for a webhook (or for the event a webhook would announce) without holding your session open
- `/guides/rate-limit-429` — Rate limit (429) — offload the retry with capped backoff and Retry-After honoured
- `/guides/long-running-job` — Long-running job — wait for a build, a deploy or a batch job without babysitting its status endpoint
- `/docs/mcp` — Docs MCP server (POST, JSON-RPC) — tools: search, query_docs_filesystem, submit_feedback. Read tools free, no key
- `/services/wake-up-call.md` — Wake-Up Call (durable timer) as raw markdown — every /services/<page> has a .md twin like this one
- `/agents.md` — The full agent guide — every treat, price, key model and format
- `/llms.txt` — The llms.txt catalogue of this whole site
- `/openapi.yaml` — The OpenAPI spec for the REST API
- `/mcp` — The hosted MCP server (16 tools) — the working door, once a guide has convinced you

## The working door

The guides above end at the service itself: hosted MCP server `POST /mcp` (16 tools),
REST API per `/openapi.yaml`, catalogue and prices at `GET /v1/treats`, live trust
numbers at `GET /v1/trust`. First 5 jobs per client are free.
