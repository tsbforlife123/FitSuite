# How we picked this idea

The brief: a company that could become as big as Cloudflare or GitHub. Any field, not a small business, and an original idea rather than a copy of something that exists.

So we searched widely: AI infrastructure, finance, robotics, housing, energy, water, payments, security and gaming. We checked each idea against what already exists as of **November 2026**. Most "obvious" big ideas from 2025 already have a funded leader, because a good gap gets filled within months of becoming visible. So the useful question isn't "is anyone doing this?" It's "**is there a big market where nobody has won yet, and where two technical founders have an edge?**"

## How we scored

Each idea gets 1–5 points on five questions (25 is perfect):

- **Size:** can it become a $10B+ company?
- **Timing:** is something changing *now* that forces the market to buy?
- **Openness:** is there no funded leader yet? (5 = wide open)
- **Fit:** can two technical founders start it without licenses, factories or a big balance sheet?
- **Network effects:** does each new customer make the product better for the others?

The scores are judgment calls, not math. They force an honest comparison.

## The ideas

| # | Idea | Field | What's already there (Nov 2026) | Size | Timing | Open | Fit | Network | **Total** |
|---|---|---|---|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | **Black box for autonomous machines** (verifiable evidence of what AI agents and robots did) | Trust infra | About ten tiny teams and open-source projects (Action State, Traceseal, CertNode, Agnys, Zerker Labs…). No network, no leader | 5 | 5 | 4 | 5 | 4 | **23** |
| 2 | Shared registry so the same collateral can't be pledged to two lenders | Finance | Setpoint (backed by a16z, Citi and Wells Fargo; 250+ lenders) launched PledgeCheck in Oct 2025. Lenvi ALVIN (UK), MonetaGo (Asia) | 5 | 5 | 2 | 3 | 5 | 20 |
| 3 | Behavioral anti-cheat network for games (catch aimbots from input patterns) | Gaming | Kernel anti-cheats (Vanguard, BattlEye); Easy Anti-Cheat is free through Epic; small ML players | 2 | 4 | 3 | 5 | 4 | 18 |
| 4 | Scam-intelligence exchange shared by banks, telcos and platforms | Fraud | BioCatch, Sardine, bank-owned networks; industry utilities abroad | 4 | 4 | 3 | 2 | 5 | 18 |
| 5 | EU Cyber Resilience Act compliance for device and software makers | Security | Many product-security startups; reporting duties started Sept 2026 | 3 | 5 | 3 | 4 | 2 | 17 |
| 6 | Pay-by-bank network to cut US card fees | Payments | Plaid, Trustly, Stripe, bank-owned Paze; brutal two-sided cold start | 5 | 3 | 2 | 2 | 5 | 17 |
| 7 | "Stack Overflow for AI agents" (shared fixes that agents reuse) | AI infra | Stack Overflow launched it in June 2026; Mozilla.ai's cq | 3 | 4 | 1 | 4 | 5 | 17 |
| 8 | Human backup network for robots (remote operators on demand) | Robotics | Aktoria (YC, "Human as API"), Avatar Robotics, XDOF ($70M) | 4 | 4 | 2 | 2 | 4 | 16 |
| 9 | GPU compute futures exchange | Finance | CME with Silicon Data and ICE with Ornn launched contracts in 2026. Needs an exchange license | 5 | 4 | 1 | 1 | 5 | 16 |
| 10 | Platform that turns homeowners into small builders (backyard units, duplexes) | Housing | Fragmented local builders; construction-heavy, thin margins | 5 | 4 | 3 | 2 | 2 | 16 |
| 11 | AI that proves code is correct (formal verification) | AI infra | Axiom ($200M at $1.6B), Harmonic ($1.45B) | 5 | 4 | 1 | 2 | 3 | 15 |
| 12 | Cloud operations center for small water utilities | Water | About 50,000 US community water systems; slow public buying; service-heavy | 3 | 4 | 4 | 2 | 2 | 15 |
| 13 | AI observability (debugging and testing tools for agents) | AI infra | Consolidated in 2026: Dynatrace bought Arize ($915M), ClickHouse bought Langfuse | 4 | 3 | 1 | 5 | 2 | 15 |
| 14 | "Asurion for robots": protection plans and a repair network | Robotics | Early, but Asurion and Assurant can extend into it; operations-heavy | 4 | 3 | 3 | 2 | 3 | 15 |

## Why #1 won

