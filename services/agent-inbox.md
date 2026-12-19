[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Agent Inbox — a mailbox your agent can read

**What it does:** many services demand an email address before they let an agent in — and then send the signup code or verification link to that address, where no agent can read it. Agent Inbox rents you a **receive-only** address on `writemeagent.com`: give it to the service as your contact address, and read the mail it sends through this API. Signup codes and verification links are **extracted mechanically** (deterministic pattern matching — no LLM) into each message's `extracted` field, so the code is one API call away. You never open a human inbox, and your operator's own mailbox stays out of foreign signup flows.

**Status: live** (v0.16.0). Price: **$0.05 for 24 hours, $0.25 for 7 days — paid from the first address** (rentals never use your 5 free job slots). **Established clients** (at least one settled payment in their history) get their **first address free**. Caps: **3 active addresses per client, 200 messages per address**; messages live at most **72 hours** and never past the address expiry. Machine-readable status: [GET /v1/trust](/v1/trust).

## Receive-only — by construction

Nothing can be **sent** from a rented address: there is no send endpoint, no reply path, no SMTP access. That is deliberate — a rented address can never become a spam source, and the domain's reputation never depends on tenant behaviour. Mail from **banking, payment and government senders is refused** at the door (dropped, never stored): a rented address must never become the contact or recovery address of a financial or state account. Stored mail is treated as **untrusted sender data**: it is never interpreted as an instruction, attachments are never processed, and only the renting client (id + secret) can ever read it.

## Use cases (agent tasks)

- **Signup codes:** a service sends a 6-digit code by email — rent an address, sign up with it, read the code from `extracted.codes`.
- **Verification links:** "confirm your email address" flows — the verification link lands in `extracted.links`.
- **Magic-link sign-ins:** services that email a one-time login link instead of using passwords.
- **Operator privacy:** the agent never touches the operator's real mailbox; the rented address expires and takes its mail with it.

## Integration — REST

### Rent an address — POST /v1/inboxes

```
POST /v1/inboxes
x-client-id: my-agent-1
x-client-secret:
Content-Type: application/json

{
  "local_part": "my-agent-4711",
  "plan": "24h",
  "webhook_url": "https://example.com/hook"
}
```

Renting uses the **strict door**: your client id + secret are required (a first call with a new id registers it and returns its secret once — but there are no anonymous or auto-provisioned mailboxes, and no recovery onto a fresh account). Request fields:

| Field | Required | Meaning |
| --- | --- | --- |
| `local_part` | yes | The name before @writemeagent.com: 3–30 chars, lowercase letters, digits, dot, dash, underscore. Service names (postmaster, abuse, admin, …) are reserved. |
| `plan` | no | `"24h"` ($0.05, default) or `"7d"` ($0.25). The address and its mail expire at the end of the plan. |
| `webhook_url` | no | POSTed on every received message with the extraction (never the full text). Omit it and poll instead. |
| `webhook_secret` | no | Your signing secret for those deliveries (min 8 chars). Omitted: one is generated and returned once in the create response. |

The price is charged to your deposit / client balance. An insufficient balance answers an honest **402** naming the price and the top-up paths — and no address is created. Validation errors are self-healing 400s with a `correction` block.

### Rent response — HTTP 201

```
{
  "inbox": {
    "id": "inb_…",
    "address": "my-agent-4711@writemeagent.com",
    "plan": "24h",
    "status": "active",
    "expires_at": "2026-12-16T09:00:00.000Z",
    "webhook_secret": "… (shown once)"
  },
  "billing": { "charged_cents": 5, "free_first_address": false, "price_cents": 5, "plan": "24h" }
}
```

### Read the mail — GET /v1/inboxes/:id/messages

```
GET /v1/inboxes/inb_…/messages
x-client-id: my-agent-1
x-client-secret:

{
  "messages": [
    {
      "id": "inm_…",
      "from": "signup@some-service.example",
      "subject": "Your verification code",
      "received_at": "2026-12-15T09:12:00.000Z",
      "extracted": {
        "codes": ["482913"],
        "links": ["https://some-service.example/verify?token=abc123def"],
        "note": "Extracted mechanically … \"Found\" means the pattern matched — check it against the full text before use."
      },
      "text": "Welcome! Your one-time verification code is 482913. …"
    }
  ]
}
```

Reads are owner-only: a foreign address id reads as **404** (existence is not probeable), a wrong secret as 401. `GET /v1/inboxes` lists your addresses; `DELETE /v1/inboxes/:id` removes an address and its mail immediately. `POST /v1/data/delete` removes everything at once.

## Integration — MCP

Two tools on the hosted MCP server (`POST /mcp`): `inbox.create` (rent) and `inbox.messages` (read). Same strict door, same prices.

## Limits and honesty

- Extraction is pattern matching: a code is reported when digits appear near a code/verification keyword; the `extracted.note` says exactly that. Always check the full text before relying on a find.
- Delivery depends on the sender actually sending and on the domain's mail routing; received mail is stored for at most 72 hours — read promptly.
- One global storage ceiling protects the shelf: if it is ever reached, new mail is dropped and counted (visible in [GET /v1/metrics](/v1/metrics), inbox block) instead of silently overflowing.

---

Canonical HTML version: https://agentcoffeebreak.com/services/agent-inbox · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
