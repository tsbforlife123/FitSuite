# Risks and kill criteria

## Top risks

| # | Risk | Likelihood | Impact | What we do about it | Early warning |
|---|---|:-:|:-:|---|---|
| 1 | A big platform (observability, cloud, Microsoft) bundles "tamper-evident logs" | High | High | Neutrality, receipts between companies, the relying-party network; integrate rather than fight; move fast | A bundled feature beats us in a deal |
| 2 | Agents in production grow slower than expected | Medium | High | Sell to today's pain (security reviews, incidents), not tomorrow's rules; keep spending low | Design partners' action volumes flat for 2+ months |
| 3 | Buyers see it as "nice to have," not "must have" | Medium | High | Tie the product to deals closed and incidents resolved; spread the procurement clause; push the questionnaire as a standard | Interviews show evidence rarely comes up in reviews |
| 4 | Security breach or failure in key management | Low | Fatal | Encryption before data reaches us, customer-held keys, hash-only mode, SOC 2 in year one, outside penetration tests, a security engineer as hire #4 | Any incident, near-miss or audit finding |
| 5 | Operators don't *want* records that could be used against them | Medium | Medium | Present evidence as protection (the body-camera lesson); retention controls and legal hold; hash-only mode | Prospects ask to switch recording off for "sensitive" flows |
| 6 | Open-source competitors turn the core into a commodity | High | Medium | Open-source our own core first; win on operations, compliance, the Console and the network | Other projects get more adoption than our SDKs |
| 7 | Standards split into several incompatible formats | Medium | Medium | Support several formats; push for convergence in IETF and OpenTelemetry; publish converters | Major platforms announce rival formats |
| 8 | Regulation is delayed or weakened (EU AI Act dates move again, for example) | Medium | Low–Medium | Treat regulation as a bonus, not the main reason to buy | New delays announced |
| 9 | Founders are new to enterprise sales and insurance | High | Medium | Advisors; an experienced sales hire after the seed; learn from design partners | Long sales cycles, stalled pilots |
| 10 | Fundraising gets harder | Medium | Medium | Revenue early; low spending; 18+ months of runway after each round | Peers struggling to raise |
| 11 | Insurers don't adopt our data | Medium | Medium | Start with partners who need the data (insurers and agencies focused on AI); build pilots around real claims | No lower-premium program by the end of 2028 |
| 12 | Founders fall out | Low–Medium | High | A founder agreement, clear roles, a weekly one-on-one, an outside coach or advisor | Disagreements that keep coming back unresolved |

## Kill and pivot criteria

We write these down now so we can't fool ourselves later.

| Checkpoint | If this is true… | …we do this |
|---|---|---|
| **Day 90 (28 Feb 2027)** | Fewer than 3 paying, no outside party has verified anything, and interviews show evidence doesn't come up in security reviews | Pivot within the trust idea (options below), or stop |
| **Month 9 (Sept 2027)** | Fewer than 20 paying, or existing customers spending less over time (net revenue retention below 100%) | Rethink who we sell to first: regulated companies, or merchants dealing with agent purchases |
| **Month 18 (June 2028)** | Under $2M ARR, and no insurer, auditor or large buyer accepts our records | Accept a smaller business (compliance recordkeeping for agents) and run it efficiently, or look for a buyer for the company |

## Pivot options (same skills, same technology)

1. **Agent recordkeeping for financial services:** the agent-native answer to FINRA and SEC recordkeeping rules (a "Smarsh for agents").
2. **Dispute evidence for agent purchases:** sell directly to merchants and chargeback platforms.
3. **Robot black box first:** go straight to robot makers and their insurers, where data is scarcest.
4. **Collateral and receivables registry:** use the same verifiable-ledger technology on double pledging in lending (see [idea #2](02-how-we-picked-this-idea.md)).