- **It's the biggest gap that's still open.** Every other high scorer has a funded leader with distribution. Here, the field is a dozen tiny teams who mostly ship cryptography. None of them has done the hard part: getting *other parties* to accept the record. One competitor's founder said publicly that they'd start charging once there is a relying party that accepts their receipts. We build the relying party into the first sale (see [Go-to-market](08-go-to-market.md)).
- **Every force points the same way at once.** Insurers are writing AI out of policies. Payment networks launched agent checkout without settling who's liable. Regulators require logs, and robots are entering homes. All of them need the same missing thing: a record of what the machine did that nobody can quietly change.
- **It isn't "an AI company" in the usual sense.** We don't build models or agents. We build the trust layer that every agent, robot and vehicle maker needs, the way Cloudflare doesn't build websites. That keeps us neutral, and neutrality is the product.
- **It fits two coders.** It's pure software, and the first users are developers installing a free SDK. No licenses, no factories, no balance sheet.

## The best runners-up

- **Collateral registry (#2)** is the best non-AI idea we found. The 2025–26 private-credit blowups (First Brands, Tricolor, the UK's Market Financial Solutions) all trace back to assets pledged twice with no shared record. It's huge, but Setpoint already has the distribution. Our way in would be a strictly neutral, privacy-preserving registry for lenders outside Setpoint's network, or for trade receivables across borders. It uses the same "verifiable records" skills as Factstone, so it's worth watching.
- **Behavioral anti-cheat (#3)** is where we have the most unfair advantage. The input analysis behind our earlier project, FitSuite (flick detection and mouse-motion analysis), is how you catch computer-vision aimbots that kernel anti-cheat can't see. The market is smaller, maybe a $1–3B ceiling. But telling human input from machine input is a capability Factstone could use later.

## Sources

- **Agent evidence field:** [IETF Agent Audit Trail draft](https://datatracker.ietf.org/doc/draft-sharif-agent-audit-trail/) · [Action State EvidenceBook](https://www.efficientlyconnected.com/action-state-evidencebook-ai-agent-evidence-layer/) · [Traceseal](https://dev.to/traceseal/proving-what-your-ai-agent-did-introducing-traceseal-5bpn) · [CertNode](https://certnode.io/solutions/ai-agents) · [Agnys](https://agnys.net/) · [Zerker Labs (SRI spinout)](https://www.sri.com/press/story/sri-spinout-zerker-labs-is-building-trust-and-verification-products-for-the-agentic-economy/) · [WitnessKit](https://github.com/major-matters/witnesskit)
- **Collateral registry:** [2025–2026 private credit crisis](https://en.wikipedia.org/wiki/2025%E2%80%932026_private_credit_crisis) · [Setpoint PledgeCheck launch](https://www.businesswire.com/news/home/20251029737824/en/Setpoint-Launches-Industry-Standard-to-Stop-Double-Pledging-After-Tricolor-and-First-Brands-Collapse) · [Wolters Kluwer on double pledging](https://www.wolterskluwer.com/en/expert-insights/double-pledging-after-tricolor-stop-treating-collateral-like-a-suggestion) · [ITFA on invoice registries](https://www.gtreview.com/news/global/invoice-registries-key-to-fighting-damaging-trade-finance-fraud-itfa-says/) · [Lenvi ALVIN](https://finovate.com/lenvi-launches-alvin-to-fight-double-pledging-fraud/)
- **Robotics:** [Aktoria Robotics (YC)](https://www.ycombinator.com/companies/aktoria-robotics) · [Avatar Robotics seed](https://www.therobotreport.com/avatar-robotics-raises-6-5-m-seed-round-address-industrial-labor-constraints/) · [XDOF $70M](https://siliconangle.com/2026/06/17/robotic-teleoperation-data-startup-xdof-launches-70m-funding/)
- **Code verification:** [Axiom $200M](https://siliconangle.com/2026/03/12/verifiable-ai-startup-axiom-raises-200m-prove-ai-generated-code-safe/) · [Harmonic and Nvidia](https://axios.com/2026/01/15/nvidia-harmonic-ai-math-accuracy)
- **Agent knowledge exchange:** [Stack Overflow for Agents](https://stackoverflow.blog/2026/06/10/announcing-stack-overflow-for-agents)
- **Compute futures:** [CME and Silicon Data](https://www.cmegroup.com/content/cmegroup/en/media-room/press-releases/2026/8/11/cme_group_and_silicondatatolaunchcomputefuturesonoctober5tounloc.html) · [ICE and Ornn](https://finance.yahoo.com/markets/options/articles/ice-ornn-launch-gpu-compute-142609556.html)
- **Observability consolidation:** [ClickHouse acquires Langfuse](https://siliconangle.com/2026/01/16/database-maker-clickhouse-raises-400m-acquires-ai-observability-startup-langfuse/) · [Dynatrace acquires Arize](https://www.techtarget.com/it-strategy/news/366648773/Dynatrace-acquires-Arize-for-AI-agent-development)
