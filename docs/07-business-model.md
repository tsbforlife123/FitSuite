# Business model

## How we make money, by phase

| Phase | Revenue stream | Who pays |
|---|---|---|
| 1 (2027) | Subscriptions plus usage (actions sealed, retention) | AI vendors, startups |
| 2 (2028) | Enterprise and compliance-grade retention; Verification API | Large companies, regulated firms, high-volume relying parties |
| 3 (2029) | Receipts and dispute-evidence packs (per transaction or per case) | Merchants, payment processors, platforms |
| 4 (2029–30) | Risk data and benchmarks | Insurers, insurance agencies, brokers, large buyers |
| 5 (2030+) | Per-machine pricing for robots, drones and vehicles; insurance commissions (*Cover*) | Manufacturers, fleets, insurance partners |

## Pricing (launch hypothesis)

| Plan | Price | What's included | Built for |
|---|---|---|---|
| **Free** | $0 | 100K sealed actions/month, 30-day retention, 3 seats, evidence links, open-source verifier | Developers, side projects, pre-revenue startups |
| **Team** | $99/month, plus $20 per extra 1M actions | 1M actions/month, 1-year retention, customer evidence portal (5 customers), Replay | AI startups landing their first enterprise customers |
| **Business** | $1,500/month, plus volume pricing | 20M actions/month, unlimited customer portals, compliance packs (EU AI Act, ISO 42001, SOC 2), single sign-on, bring-your-own-key, 3-year retention, 99.9% uptime SLA | Growing AI vendors, mid-size companies |
| **Enterprise** | From $60K/year | 7+ year write-once retention, legal hold, eDiscovery export, private log or deployment in the customer's cloud, dedicated witnesses, support for regulated recordkeeping, HIPAA agreement (BAA), 99.99% SLA | Banks, insurers, healthcare, government |
| **Console** | Free, always | Verify anything shared with you; monitor every vendor's agents | Buyers, auditors, insurers, courts |
| **Verification API** | Usage-based (target: fractions of a cent per check at volume) | Verify evidence and receipts from your own systems | Insurers, payment processors, marketplaces |

**Pricing rules**
- **Checking evidence is free.** Relying parties never pay to verify. That's how the network grows.
- **Charge for value, not seats.** Price follows actions recorded and how long they're kept, so revenue grows as agents do more.
- **Publish prices** for Free, Team and Business. Enterprise is negotiated but has a public starting point.
- **Revisit every quarter** for the first two years.

## Unit economics

Rough cost to record **1 million actions and keep them for a year**:

| Item | Assumption | Cost |
|---|---|---:|
| Payload storage | About 10 GB after deduplication and compression; 30 days on fast storage, then archive | ~$0.70 |
| Ingest, hashing, signing, Merkle log | Cloud compute | ~$0.10–0.30 |
| Search and metadata index | Column-store database | ~$0.30–1.00 |
| Timestamps, witnesses, data transfer | Shared infrastructure | ~$0.10–0.50 |
| **Total** | | **~$1–3** |

We charge about **$20 per million** on the Team plan, so usage earns an 85–95% margin. The free tier, support, security and compliance pull that down. We target **65% gross margin in 2027, rising to 78% by 2031**, in line with the best infrastructure companies.

## How efficiently we should acquire customers

| Motion | Plans | Target time to earn back the cost of winning a customer |
|---|---|---|
| Self-serve (the product sells itself) | Free → Team | Under 3 months |
| Founder-led, then inside sales | Business | Under 12 months |
| Enterprise field sales | Enterprise | Under 18 months |

- **Net revenue retention above 130%**: existing customers record more each year as agents spread inside them.
- **3–5% of active free organizations upgrade each year.** That should rise as the Console brings in buyers who *require* Factstone.

## The metrics we steer by

**North star: sealed actions per month.** It measures how much of the world's autonomous activity runs through Factstone.

**Network health: relying parties who verified evidence in the last 30 days.** It measures whether the record is becoming *evidence* other people rely on. That is our real moat.

Supporting metrics:

| Area | Metric | Early target |
|---|---|---|
| Activation | Time from signup to first sealed action | Under 10 minutes |
| Activation | Share of new organizations sealing in week 1 | Over 40% |
| Adoption | Share of a customer's agent actions covered | Over 80% |
| Network | Evidence links opened by someone outside the customer | Growing every month |
| Revenue | ARR, net new ARR, net revenue retention | See the [financial model](13-financial-model.md) |
| Efficiency | Burn multiple (money burned ÷ new ARR added) | Under 2 early, under 1 by 2029 |
| Trust | Security incidents · events lost after acknowledgement | 0 · 0 |
