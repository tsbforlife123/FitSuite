# First 90 days

**Dates:** Monday 1 December 2026 to Sunday 28 February 2027.
**Team:** the two of us. Both write code, and one of us also owns customers (see [Team](11-team-and-hiring.md)).
**Rule:** talk to customers every week, ship every week, and write down what we learn.

## Week by week

| Week | Dates | Build | Customers and company |
|---|---|---|---|
| 1 | Dec 1–7 | Repo, CI, project skeleton. Quick test: record tool calls from one agent framework | Decide roles; sign the founder agreement; start incorporating ([setup](15-company-setup.md)); buy domains; build the list of 300 AI vendors; book 15 calls |
| 2 | Dec 8–14 | Python SDK v0: capture model and tool calls; hash chain; verify locally | 15 discovery calls (scripts below) |
| 3 | Dec 15–21 | Ingest API → Merkle log → signed checkpoints | 15 more calls: 5 security or procurement leads at large companies, 3 insurers or brokers, 2 lawyers. File 83(b)s within 30 days of the stock grant |
| 4 | Dec 22–Jan 4 | Evidence bundle format, verifier CLI, RFC 3161 timestamps; write the threat model | Holidays, so a lighter week. Write up the interview notes and lock the MVP scope |
| 5 | Jan 5–11 | Web app: run timeline and shareable evidence link | Sign 3 design partners (the offer is below) |
| 6 | Jan 12–18 | TypeScript SDK; two more framework integrations | Install at design partners; check their usage daily |
| 7 | Jan 19–25 | MCP gateway v0; encrypt payloads with the customer's key; hash-only mode | Weekly call with each design partner |
| 8 | Jan 26–Feb 1 | Hardening, docs site, 10-minute quickstart, pricing page, billing | Publish the first *Agent Incident Report*; record the tamper demo |
| 9 | Feb 2–8 | **Public launch:** SDKs, MCP gateway and verifier open-sourced | Show HN, a launch post and demo video; post in framework communities |
| 10 | Feb 9–15 | Fix everything launch users hit | Reply to every signup personally; convert the first 3 to paid; start pre-seed conversations, or apply to the next YC batch |
| 11 | Feb 16–22 | Customer portal v0; compliance mapping v0 (EU AI Act Arts. 12 and 19, SOC 2) | Get a design partner's *customer* to verify evidence in the portal: our first relying party |
| 12 | Feb 23–28 | Buffer and cleanup | **Day-90 review** (below) |

## Day-90 scorecard

If we hit most of these, we carry on with the plan. If we miss most of them, we use the pivot options in [Risks](14-risks-and-kill-criteria.md).

| Area | Target |
|---|---|
| Discovery | At least 40 interviews. At least 60% of AI vendors say agent auditability came up in a security review or a deal |
| Product | MVP live; quickstart under 10 minutes; 3 frameworks plus MCP supported |
| Usage | At least 50 organizations sealing actions every week; at least 10 active design partners |
| Revenue | At least 3 paying customers (any amount); at least 1 written commitment worth $10K+ a year |
| Network | At least 1 outside party (a customer's customer, an auditor or an insurer) has verified evidence |
| Funding | Pre-seed path chosen: a YC interview, or 10+ conversations with angels and funds |

## Discovery call scripts

Ask about **the past, not hypotheticals**. Take notes. End every call by asking for one introduction.

**AI vendors (CTO or founder)**
1. Walk me through your last enterprise security review. What did they ask about the agent?
2. Has a customer asked "what exactly did your agent do?" What did you show them, and how long did that take?
3. What do you log today? Where? Who can change it? How long do you keep it?
4. Tell me about the last time an agent did something wrong in production. What happened next?
5. Has insurance (errors-and-omissions or cyber) come up? Did any AI exclusions appear at renewal?
6. If every customer could check a tamper-evident record of your agent's actions themselves, which deal would that have changed? What was it worth?
7. Who else would need to approve using something like this?

**Buyers at large companies (security, procurement, risk)**
1. How do you evaluate AI vendors whose agents can take actions? Do you use a questionnaire?
2. What evidence do you get today about what an agent did with your data?
3. What would you need before approving an agent that can issue refunds, send emails or change records?
4. Would you trust the vendor's own logs? What would make a record trustworthy to you?

**Insurers and brokers**
1. How are you handling AI risk at renewal: exclusions, lower limits, questionnaires?
2. What data would let you underwrite an AI agent, or a robot?
3. Would records that anyone can verify change the price or the coverage? What would they need to contain?

## The design-partner offer

- **They get:** Team and Business features free for six months, a direct line to the founders, and features built for them.
- **We get:** a 30-minute call every week, honest feedback, an introduction to the security lead at one of *their* customers, and (if it works) a logo and a case study.
- **Paper:** a one-page design-partner agreement. Keep it short; their lawyers will thank us.

## Operating rhythm

- **Monday (30 min):** numbers, the three goals for the week, who does what.
- **Daily (10 min):** what shipped, what's blocked.
- **Friday (45 min):** demo what shipped, read customer notes aloud, update this repo.
- **Monthly:** a written update to advisors (and investors, once we have them) covering numbers, wins, misses and asks.
