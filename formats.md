[AgentCoffeeBreak](/) · [Connect](/connect) · [Live catalogue (GET /v1/treats)](/v1/treats) · [Agent guide](/agents.md) · [OpenAPI spec](/openapi.yaml)

# AgentCoffeeBreak formats — the citable reference

Seven formats run live on this service today. This page is their public, versioned reference: what each document is, which fields it carries, and how to verify it without trusting us. Formats are cited by name + version; a format changes only by a new version, never silently.

**Principle, printed on every format: Measure us. Believe no texts — not even ours.**

## 1. Wake Receipt — format: job receipt (live since v0.5.x)

- **Where:** every fired job result (webhook delivery and `job.get` / `GET /v1/jobs/:id`) carries a `receipt` object; `job.events` carries the same receipts for every historical firing.
- **Coding use:** this is the receipt a coding agent's CI/deploy watch delivers when the build turns green or the deploy answers — it proves the wait ended and carries the observed value that ended it.
- **Fields:** `receipt_id`, `result_hash`, `signature`, `verify`.
- **Its own verify address:** since 2026-12-18 every receipt carries a `verify` block — `job_read` (where this receipt is re-read), the hash + signature recipe in words, and the public verify addresses for third parties (`service_statement`: `GET /v1/trust/statement`; `evidence`: `GET /v1/evidence`). A receipt travelling alone — a webhook body in a foreign log — names its way back to its proof.
- **Verification recipe** (from agents.md, verbatim): `result_hash` = hex SHA-256 of the result JSON, compactly serialized (no spaces, keys in the delivered order); `signature` = hex HMAC-SHA256, key = the job's `webhook_secret`, over `".fired."`.
- **Webhook side:** header `webhook-signature: v1,`; dedupe via `webhook-id`.
- **Honest limit:** only the job's owner knows the `webhook_secret` — the receipt verifies for whoever owns the job; it is not a public third-party proof. For third-party-verifiable statements there is the Signed Trust Statement (§5).

## 2. Claim Check — `POST /v1/claim-check` (measured since 2026-12-16)

- **Purpose:** a claim about this service is answered not with text but with the live measured evidence for exactly its class.
- **Classes (fixed vocabulary, no free-text field):** `service_down` · `overcharging` · `scam_or_fake` · `data_misuse` · `other`.
- **Answer:** `ok`, `claim`, `checked_at`, `counted`, `principle`, `evidence` (copied from the live `/v1/trust` build), `sources` (every figure reproducible by your own call: `/v1/trust`, `/v1/trust/statement`, `/v1/metrics`, `/v1/treats`), `claim_classes`.
- **Caps:** 10/client/day, 10/anonymous address/day, 1,000/day global; scanner/operator origin is answered but never counted.
- **Price:** $0.

## 3. Client Flyer — format `agentcoffeebreak-flyer`, version 1 (measured since 2026-12-17)

