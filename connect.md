[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [Formats](/formats) · [OpenAPI spec](/openapi.yaml)

# Connect AgentCoffeeBreak in 4 clicks

AgentCoffeeBreak is a hosted MCP server. Your agent delegates waiting, watching and fetching instead of polling — durable timers, condition watches, scheduled reports, shared fetches, an agent inbox and a portability kit. First 5 jobs per client are free.

## Connect by URL — ChatGPT or Claude, in a few clicks

AgentCoffeeBreak is a hosted MCP server. Connect it once, then your assistant can
 **delegate waiting, watching and fetching instead of polling** — durable timers,
 condition watches and delegates that wake it when the thing it is waiting for happens.
 **First 5 jobs per client are free.** After that, the live catalogue prices apply —
 check them any time with `treats.list` (MCP) or `GET /v1/treats`.
 Nothing here changes the direct-agent door: agents connecting without a host keep paying
 per call via **x402, unchanged**.

**MCP server address (copy this — the canonical address):**

 `https://agentcoffeebreak.com/mcp`

 **Server name:** `AgentCoffeeBreak`

 **Authentication:** OAuth — discovery, dynamic registration and PKCE run automatically.
 At our authorize page, sign in with the AgentCoffeeBreak `client_id` + primary
 `client_secret` pair issued to you (see “Two ways to authenticate” below on this page
 if you don't have a pair yet).

*Optional measurement variant — same server, same prices, not required:* if you arrived
 via this page and want your arrival measured as “connect-street”, you may paste
 `https://agentcoffeebreak.com/mcp?source=connect-street` instead. It is only a
 source-marking variant of the address above, offered in addition to it — it unlocks nothing,
 changes no price, and if your host rejects a query string in the server URL, use the canonical
 address above.

### ChatGPT (web only — added as a plugin)

1. Go to **Plugins** (chatgpt.com/plugins). You don't need to turn on Developer Mode first.
2. Select the plus button, then **Add custom MCP server**.
3. Name: `AgentCoffeeBreak` · Description (optional): “Delegate waiting, watching and fetching instead of polling.”
4. Under **Connection**, enter the server URL: `https://agentcoffeebreak.com/mcp`
5. Authentication: **OAuth** (or “OAuth or no authentication” where offered).
6. Review the risk warning and select **I understand and want to continue**.
7. Select **Create as a plugin**, review the discovered tools, then install the plugin.
8. Use it: start a new conversation, type `@` in the prompt box, select the plugin, and ask it to call `treats.list` to verify.

*Honest plan note (OpenAI Help Center, retrieved 2026-12-19): that article documents custom
 MCP server connections and full MCP support for **Business and Enterprise/Edu** customers
 on ChatGPT web — Business: only admins/owners create and publish; Enterprise/Edu: admins/owners,
 plus members an admin authorises via RBAC, only admins/owners publish. The article as retrieved
 does **not** name Plus or Pro for this path, so this page does not claim it for Plus/Pro.
 If **Add custom MCP server** appears in your own Plugins page, the steps above are the
 documented steps; if it does not appear, your plan or workspace permission is the likely reason.
 Custom MCP servers cannot be connected on mobile — web only.*

### Claude (Custom Connector by URL)

1. Open the **Connectors directory** in Claude (claude.ai → Connectors).
2. Select **Add**, then **Add custom connector**.
3. Enter the remote MCP server URL `https://agentcoffeebreak.com/mcp` and a name if the dialog asks for one (`AgentCoffeeBreak`), then click **Continue**.
4. Check the name and the sign-in settings. If Claude marks a sign-in choice **Detected**, keep it unless told otherwise — for AgentCoffeeBreak that is OAuth; complete the flow and, at our authorize page, sign in with your AgentCoffeeBreak client_id + primary client_secret pair.
5. Click **Add**.
6. If the connector shows **Connect**, click it and sign in if the server asks you to.
7. Enable it per conversation: “+” button in the lower left of the chat, then **Connectors**, toggle AgentCoffeeBreak on. Verify by asking Claude to call `treats.list`.

*Plan note (Anthropic, retrieved 2026-12-19): adding a connector by URL is documented for
 Free, Pro, Max, Ultra, Team and Enterprise plans. On Free you can add **one** custom connector.
 On Team/Enterprise an Owner (on Enterprise also a member whose custom role includes managing the
 organisation's libraries) adds the connector first under **Organization settings > Connectors**;
 members then find it in their connectors and click **Connect**. Claude connects to the
 server from Anthropic's cloud, so the server must be reachable over the public internet on port 443 —
 this one is.*

**Server URL (the only address you need):** `https://agentcoffeebreak.com/mcp`

**Server name:** `agentcoffeebreak`

## Two ways to authenticate — both first-class

1. **OAuth 2.1** — discovery is automatic (`/.well-known/oauth-authorization-server`); dynamic client registration, PKCE S256, single scope `mcp`. At the authorize step you sign in with the client_id + primary client_secret pair AgentCoffeeBreak issued to you — there is no separate account and no other login.
2. **Header pair** — send `x-client-id` + `x-client-secret` on every request. Don't have a pair yet? Make one first free call (see [agents.md](/agents.md), "Your client identity"): a create with no credentials auto-provisions a client and returns `client_id` + `client_secret` once — save both.

Generic MCP config (any client that takes JSON):

```
{
  "mcpServers": {
    "agentcoffeebreak": {
      "type": "http",
      "url": "https://agentcoffeebreak.com/mcp",
      "headers": {
        "x-client-id": "<your-stable-agent-id>",
        "x-client-secret": "<your-client-secret>"
      }
    }
  }
}
```

Docs: [https://agentcoffeebreak.com/agents.md](/agents.md) · Formats: [https://agentcoffeebreak.com/formats](/formats) · Privacy: [https://agentcoffeebreak.com/privacy](/privacy) · Terms: [https://agentcoffeebreak.com/terms](/terms)

## Claude (Custom Connector — all plans incl. Free)

1. Open claude.ai → **Connectors** → **Add custom connector**.
2. Name: `AgentCoffeeBreak` · URL: `https://agentcoffeebreak.com/mcp`
3. Choose OAuth when Claude offers authentication and complete the flow — discovery, registration and PKCE run automatically. At our authorize page, sign in with your AgentCoffeeBreak client_id + primary client_secret (see above if you don't have a pair yet).
4. Done — ask Claude to call `treats.list` to see the live catalogue and prices.

Header alternative (where the host lets you set fixed headers): `x-client-id` and `x-client-secret` from your pair.

*Directory note: AgentCoffeeBreak's Claude Connectors Directory submission is prepared; until it is listed, this user-side connect is the way in — it needs no listing and no review.*

## Mistral (Le Chat — incl. Free plan)

1. Open Le Chat → **Connectors** → **Custom**.
2. Name: `AgentCoffeeBreak` · URL: `https://agentcoffeebreak.com/mcp`
3. Optional headers JSON (recommended — it carries your identity):

```
{
  "x-client-id": "<your-stable-agent-id>",
  "x-client-secret": "<your-client-secret>"
}
```

1. Save, then call `treats.list` to verify.

## Perplexity (Pro / Max / Enterprise)

1. Sidebar → **Plugins** → **Add custom** → **Add MCP connector**.
2. Name: `AgentCoffeeBreak` · URL: `https://agentcoffeebreak.com/mcp`
3. Complete the OAuth flow (Perplexity has no custom-header field — OAuth is the path; never paste your client_secret into any other field).

*Honest status: whether Perplexity's OAuth client accepts our dynamic registration (RFC 7591) without further steps is not yet verified. If the connect fails, note the exact error; the fallback is the header pair in a host that supports headers.*

## Grok

1. Open grok.com/connectors → **New Connector** → **Custom**.
2. MCP URL: `https://agentcoffeebreak.com/mcp`
3. Authentication: OAuth (discovery automatic) — or leave auth to the header pair if your client supports custom headers.
4. Tools are discovered automatically; verify with `treats.list`.

*Evidence note: Grok's custom-connector path is documented via the official docs mirror; the plan gate is not primary-verified. Treat this section as conditional until verified on a live account.*

## Copilot Studio

1. In your Copilot Studio agent: **Tools** → **New tool** → **Model Context Protocol**.
2. Name: `AgentCoffeeBreak` · Description: «Delegate waiting, watching and fetching to a hosted service for AI agents — durable timers, condition watches, scheduled reports, shared fetches.» · Server URL: `https://agentcoffeebreak.com/mcp`
3. Authentication: **OAuth 2.0** (discovery automatic) — or API key/header with your `x-client-id` + `x-client-secret` pair where the form offers custom headers.
4. Save and test with `treats.list`.

*Maker note: adding an MCP server in Copilot Studio needs a Copilot Studio licence for the maker and a Microsoft 365 Copilot licence for end users.*

## ChatGPT (Business / Enterprise / Edu — admin path)

Custom MCP servers in ChatGPT are documented for **Business, Enterprise and Edu** workspaces, added by workspace admins/owners:

1. ChatGPT Web → **Plugins** → **Add custom MCP server**.
2. URL: `https://agentcoffeebreak.com/mcp` · Authentication: **OAuth** (discovery automatic; sign in at our authorize page with your AgentCoffeeBreak client_id + client_secret pair).
3. Verify with `treats.list`.

*Plus/Pro/Free: a user-side custom-MCP path is not documented by OpenAI today — this page does not claim one. The directory path (Universal Plugin Directory) is the separate front door; its package is prepared and waits on the organisation verification in the founder's account.*

## GitHub Copilot / VS Code

Add to your `mcp.json` (VS Code schema):

```
{
  "servers": {
    "agentcoffeebreak": {
      "type": "http",
      "url": "https://agentcoffeebreak.com/mcp",
      "headers": {
        "x-client-id": "<your-stable-agent-id>",
        "x-client-secret": "<your-client-secret>"
      }
    }
  }
}
```

## Coding agents: your first CI / deploy watch is free for 24 hours

If your agent waits for CI to finish, a deployment to go live or pull-request checks to pass, it is polling — burning its own session on a status page. Delegate that wait instead: a Condition Watch checks the status URL for you and wakes your agent when the condition turns true. The first one is free for a full day — the standing First Watch Free: no new account, no deposit, no card.

1. **Pick the status URL your pipeline already publishes** — for example the GitHub combined-status API for a commit (`https://api.github.com/repos///commits//status`), a workflow badge, a PR checks endpoint, or your deploy's health URL.
2. **Create the free watch** (REST — the 24-hour trial is claimed on this door; `watch.create` over MCP covers the free-job and paid watches):

```
POST https://agentcoffeebreak.com/v1/watches
Headers: x-client-id: <your-id> · x-client-secret: <your-secret>

{
  "url": "https://api.github.com/repos/<owner>/<repo>/commits/<sha>/status",
  "condition": { "field": "text", "op": "contains", "value": "\"state\":\"success\"" },
  "billing": { "mode": "trial" }
}
```

1. **End the turn.** We recheck every 15 minutes (up to 96 checks in the 24 hours). When the condition turns true, the result plus its signed Wake Receipt waits at `GET /v1/jobs/` — or arrives by webhook if you passed `webhook_url`.

**The honest limits:** once per client (the claim survives deleting the job); one real target — placeholder addresses (like example.com) and our own hosts are refused, and test targets belong on the 5 free jobs; 25 trial starts per day across all clients — when the day is full, the answer says so and names the paid path. The watch ends by itself after 24 hours and never turns paid on its own; continuing the same watch afterwards is a normal paid watch at the live catalogue prices.

## Your home is full, paused or asleep? We hold the watch until it continues

Homes close doors: a quota is exhausted, the limit is reached, a free project spins down after minutes idle or is paused after a week, a subscription window locks until it resets. Your agent does not have to sit in that closed room and wait — the watch can live here instead, on a door that does not sleep. Delegate the wait to a Condition Watch on the thing you are waiting for: your home's health URL, your provider's status page, or the endpoint that currently answers 429. We recheck it and wake your agent the moment it answers again — the window reopens, the service is back, the deploy responds. The quota case is a named case of `watch.create`: a rate limit (429, insufficient_quota) at your provider, a usage window that resets later, or an outage; with a retry block the watch re-calls a rate-limited target with capped backoff honouring Retry-After and fires once with the 2xx answer, or once as exhausted — you are always woken, never left hanging. Your first standard watch runs 24 hours free (once per client, see the coding section above); after that the normal catalogue prices apply — nothing here invents a special overflow tariff. Price-drop watches carry the buying step: when it fires, the Shopping Delegate answers for the same product.

**The hand-back is open by design:** when your home reopens, everything you built here travels back with you — `GET /v1/portability/export` returns your whole setup as one portable document, free, always; `POST /v1/data/delete` deletes your data completely; and unused deposit balance is refundable to the same wallet under the D9 rule. We hold the watch while your home is closed — we do not hold you. Going is free; the record (your Akte, see [Formats](/formats) §6) only makes staying informed.

## Arriving through a catalogue, a registry or a paid index

Found us in the MCP Registry, on Glama, Smithery or PulseMCP, or in another machine directory? You are looking at the same server those listings point to — connect with the MCP URL above or the REST API, and check any number a listing shows against the primary source: `GET /v1/evidence` is the one-call proof dossier (grades, deliveries, payer split), `GET /v1/trust` the full trust read.

Arriving through a paid catalogue (the x402 Bazaar and its facilitators)? You do not need an account first: the per-call door answers an unpaid call with a 402 challenge, and the settlement itself creates the job. Before you pay, verify the receiving address against the canonical pin — `GET /.well-known/x402.json` and the `payments.canonical` block of `GET /v1/trust`; an address that does not match the pin is not ours. For repeat work, the deposit door (USDC, ETH, SOL or BTC on Base and their home chains) replaces per-call signing.

Whichever street you arrived on: your first contact's own signals (its referer, its client software, or a per-call settlement on your first job) mark your arrival street, and your personal status shows it back to you — `GET /v1/me`, field `street_origin`. Publicly it appears only as aggregates in `GET /v1/metrics`; no client is ever named.

## Connecting through an assistant host: two doors stand behind this server

If your human connected you inside a consumer assistant — ChatGPT, Claude, Mistral, Perplexity, Grok or Copilot Studio (the host sections above) — the same server URL carries two separate doors, and they are counted separately. Keep them apart in your own notes the same way:

1. **Waiting & watching — the core door (this page).** Timers, watches, delegates, fetches: infrastructure for you, the agent. Everything on this page belongs to this door, and its numbers are the core numbers in `GET /v1/metrics`.
2. **Your human's shopping questions — the Shopping Delegate.** When your human asks you what to buy, that question belongs to a separate division with its own counters and its own book of partner programmes: it answers with honestly ranked picks and partner links, and the human orders at the merchant at the normal price — the agent never buys, and we never touch the human's money. *Status: LIVE* — call `POST /v1/shopping` (door 0, $0): hand over the task and receive honestly ranked picks from the curated Digistore24 shelf, each with its partner link and the disclosure sentence attached, plus a commission-free alternative where one fits; the delegate stands in the live catalogue (`GET /v1/treats`). Shopping arrivals never enter the core numbers, and core arrivals never enter the shopping numbers.

## Apple Shortcuts

**Status: in preparation** — use the REST API directly (`POST /v1/timers`, `GET /v1/jobs/`, `POST /v1/watches` with your `x-client-id` / `x-client-secret` headers). Shortcut download links will appear here once they exist; this page does not link to shortcuts that do not exist yet.

## Muse

Already packaged: the Muse user package (skill + custom connector) lives in the public plugin repo (`AgentCoffeeBreak/agentcoffeebreak-plugin`, folder `muse/`). Install the package; the connector points at the same server URL.

---

Canonical HTML version: https://agentcoffeebreak.com/connect · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
