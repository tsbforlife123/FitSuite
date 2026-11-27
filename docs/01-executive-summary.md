# Executive summary

**Factstone is the black box for autonomous machines.** It's a neutral, tamper-evident record of everything an AI agent (and later a robot, drone or vehicle) does, which customers, insurers, auditors and courts can verify without trusting the machine's owner.

## The problem

Software agents now issue refunds, file claims, change records, send email and buy things on people's behalf. Robots are moving into warehouses and homes. When one of them gets something wrong, three questions come up at once. What exactly happened? Was the machine allowed to do it? Who pays?

Today the only answer is the operator's own logs. The operator can edit them, nobody else can check them, and they rarely capture what the machine actually saw and decided. So:

- **Enterprise buyers stall deals.** Security reviews ask AI vendors to prove what their agents do with customer data, and the vendors can't.
- **Insurers back away.** In January 2026 the body that writes standard US policy forms (ISO) published generative-AI exclusions for liability policies, and carriers keep filing more. You can't price what you can't see.
- **Disputes have no referee.** When an agent buys the wrong thing, liability between the user, the merchant, the card issuer and the agent platform is, in Worldpay's words, "still being written."
- **Regulators require records that nobody can prove are complete.** The EU AI Act's logging rules for high-risk systems apply from December 2027. FINRA's 2026 oversight report warns that AI agents and AI-generated communications fall under supervision and recordkeeping rules.

## What we build

1. **Recorder.** A one-line SDK, OpenTelemetry collector and MCP gateway. It captures every model call, tool call, approval and outcome.
2. **Ledger.** An append-only Merkle log. Each action is signed with the customer's own key, independently witnessed and timestamped, so edits, deletions and backdating get caught.
3. **Replay.** Investigate any run step by step: what the agent saw, what policy allowed, what it did.
4. **Evidence links and Receipts.** Share a verifiable record with a customer, an insurer or the other side of a transaction. Redact sensitive fields without breaking the proof.
5. **Console.** A free place for relying parties (anyone who needs to trust the record: buyers, insurers, auditors) to verify evidence and watch all their vendors' agents in one view.
6. **Open-source verifier.** Anyone can check an evidence bundle offline. *Don't trust us. Verify.*

Privacy is built in. Payloads are encrypted with keys the customer holds, and a hash-only mode keeps raw data inside the customer's own cloud. We prove a record is intact without being able to read it.

## Why we win

- **Value for one customer first.** Our first buyer is an AI vendor trying to pass enterprise security reviews. Their customer is the relying party, so one shows up with every sale. Vanta used this playbook for SOC 2 and passed $300M ARR in April 2026.
- **Then a network.** Every shared evidence link brings a relying party into the free Console. The more buyers, insurers and auditors accept Factstone records, the more vendors need them.
- **Neutral by design.** We don't sell models, clouds, agents or debugging tools. Observability tools and control planes belong to the operator. Evidence has to come from a third party.
- **Open standards, our implementation.** We build on IETF SCITT/COSE receipts and OpenTelemetry, and open-source the SDKs and verifier. The open format becomes the default, and we're the best place to run it. Chainguard grew up around Sigstore the same way.

## The opportunity

IDC expects AI spending, driven by agents, to reach **$1.3 trillion in 2029**. If trust infrastructure takes even 0.5–1% of that, it's a $6–13B market by 2029, before robots and insurance. The closest analogs are large companies:

- **Axon** (police body cameras plus Evidence.com) made $2.8B in revenue in 2025.
- **Cloudflare** made $2.17B from 332,000 paying customers.
- **Vanta** passed $300M ARR.

Details: [Market](05-market.md).

## Business model

Usage-based SaaS with a generous free tier: Free → Team ($99/mo) → Business ($1,500/mo) → Enterprise (from $60K/yr). The Console is always free for relying parties, with a paid Verification API for high-volume ones. Later layers:

- Dispute-evidence packs for agent purchases.
- Risk data for insurers.
- Possibly our own insurance program (*Factstone Cover*).

Storage and signing cost about $1–3 per million actions per year, and we charge about $20. Target gross margin is 65% in 2027, rising to 78%.

## Plan and targets

| | 2027 | 2028 | 2029 | 2030 | 2031 |
|---|---:|---:|---:|---:|---:|
| Ending ARR | $0.6M | $4M | $14M | $38M | $85M |
| Paying customers | 45 | 220 | 600 | 1,400 | 2,800 |
| Relying parties verifying | 5 | 60 | 400 | 1,500 | 4,000 |
| Headcount | 8 | 28 | 70 | 150 | 280 |
| Capital raised | $2.5M pre-seed + $8M seed | — | $35M Series A | $70M Series B | — |

These are targets for a top-decile outcome, not forecasts. The conservative case is in the [financial model](13-financial-model.md).

**Phases:**
1. The default black box for AI vendors (2027).
2. The relying-party network and compliance-grade retention (2028).
3. Receipts and dispute evidence for agent commerce (2029).
4. Robots, drones and vehicles (2030).
5. The trust standard of the machine economy (2031+).

## Biggest risks

1. **A big platform bundles "tamper-evident logs."** Our answer is neutrality, receipts between companies, the relying-party network and speed.
2. **Agents in production grow slower, or rules arrive later.** We sell to today's pain (security reviews, incidents), not to future regulation.
3. **We hold sensitive data.** Client-side encryption, customer-held keys, hash-only mode, and SOC 2 in year one.

Full list, with dates when we'd change course: [Risks and kill criteria](14-risks-and-kill-criteria.md).

## The next 14 days

1. Incorporate, split equity, and file 83(b)s.
2. Book 30 discovery calls with AI vendors, enterprise buyers and insurers.
3. Build a prototype that seals an agent's tool calls and verifies them offline.

Details: [First 90 days](10-first-90-days.md).
