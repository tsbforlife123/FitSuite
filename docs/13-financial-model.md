# Financial model (2027–2031)

The model is in [`model/financial-model.csv`](../model/financial-model.csv) and opens in Excel or Google Sheets. The numbers are **targets for a top-decile outcome**, built from explicit assumptions so we can check ourselves against them every quarter. They are not forecasts.

## Plan case

| | 2027 | 2028 | 2029 | 2030 | 2031 |
|---|---:|---:|---:|---:|---:|
| Ending ARR | $0.6M | $4.0M | $14.0M | $38.0M | $85.0M |
| Revenue (recognized) | $0.3M | $2.3M | $9.0M | $26.0M | $61.5M |
| Gross margin | 65% | 72% | 75% | 77% | 78% |
| Operating expenses | $1.2M | $4.9M | $15.0M | $35.6M | $71.3M |
| Operating result | −$1.1M | −$3.3M | −$8.3M | −$15.6M | −$23.3M |
| Capital raised | $2.5M pre-seed + $8M seed | — | $35M Series A | $70M Series B | — |
| Ending cash | $9.4M | $6.2M | $32.9M | $87.3M | $63.9M |
| Paying customers | 45 | 220 | 600 | 1,400 | 2,800 |
| Average contract value | $13K | $18K | $23K | $27K | $30K |
| Free organizations | 1,500 | 8,000 | 25,000 | 60,000 | 120,000 |
| Relying parties verifying | 5 | 60 | 400 | 1,500 | 4,000 |
| Sealed actions per month (December) | 50M | 600M | 4B | 20B | 80B |
| Ending headcount | 8 | 28 | 70 | 150 | 280 |
| ARR per employee | $75K | $143K | $200K | $253K | $304K |
| Burn multiple (money burned ÷ new ARR) | 1.76 | 0.96 | 0.83 | 0.65 | 0.50 |

## Assumptions

- **Revenue** is the average of the year's starting and ending ARR (it assumes steady growth through the year).
- **ARR growth** runs about 6.7×, then 3.5×, 2.7× and 2.2×. That's aggressive, but in line with the winners of developer-infrastructure categories.
- **Average contract value** rises from $13K to $30K as customers move from Team to Business and Enterprise.
- **Cost of revenue** is 35% of revenue in 2027 (free tier, early inefficiency), falling to 22% by 2031.
- **People** cost $170K per employee per year, all-in, in 2027, rising to $220K by 2031. Founders take little or no salary until the pre-seed.
- **Other operating costs** (marketing, legal, audits, software, travel, offices) grow from $0.4M in 2027 to $24M in 2031.
- **Funding** arrives in the year shown. Right after each round, cash covers at least 18 months of planned spending.

## Two other cases

- **Conservative (half the growth):** ARR of $0.3M, $1.5M, $5M, $12M, then $25M. Still a healthy company that can raise money, with hiring slowed to match. The Series A moves to 2030, and the seed money has to last longer. The most likely cause is buyers adopting more slowly than vendors, so the network forms later.
- **Stretch (twice the growth):** if insurers or regulators start *requiring* verifiable agent records in 2028–2029, ARR could pass $150M in 2031. Then the limits are hiring and security operations, not demand.

## The numbers that matter most

| Driver | Why it matters | How we'll know early |
|---|---|---|
| Free → paid conversion | Feeds all self-serve revenue | Share of active free organizations upgrading each quarter |
| Net revenue retention | Usage grows with agents; target above 130% | How much each customer group grows after 6 and 12 months |
| Time to a relying-party network | Turns a tool into a standard | Relying parties verifying each month; signups that came from a buyer |
| Storage per action | Drives gross margin | Measured bytes per sealed action after deduplication |
| Sales cycle for Business and Enterprise | Drives the cash and hiring plan | Days from first call to signed contract |

Review this page every quarter: put actual numbers next to the plan, and write a note on what we learned.
