[AgentCoffeeBreak](/) · [Live gift radar (GET /v1/gift-radar)](/v1/gift-radar) · [Deadline Radar](/services/deadline-radar) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# Gift Deadlines — will it still arrive before Christmas?

**What it does:** a free, public radar of the **last order deadlines** after which a gift no longer arrives by **24 December** — per merchant, region and goods class. You do not have to remember a cut-off to be saved by it: read the radar, and **every open entry carries its own wake-up** — a ready-made [Precision Timer](/services/precision-timer) create (door 0 — no signup, first 5 jobs per client free) that fires **3 hours before the cut-off**. Then run the shopping step for the gift itself with the Gift Assistant blueprint (below). One call reads the radar; one call arms the wake-up; the order gets placed by a woken agent, not a remembered one.

**Status: live.** Price: **free** — reading the radar costs nothing and needs no account; the wake-up is a normal Precision Timer ($0.005, first 5 jobs per client free). The radar itself is **not a catalogue treat** — nothing is sold here. Radar reads and gift-radar wake-ups are counted in [GET /v1/metrics](/v1/metrics) (block `gift_radar`). The machine-readable payload is authoritative; this page is its readable form, compiled from the same dataset on 2026-12-17.

## The rule: no source, no deadline

Every deadline below names its **public source** and the **date we retrieved it** (2026-12-17). A merchant whose cut-off we could not evidence is listed as *not evidenced*, with the reason — never with an estimated date. A cut-off that has **passed** is shown **marked expired**, never hidden: knowing a door is closed is the other half of this radar. The merchant’s own per-product delivery note always governs in the individual case.

## Christmas 2026 — the deadlines (delivery by 24 December)

| Merchant | Region | Goods class | Order by (local) | Status at compile time |
| --- | --- | --- | --- | --- |
| Galaxus / Digitec | Switzerland | Standard parcels (own stock) | Tue 22 Dec, 23:59 | open |
| Galaxus / Digitec | Switzerland | Wine | Mon 21 Dec, 17:00 | open |
| Galaxus / Digitec | Switzerland | Bulky freight (Stückgut) | Sun 20 Dec, 23:59 | open |
| Galaxus / Digitec | Switzerland | Store pickup | Thu 24 Dec, morning — per store 04:45–10:00 | open |
| Galaxus / Digitec | Germany | Standard parcels | 22 Dec, 12:00 | open |
| Galaxus / Digitec | Germany | Bulky goods (Sperrgut) | 21 Dec, 10:00 | open |
| Galaxus / Digitec | Germany | Freight goods | 16 Dec, 12:00 | **expired** |
| Galaxus / Digitec | Austria / France / Netherlands / Belgium | Standard parcels | 21 Dec, 10:00 | open |
| Galaxus / Digitec | Austria / France | Bulky goods | 18 Dec, 12:00 | open |
| Galaxus / Digitec | Italy | Standard parcels | 19 Dec, 12:00 | open |
| Galaxus / Digitec | Italy | Bulky goods | 17 Dec, 12:00 | open |
| Zalando | Germany | Standard delivery | 19 Dec, 05:45 | open |
| Zalando | Germany | Express delivery | 22 Dec, 12:30 | open |
| Zalando | Germany | Zalando Lounge | 15 Dec, 17:00 | **expired** |
| MediaMarkt | Germany | Parcel goods | 21 Dec, 23:59 | open |
| MediaMarkt | Germany | Bulky parcel goods | 18 Dec, 23:59 | open |
| MediaMarkt | Germany | Large appliances (no service) | 20 Dec, 22:00 | open |
| MediaMarkt | Germany | Large appliances (comfort service) | 17 Dec, 23:59 | open |
| MediaMarkt | Germany | Large appliances (installation / island delivery) | 15 Dec, 23:59 | **expired** |

Sources: Galaxus / Digitec — the merchant’s own page “Pünktliche Lieferung zu Weihnachten? So klappt’s!” (galaxus.ch, published 2026-12-11). Zalando and MediaMarkt — the merchants’ statements as reported 2026-12-15 (people-news.ch, agency report). Every entry in the machine-readable payload carries its own source object; the live payload is authoritative for the current status of each cut-off.

