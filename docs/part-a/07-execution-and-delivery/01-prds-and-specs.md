---
id: A7.1
title: "PRDs and specs"
last_reviewed: 2026-12-04
---

# A7.1 PRDs and specs

## In one line

A PRD is a living, shared document that explains the problem, the goal, what's in and out of scope and how you'll measure success, so the whole team can build the right thing without asking you every five minutes.

## Why this matters

Once a team agrees to work on a problem, dozens of people need the same picture in their heads: designers, engineers, QA, data, legal, support, marketing and leaders. Without a written spec, each of them fills the gaps with their own guesses, and you find out at launch.

Writing a clear spec is also how a PM thinks. If you can't write down the problem, the goal and the non-goals in plain words, you don't understand them yet. In interviews and on the job, the quality of your specs is one of the most visible signs of your quality as a PM.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **PRD (product requirements document)** | The document that explains what problem a feature solves, for whom, what it must do and how success is measured. |
| **One-pager** | A short, early version of a PRD (about one page) used to agree on the problem and the bet before detailed work starts. |
| **Tech spec (engineering design doc)** | The engineers' document explaining *how* they'll build it: architecture, data, APIs, risks. |
| **Goals and non-goals** | What this work is meant to achieve, and what it deliberately won't do. Non-goals stop scope from creeping in. |
| **Functional requirement** | Something the product must *do* ("the shopkeeper can send a reminder to all customers with dues"). |
| **Non-functional requirement** | A quality the product must *have*: speed, reliability, security, accessibility, language support, legal compliance. |
| **Edge case** | An unusual but possible situation the product must handle (no internet, a ₹0 balance, a name in Tamil script). |
| **PR/FAQ** | Amazon's "working backwards" document: an imagined press release plus frequently asked questions, written before building. |

## The idea, simply

!!! tip "Analogy: briefing the wedding caterer"
    Imagine your sister's wedding. You meet the caterer. You don't tell them how to fry the pakoras. You tell them what they need to know to do great work: 400 guests, 60 of them Jain, the reception starts at 7 pm, the budget is ₹900 a plate, grandparents need soft food, and the hall has no gas connection.

    You also tell them what you *don't* want: "no live counters, the hall is too small". And you agree how you'll know it went well: nobody waits more than 10 minutes, nothing runs out.

    If you skip this brief, the caterer still cooks. They just cook *their* idea of a wedding. That's what happens to a product team without a spec.

A PRD is that brief. It says what the problem is, who it's for, the constraints, what's out, and what "good" looks like. It leaves the *how* to the experts: designers and engineers.

### 1. What a PRD is for (and what it isn't)

A PRD has three jobs:

1. **Shared understanding.** Everyone reads the same problem, goal and scope.
2. **Decisions on record.** Why we chose this, what we ruled out, and what's still open.
3. **A reference during build and launch.** When someone asks "should it do X?", the answer is in the doc.

