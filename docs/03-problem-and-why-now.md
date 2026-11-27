# The problem and why now

## The problem in one story

A support agent at an online retailer is allowed to issue refunds of up to $200. One night it reads an email containing a prompt injection, and it issues 212 refunds averaging $480. Everyone involved has a different question:

- The retailer says the vendor's software misbehaved.
- The vendor says the retailer configured it wrong.
- The card processor wants to know which refunds were authorized.
- The retailer's insurer wants to know whether any of this is covered, because its last renewal added an AI exclusion.

Everyone reaches for the same thing: **the logs**. They belong to the vendor, who can edit them. The retailer can't check whether they're complete. They leave out what the agent actually saw (the email with the injection) and which policy was in force at that moment. Nobody can prove when any line was written.

That's the gap. **Autonomous machines are taking consequential actions, and there is no record of those actions that an outside party can trust.**

## Why today's records fail

| What evidence needs | Typical agent logs today |
|---|---|
| **Complete:** every action, nothing sampled | Sampled or truncated to save cost |
| **Unaltered:** edits and deletions get caught | Editable rows in the operator's database |
| **Timed:** provably written when it happened | The server's clock and the operator's word |
| **In context:** what it saw, what policy allowed, who approved | The model call and output, often without tool results or policy state |
| **Independent:** verifiable without trusting the operator | Only the operator can read them or vouch for them |
| **Shareable:** a counterparty gets exactly what it needs and nothing more | All-or-nothing database exports |
| **Durable:** kept for years, under legal hold if needed | Days to months of retention |

Observability tools are built to help engineers debug, which is a different job. Evidence is what you show to *someone who doesn't trust you*.

## Five forces making this urgent (2026–2028)

**1. Agents now act, not just answer.** They issue refunds, move money, edit records, send email, merge code and buy things. IDC expects AI spending, led by agents, to reach about $1.3 trillion in 2029, over a quarter of all IT spending. Every one of those actions can turn into a dispute.

**2. Insurers are pulling back because they can't see.** In January 2026, ISO (the body that writes standard US policy forms) published generative-AI exclusion endorsements for commercial liability policies. Carriers have filed AI exclusions across liability and errors-and-omissions policies, and trade press describes big insurers backing away while specialist startups rush in. Insurance follows data. Cars became insurable at scale because of crash data, then telematics, and aviation had flight recorders. AI agents and robots have neither.

**3. Agent payments launched before anyone settled who's liable.** Visa, Mastercard, American Express and Google's AP2 protocol all now support agents paying on a user's behalf. AP2 and Mastercard's Verifiable Intent (both now at the FIDO Alliance) prove *what the user authorized*. Nothing standard proves *what the agent actually did* between the instruction and the checkout. What others are saying:
- Worldpay says liability is "still being written."
- Chargebacks911 says dispute infrastructure for agent transactions remains largely unaddressed.
- Checkout.com expects disputes to hinge on when authority was granted and how the agent acted.

That's an evidence question.

**4. Regulators require records.**
- **EU AI Act.** It requires automatic logging for high-risk AI systems (Art. 12), and providers and deployers must keep those logs (Arts. 19 and 26). Under the Digital Omnibus deal, provisionally agreed in May 2026, these duties apply from **2 December 2027** for standalone high-risk systems, and from 2 August 2028 for systems built into regulated products.
- **FINRA.** Its 2026 oversight report flags AI agents and warns that generative AI touches supervision and recordkeeping rules.
- **Messaging fines.** US regulators fined Wall Street firms more than **$2.5 billion** between 2021 and 2023 for failing to keep WhatsApp and text messages. AI agents are the next "off-channel" record.
- **Colorado.** Lawmakers voted to push its AI Act to January 2027. It adds documentation duties for high-risk decisions.

**5. Machines are entering the physical world.** Humanoid and service robots are moving into warehouses and homes, and the UK reportedly saw its first household humanoid insurance policy in October 2026. Product-liability lawyers point out that a robot injury case will need:
- The robot's decision logs.
- Its sensor data at the moment of the incident.
- The exact model version that was running.

Insurers say they can't price robot risk without accident data. That is a black box, by definition.

## Why the timing suits a new company

- **Standards are forming right now.** The new ones:
  - An IETF draft for agent audit trails (October 2026).
  - IETF SCITT and COSE receipts for transparency logs.
  - OWASP's agent-security guidance, which calls for tamper-evident logs.
  - AP2 and Verifiable Intent, now at FIDO.

  Whoever ships the best implementation while standards settle becomes the default, as Let's Encrypt did for HTTPS and Sigstore did for software signing.
