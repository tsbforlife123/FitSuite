# Competition

We're not first, and that's fine: Akamai came before Cloudflare, and SourceForge came before GitHub. The question is who becomes the **default**. This is the honest map as of November 2026.

## The landscape

| Category | Examples | What they're good at | Why they don't own *evidence* | How we relate |
|---|---|---|---|---|
| **Early evidence startups and open source** | Action State (EvidenceBook, Countersign), Traceseal, CertNode, TraceAgent, Agnys, Weilliptic Receipts, Zerker Labs (SRI spinout), WitnessKit, Agent-Aegis; open specs like Agent Receipts | Signing and hash-chaining agent actions; transparency logs | Tiny, little distribution, no relying-party network; mostly building blocks | Out-execute them. Use the same open standards, so we're the easiest to integrate |
| **AI observability** | Datadog, Dynatrace (with Arize), Splunk/Cisco (with Galileo), ClickHouse (with Langfuse), Braintrust, LangSmith | Debugging, testing, dashboards | Built for the operator's engineers: sampled, short retention, editable. A counterparty can't rely on it | Integrate through OpenTelemetry: "debug in your observability tool, prove it with Factstone" |
| **Agent control planes and governance** | Microsoft Agent 365, ServiceNow AI Control Tower, Okta and Entra agent identity, Credo AI, IBM watsonx.governance | Inventories, identity, access policy | Record who was *allowed* to connect, not a verifiable record of what *happened*. Tied to one platform, not neutral | Seal their policy decisions as evidence. Be the neutral record they point to |
| **Compliance archiving** | Smarsh, Global Relay, Theta Lake | Regulated recordkeeping, surveillance, eDiscovery | Capture chat products through vendor compliance APIs, not the tool calls of agents companies build themselves. Not built for developers, and outsiders can't verify them | Partner: export records into them for regulated customers. Possible acquirer later |
| **Compliance automation** | Vanta, Drata | SOC 2 and ISO programs, trust centers | Prove *policies and settings*, not what actually ran | Integrate: Factstone satisfies their AI controls. Sell together |
| **Agent runtime security** | Certiv; Lakera (Check Point), Prompt Security (SentinelOne), Protect AI (Palo Alto Networks) | Blocking bad actions | They prevent, they don't prove. Security vendors aren't neutral evidence | Complementary: we seal their block/allow decisions |
| **AI insurance and standards** | AIUC (AIUC-1), Armilla, Testudo, Munich Re aiSure | Underwriting, certification | Need behavior and loss data they can trust | Partners first. Maybe our own insurance program later |
| **Clouds and model providers** | AWS, Google Cloud, Azure; model providers' enterprise compliance APIs | Built-in logs inside their own platform | One platform each, and a party to any dispute | Pull them in as sources. Neutrality is what we sell |
| **Payment authorization** | AP2 and Verifiable Intent (FIDO), Visa Intelligent Commerce, Mastercard Agent Pay; chargeback platforms | Proving what the user authorized | Prove *intent*, not what the agent did between the instruction and the checkout | Complete the chain: mandate → actions → outcome |

## "What if…"

**…Datadog, or another observability giant, adds tamper-evident logs?** Some will, for some customers. But their customer is the operator, their pricing pushes toward sampling and short retention, and they sell to engineers. Evidence needs every action captured, years of retention, legal workflows, receipts between companies, and acceptance by *outsiders*. We integrate with them, so customers use both.

**…Microsoft builds it into Agent 365?** Microsoft sells models, agents and clouds. When the dispute involves Microsoft's own stack, or the agent runs somewhere else, a Microsoft log isn't neutral. Large customers run agents across several clouds and models. Microsoft is more likely to partner with us, or buy us.

**…a model provider ships "verified logs"?** Same problem: they're a party to the dispute, and agents use many models. It helps us if they emit signed events we can pull in.

**…Smarsh extends to agents?** They will, for chat-style tools at regulated firms. But they're slow, rely heavily on services, and aren't built for developers or for verification by outsiders. We'd rather be their best source of agent records than fight them in their core market.

**…an open standard turns this into a commodity?** We want the standard to be open, and we intend to lead it. Chainguard grew up around open-source Sigstore. The money isn't in the hash function. It's in:
- Running the log at scale.
- Compliance and retention.
- The Console.
- The network of relying parties.

## Our moats, in the order they form

1. **Speed and developers who love us** (months 0–12): the best SDKs and docs, every framework, built for MCP from the start.
2. **Standards position** (years 1–2): the reference implementation of the open formats.
3. **Switching costs** (year 1 on): years of sealed evidence, legal holds, retention duties.
4. **Trust credentials** (years 1–3):
   - SOC 2 Type II, ISO 27001 and ISO 42001.
   - Attestations for regulated recordkeeping.
   - Evidence that audits, arbitrators and courts have accepted.
5. **The relying-party network** (year 2 on): buyers, insurers, auditors and payment players who *expect* Factstone records. This is the real moat.
6. **Data** (year 3 on): the largest anonymized, aggregate dataset of what autonomous machines actually do and how they fail. It feeds underwriting and benchmarks.

## Our honest weaknesses

- **No track record with banks or insurers.** We fix that with advisors, and an experienced sales lead after the seed round.
- **Competitors use similar cryptography.** We'll win on distribution, product and partners, not on math.
- **We'll hold sensitive data,** even if it's encrypted. One security incident could be fatal, so security is a founding discipline, not a later hire.

## Sources

[IETF Agent Audit Trail draft](https://datatracker.ietf.org/doc/draft-sharif-agent-audit-trail/) · [Action State EvidenceBook](https://www.efficientlyconnected.com/action-state-evidencebook-ai-agent-evidence-layer/) · [Traceseal](https://dev.to/traceseal/proving-what-your-ai-agent-did-introducing-traceseal-5bpn) · [CertNode](https://certnode.io/solutions/ai-agents) · [TraceAgent](https://www.traceagent.dev/) · [Weilliptic Receipts](https://weilliptic.ai/receipts/) · [Zerker Labs](https://www.sri.com/press/story/sri-spinout-zerker-labs-is-building-trust-and-verification-products-for-the-agentic-economy/) · [Certiv](https://www.geekwire.com/2026/seattle-startup-certiv-launches-with-4-2m-to-build-endpoint-security-layer-for-ai-agents/) · [ClickHouse and Langfuse](https://siliconangle.com/2026/01/16/database-maker-clickhouse-raises-400m-acquires-ai-observability-startup-langfuse/) · [Dynatrace and Arize](https://www.techtarget.com/it-strategy/news/366648773/Dynatrace-acquires-Arize-for-AI-agent-development) · [Braintrust Series B](https://siliconangle.com/2026/02/17/braintrust-breaks-80m-series-b-funding-round-become-observability-layer-ai/) · [Microsoft Agent 365 GA](https://microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations) · [Smarsh and Claude Enterprise](https://www.smarsh.com/press-release/smarsh-introduces-new-anthropic-integration-to-capture-and-govern-claude-enterprise-data-within-its-platform) · [FIDO: AP2 and Verifiable Intent](https://www.fidoalliance.org/building-the-trust-layer-for-agentic-payments-with-ap2-and-verifiable-intent/)
