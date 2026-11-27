# Pitch kit

## One-liner

**Factstone is the black box for autonomous machines: a neutral, tamper-evident record of everything an AI agent or robot does, which customers, insurers and courts can verify.**

## 30 seconds

> AI agents now move money, change records and talk to customers on their own. When one gets something wrong, the only record is the operator's own logs. The operator can edit them, and nobody else can check them. Insurers have started writing AI out of their policies because they can't see what happened. Factstone is a one-line install that seals every action an agent takes into evidence anyone can verify, and shares it with the people who need to trust it. We start with AI vendors who need to pass security reviews at big companies, and we're building the network of buyers, insurers and auditors who rely on that evidence. Flight recorders made flying insurable. We're doing the same for autonomous machines.

## Two minutes

Add three things to the 30-second version:
1. **Why now:**
   - Insurers started adding AI exclusions in 2026.
   - Agent checkout is live at Visa, Mastercard, Amex and Google's AP2, while liability is "still being written."
   - EU AI Act logging rules apply from December 2027.
   - Robots are entering homes.
2. **Why we win:**
   - Our customer's buyer is the relying party (the Vanta playbook).
   - Open format, best implementation.
   - Neutral: we sell no models, clouds or agents.
3. **Where it goes:** records → receipts between companies → dispute evidence → insurance data → robots, drones and vehicles.

## Deck (12 slides)

1. **Title:** Factstone. The black box for autonomous machines.
2. **The story:** the refund agent that issued 212 refunds overnight. Who's liable? Where's the record?
3. **The problem:** today's logs are editable, incomplete, unverifiable and private. Buyers stall, insurers exclude, disputes drag on.
4. **Why now:** five forces. Agents act, insurers retreat, agents pay, regulators require logs, robots arrive.
5. **The product:** Recorder → Ledger → Replay → Evidence links → Console.
6. **Demo:** screenshots, or live (script below).
7. **How it works:** customer keys, Merkle log, witnesses, timestamps, offline verification. "Don't trust us. Verify."
8. **Go-to-market:** AI vendors first. Their buyers become relying parties. Show the network flywheel as a diagram.
9. **Traction:** design partners, sealed actions per month, relying parties, revenue, customer quotes.
10. **Market:**
    - $1.3T in AI spending by 2029 (IDC).
    - Axon, Cloudflare and Vanta as analogs.
    - The expansion map.
11. **Competition and moats:** the landscape table, condensed. Why neutral evidence is its own category.
12. **Team and ask:** who we are, how much we're raising, and the milestones it buys (see [fundraising](12-fundraising.md)).

## Three-minute demo

1. **Install:** `pip install factstone`, then add one `init()` line to a sample refund agent.
2. **Run:** the agent handles five tickets. One contains an email with a prompt injection.
3. **Replay:** open the run. Show what the agent saw, the policy decision and the tool call.
4. **Share:** create an evidence link for "the customer," with card numbers redacted.
5. **Verify:** open the link in the Console as the customer. Everything is green: signatures, log inclusion, witnesses, timestamps.
6. **Tamper:** change one refund amount in the exported bundle and verify again. **Red: tamper detected at event 42.** This is the moment people remember.
7. **Close:** "That's the difference between a log and evidence."

## Email templates

**To an AI vendor (design partner)**

> Subject: the "what did your agent do?" question in security reviews
>
> Hi {name}, we're building Factstone, a black box for AI agents. One line of code seals every action your agent takes into a record your customers can verify themselves, without trusting your logs. We're looking for 10 design partners who sell agents to large companies. It's free for six months, built around your next security review. Worth 20 minutes this week?

**To an insurer or broker**

> Subject: data for underwriting AI agents
>
> Hi {name}, insurers are adding AI exclusions because nobody can see what agents actually do. We record agents' actions as tamper-evident evidence that anyone can verify, signed with the operator's own keys. We'd like to learn what data would let you price this risk, and explore a pilot where recorded agents qualify for better terms. Open to a call?

**To an investor**

> Subject: Factstone, the black box for autonomous machines
>
> Hi {name}, a quick update from two founders. We've built a recorder that seals AI agents' actions into evidence anyone can verify. In {N} weeks we have {X} design partners, {Y} sealed actions a week, {Z} paying customers, and {a buyer at a large company / an insurer} verifying our records. We're raising {amount} to reach {milestone}. Our two-page memo is attached. Could we show you a three-minute demo?

## Hard questions, short answers

- **"Isn't this just logging?"** Logging is for you. Evidence is for people who don't trust you. That takes every action captured, outside verification, years of retention, and proofs you can share.
- **"Why won't Datadog or Microsoft do it?"** They're the operator's tool, or a party to the dispute. Evidence has to be neutral. We integrate with them.
- **"Will companies really record things that could be used against them?"** Body cameras answered that: records protect honest operators far more often than they hurt them. And buyers and insurers will increasingly insist on them.
- **"Can you read our data?"** No. Payloads are encrypted with your keys, or never leave your cloud at all (hash-only mode).
- **"Why you?"** {Your specific edge: what you've built, who you know, what you learned in 40 interviews.}