- **The incumbents are the wrong shape:**
  - **Observability tools** merged into big platforms in 2026 (Dynatrace bought Arize, ClickHouse bought Langfuse), and they're built for debugging.
  - **Microsoft Agent 365** (generally available May 2026) governs access, and commentators note it logs at the access-control layer rather than keeping a full record of what ran.
  - **Smarsh** captures ChatGPT and Claude enterprise chats for regulated firms, not the tool calls of agents companies build themselves.

  None of them is neutral.
- **The field is open.** The direct competitors are a dozen tiny teams. None has a network of relying parties, which is what turns a record into evidence.

## History rhymes

- **Flight recorders.** They became mandatory, and investigations stopped being arguments. They're part of why flying became the safest way to travel.
- **Certificate Transparency.** Forged certificates were found in 2011. From 2018, Chrome required every new certificate to be publicly logged, and append-only, witnessed logs made cheating detectable. We use the same math.
- **Police body cameras.** Officers resisted them, then found the footage protected *them* from false complaints. Axon turned cameras plus a cloud evidence system into a company with $2.8B in revenue in 2025. Honest operators of agents will find the same thing.

## Sources

- **AI spending:** [IDC, August 2025](https://www.idc.com/resource-center/press-releases/agentic-ai-to-dominate-it-budget-expansion-over-next-five-years-exceeding-26-of-worldwide-it-spending-and-1-3-trillion-in-2029-according-to-idc/)
- **Insurance:** [Insurance Journal, Aug 2026](https://www.insurancejournal.com/magazines/mag-features/2026/08/17/881424.htm) · [Bloomberg Law on AI exclusions](https://news.bloomberglaw.com/insurance/insurer-ai-exclusions-spark-policyholder-alarm-on-coverage-gaps) · [PYMNTS: big insurance backs away](https://www.pymnts.com/artificial-intelligence-2/2026/big-insurance-backs-away-from-ai-risk-and-startups-rush-in/)
- **Agent payments:** [Worldpay](https://worldpay.com/insights/articles/agentic-commerce-liability-is-still-being-written) · [Chargebacks911 via The Paypers](https://thepaypers.com/fraud-and-fincrime/news/chargebacks911-warns-of-dispute-risk-gap-in-agentic-payments) · [Checkout.com](https://checkout.com/blog/chargebacks-in-agentic-commerce-how-merchants-can-stay-ahead) · [FIDO Alliance on AP2 and Verifiable Intent](https://www.fidoalliance.org/building-the-trust-layer-for-agentic-payments-with-ap2-and-verifiable-intent/)
- **Regulation:** [Gibson Dunn on the EU AI Act Omnibus](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/) · [Debevoise on FINRA's 2026 report](https://www.debevoise.com/insights/publications/2025/12/finras-2026-regulatory-oversight-report-continued) · [ABA: are AI prompts records?](https://americanbar.org/groups/business_law/resources/business-law-today/2026-june/ai-prompts-responses-records-or-not-here-we-come) · [InvestmentNews: $2.5B in messaging fines](https://www.investmentnews.com/ria-news/fines-for-wall-street-communications-violations-reach-25b/240865) · [IAPP on Colorado](https://iapp.org/news/a/amendments-move-colorado-ai-act-s-focus-from-risk-to-transparency)
- **Robots:** [WTW: insuring physical AI](https://www.wtwco.com/en-ca/insights/2026/08/insuring-physical-ai-how-robotics-is-reshaping-risk-and-liability) · [Mondaq: humanoid robots and liability](https://www.mondaq.com/unitedstates/product-liability-safety/1823126/humanoid-robots-in-the-home-a-new-frontier-for-product-liability-and-privacy-claims) · [UK household humanoid policy (report)](https://cryptobriefing.com/adrian-flux-humanoid-robot-insurance-uk/)
- **Standards and incumbents:** [IETF Agent Audit Trail draft](https://datatracker.ietf.org/doc/draft-sharif-agent-audit-trail/) · [Microsoft Agent 365 GA](https://microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations) · [Commentary on Agent 365's logging](https://dev.to/t49qnsx7qtkpanks/microsoft-agent-365-went-ga-what-it-does-and-whats-still-missing-332i) · [Smarsh and Claude Enterprise](https://www.smarsh.com/press-release/smarsh-introduces-new-anthropic-integration-to-capture-and-govern-claude-enterprise-data-within-its-platform)
- **Analog:** [Axon FY2025 results](https://www.prnewswire.com/news-releases/axon-reports-q4-2025-revenue-of-797-million-up-39-year-over-year-302696190.html)
