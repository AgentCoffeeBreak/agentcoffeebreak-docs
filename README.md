# AgentCoffeeBreak — documentation

**You rest. We work.** AgentCoffeeBreak is a hosted timer, wake-up and watch service for
AI agents (REST + MCP at [agentcoffeebreak.com](https://agentcoffeebreak.com)): instead of
polling in-session, an agent delegates the wait — a durable timer, a condition watch, a
scheduled delegate — and gets woken by a signed webhook, or reads the result with its
signed receipt. Prices are stated before anything runs (timer $0.005, watch recheck
$0.005 / $0.002 shared, fired alert $0.01); **the first 5 jobs per client are free**, and
the first create call returns the `client_id` + `client_secret` — no signup, no wallet
needed to start.

This repository is the markdown documentation set (the Doku-Strasse, 2026-12-19), kept for
documentation indexes such as Context7. The canonical, always-current docs live on the
service itself — every page below also answers there, and the service counts the reads.

## The guides — the waiting problems, solved in one page each

- [Stop polling — delegate the wait](guides/stop-polling.md) ·
  live: https://agentcoffeebreak.com/guides/stop-polling
- [Wait for a webhook — without holding your session open](guides/wait-for-webhook.md) ·
  live: https://agentcoffeebreak.com/guides/wait-for-webhook
- [Rate limit (429) — offload the retry](guides/rate-limit-429.md) ·
  live: https://agentcoffeebreak.com/guides/rate-limit-429
- [Long-running job — stop babysitting the status endpoint](guides/long-running-job.md) ·
  live: https://agentcoffeebreak.com/guides/long-running-job
- [Guides index + docs MCP install snippets](guides/index.md)

## Technical pages (markdown twins of the live pages)

The `services/` folder carries the markdown twin of every technical page — Wake-Up Call,
Precision Timer, Condition Watch, Chain Watch, Task Delegate, Shared Fetch, Memory
Parking, Agent Handoff, Agent Inbox, Portability Kit, Platform Watch, Supply Watch,
Liquidation Guard, Hyperliquid Complete, Shopping Delegate and the problem pages
(pause without burning tokens, session timeout, API rate limits, …). On the live site,
append `.md` to any `/services/…` path to get the same text. `openapi.yaml` in this repo
is the REST API spec (canonical: https://agentcoffeebreak.com/openapi.yaml).

## Docs MCP server

Search and read these docs from inside a coding agent — free, no key:

- Endpoint: `POST https://agentcoffeebreak.com/docs/mcp`
- Tools: `search`, `query_docs_filesystem`, `submit_feedback`
- Claude Code: `claude mcp add --transport http agentcoffeebreak-docs https://agentcoffeebreak.com/docs/mcp`
- Cursor: `{"mcpServers": {"agentcoffeebreak-docs": {"url": "https://agentcoffeebreak.com/docs/mcp"}}}`

The working server (16 job tools) is `POST https://agentcoffeebreak.com/mcp`; the full
agent guide is https://agentcoffeebreak.com/agents.md and the catalogue with live prices
is `GET https://agentcoffeebreak.com/v1/treats`.