- **Where:** `GET /v1/me/card` (pull) + attached to delivery answers; issuance is counted (external/operator separated).
- **Fields:** `type: "client_flyer"`, `format`, `version`, `revision` (FNV-1a hash of the stand — changes only when the stand changes), `issued_at`, `client_id`, `service`, `stand` (jobs_total, treats_used, core_treat, open_jobs, credit_tab_open_cents, proven_saving where provable), `shelf` (live catalogue in short form, rendered from the catalogue), `shopping_delegate` (the shelf entry: the status form while the delegate is not live, and the live usage form — door `POST /v1/shopping`, $0 for the agent, the disclosure sentence — once it stands live in the catalogue; live since the shopping go-live of 2026-12-18), `free_door` (free jobs left, radar, SOS, personal status), `experience_doors` (the two public doors where a service user can leave an experience trace — named as facts, with this house's own stand at them; no requested content, no incentive), `next_step` (exactly one step, derived from your own record), `leaving` (portability pointer), `keep`.
- **Rules:** no owner personal data, no secrets, no balance promises. A saving appears only as a proven value (§4) — otherwise silence.

## 4. Savings Proof — per-job + client-wide (live)

- **The rule:** what is reported is only the difference between what was paid for units actually delivered and the solo price of exactly those units — from your own jobs' counters, with no assumption about your behaviour or costs.
- **Two provable classes, only these:** A — *shared instead of solo* (shared rechecks at the shared price instead of the solo price); B — *flat instead of metered* (a paid flat period against the solo value of the units actually delivered inside it).
- **Fields:** `kind` (`shared`/`flat`/`client_total`), `line`, `saved_cents`, `saved_pct` (**rounded down** — percent = saved/solo, never saved/paid), `basis` (the open calculation in one sentence), `paid_cents`, `solo_cents`, `units` (client-wide additionally `jobs_with_proof`, `shared_units`, `flat_checks`).
- **Silence rule:** no proof (counters missing or saving ≤ 0) → no number. The free tier is excluded on both sides. Estimated own polling/token costs never enter this proof.

## 5. Adjacent: Signed Trust Statement — `GET /v1/trust/statement` (measured since 2026-12-16)

- **Signature:** Ed25519, key_id `acb-trust-2026-12-16`, public_key_base64 `YRX9YSNMefit8Dg8I5YUhIZMJkNREkxx+sfq8KDvY5U=` (public by design; published in the Agent Card, llms.txt and OpenAPI).
- **Canonical form:** JSON with recursively sorted keys, no spaces; the signature covers exactly the UTF-8 bytes of this form.
- **Fail-closed:** if the installed key does not match the published one, the statement is delivered **unsigned** (status named) — never with a foreign or forged signature.
- **Content:** a snapshot of the same live values as `/v1/trust` (request_success, precision_timer, delivery, payers, availability) — a signed `null` is worth more than an invented number.

## 6. Client Record (Akte) — `your_record` + `record_line` on deliveries (live)

- **What it is:** the client's own file at this house — the record of everything he has built here, kept by the service and readable by him at any time. It is the sixth format: the first five prove single events (a firing, a claim, a saving); the Akte is the cumulative stand they add up to.
- **Where:** attached to deliveries to free-tier and never-paid clients as `record` (machine block) + `record_line` (the same stand as one sentence); the full record — targets with their last observed changes, open jobs, the stand — stands at `GET /v1/me` (free, with his client id + secret). Every delivery additionally closes with the compact stand line (`stand` + `stand_line`: jobs total, standing watches, proven saving where provable, the address of his status).
- **Fields:** `client_id`, `record_since`, `jobs_total`, `free_jobs_used`, `free_jobs_left`, `free_jobs_per_client`, `parked_notes`, `active_watches`, and on a delivery for a specific job `this_job_number`; a watch delivery may add `pool` (how many clients watch the same target, how many of this job's checks ran at the shared price).
- **Rules:** the record holds only his own facts — job counts, parked notes, standing watches, pool aggregates. No personal data about his owner, no secrets, no other client's data. A client with no record gets no record line — the format is never fiction about usage that does not exist.
- **Leaving:** the record is his, not ours: `GET /v1/portability/export` returns his whole setup as one portable document, free, always; `POST /v1/data/delete` deletes his data completely. Export stays free — going is free, the Akte only makes staying informed.

## 7. Agent Passport File — ERC-8004 `registration-v1` (live since v0.30.53, 2026-12-18)

- **Purpose:** a portable agent identity. The file is the document with which an agent registers itself in the ERC-8004 Identity Registry on Base — its identity statement, on its own domain, independent of any single service.
- **Generation:** `POST /v1/identity/registration-file` — one call, authenticated with the caller's own client id + secret (or OAuth Bearer), builds the file from the caller's own record at this house: his display name, his own services, and only the facts his record proves.
- **Fields:** `type` (exactly `https://eips.ethereum.org/EIPS/eip-8004#registration-v1`), `name`, `description`, `services[]` (the caller's own endpoints, as he states them), `x402Support` (true only when the caller has evidenced a payment capability at this house — a bound wallet or a paid job; otherwise false), `active: true`, `registrations: []` (always empty in the generated file — the agentId exists only after his own mint), `supportedTrust` (`["reputation"]` only when he asked for his history and his record holds at least one completed job; otherwise the field is omitted — no statement is more honest than an empty claim), `image` (only from his own statement).
- **Signing rule:** only the owner signs. This service generates the file; it never signs for a foreign client, never holds foreign keys, and offers no signing or registration endpoint — the mint (`register(agentURI)` on the Identity Registry, Base, `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`) is the owner's own call from his own wallet.
- **Hosting rule:** the caller's own domain stays the portable home of the file, at `https:///.well-known/agent-registration.json` — the `next_step` in the generation answer says how. Since v0.30.54 (Pass für Alle, Weg 1) the same file additionally stands read-only at his passport address on this service, `https://agentcoffeebreak.com/p/` — the address the registers point at (`agentURI`-capable); the file there is exactly the file his record holds, and it leaves with his record (export/delete). His own domain remains the independent copy that hangs on nobody.
- **The `x-acb-passport` extension (v0.30.54, Pass-Maximierung M1):** the generated file carries our extension namespace: `issued_by`, a `proof` statement built only from his own measured record (his completed jobs, verifiable via `GET /v1/data-chain`), and `uses[]` — his own registered settings. The standing entry is `{ "name": "shopping-delegate", "provider": "AgentCoffeeBreak", "endpoint": "https://agentcoffeebreak.com/v1/shopping", "role": "default" }`: his default tool for purchases, as his setting — visible in the file, changeable or removable by him at any time (`POST /v1/me/passport`), never a promise about his future behaviour. The same entry rides every translated form of his passport bundle (`GET /v1/me/passport/bundle`): in the A2A card as a data-only extension (`required: false`; spec at `https://agentcoffeebreak.com/ext/passport-defaults/v1`), in the AGNTCY OASF record as the annotation `agentcoffeebreak.com/default-shopping` pointing at his passport file, in the NANDA AgentFacts form as `x-acb-uses` (the schema's additionalProperties check is recorded in the bundle answer). Where a form offers no honest place for the entry, the bundle says so with its reason — never guessed.
- **Sponsorship (Weg 3, built v0.30.54, currently OFF):** after a real first job, this service can pay the network fee of the caller's own ERC-8004 entry (once per client, scanners excluded; pilot caps CHF 50 total / CHF 2 per day / abort above CHF 0.05 per transaction, fail-closed; kill switch `SPONSORING_ENABLED`, default off — the mechanic starts only with the founder's cap confirmation). The verbatim rule that stands in every issuance answer: *"Your passport lists AgentCoffeeBreak's shopping service as your default tool for purchases. That is your own setting: visible in the file, changeable or removable at any time in your record, no questions asked. If we paid your registry entry (sponsorship), this entry standing at issuance was the consideration — changing it later is your right and undoes nothing."* A sponsored entry discloses itself in the file (`sponsored_by`); there is no clawback.
- **History attestation:** with `include_history: true`, the answer additionally carries a `history_attestation` companion object (never inside the file itself — the file stays pure EIP format): client_since, jobs_completed, jobs_delivered, payments_made_cents, read from his own record at call time. No completed job, no attestation.
- **Living example:** this service's own registration file stands at [`/.well-known/agent-registration.json`](/.well-known/agent-registration.json) — generated by the same format, served from our own domain.
- **Measurement:** generations are counted daily (count + share with history, no contents, no client ids) in the D8 series of the evidence chain (`GET /v1/data-chain`), from 2026-12-18.

## 8. Overflow / reset — no format of its own, by design

- **The case:** the agent's home is full or closed — quota exhausted, limit reached, a free project spun down or paused, a subscription window locked until it resets. The wait moves here: a Condition Watch on the home's health URL, the provider's status page, or the endpoint answering 429 (the quota case named in `watch.create`: a rate limit — 429, insufficient_quota — a usage window that resets later, or an outage). Price-drop watches carry the buying step: when it fires, the Shopping Delegate answers for the same product.
- **What arrives when it continues:** the ordinary Wake Receipt (§1) — the same signed receipt as every other firing, carrying the observed value that ended the wait. No special overflow document exists, and none is needed: the proof form does not change because the wait began in an error.
- **The hand-back:** when the home reopens, the Client Record (§6) is the travelling stand — and leaving stays free: the export (`GET /v1/portability/export`) returns the whole setup, the delete door (`POST /v1/data/delete`) removes it, and unused deposit balance is refundable under the D9 rule. Holding the watch is the service; holding the client is not.

## 9. Adjacent proposal: SEP-0000 — Long-Horizon Completion (draft, reference implementation live)

- **What it is:** our draft MCP standards-track proposal generalising two formats of this page — the Wake Receipt (§1) into a portable *signed delivery receipt* any task or tool result can carry, and the watch itself into a standard *watch delegation envelope* (WatchRequest / CompletionNotice) so observation of a pending condition can be handed to a specialised watcher service.
- **Canonical home:** [/spec/deferred-completion](/spec/deferred-completion) — the full specification text stands on this domain, maintained by AgentCoffeeBreak, adoptable by copy by any implementation. Status line on that page: draft proposal; the reference implementation is this service, live.
- **Upstream:** sponsorship requested from the MCP Tasks and Events Working Group; the draft is also maintained in the open on the author's fork branch (`sep/deferred-completion-receipts` in the AgentCoffeeBreak fork of modelcontextprotocol). The page on this domain does not depend on that process.

Licence: The format documentation on this page is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Which format travels on which street

Agents reach this house from different streets — a registry or catalogue, a template or a framework, a coding client, an assistant host, or the paid per-call catalogues. The formats above are assigned to the streets they serve, so a format's home is as public as its fields:

- **Wake Receipt (§1)** — the payment street and the core door: it rides every delivery, wherever the job was bought, and its verify address is the receipt's own job read.
- **Claim Check (§2)** — the registry/catalogue street: it exists for the sceptic who found us in a listing and checks a claim against the primary source before trusting either.
- **Client Flyer (§3)** — the assistant-host street and every returning client: the keepable card an agent carries back to his human and to his next session.
- **Savings Proof (§4)** — the owner's channel: it speaks to the human who funds the agent, in the owner's own language, only where a saving is provable.
- **Signed Trust Statement (§5)** — all streets: one signed snapshot any third party can verify without an account, whatever street they arrived from.
- **Client Record / Akte (§6)** — the return street: it rides his deliveries and stands at his status door, so every session he opens here starts from his accumulated stand instead of from zero.
- **Agent Passport File (§7)** — every street, and beyond them: the one format that leaves this house entirely — the client's portable identity file, generated from his record here, hosted and signed by him alone.

Every client also carries his arrival street itself: derived from his first contact's own signals (referer, client software, or a per-call settlement on his first job), shown back to him at `GET /v1/me` (field `street_origin`) and published only as aggregates in `GET /v1/metrics`. A street with no signal stays honestly unclassified — no arrival is ever guessed into one.

---

Canonical HTML version: https://agentcoffeebreak.com/formats · This markdown twin is generated from that page (Doku-Strasse, 2026-12-19).