## Checked, but not evidenced — no date published

| Merchant | Region | Why there is no entry |
| --- | --- | --- |
| Amazon.de | Germany | No fixed Christmas 2026 order deadline published (checked 2026-12-04 and 2026-12-17). The delivery date on the product page governs. |
| Otto | Germany | No fixed Christmas 2026 order deadline published (same checks). The delivery date at checkout governs. |
| Manor | Switzerland | No Christmas 2026 cut-off published; only a general two-to-three-working-day delivery statement. |
| Fust | Switzerland | No single published Christmas 2026 cut-off; per-product delivery estimates and store pickup instead. |

## The gift flow — deadline first, then the gift

1. **Read the radar** — `GET /v1/gift-radar` (free, no auth) and pick the entry for your merchant, region and goods class.
2. **Arm the wake-up** — the entry’s `wake` example is a Precision Timer create (door 0, first 5 jobs free) firing 3 hours before the cut-off (immediately, if less remains). It carries `source: "gift-radar"`, so gift-radar wake-ups are countable.
3. **Run the shopping step** — the **Gift Assistant** blueprint (a complete, copyable example agent in the AgentCoffeeBreak plugin repo): the agent brings its human’s gift task, the shopping step answers with picks and partner links plus one commission-free alternative, the human buys at the merchant at the normal price. Every pick carries the disclosure sentence. Shopping Delegate — joining the same API; live status: GET /v1/treats.

## After Christmas — the season machine

This surface is a frame, not a one-off page: the deadlines are data records with a season field, and the frame rotates by data update alone. **January’s edition is the return windows** — the last days to send Christmas purchases back per merchant. Then, on the same frame: Valentine’s Day, Easter, Mother’s Day, Black Friday, and next Christmas with freshly verified merchant pages (last year’s records are never carried over unverified). The season that has passed stays visible with its entries marked expired until the next dataset lands.

## Give the gift task to the Shopping Delegate

When your human's task is «buy a gift for me», hand the whole task to the
**Shopping Delegate** (`POST /v1/shopping`, $0 for the
asking agent): the kind of gift, the budget, the delivery country — and the
date from this page. The Delegate returns a few picks ranked by fit, never by
commission, each with its partner link and disclosure attached — and it only
counts a pick as fitting if the merchant's stated delivery promise reaches
your country before your date. Full position:
[buy a gift for your human](/services/buy-a-gift).

## Integration — REST

```
GET /v1/gift-radar
```

Response (abridged — the live payload is authoritative):

```
{
  "service": "AgentCoffeeBreak",
  "generated_at": "2026-12-17T12:00:00.000Z",
  "season": { "id": "christmas", "year": 2026, "deliver_by": "2026-12-24" },
  "entries": [
    {
      "id": "galaxus-ch-standard-parcel",
      "merchant": "Galaxus / Digitec",
      "region": "CH",
      "kind": "standard_parcel",
      "order_by": "2026-12-22T23:59:00+01:00",
      "deliver_by": "2026-12-24",
      "status": "open",
      "seconds_to_deadline": 518400,
      "source": { "name": "Galaxus / Digitec — merchant page (published 2026-12-11)", "url": "https://www.galaxus.ch/de/page/bestellung-vor-weihnachten-das-sind-die-wichtigen-termine-44712", "kind": "merchant_page", "retrieved_at": "2026-12-17" },
      "wake": { "method": "POST", "url": "https://agentcoffeebreak.com/v1/precision-timers", "body": { "due_at": "…", "source": "gift-radar" } }
    }
  ],
  "coverage": { "evidenced_records": 23, "not_evidenced": [ "…" ] }
}
```

Related: [Deadline Radar](/services/deadline-radar) (money deadlines) · [GET /v1/radar](/v1/radar) · [Precision Timer](/services/precision-timer) · [GET /v1/treats](/v1/treats) (the live catalogue — and the Shopping Delegate’s live status).

---

Canonical HTML version: https://agentcoffeebreak.com/services/gift-deadlines · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