A PRD is **not** a contract, a full design, or a list of every button. Old-style PRDs tried to be all three. They ran to 40 pages, were written by the PM alone, were "signed off", and then were ignored. In *[Inspired](https://svpg.com/books/product-is-hard-svpg-box-set)*, Marty Cagan argues that for most products a prototype communicates the solution far better than a long requirements document, and that the problem and the outcome matter more than a list of features ([A6.3](../06-product-design-and-ux/03-wireframes-and-prototypes.md)).

The modern view: **write down the problem, goals and constraints in words; show the solution in designs and prototypes; let engineers write the "how" in their own tech spec.**

### 2. The family of documents: one-pager, PRD, tech spec, tickets

Specs aren't one document. They're a ladder, and each step adds detail only once the previous step is agreed.

```mermaid
flowchart LR
    A["Idea or<br/>opportunity"] --> B["One-pager<br/>problem + bet"]
    B --> C["PRD<br/>scope, metrics,<br/>requirements"]
    C --> D["Designs and<br/>prototype"]
    C --> E["Tech spec<br/>how to build"]
    D --> F["Stories and<br/>tickets"]
    E --> F
    F --> G["Launch plan"]
```
<p class="caption">Each document answers a different question. Don't write the detailed PRD before leaders agree the one-pager is worth betting on.</p>

| Document | Main question | Written by | Length |
|---|---|---|---|
| **One-pager** | Is this problem worth solving now? | PM (with trio input) | 1 page |
| **PRD** | What exactly are we solving, for whom, and how will we know? | PM, with design and engineering | 3–8 pages |
| **Designs / prototype** | What will it look and feel like? | Designer | As needed |
| **Tech spec** | How will we build it safely? | Engineers | Varies |
| **User stories / tickets** | What's the next small piece to build and test? | Team | One per story ([A7.2](02-user-stories-and-acceptance-criteria.md)) |

Lenny Rachitsky's widely shared [collection of PM templates](https://www.lennysnewsletter.com/p/my-favorite-templates-issue-37) includes one-pagers and PRDs from several well-known companies. Look at a few: you'll notice they differ in format, but almost all start with the problem and end with metrics.

### 3. The anatomy of a good PRD

Here's a structure that works for most features. Drop sections that don't apply.

| Section | What it answers | Common mistake |
|---|---|---|
| **1. Summary** | Three sentences: problem, solution idea, expected result | Writing a paragraph of background instead |
| **2. Problem and evidence** | Who struggles, with what, and how we know | No data, no user quotes |
| **3. Why now** | Why this beats other work this quarter | Missing; readers wonder why it matters |
| **4. Goals and non-goals** | What we want to achieve; what we won't do | No non-goals, so scope creeps |
| **5. Success metrics** | One primary metric, inputs and guardrails, with baseline and target | Vanity metrics or none at all ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)) |
| **6. Users and use cases** | Who uses it, in what situation | "All users" |
| **7. Requirements** | What it must do, with priority (P0/P1/P2) | Mixing must-haves with wishes |
| **8. Non-functional requirements** | Speed, reliability, security, accessibility, languages, compliance | Left to engineers to guess |
| **9. Design** | Links to designs and prototypes, every key state | Pasting old screenshots that go stale |
| **10. Edge cases and failure** | What happens when things go wrong | Only the happy path |
| **11. Analytics** | Which events to track to measure success | Discovered after launch that nothing was tracked |
| **12. Rollout and launch** | Phases, feature flags, who's told, how to roll back | "Ship to everyone on Friday" ([A7.5](05-launches-and-release-management.md)) |
| **13. Risks, assumptions, open questions** | What could go wrong; what we're unsure of | Pretending everything is known |
| **14. Decision log and changelog** | What changed and why, with dates | Silent edits that confuse readers |

The first five sections are the heart. If someone only reads the top half page, they should understand the problem, why it matters, what's in and out, and how you'll measure it.

### 4. Writing requirements people can actually build and test

A requirement is good if an engineer can build it and a tester can check it without asking you. Four habits help:

1. **Describe the user outcome, not the UI.** "The shopkeeper can see which customers owe money, highest first" is better than "add a sorted list with a red badge". Leave the UI to the designer.
2. **Make it testable.** "Fast" can't be tested. "The list loads in under 2 seconds on a 4G connection for 95% of shopkeepers" can.
3. **Number and prioritise every requirement.** P0 = launch blocker. P1 = important, can follow soon. P2 = nice to have. This is MoSCoW in different clothes ([A5.2](../05-roadmaps-and-prioritisation/02-prioritisation-frameworks-rice-ice-moscow-kano.md)).
4. **One requirement, one idea.** Split "users can send and schedule reminders in any language" into three.

| Vague requirement | Clear, testable version |
|---|---|
| "Reminders should be easy to send." | "P0: A shopkeeper can send a reminder to one customer in 2 taps or fewer from the customer's page." |
| "Support regional languages." | "P0: Reminder text is available in Hindi, English, Marathi, Tamil and Telugu. The shopkeeper picks the language per customer." |
| "It should be secure." | "P0: Only the shopkeeper's account can see a customer's balance. The reminder shows the amount and shop name, not the full ledger." |
| "Handle errors." | "P0: If a reminder fails to send, the shopkeeper sees 'Not sent' with a retry button within 10 seconds." |

Detailed acceptance criteria ("Given… when… then…") usually live in user stories, covered in [A7.2](02-user-stories-and-acceptance-criteria.md).

### 5. Goals, non-goals and why non-goals are your best friend

Goals say what success is. **Non-goals say what you're deliberately not doing**, even though someone might reasonably expect it.

Non-goals are powerful because they end arguments before they start:

- "Non-goal: automatic reminders on a schedule. V1 is manual only, so shopkeepers stay in control of customer relationships."
- "Non-goal: collecting payments for customers without a UPI app."
- "Non-goal: iOS in V1. 97% of our shopkeepers use Android." *(Use your own data here.)*

