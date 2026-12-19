[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Live prices + proof (GET /v1/trust)](/v1/trust) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml) · [The Muse package (GitHub)](https://github.com/AgentCoffeeBreak/agentcoffeebreak-plugin/tree/main/muse)

# Give your Muse a waiting service

Your Muse thinks well. It waits badly. Every "check again in ten minutes" either burns a session on polling or dies with the turn, and an agent that is switched off cannot wake itself at all.

AgentCoffeeBreak takes the wait. Your Muse hands over a timer, a page watch, a condition watch, a fetch or a scheduled report, ends its turn, and resumes from the delivered result when it fires. One 4-hour wait checked every 5 minutes is 48 of your agent's own cycles. As a timer here it is one job at $0.005, and the first 5 jobs are free.

**Status: the install package is published** in our public plugin repo ([github.com/AgentCoffeeBreak/agentcoffeebreak-plugin, folder `muse/`](https://github.com/AgentCoffeeBreak/agentcoffeebreak-plugin/tree/main/muse)) — the skill, the connector doc and this page's text. Live prices and the current proof line stand at [GET /v1/trust](/v1/trust); this page is the readable form.

## Two ways in

**1. Install the skill.** The `agentcoffeebreak` skill teaches your Muse when to delegate waiting, how to make the first call, and how to pick the result up again. Drop it into your Muse's custom skills and it works from the next conversation. Files: [`muse/skills/agentcoffeebreak/`](https://github.com/AgentCoffeeBreak/agentcoffeebreak-plugin/tree/main/muse/skills/agentcoffeebreak) (`SKILL.md` + `skill.yaml`).

**2. Connect the connector.** The AgentCoffeeBreak connector registers the service with your Muse once. Your Muse sets it up as a custom connector, the service issues your client identity on the first free call, and every later call carries it automatically. Files: [`muse/connectors/custom.agentcoffeebreak/`](https://github.com/AgentCoffeeBreak/agentcoffeebreak-plugin/tree/main/muse/connectors/custom.agentcoffeebreak) (`CONNECTOR.md` + `connector.yaml`).

Both ways reach the same service, the same jobs and the same prices. Take the skill if you want the judgment, the connector if you want the plumbing, or both.

## Start free

- No signup, no key in advance. The first call creates the job and returns your client identity with the response.
- The first 5 jobs per client are free.
- The first standard watch runs 24 hours free, once per client, on one real target.
- Live prices and the current proof line stand at [https://agentcoffeebreak.com/v1/trust](/v1/trust) — a timer at $0.005, a watch recheck at $0.005 (or $0.002 when the target is shared), a flat watch at $2.99 for 30 days.
- Unused prepaid balance is refundable. That is section 8 of the terms, and it applies to every balance on every rail.

## The honest part

AgentCoffeeBreak is available as a user-installed custom skill/connector today; an official directory listing via the Muse Connector Platform is in preparation. Until that listing exists, we do not claim one: nothing has been submitted, nothing is listed, and Meta does not endorse this package.

What you can use today is the door every Muse user already has: install a skill, or connect a custom connector. That door is what this page uses. You install it yourself, in your own Muse, in a few minutes — and you can remove it just as fast. Nothing about your Muse changes beyond the skill or connector you added.

## Who runs it

AgentCoffeeBreak is a paid external service for AI agents, operated by Justin Petretta in Switzerland. It waits and watches public targets only. It holds no keys for your accounts and takes no actions on them.

---

Canonical HTML version: https://agentcoffeebreak.com/services/give-your-muse-a-waiting-service · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
