# Company setup

A checklist for the first month and the first year. This isn't legal or tax advice. For anything you're unsure about, use a startup lawyer; many will defer their fees until you raise money.

## Weeks 1–2: the company

- [ ] **Incorporate a Delaware C-corporation,** the standard for venture-backed startups. Use Stripe Atlas, Clerky or a startup law firm.
- [ ] **Founder stock:** buy it at a tiny price, with **4-year vesting and a 1-year cliff**. Consider "double-trigger acceleration," which speeds up vesting if the company is sold and you're let go.
- [ ] **83(b) elections:** each founder files with the IRS **within 30 days** of receiving restricted stock. Missing this can cost a fortune in taxes later. Keep proof that you filed.
- [ ] **IP assignment:** each founder signs an agreement assigning all Factstone work to the company, including anything written before incorporating.
- [ ] **Paperwork:** get an Employer Identification Number (EIN), register in the state where you work, and get a registered agent.
- [ ] **Bank account** at a startup-friendly bank, plus a company card. Never mix personal and company money.
- [ ] **Cap table** in a cap-table tool from day one. Use YC's standard **post-money SAFE** for early checks.
- [ ] **If either founder is under 18:** a parent or guardian will usually need to sign documents or hold shares for you. Talk to a lawyer before incorporating.

## Weeks 1–4: name and presence

- [ ] **Domains:** check and buy the best available (for example factstone.ai, factstone.dev or getfactstone.com). Point them at a simple landing page with a waitlist.
- [ ] **Trademark:** search the USPTO database for "FACTSTONE" in the software classes (9 and 42). If it's clear, file an intent-to-use application. Consider an EU filing (EUIPO) before launching there.
- [ ] **Accounts:** claim the `factstone` GitHub organization now (it was free on 27 Nov 2026), plus X, LinkedIn, Bluesky and YouTube (for demos).
- [ ] **Email and documents:** a company workspace. This repository is where plans live.

## Months 1–3: product and legal basics

- [ ] **Open-source license:** Apache-2.0 for the SDKs, MCP gateway, verifier and spec. It includes a patent grant and big companies are comfortable with it. Accept contributions under the DCO (a sign-off on each commit), which is simpler than a contributor agreement.
- [ ] **Customer paperwork:** Terms of Service, Privacy Policy, Data Processing Agreement (for GDPR), SLA, a one-page design-partner agreement, then a master services agreement template.
- [ ] **A security page** that explains encryption, keys and our threat model in plain words.
- [ ] **Cloud credits:** apply to the AWS, Google Cloud and Microsoft startup programs. They're worth much more once you're in an accelerator.
- [ ] **Billing:** a standard payments and subscriptions provider, with usage counted from the ledger.

## Months 3–18: trust credentials

| Milestone | Target date | Why |
|---|---|---|
| Security program (policies, access control, logging, vendor reviews) | Q1 2027 | We sell trust, so start right |
| **SOC 2 Type I** | Q3 2027 | Large buyers ask about it on the first call |
| Outside penetration test | Q3 2027, then yearly | Credibility with security teams |
| **SOC 2 Type II** | Q2 2028 | Required for most enterprise deals |
| ISO 27001, plus ISO 42001 for AI management | 2028 | EU and global buyers |
| HIPAA readiness (signing BAAs) | 2028 | Healthcare agents |
| Attestation for regulated recordkeeping (e.g., SEC Rule 17a-4 storage) | 2028 | Financial services |
| FedRAMP | When government demand justifies it | US government |

## Insurance for us

- **Cyber and technology errors-and-omissions:** before the first enterprise contract.
- **General liability:** early.
- **Directors and officers (D&O):** after the first priced round; investors will ask.

## Money hygiene

- Do the books monthly from day one, and pay taxes on time.
- Calculate Delaware franchise tax with the "assumed par value" method. The default notice can show a scary, wrong number.
- Run payroll through a standard provider once anyone gets paid.
- Keep a simple monthly dashboard: cash, burn, runway, ARR, customers.