Each non-goal should have a short reason. A non-goal without a reason looks like a missed requirement. A non-goal with a reason looks like a decision.

### 6. Non-functional requirements: the part PMs forget

Functional requirements describe what the product does. **Non-functional requirements (NFRs)** describe how well it must do it. They're often where launches fail.

| Type | Question to answer | Example |
|---|---|---|
| **Performance** | How fast, on what device and network? | Loads in under 2 s on a ₹8,000 Android phone on 4G |
| **Reliability** | How often may it fail? What happens then? | 99.9% of reminders sent within 1 minute; failures retried once |
| **Scale and limits** | How many users, requests, messages? | 2 lakh reminders a day at peak (month start) |
| **Security and privacy** | Who can see what? What data is stored? | Balances visible only to the shop's account; data handled per India's DPDP Act ([B4.3](../../part-b/04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md)) |
| **Accessibility** | Can everyone use it? | Works with large fonts and screen readers ([A6.4](../06-product-design-and-ux/04-usability-heuristics-and-accessibility.md)) |
| **Localisation** | Which languages, scripts, formats? | Indian number format (₹1,20,000), 5 languages |
| **Compliance and platform rules** | Which laws, regulators or partner rules apply? | Payment network limits, messaging platform rules |

You don't need to know how to meet these. You need to make sure someone has *decided* them, and written them down, before the team starts building.

### 7. A living document, not a stone tablet

A PRD changes as the team learns. Good teams make change visible:

- **A status at the top:** Draft, In review, Approved for build, Shipped.
- **A decision log:** "12 Nov: dropped scheduled reminders (non-goal) after shopkeeper interviews showed they want control."
- **Open questions with owners and dates:** "Can we show UPI payment status in real time? Owner: Arjun (eng). By 20 Nov."
- **One home:** the PRD links to designs, tech spec, tickets and dashboards, so it's the front door to everything about the feature.

When the PRD and reality disagree, update the PRD. A stale PRD is worse than none, because people trust it.

### 8. How the PRD gets written: together, not alone

The best PRDs aren't written by a PM alone in a dark room and then "presented". A practical rhythm:

1. **PM drafts the top half** (problem, why now, goals, non-goals, metrics), using discovery evidence.
2. **Trio review:** designer and tech lead challenge the problem and scope. Engineers flag feasibility and NFRs early.
3. **Wider review:** data, legal, support, marketing comment asynchronously. Set a deadline.
4. **Kick-off:** a 30–45 minute meeting where the team walks through it and asks questions.
5. **Keep it alive** through build and launch.

Many teams now use AI assistants to draft PRD sections or turn interview notes into a first version. That can save time, but treat the output as a draft: check every number, and make sure the problem and evidence are real, not invented. The thinking is still your job ([B6.1](../../part-b/06-the-ai-pm-role/01-ai-pm-careers-teams-and-using-ai-in-your-own-pm.md)).

## Frameworks: three ways to write the spec

There's no single official PRD format. Three well-known approaches are worth knowing, and most good PRDs borrow from all three.

### Framework 1: The problem-first PRD (one-pager, then PRD)

This is the common modern format, shaped by Cagan's *[Inspired](https://svpg.com/books/product-is-hard-svpg-box-set)* and shared widely through templates like those in [Lenny's Newsletter](https://www.lennysnewsletter.com/p/my-favorite-templates-issue-37).

**Steps:**

1. Write a **one-pager**: problem, evidence, why now, goal metric, rough solution idea, biggest risks. Get agreement to invest.
2. Run discovery until the riskiest assumptions are tested ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)).
3. Expand into the **PRD** using the anatomy above. Link designs; don't describe screens in prose.
4. Review with the trio, then the wider team, then kick off.
5. Keep the decision log and status current until launch and the post-launch review.

**When to use:** most features in most companies. **When not to:** a tiny change (a ticket is enough) or a fuzzy, early idea (do discovery first; a PRD will fake certainty).

### Framework 2: Amazon's Working Backwards PR/FAQ

Amazon's CTO Werner Vogels described the method in a [2006 blog post](https://www.allthingsdistributed.com/2006/11/working_backwards.html). Before building, the team writes:

1. A **press release** announcing the finished product: what it does, who it's for and why they'd care, written from the customer's point of view.
2. **FAQs** answering the questions customers and the team would ask.
3. A description of the **customer experience** (with mockups for UI products).
4. Sometimes a **user manual**.

