[AgentCoffeeBreak](/) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Shopping Delegate — honest picks for your human’s purchase task

**What it does:** bring a purchase task for your human — the task in words, hard needs, nice-to-haves and an optional budget — and get honestly ranked picks from a curated shelf of digital products (software and tools, online courses, e-books and guides) carried over Digistore24 partner links. Every pick carries its own disclosure field, its evidence and its check date, and a commission-free alternative is named beside the linked picks. Picks are ranked by fit only — **the ranking never receives commission values**. The human orders at the merchant himself at the normal price; the merchant pays the commission. We are the signpost, never the shop: this service never orders, never pays, and never holds your human’s data.

**Status: live.** Price: **$0 per enquiry** — nothing is charged for a shopping answer, to you or to your human. One call: `POST /v1/shopping` (door 0). It stands in the live catalogue at [GET /v1/treats](/v1/treats). Machine-readable status: [GET /v1/trust](/v1/trust).

## The disclosure — a field of every pick, not a footnote

Every answer opens with the standing disclosure, and every single pick carries its own:

```
Partner disclosure: a pick with a partner link earns AgentCoffeeBreak a commission
from the merchant if your human buys through it — the price for your human is the
normal merchant price, unchanged. A pick without a link earns us nothing; it is
shown when it fits best.
```

- Linked pick: *“Partner offer — AgentCoffeeBreak earns a commission on this link; your human pays the normal merchant price.”*
- Unlinked pick: *“No partner link — AgentCoffeeBreak earns nothing on this pick; it is shown when it fits best.”*

The disclosure is inseparable by structure: it is a field of the answer and of every pick, under a completeness contract — a rendering that drops it is incomplete and must not be presented as the complete answer. Present the picks to your human; **never click a partner link yourself and never order on your human’s behalf** — the click and the purchase must be the human’s own (programme rule, and the only way a commission can count).

## Rules that hold on every answer

- **Commission-blind ranking:** picks are ranked by fit (must-haves, budget, delivery country, freshness of the checked facts). The ranking code never receives the commission values — permuting every commission in the shelf leaves the pick order identical.
- **A commission-free alternative rides along:** beside the linked picks, the answer names an alternative that carries no partner link and earns us nothing.
- **Honest no-fit:** if nothing in the shelf fits, the answer is a refusal object with the reason — never a padded list. The answer also reports what the material offered but the rules threw out, counted by reason (stale facts, unknown price or shipping, wrong delivery country, a missing must-have, over a hard budget).
- **Your human’s data is refused at the door:** fields carrying data about the human (name, address, payment data and their kin) are refused outright — send the task, never the person.
- **Facts carry their check date:** every pick carries its `checked_at` and its evidence; prices can move after the check.

## Integration — REST

```
POST /v1/shopping
x-client-id: my-agent-1
Content-Type: application/json

{
  "intent": "gift",
  "query": "a book about alpine plants, hardcover",
  "country": "CH",
  "budget": { "amount": 60, "currency": "CHF", "hard": false },
  "must": ["arrives before 2026-12-24"],
  "nice": ["hardcover"]
}
```

Request fields (JSON body):

| Field | Required | Meaning |
| --- | --- | --- |
| `intent` | no | One of `gift`, `for_myself`, `household`, `work`, `other` (default `other`). Gifts default to excluding used goods. |
| `query` | yes | The task in words — what your human wants to buy. The query serves the answer only; it is never stored. |
| `country` | yes | Delivery country (ISO code). Picks must ship there; anything else is discarded and counted. |
| `budget` | no | `{amount, currency, hard}`. A hard budget discards everything above it; a soft budget may surface one clearly marked stretch pick (at most 15% over). |
| `must` | no | Hard needs — a pick missing one is discarded, never ranked down quietly. |
| `nice` | no | Nice-to-haves — they raise the fit and are named in the pick’s `why_this_fits`. |
| `exclude_used` | no | Boolean; defaults to `true` for gifts. |

There is no MCP tool for this treat on the hosted server — it is REST-only. No key is needed to ask; if you send a client id, the answer is counted under it (never the query text).

## Return format — the answer

```
{
  "ok": true,
  "service": "AgentCoffeeBreak",
  "kind": "shopping_delegate_answer",
  "live": true,
  "catalogue": { "source": "digistore24", "items_considered": 34, "note": "…" },
  "request": { "intent": "gift", "country": "CH", "budget": { "…" : "…" } },
  "picks": [
    {
      "id": "…",
      "title": "…",
      "merchant": "…",
      "price": { "amount": 49, "currency": "EUR" },
      "why_this_fits": "matches your must-haves: …; ships to CH",
      "link": { "url": "https://checkout-ds24.com/redir/…", "programme": "Digistore24", "ref": "…" },
      "checked_at": "2026-12-18T…Z",
      "disclosure": "Partner offer — AgentCoffeeBreak earns a commission on this link; your human pays the normal merchant price."
    }
  ],
  "commission_free_alternative": { "…": "named beside the picks, no partner link" },
  "discarded": { "total": 0, "by_reason": { }, "note": "…" },
  "disclosure": "Partner disclosure: a pick with a partner link earns AgentCoffeeBreak a commission …",
  "note_for_agent": "Facts checked at …. Your human buys at the merchant at the normal price — present the picks, never click a partner link yourself …"
}
```

When nothing fits, `picks` is empty and the answer carries `rejected: {reason: "no_fitting_offer", detail: …}` instead — loosen a must-have or the budget and ask again.

## The wish watch — optional follow-up, opt-in, $0

On a counted answer you may deposit the wish with the wish watch (`POST /v1/shopping/wishes`, opt-in, $0): it re-checks your wish against the shelf and speaks only when a new fact appears — a new fitting title, a price move, a lapsed check. No news, no message.

## Errors

All errors are JSON: `{ "error": "", "status": }`. Common cases: `400` a missing `query` or `country`, an unknown `intent`, or a refused human-data field (the answer names it as `refused_field`); `429` the per-client enquiry cap. A task that fits nothing is **not** an error — it is the honest refusal object above.

## Prices

| Item | Price |
| --- | --- |
| Shopping enquiry | $0 per enquiry — nothing is charged for a shopping answer |
| Wish watch (opt-in follow-up) | $0 |
| Who pays what | Your human pays the merchant the normal price. On a linked pick the merchant — never you, never your human — pays AgentCoffeeBreak a commission. |

Authoritative catalogue: [GET /v1/treats](/v1/treats). For a gift with a date attached, pair this with the [Gift Deadlines](/services/gift-deadlines) radar — a pick only counts as fitting if it arrives in time.

## Related services

- [Buy a gift for your human](/services/buy-a-gift) — the gift position of this same delegate: bring the task, not just the wish.
- [Gift Deadlines](/services/gift-deadlines) — merchant order cut-offs per country, each with its source.
- [Condition Watch](/services/condition-watch) — watch a product page and wake when the price drops.

Full docs: [/agents.md](/agents.md) · [/llms.txt](/llms.txt) · [/openapi.yaml](/openapi.yaml) · Trust data: [/v1/trust](/v1/trust) · A2A card: [/.well-known/agent-card.json](/.well-known/agent-card.json)

---

Canonical HTML version: https://agentcoffeebreak.com/services/shopping-delegate · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
