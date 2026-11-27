# Product and technology

## Principles

1. **Own the outcome.** Every feature answers one question: does this get the job done on budget, on time, done right?
2. **One price, in writing, up front.** A clear scope, a fixed price, and a defined process for real surprises.
3. **Money follows proof.** Nobody is paid for work that hasn't been shown to be done.
4. **Pros are customers too.** If the best pros don't prefer working through us, nothing else matters.
5. **AI does the busywork; people make the calls.** AI scopes, prices, schedules and checks. Humans approve the plan, own the craft, and settle anything unclear.

## The homeowner experience

| Step | What happens |
|---|---|
| **1. Scan** | Film the room, or scan it with an iPhone that has a depth sensor. The AI builds a floor plan with measurements, identifies fixtures, materials and visible problems, and asks a few questions ("keep the tub or switch to a shower?") |
| **2. Choose** | Three design options (good / better / best), shown as renderings of *your* room, each with a price |
| **3. Approve the plan** | A plain-English scope of work, a line-item price, a timeline, permit needs, and the stages where payment is released. One fixed price under the **Price Guarantee** |
| **4. Meet your pro** | Up to three matched, licensed, insured, background-checked pros, with their verified Homewright track record. Pick one, or take our recommendation |
| **5. Build** | The AI project manager handles dates, deliveries, inspections and daily updates. Changes get re-priced instantly and need your OK before work continues |
| **6. Approve each stage** | Photos from the required angles, checked by AI. A spot inspection on key stages. You approve, and the pro is paid |
| **7. Keep the record** | The **Homewright Record**: scope, materials, warranties, permits and photos behind the walls, for your next project or when you sell |

**Guarantees**
- **Price Guarantee:** the price only changes if you change the plan, or a hidden condition is found (we show photos and the cost, and you decide before work continues).
- **Workmanship Guarantee:** one year. If something we built fails, we get it fixed or pay for the fix.
- **Payment protection:** you only ever pay for work that's been verified.

## The pro experience (Homewright Pro)

- **Real jobs, not leads.** A complete scope, measurements, photos, materials list and fixed price. Accept or decline.
- **0% fee on Homewright jobs.** Payment within two business days of milestone approval.
- **Less paperwork.** The AI handles scheduling, homeowner messages, change orders, permit forms and invoices.
- **A track record that pays.** Every on-time, verified, well-reviewed job raises your ranking and brings bigger jobs.
- **Pro Plus ($49/month):** the same AI quoting, scheduling, invoicing and payments for your own customers. The free version covers Homewright jobs.

## How it works

```mermaid
flowchart LR
  H["Homeowner app<br/>scan · choose · approve"] --> S["Scan AI<br/>geometry · fixtures · conditions"]
  S --> P["Scope and Price engine<br/>line items · quantities · local costs"]
  P --> G["Price Guarantee<br/>+ payment stages"]
  G --> M["Matching<br/>license · insurance · verified record"]
  M --> R["Pro app<br/>accept · schedule · photos"]
  R --> A["AI project manager<br/>texts · deliveries · inspections · changes"]
  A --> V["Verification<br/>photo checklists · AI review · spot inspections"]
  V --> Y["Homewright Pay<br/>protected account → release to pro"]
  V --> K["Homewright Record"]
  K -.->|"every job improves"| P
```

### The AI system

| Component | What it does | How we build it |
|---|---|---|
| **Scan** | Room geometry; fixtures, finishes, visible damage | iPhone depth-sensor room capture (Apple's RoomPlan) plus video frames, read by multimodal models |
| **Scope writer** | Turns the scan and the homeowner's choices into a scope in trade language (demolition, rough-in, waterproofing, tile, fixtures, finish) with quantities | Large language model with a structured trade catalog; validated against rules ("a shower needs waterproofing") |
| **Pricing engine** | Line-item price: local labor rates, material prices, regional factors, risk buffer | Our own cost database: pro rates from accepted jobs, material catalogs, and every estimate compared with the final cost |
| **Design renderer** | Shows options in the actual room | Image generation conditioned on the scan and photos |
| **Permit checker** | Which permits each scope needs, and what the city's process is | Rules per city, kept up to date; applications pre-filled where cities have online portals |
| **Matcher** | Picks pros for the job | Ranks by trade, license, availability, distance and verified results (on-time, on-budget, rework, reviews) |
| **Project manager agent** | Keeps the job moving | Text and WhatsApp agent with the schedule, materials, inspections and change orders. Escalates to a human coordinator |
| **Verifier** | Decides whether a stage is really done | A required-photo checklist for each stage; vision models check completeness and obvious defects; humans spot-check, more often on new pros |

**The flywheel:** each finished job adds real costs, durations and outcomes. Better data makes estimates more accurate, which makes the Price Guarantee cheaper for us to offer. That brings more homeowners, more jobs for pros and more data.

### Suggested stack

- **Homeowner app:** iOS first (Swift, ARKit, RoomPlan) because the depth sensor matters. Web version for video-only scans.
- **Pro app:** React Native or mobile web. Text-message-first, because pros live on their phones.
- **Backend:** TypeScript or Python services, Postgres, object storage for media, a job-queue system.
- **AI:** hosted multimodal models for scanning, scoping and checking photos; our own pricing models trained on our cost data.
- **Messaging:** a text and WhatsApp provider.
- **Payments:** a marketplace payments provider plus a licensed escrow or payments partner ([setup](15-company-setup.md)).
- **Data:** permit records, license lookups, background checks through a compliant provider.

## MVP (weeks 1–8)

**In scope**
1. Video upload (web) and iPhone scan, producing a scope and price for **bathrooms** and **small jobs** (painting, flooring, fixtures, drywall, doors).
2. A one-page plan the homeowner approves, with a price, stages and a timeline.
3. A pro flow: receive a job, accept it, schedule it, upload photos for each stage.
4. Payments by stage through a partner, released on homeowner approval plus our check.
5. A project manager agent that sends texts, with a human (us) behind it.

**Not yet:** kitchens, structural or additions, financing, materials purchasing, Pro Plus, the full Homewright Record. Each one waits until the core loop works in city #1.

## Trust and safety

- **Pro vetting:** state license and insurance checks at signup and every quarter, background checks through a compliant provider, a trial job, and probation with more inspections.
- **Homeowner safety:** pros carry ID, arrival and departure are logged, and there's a direct line to a human.
- **Privacy:** home videos are sensitive. They're encrypted, never sold, and shared only with the assigned pro and inspector. Faces and personal items are blurred where possible.
- **Disputes:** clear stage definitions and photo evidence make most disputes short. Escalation goes to a human reviewer, then an independent inspector.