The book *[Working Backwards](https://www.workingbackwards.com/)* by former Amazon executives Colin Bryar and Bill Carr explains how Amazon uses PR/FAQs to decide which ideas to fund.

**Why it works:** if you can't write a press release customers would care about, the idea probably isn't worth building. It forces customer language over internal jargon.

**When to use:** new products, big bets, anything where the main risk is "will customers care?". **When not to:** small improvements to an existing flow, where a press release would be theatre.

### Framework 3: Shape Up's pitch

Basecamp's free book *[Shape Up](https://basecamp.com/shapeup/1.5-chapter-06)* by Ryan Singer replaces the PRD with a **pitch** containing five ingredients:

| Ingredient | Meaning |
|---|---|
| **Problem** | A specific story showing why the status quo fails |
| **Appetite** | How much time the team is willing to spend (for example, 2 or 6 weeks) |
| **Solution** | The core elements, sketched roughly so people grasp them quickly |
| **Rabbit holes** | Tricky details called out in advance so the team doesn't get stuck |
| **No-gos** | Things deliberately left out |

**Why it works:** "appetite" flips the usual question. Instead of "how long will this take?", it asks "how much is this worth to us?", and shapes the solution to fit.

**When to use:** teams that work in fixed cycles and want to give builders freedom on details. **When not to:** heavily regulated work where detailed, reviewable requirements are mandatory.

### Choosing between them

| If your main risk is… | Lean on… |
|---|---|
| "Will customers want this at all?" | PR/FAQ |
| "Will we over-build and run late?" | Shape Up's appetite and no-gos |
| "Will 40 people across 6 teams build the same thing?" | Problem-first PRD with clear requirements and NFRs |

## Diagram

![A wireframe of a one-page PRD showing its sections from summary and problem at the top down to rollout and open questions](../../assets/A7.1/prd-anatomy.svg)
<p class="caption">The top third carries most of the value: if a busy reader stops after the metrics box, they should still know what you're doing and why.</p>

## Worked example

You're the PM at a "digital khata" app: a credit ledger that kirana shopkeepers use to record what customers owe them. Shopkeepers say chasing dues is awkward and slow. You've done discovery. Now you write the PRD for **WhatsApp payment reminders with a UPI payment link**. The numbers below are illustrative.

**Step 1: Problem and evidence (the top of the PRD).**

| Fact | Value |
|---|---|
| Active shopkeepers | 60,000 |
| Customers with dues per shopkeeper (average) | 40 |
| Average amount due per customer | ₹800 |
| **Total outstanding on the platform** | **60,000 × 40 × ₹800 = ₹19.2 crore** |
| Dues a shopkeeper reminds customers about today | 25% |
| Share of reminded dues paid within 14 days | 30% |

From 18 interviews: shopkeepers find reminding customers embarrassing ("he's my neighbour"), and they forget. Customers who get a reminder often say "I'll pay tomorrow" and then forget too, because paying means visiting the shop.

**Problem statement:** *Kirana shopkeepers recover dues slowly because reminding customers is awkward and paying requires a trip to the shop. This ties up their working capital.* ([A2.2](../02-problem-discovery/02-framing-the-problem-problem-statements.md))

**Step 2: Goals, non-goals and metrics.**

- **Goal:** help shopkeepers recover more dues, faster, without hurting customer relationships.
- **Primary metric:** % of reminded dues paid within 14 days. Baseline 30%, target 38%.
- **Input metric:** % of outstanding dues that get a reminder. Baseline 25%, target 50%.
- **Guardrails:** customer opt-out rate from reminders (below 3%); shopkeeper weekly retention (no drop); complaints about messages.
- **Non-goals for V1:** automatic scheduled reminders (shopkeepers want control); interest or late fees; iOS app.

**Step 3: What is it worth?**

| | Today | With feature (target) |
|---|---|---|
| Dues reminded | 25% of ₹19.2 cr = ₹4.8 cr | 50% of ₹19.2 cr = ₹9.6 cr |
| Paid within 14 days | 30% of ₹4.8 cr = ₹1.44 cr | 38% of ₹9.6 cr = ₹3.65 cr |
| **Extra cash back to shopkeepers per cycle** | | **≈ ₹2.2 crore** |

For the business, this matters because shopkeepers who get money back are far more likely to keep using the app, and payments through the UPI link add payment volume. You'd confirm the retention link with a test before claiming it ([A9.1](../09-experimentation/01-a-b-testing-basics.md)).

**Step 4: Requirements (prioritised).**

| # | Requirement | Priority |
|---|---|---|
| R1 | From a customer's page, the shopkeeper sends a reminder in 2 taps or fewer. | P0 |
| R2 | The message shows shop name, amount due and a UPI payment link. Not the full ledger. | P0 |
| R3 | The shopkeeper chooses the message language per customer (Hindi, English, Marathi, Tamil, Telugu). | P0 |
| R4 | When the customer pays via the link, the ledger updates automatically and the shopkeeper gets a notification. | P0 |
| R5 | "Remind all" sends to every customer with dues above a chosen amount, with a preview first. | P1 |
| R6 | The shopkeeper can choose a polite, neutral or firm tone. | P2 |

**Step 5: Non-functional requirements.** Reminder sent within 1 minute for 99% of cases; works on low-end Android; customer can opt out from the message itself; follows messaging-platform rules and India's data protection law (legal review is a launch gate); amounts in Indian number format.

**Step 6: Edge cases.**

- Customer's number isn't on WhatsApp → offer SMS instead.
- Customer pays part of the amount → ledger shows the remaining balance; no "paid" message.
- Customer pays in cash after the reminder → shopkeeper can mark it paid; the payment link should then show "already paid", not take money twice.
- Customer disputes the amount → message has "Wrong amount? Tell the shop" which notifies the shopkeeper.

**Step 7: Rollout.** 5% of shopkeepers in two cities for 2 weeks → check guardrails → 25% → 100%. A feature flag allows instant switch-off ([A7.5](05-launches-and-release-management.md)).

**Step 8: Open questions.** Can we confirm UPI payment status in under 30 seconds? (Owner: engineering lead, due in one week.) Will "Remind all" feel like spam to customers? (Test with 10 shopkeepers before building R5.)

**What the PRD saved.** In a previous project without written edge cases, the team discovered the "paid in cash" problem two days before launch. Rework took about 5 engineers for 2 weeks: roughly 50 person-days. Writing Step 6 took the PM an afternoon.

## Going deeper: nuances and trade-offs

### 1. How long should a PRD be?

As long as the risk demands, and no longer. A copy change needs a ticket. A new payments product with regulatory rules may need 10 pages and a separate compliance annex. A useful test: **could a new engineer joining tomorrow understand what we're building and why, from this document alone?** If yes, stop writing.

Length also depends on distance. A trio sitting together can rely on conversation and a short doc. Teams spread across cities, time zones or vendors need more written down, because they can't lean across the desk.

### 2. Prototypes vs documents: you need both

AI prototyping tools make it easy to build a clickable version in an afternoon. Some PMs now argue that ["prototypes are the new PRDs"](https://www.figma.com/blog/prototypes-are-the-new-prds/) (a view promoted by Figma, which sells such a tool). Prototypes are excellent for showing behaviour and testing with users.

But a prototype doesn't explain **why** you chose this, **what's out of scope**, **which metric** you'll judge it by, or **what the NFRs are**. Even the PMs quoted in that article add a narrative, such as a recorded walkthrough, to their prototypes. The strong combination: a short written doc for problem, goals, non-goals, metrics and NFRs, plus a prototype for the solution.

### 3. Specs for AI features need extra sections

An AI feature's output is probabilistic: it'll be right most of the time, not every time ([B0.1](../../part-b/00-foundations/01-what-makes-ai-products-different.md)). So an AI PRD needs sections a normal PRD doesn't:

| Extra section | What it says |
|---|---|
| **Quality bar** | Which evals, what pass rate, on what test set ([B3.1](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md)) |
| **Failure behaviour** | What happens when the AI is unsure or wrong; when it hands off to a human |
| **Cost and latency budget** | Maximum cost per task and response time |
| **Data and safety** | What data the model sees; what it must never do |
| **The prompt as spec** | The system prompt is itself a spec, so it gets reviewed like one ([B1.1](../../part-b/01-building-blocks/01-prompt-engineering-for-pms.md)) |

### 4. Specs as instructions for AI coding agents

A newer twist: specs are now read by AI coding agents, not just people. In September 2025, GitHub released **Spec Kit**, an open-source toolkit for "spec-driven development". The developer writes a spec, the agent proposes a technical plan, splits the work into small tasks, and then implements them while the developer checks each step ([Visual Studio Magazine](https://visualstudiomagazine.com/articles/2025/09/03/github-open-sources-kit-for-spec-driven-ai-development.aspx)). The reasoning: ad-hoc prompting can produce code that compiles but misses the intended behaviour.

For PMs, this raises the value of clear, testable requirements and explicit non-goals. A vague PRD used to cost a few clarifying meetings. Fed to an agent, it can produce a lot of confidently wrong code quickly. Early research (see below) suggests specs help but also drift and go stale, so human review still matters.

### 5. Interfaces and contracts: where specs between teams fail

Many of the worst failures happen not inside one feature, but at the **boundary** between two systems or teams: one side sends something the other doesn't expect. Good PRDs and tech specs make these contracts explicit: what data, what format, what limits, what happens on bad input. The CrowdStrike outage below is a dramatic example of a mismatch at such a boundary.

As a PM you won't write the API contract, but you should ask: "Where does our feature depend on another team's system, and is that agreement written down and tested?"

### 6. B2B, regulated and platform work need more formality

- **B2B and enterprise:** customers may ask for written commitments; a sales team may promise features. The PRD needs clear "committed vs exploring" labels.
- **Regulated industries** (payments, lending, health, insurance): requirements often come from regulators, partners or networks, with deadlines. Each external rule should be traced to a requirement and a test. The NPCI case below shows how a network rule becomes product requirements.
- **Platform and API products:** the spec *is* the product for developers. Limits, error codes and versioning rules need the same care as UI flows.

### 7. Who should write it, and how much should engineers shape it?

The PM usually owns the PRD, but owning isn't writing alone. Two healthy patterns:

- **PM writes "why and what", engineers write "how".** The PRD links to the tech spec; neither duplicates the other.
- **Engineers shape scope early.** A tech lead who reads the one-pager might say, "If we drop real-time status, this is 2 weeks instead of 6." That's often the most valuable comment the PRD gets.

Warning sign: engineers start building from tickets without ever reading the PRD. Either the PRD is too long, too late, or not seen as useful. Ask them which one.

### 8. India-specific requirements worth checking every time

Many Indian products fail on requirements nobody wrote down:

- **Languages and scripts:** which languages, who translates, and how long text fits in the UI.
- **Devices and networks:** low-end Android, patchy 4G, offline states.
- **Payments:** UPI flows, failure and pending states, refunds, network rules and limits.
- **Festivals and peaks:** Diwali sales, salary days and IPL evenings create load spikes; NFRs should state peak load.
- **Data protection:** consent and data handling under the DPDP Act ([B4.3](../../part-b/04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md)).

Keep a short "India checklist" in your PRD template so these aren't forgotten.

## Real-world examples (2023 onwards)

!!! example "CrowdStrike, July 2024: a 21-versus-20 mismatch that crashed 8 million computers"
    On 19 July 2024, a content update to CrowdStrike's Falcon security software sent more than 8 million Windows computers into reboot loops. CrowdStrike's [root cause analysis](https://crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf), summarised by [TechTarget](https://www.techtarget.com/searchSecurity/news/366602392/CrowdStrike-details-errors-that-led-to-mass-IT-outage), found that a new template type defined **21 input fields**, but the code that fed it supplied only **20**. The validator checked against 21, the interpreter received 20, and reading the missing 21st value crashed the system. The mismatch slipped through build checks, testing and early deployment. CrowdStrike committed to more testing, staged "canary" rollouts and giving customers control over when updates arrive.

    **PM lesson:** most specs fail at the boundary between two parts of a system, not inside one. Write down the contract between parts (what is sent, in what shape, what happens on bad input), test the edge cases against it, and specify the rollout too: a staged rollout is a requirement, not an afterthought.

!!! example "NPCI, August 2025: a network rule becomes everyone's requirements"
    The National Payments Corporation of India (NPCI) told UPI apps to limit heavy "non-financial" API traffic from 1 August 2025. According to [Business Standard](https://www.business-standard.com/finance/personal-finance/upi-apps-to-limit-balance-checks-autopay-from-aug-1-how-changes-help-you-125072900572_1.html), apps could allow up to **50 balance checks per app per day**, up to **25 "list linked accounts" requests** a day, and had to process AutoPay mandates outside peak hours with one attempt and three retries. Banks had to show the balance after each successful transaction. Apps had to comply by 31 July, with audits due by 31 August and penalties possible for non-compliance. NPCI's stated reason: high volumes of such requests were straining the system.

    **PM lesson:** in regulated and platform businesses, many requirements come from outside your company, with fixed dates. Each rule becomes functional requirements (show remaining balance checks? show balance after payment?), non-functional requirements (rate limits, retry rules, peak-hour scheduling), user communication ("why can't I check my balance again?") and a compliance test. A PM who reads the circular early and turns it into a clear spec saves the team a last-minute scramble.

## Common mistakes

!!! warning "Watch out for"
    - **Starting with the solution** ("build a reminder button") instead of the problem and evidence.
    - **No non-goals,** so every review adds scope.
    - **Untestable requirements** like "fast", "easy" or "secure".
    - **Only the happy path:** no errors, empty states, partial payments or offline cases.
    - **Forgetting non-functional requirements:** speed, peak load, accessibility, languages, compliance.
    - **No success metric or tracking plan,** so nobody can say after launch whether it worked.
    - **Writing it alone and "presenting" it,** instead of shaping it with design and engineering.
    - **Letting it go stale:** decisions change in Slack but the PRD still says the old thing.

## Common questions

**Are PRDs dead?**
The 40-page, signed-off requirements document mostly is. Written specs aren't. Teams still need a shared record of the problem, goals, non-goals, metrics and decisions. The form has become shorter and more collaborative, with prototypes showing the solution.

**How detailed should I be about the UI?**
Not very. Describe the user outcome and link the designs. If you're specifying pixels and colours, you're doing the designer's job and making the PRD go stale faster ([A6.5](../06-product-design-and-ux/05-working-with-designers-and-design-systems.md)).

**What's the difference between a PRD and user stories?**
The PRD explains the whole feature: why, what, for whom and how you'll measure it. User stories break it into small, buildable pieces with acceptance criteria ([A7.2](02-user-stories-and-acceptance-criteria.md)). One PRD usually leads to many stories.

**Should I write a PRD for an experiment?**
Write a short one: the hypothesis, the metric, the guardrails, the variants and the decision you'll make on each result. Skip the long requirements list.

**Can I use AI to write my PRD?**
To draft and tidy, yes. But check every claim and number, and never let it invent user evidence. A PRD's value is the thinking behind it. If the AI wrote the problem statement, ask yourself whether you actually believe it.

## In the interview

!!! question "In the interview"
    **How it's tested:** execution rounds ("Walk me through how you'd take this feature from idea to launch"), take-home assignments ("Write a one-page PRD for…"), and behavioural questions ("Tell me about a spec that went wrong").

    **Sample question:** *"Write a one-page PRD for adding split-bill payments to a UPI app."*

    **Outline of a strong answer:**

    1. **Problem and user:** friends splitting dinner bills track who owes what in their heads or in a separate app, and reminders are awkward. Give a rough size (how many group payments, how often).
    2. **Goals and non-goals:** goal is more completed group settlements; non-goals could be expense tracking over months, or splitting with non-UPI users in V1.
    3. **Success metrics:** primary: % of split requests fully settled within 7 days. Inputs: split requests created per weekly user. Guardrails: request decline rate, spam reports, payment failures.
    4. **Key requirements, prioritised:** create a split from a payment in a few taps; equal and custom splits; reminders; status view. Label P0/P1/P2.
    5. **Edge cases and NFRs:** someone pays outside the app, a contact not on UPI, partial payments, request limits and fraud checks.
    6. **Rollout and risks:** phased launch, the biggest risk (reminders feeling pushy), and how you'd test it.

    Interviewers look for a crisp problem, explicit non-goals, one clear metric with guardrails, prioritised requirements and edge cases. Mentioning NFRs and rollout sets you apart.

## Research happening now

!!! info "Research happening now"
    - **How spec-driven development works in practice (Carnegie Mellon University, 2026).** Shyam Agarwal and colleagues studied [spec-driven development as prescribed and as practised](https://arxiv.org/pdf/2608.25202), combining 21 practitioner interviews, Reddit discussions and an analysis of 266 popular repositories from a corpus of over 470,000 spec files. They found that 77.6% of sampled spec files include implementation detail ("how"), even though tool makers advise specs to focus on "what". Practitioners reported more reliable AI agent work but couldn't separate that from model improvements, and agents drifted from specs while specs went stale as code changed. *Status: preprint, not peer-reviewed.*
    - **Spec Kit's growing ecosystem (GitHub, 2025–2026).** Since its September 2025 launch, the project says Spec Kit works with 30-plus AI coding agents and its extension ecosystem is approaching 100 extensions ([Visual Studio Magazine, May 2026](https://visualstudiomagazine.com/articles/2026/05/12/github-spec-kit-takes-off-as-antidote-to-piecemeal-vibe-coding.aspx)). A GitHub speaker on the project still described the agent as "a very capable intern" that needs oversight. *Status: fast-moving practice; no independent evidence yet on outcomes.*

## Try it yourself (30 minutes)

Pick a small feature you wish an app you use had (for example, "remind me to recharge my metro card" or "split a grocery order with my flatmates"). Write a one-page PRD with these headings:

1. Summary (3 sentences)
2. Problem and evidence (what you've seen; be honest about what's a guess)
3. Goals and 3 non-goals, each with a reason
4. Primary metric, one input metric and two guardrails, each with a rough baseline and target
5. Five requirements, labelled P0/P1/P2
6. Three edge cases and two non-functional requirements
7. Two open questions with an owner

??? success "Check your answer"
    Check your one-pager against this list:

    - [ ] The summary says the **problem** before the solution.
    - [ ] The evidence separates **facts** from **assumptions**.
    - [ ] Every non-goal has a **reason**.
    - [ ] The primary metric reflects **user value**, not just usage, and you have at least one **guardrail** ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)).
    - [ ] Every requirement describes a **user outcome** and could be **tested** without asking you.
    - [ ] At least one P0 is about failure or an edge case, not just the happy path.
    - [ ] Your NFRs include at least one of: speed on a low-end phone, languages, accessibility, data privacy.
    - [ ] Open questions have **names and dates**.

    If a stranger could read it and explain back the problem, the scope and how you'll measure success, it's good.

## How this connects

- [A2.2 Framing the problem](../02-problem-discovery/02-framing-the-problem-problem-statements.md): the problem statement is the first section of every PRD.
- [A8.1 Metric basics](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md): how to choose the success metric and guardrails in your PRD.
- [A6.5 Working with designers and design systems](../06-product-design-and-ux/05-working-with-designers-and-design-systems.md): how to brief designers and link designs from the PRD.
- [A7.2 User stories and acceptance criteria](02-user-stories-and-acceptance-criteria.md): turning the PRD into small, testable pieces.
- [A7.5 Launches and release management](05-launches-and-release-management.md): turning the PRD's rollout section into a real launch plan.

## Go deeper

- **Book:** [*Inspired*](https://svpg.com/books/product-is-hard-svpg-box-set) by Marty Cagan. Why prototypes and outcomes matter more than long requirements documents.
- **Article:** [Werner Vogels: Working Backwards](https://www.allthingsdistributed.com/2006/11/working_backwards.html) (2006). Amazon's CTO on the press release, FAQ and customer experience documents.
- **Book:** [*Working Backwards*](https://www.workingbackwards.com/) by Colin Bryar and Bill Carr. The full story of PR/FAQs and Amazon's document culture.
- **Book:** [*Shape Up*](https://basecamp.com/shapeup/1.5-chapter-06) by Ryan Singer (free online). The pitch format: problem, appetite, solution, rabbit holes, no-gos.
- **Templates:** [Lenny's Newsletter: My favorite PM templates](https://www.lennysnewsletter.com/p/my-favorite-templates-issue-37). A collection that includes one-pagers and PRDs from well-known companies.
- **Article:** [Figma: Prototypes are the new PRDs](https://www.figma.com/blog/prototypes-are-the-new-prds/). The case for prototype-led specs; read it alongside this chapter's caveats.
- **Tool:** [GitHub Spec Kit](https://github.github.com/spec-kit/). See how specs are structured when AI coding agents are the readers.
- **Case:** [CrowdStrike Channel File 291 root cause analysis](https://crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf). A real post-incident report; read the summary to see how a contract mismatch slipped through.

## Key takeaways

- A PRD's job is **shared understanding and decisions on record**, not a contract or a full design.
- Use a **ladder**: one-pager to agree the bet, PRD for scope and metrics, designs for the solution, tech spec for the how, stories for the pieces.
- Put the value at the top: **problem, evidence, why now, goals, non-goals, success metric with guardrails.**
- Write requirements as **testable user outcomes**, prioritised P0/P1/P2, and include **edge cases and non-functional requirements**.
- **Non-goals with reasons** prevent scope creep better than any meeting.
- Borrow from **PR/FAQ** (customer-first) and **Shape Up** (appetite, no-gos) depending on your main risk.
- Keep it **alive**: status, decision log, open questions with owners. Now that AI agents read specs too, clarity matters more than ever.

## Updates

*No updates yet.*
