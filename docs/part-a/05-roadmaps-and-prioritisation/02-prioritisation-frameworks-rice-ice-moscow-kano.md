---
id: A5.2
title: "Prioritisation frameworks: RICE, ICE, MoSCoW, Kano"
last_reviewed: 2026-12-01
---

# A5.2 Prioritisation frameworks: RICE, ICE, MoSCoW, Kano

## In one line

Prioritisation frameworks don't make the decision for you; they force you to write down your guesses about value, effort and evidence so the team can argue about the guesses instead of about opinions.

## Why this matters

A PM always has more good ideas than people to build them. Every "yes" quietly says "no" to something else, so choosing what comes first is one of the most important calls you make.

Without a shared method, the loudest voice, the biggest customer or the most senior person wins. Frameworks like RICE, ICE, MoSCoW and Kano give you a common language. They make your reasoning visible, so others can challenge it and you can defend it. This chapter teaches what each one does, where each one breaks, and how experienced PMs combine them.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Prioritisation** | Deciding the order in which to work on things, given limited people and time. |
| **Opportunity cost** | What you give up by choosing one option over another. |
| **RICE** | A score: Reach × Impact × Confidence ÷ Effort. Created at Intercom. |
| **ICE** | A quicker score: Impact, Confidence and Ease, each rated 1–10. Popularised by Sean Ellis for growth experiments. |
| **MoSCoW** | Sorting work for a fixed deadline into Must have, Should have, Could have, Won't have this time. |
| **Kano model** | A way to classify features by how they affect customer satisfaction: basic, performance, delighter, indifferent or reverse. |
| **Cost of delay** | How much value you lose for every week something isn't shipped. |
| **WSJF** | Weighted Shortest Job First: cost of delay ÷ job size. Do the highest first. |
| **Person-month** | One person working for one month. A common unit for effort. |

## The idea, simply

!!! tip "Analogy: packing for a trip with one small bag"
    You're going home for Diwali with one cabin bag. You want to carry gifts, clothes, sweets, a laptop and a cricket bat. They won't all fit.

    You don't pick by what you saw first. You ask quick questions. **How many people does this make happy?** (Sweets: the whole family. The bat: one cousin.) **How much will they care?** **Am I sure they want it?** **How much space does it take?** Some things are simply **non-negotiable**: your ID and charger go in first, whatever their "score".

    That's prioritisation. RICE and ICE are the quick questions turned into numbers. MoSCoW is the "non-negotiable vs nice to have" sort. Kano reminds you that a missing charger makes you furious, but an extra charger doesn't make you happy.

### 1. Why we need frameworks at all

Human judgement is good but biased. Without structure, teams tend to fall into a few traps:

| Trap | What it looks like | What a framework adds |
|---|---|---|
| **HiPPO** (highest-paid person's opinion) | "The CEO mentioned it, so it's top." | A written case anyone can question. |
| **Recency** | Last week's angry customer email jumps the queue. | A check on how many users are actually affected (reach). |
| **Squeaky wheel** | The sales team that complains most gets its features. | A comparison across all requests on the same scale. |
| **Shiny object** | The fun, new idea beats the boring fix. | Impact and evidence, not excitement. |
| **Sunk cost** | "We've already spent 3 months, let's finish it." | A fresh look at remaining value vs remaining effort. |

A framework does three useful things. It **breaks a big fuzzy question into smaller ones** you can estimate. It **makes assumptions visible**, so a disagreement becomes "I think reach is 50,000, not 5,000" rather than "I just don't like it". And it **creates a record**, so in three months you can check which guesses were wrong.

What a framework doesn't do: tell you your strategy. You need goals first ([A4.3](../04-strategy-and-vision/03-okrs-and-goal-setting.md)) and a roadmap of problems ([A5.1](01-outcome-based-roadmaps-now-next-later.md)). Frameworks rank options *within* that direction.

### 2. RICE: Reach, Impact, Confidence, Effort

RICE was developed at Intercom, the customer-messaging company, and explained in [Intercom's blog post on RICE](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/). [Tempo's guide](https://www.tempo.io/guides/rice-score-prioritization-framework-product-management) credits Sean McBride, then a PM on Intercom's growth team. It asks four questions of every idea:

| Factor | Question | How it's usually scored |
|---|---|---|
| **Reach** | How many people will this affect in a fixed period? | A real count, e.g. users or transactions per quarter |
| **Impact** | How much will it move the goal for each person reached? | 3 = massive, 2 = high, 1 = medium, 0.5 = low, 0.25 = minimal |
| **Confidence** | How sure are we about these estimates? | 100% = high, 80% = medium, 50% = low (below 50% is a "moonshot") |
| **Effort** | How much work will it take, across design, engineering and everyone else? | Person-months (Intercom scores anything under a month as 0.5) |

**RICE score = (Reach × Impact × Confidence) ÷ Effort.** The scales above are the ones summarised in [ProductPlan's RICE glossary](https://www.productplan.com/glossary/rice-scoring-model).

**Why it works.** It mirrors simple economics: value delivered (how many × how much × how likely) divided by cost. Confidence is the clever part. It punishes ideas you're excited about but have no evidence for, which is exactly where teams overestimate.

**How to recognise good RICE use:** reach is a real number pulled from analytics, not a guess; impact is tied to one named goal; and the team can explain each confidence level.

| Idea | Reach / quarter | Impact | Confidence | Effort (person-months) | RICE |
|---|---|---|---|---|---|
| Fix confusing OTP screen | 40,000 | 1 | 80% | 0.5 | 64,000 |
| New referral programme | 10,000 | 2 | 50% | 3 | 3,333 |
| Saved addresses | 25,000 | 0.5 | 100% | 1 | 12,500 |

The boring OTP fix wins by a mile. That's a common and useful result: RICE often surfaces small fixes on busy paths that nobody finds exciting.

### 3. ICE: Impact, Confidence, Ease

ICE is RICE's quicker cousin. Product coach Itamar Gilad writes that ICE scoring was "invented by Sean Ellis", the growth marketer who coined "growth hacking", and that RICE is a derivative of ICE that adds Reach ([Gilad on ICE scores](https://itamargilad.com/ice-scores/)).

- **Impact:** how much will this move our target metric? (1–10)
- **Confidence:** how strong is the evidence for that impact? (1–10)
- **Ease:** how easy is it to do? (1–10; roughly the opposite of person-weeks)

You multiply the three (or average them). ICE is popular with growth teams that run many small experiments a week, where speed of scoring matters more than precision.

**Why it works.** It's fast. A team can score 30 test ideas in a 45-minute meeting.

**Where it breaks.** 1–10 scales are vague, so two people give the same idea a 4 and an 8. Gilad's fix is to make **confidence evidence-based**: an opinion or a trend report earns very little confidence; data from a real test earns a lot. He also warns that "the scores themselves are meaningless": they help only if you go and test the top ideas.

| Use ICE when… | Use RICE when… |
|---|---|
| Ideas are small, cheap tests | Ideas are features costing weeks or months |
| Reach is roughly the same for all ideas (same funnel step) | Reach differs a lot between ideas |
| You'll re-score weekly | You score once a quarter for planning |

### 4. MoSCoW: sorting work for a fixed deadline

MoSCoW was created by Dai Clegg in 1994 for rapid application development and became a core part of the DSDM agile method ([background](https://en.wikipedia.org/wiki/MoSCoW_method)). The Agile Business Consortium, which maintains DSDM, explains it in its [guide to MoSCoW prioritisation](https://www.agilebusiness.org/resource/what-is-moscow-prioritization/):

| Category | Meaning | Simple test |
|---|---|---|
| **Must have** | Without it there's no viable solution. DSDM calls the set of Musts the *Minimum Usable SubseT*. | "What happens if this isn't there?" If the answer is "we can't launch", it's a Must. |
| **Should have** | Important but not vital. There's a painful workaround. | Could we launch and add it two weeks later? |
| **Could have** | Nice to have. The first thing to drop if time runs short. | Would most users notice it missing? |
| **Won't have this time** | Agreed *not* to do in this timeframe, and written down. | Recorded so it isn't sneaked back in. |

The most useful and least known rule: DSDM recommends **no more than about 60% of the effort be Must haves**, with around **20% as Could haves**. The Coulds are your safety cushion. If estimates turn out wrong, you drop Coulds and still hit the date with every Must done.

**Why it works.** It turns "everything is important" into an honest conversation about what *must* ship by a fixed date. It's especially useful with a non-negotiable deadline: a festival sale, a regulatory date, a client go-live.

**Where it breaks.** MoSCoW doesn't rank items *within* a category, and it gives no reason why something is a Must. Stakeholders tend to call everything a Must. That's why the 60% rule matters: it forces a real trade-off.

### 5. Kano: not all features make users happy in the same way

Professor Noriaki Kano published the model in 1984 in a paper titled "Attractive quality and must-be quality" ([background](https://en.wikipedia.org/wiki/Kano_model)). His insight: satisfaction is not a straight line. Different features affect happiness in different ways.

| Kano category | How it behaves | Everyday example |
|---|---|---|
| **Must-be (basic)** | Missing → very angry. Present → nobody notices. | A payment app that doesn't double-charge you |
| **One-dimensional (performance)** | More is better, in a straight line. | Faster delivery, lower fees, longer battery |
| **Attractive (delighter)** | Missing → nobody minds. Present → pleasant surprise. | Live tracking of your delivery partner when it was new |
| **Indifferent** | Users don't care either way. | A settings toggle almost nobody opens |
| **Reverse** | Some users actively dislike it. | Autoplay videos with sound |

**How you find the category.** Kano used a pair of questions for each feature:

- **Functional:** "How would you feel if the product *had* this?"
- **Dysfunctional:** "How would you feel if the product *did not have* this?"

Each is answered on a five-point scale: *I like it, I expect it, I'm neutral, I can tolerate it, I dislike it*. "Like it" + "dislike not having it" means performance. "Expect it" + "dislike not having it" means must-be. "Like it" + "neutral without it" means delighter.

**Why it matters for prioritisation.** RICE might tell you a delighter has a high score. Kano reminds you that if a **must-be is broken**, no delighter will save you. Fix basics first, invest steadily in performance, and sprinkle in delighters.

**The decay rule.** Categories move over time. Today's delighter becomes tomorrow's expectation. Live order tracking was a delight when food apps first showed it; now an app without it feels broken. So re-check Kano categories every year or two.

### 6. Cost of delay and WSJF: when timing changes the answer

RICE assumes value is the same whether you ship this month or next. Often it isn't. A feature for the IPL season is worth a lot in March and little in June.

**Cost of delay** asks: *how much value do we lose for each week this isn't live?* Donald Reinertsen made the idea central in *The Principles of Product Development Flow*; the Scaled Agile Framework (SAFe) quotes his line "If you only quantify one thing, quantify the Cost of Delay" ([SAFe WSJF](https://framework.scaledagile.com/wsjf/)).

SAFe turns it into **WSJF (Weighted Shortest Job First)**: relative cost of delay ÷ relative job size. Cost of delay itself is the sum of three things:

- **User and business value:** how much it's worth
- **Time criticality:** does value drop fast if we wait?
- **Risk reduction or opportunity enablement:** does it reduce risk or unlock future work?

**Why "shortest job first" works.** If two jobs are equally valuable, do the shorter one first. Its value starts flowing sooner, and the longer one is delayed only slightly.

| Job | Cost of delay (₹ lakh / week) | Duration (weeks) | WSJF | Order |
|---|---|---|---|---|
| A: festival offer page | 10 | 2 | 5.0 | 1st |
| B: new seller dashboard | 6 | 6 | 1.0 | 3rd |
| C: GST invoice fix | 4 | 1 | 4.0 | 2nd |

Doing A, then C, then B loses far less value than doing B first.

### 7. Where frameworks come from, and what they share

All four tools are answers to the same three questions:

1. **How much value?** (Reach × Impact; Kano category; cost of delay)
2. **How sure are we?** (Confidence)
3. **What does it cost?** (Effort; Ease; job size)

```mermaid
flowchart LR
    G["Goal / OKR"] --> O["Options<br/>(problems & ideas)"]
    O --> K["Kano: fix broken<br/>basics first"]
    K --> S["Score: RICE or ICE<br/>(+ cost of delay)"]
    S --> J["Sanity check:<br/>strategy, dependencies,<br/>risk"]
    J --> M["MoSCoW for the<br/>release / deadline"]
    M --> T["Test & learn;<br/>re-score"]
    T --> S
```
<p class="caption">Each tool answers a different question. Used in sequence, they move you from "what matters to users" to "what ships by the deadline".</p>

## Framework: The Prioritisation Stack

There's no single official method that combines these tools. The stack below is how this book recommends using them together, drawn from the sources linked above and from *Product Roadmaps Relaunched* (Lombardo et al.), which argues that prioritisation should start from outcomes, not feature lists ([book](https://www.oreilly.com/library/view/product-roadmaps-relaunched/9781491971710/)).

**Step 1: Anchor on one goal.** Write the outcome you're prioritising for: "raise successful bill payments per monthly user from 2.1 to 2.4 this quarter". Every score uses that goal for "impact". Ideas that don't serve it go to a separate list.

**Step 2: Write options as problems, then ideas.** List 8–15 candidates. For each, note the user problem and the evidence you have (support tickets, funnel data, research).

**Step 3: Kano pass.** Mark anything that's a broken basic (crashes, failed payments, data errors). These usually jump the queue; a score isn't needed to justify fixing what users expect to work.

**Step 4: Score the rest with RICE** (or ICE for small experiments). Pull reach from analytics. Get effort from engineering and design together, as a range. Agree confidence by evidence level.

**Step 5: Check time.** For anything with a real deadline or a fast-shrinking window, estimate cost of delay. Move it up if waiting is expensive.

**Step 6: Sanity check.** Look at the ranked list as a whole. Does it fit the strategy? Are dependencies respected? Is there one balanced bet (not only small fixes)? Does anything feel wrong? If so, find which assumption makes it feel wrong and debate that.

**Step 7: Commit with MoSCoW.** For the release or quarter, mark Musts (≤60% of capacity), Shoulds and Coulds (~20%), and an explicit Won't-have-this-time list. Share it.

**Step 8: Learn and re-score.** After launch, compare actual reach and impact with your estimates. Teams that do this get much better at estimating within a few quarters.

**When to use:** quarterly planning, choosing between competing feature requests, planning a release with a fixed date, or explaining a decision to stakeholders.

**When not to:**

- **For strategy.** Scoring can't tell you whether to enter a new market. That's a strategy call ([A4.2](../04-strategy-and-vision/02-good-strategy-vs-bad-strategy-the-kernel.md)).
- **For tiny decisions.** Don't RICE-score a copy change. Just do it.
- **When you have almost no data.** In very early products, talk to users and test the riskiest assumption first ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)). Scores built on pure guesses give false precision.
- **For non-negotiables.** Legal, security and must-be fixes shouldn't compete on score with growth ideas.

## Diagram

![Kano model chart: horizontal axis from feature missing to fully done, vertical axis from frustrated to delighted, with curves for must-be, performance and delighter features](../../assets/A5.2/kano-model.svg)
<p class="caption">Notice the asymmetry: doing a must-be well only gets you back to neutral, while a delighter costs nothing when missing. And every curve drifts downward over time as users get used to it.</p>

## Worked example

You're the PM for bill payments in a UPI app. About **20 lakh people** use it each month. They make **2.1 bill payments per month** on average (electricity, mobile recharge, broadband, gas). Your quarterly goal: raise that to **2.4**. Your squad has about **6 person-months** of capacity this quarter.

**Step 1: Anchor on the goal.** Impact in every score means "more successful bill payments per monthly user". Ideas aimed at anything else (say, brand awareness) go on a separate list.

**Step 2: List options with evidence.**

| # | Option | Evidence you have |
|---|---|---|
| 1 | Smart retry for failed payments | 3% of payments fail; support tickets on "money debited, bill not paid" |
| 2 | Auto-fetch bills + due-date reminders | 30% of users have a recurring biller saved; interviews show people forget due dates |
| 3 | Dark mode | Frequently requested in app reviews |
| 4 | Hindi and Telugu interface | 10% of users have their phone in an Indian language; no test yet |
| 5 | Scratch-card cashback on bills | Competitors run them; worked for a past recharge campaign |
| 6 | Split a bill with flatmates | A few requests; no data |

**Step 3: Kano pass.** Option 1 is a **broken must-be**. Users expect a payment to either work or fail cleanly. "Money debited, bill not paid" is the kind of failure that makes users leave. It goes on the list as a Must, whatever its score. You still score it, to size it.

Quick numbers: 20 lakh users × 2.1 payments × 3 months ≈ **1.26 crore payments a quarter**. 3% fail, so about **3.8 lakh failed payments**, hitting roughly **2.5 lakh users**.

**Step 4: Score with RICE.**

| Option | Reach (users / quarter) | Impact | Confidence | Effort (person-months) | RICE |
|---|---|---|---|---|---|
| 1 Smart retry | 2,50,000 | 2 | 80% | 1 | **4,00,000** |
| 2 Auto-fetch + reminders | 6,00,000 | 1 | 80% | 2 | **2,40,000** |
| 5 Scratch-card cashback | 8,00,000 | 0.5 | 50% | 1.5 | **1,33,333** |
| 3 Dark mode | 10,00,000 | 0.25 | 50% | 1 | **1,25,000** |
| 4 Hindi + Telugu | 2,00,000 | 2 | 50% | 3 | **66,667** |
| 6 Split bill | 60,000 | 1 | 50% | 2 | **15,000** |

Two scores deserve a closer look:

- **Dark mode** scores well only because its reach is huge. But "impact on payments per user" is honestly tiny, and confidence is low. Kano would call it a performance or indifferent feature for most users. It's a fine Could, not a priority.
- **Language support** scores low because confidence is 50% and effort is high. But it may matter for your growth in smaller cities. Rather than accept or reject it on a weak score, **raise the confidence cheaply**: translate only the three main payment screens for a small test group (about 0.5 person-months).

**Step 5: Check time.** Nothing has a hard external date this quarter. But auto-fetch has some time value: the next quarter includes the festival season, when spending and bill-related reminders matter more. That nudges it firmly into the Musts.

**Step 6: Sanity check.** The scratch card raises a guardrail question: are you *buying* payments with cashback that costs more than you earn? You keep it only as a capped test with a cost-per-extra-payment limit.

**Step 7: Commit with MoSCoW.**

| Category | Items | Effort | Share of 6 person-months |
|---|---|---|---|
| **Must** | Smart retry; auto-fetch + reminders | 3 | 50% |
| **Should** | Language pilot (3 screens); capped scratch-card test | 2 | 33% |
| **Could** | Dark mode | 1 | 17% |
| **Won't (this quarter)** | Split bill; full language rollout | — | — |

Musts stay under DSDM's 60% guide, and the Could gives a cushion if estimates slip.

**Step 8: What is it worth?** Assumptions are marked; replace them with your own data.

| Item | Assumption | Extra successful payments / quarter |
|---|---|---|
| Smart retry | Recovers 40% of 3.8 lakh failed payments | ~1.5 lakh |
| Auto-fetch + reminders | 10% of the 6 lakh users pay one extra bill a month in-app | ~1.8 lakh |
| **Total** | | **~3.3 lakh** |

3.3 lakh on a base of 1.26 crore is about **+2.6%**. That lifts payments per monthly user from 2.1 to roughly **2.16**, not 2.4. If you earn about ₹3 per payment (an assumption), that's around ₹10 lakh a quarter, plus fewer angry users.

**The honest lesson:** the top-scoring work is clearly right, but it won't reach the goal on its own. Either the goal is too ambitious for one quarter, or you need a bigger bet (perhaps the language pilot shows a large effect). Prioritisation frameworks are good at revealing exactly this gap early, which is far better than discovering it in the quarterly review.

## Going deeper: nuances and trade-offs

### 1. False precision: a score is an argument, not a measurement

A RICE score of 2,40,000 looks scientific. It isn't. It's four guesses multiplied together, and errors multiply too. If reach is 30% too high and impact is one level too high, the score can be off by 2–3×.

How experienced PMs handle it:

- **Look at big gaps, not small ones.** 4,00,000 vs 66,667 is a real difference. 1,33,333 vs 1,25,000 is a tie.
- **Use ranges for effort.** "1–3 person-months" is more honest than "2".
- **Debate the input, not the output.** "Why do you think impact is 2?" is a better conversation than "I don't like this score".
- **Track estimates vs actuals.** After a quarter, check how far off reach and impact were. That's how a team's confidence levels become meaningful.

### 2. Confidence should come from evidence, not mood

Many teams give 80% confidence to everything they like. That defeats the point. Tie confidence to the *kind* of evidence you have. Gilad's [ICE article](https://itamargilad.com/ice-scores/) argues that opinions and trend reports are weak evidence, while data from real users and tests is strong. A simple ladder:

| Evidence | Suggested confidence |
|---|---|
| Our own belief, or a senior person's request | Low (≤50%) |
| A few customer requests or a competitor has it | Low to medium |
| Clear analytics data (e.g. funnel drop-off) or many interviews | Medium (~80%) |
| A prototype test, fake-door test or A/B result | High (~100%) |

The useful habit: **when an important idea has low confidence, don't argue. Run a cheap test to raise it** ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)).

### 3. Scoring frameworks favour small, safe work

Effort sits in the denominator, so RICE and ICE love quick wins. That's good for a while. But a team that only ever picks the top score can end up making many small improvements and never a big leap. Big, uncertain bets almost always score badly: high effort, low confidence.

A common fix is a **portfolio**. Decide upfront how capacity splits across kinds of work, then score *within* each bucket. For example:

| Bucket | Share of capacity | Scored how |
|---|---|---|
| Fix basics and tech debt | 20–30% | Severity and reach |
| Improve core metrics | 50–60% | RICE |
| Bigger bets / exploration | 10–20% | Strategic fit + learning value |

The exact split depends on your stage. A young startup may put more in bets; a mature payments product more in reliability.

### 4. Not everything should be scored

Some work doesn't compete on score:

- **Legal and regulatory requirements** (data protection, payment rules). Missing a deadline here can stop the business.
- **Security and privacy issues.** In June 2024 Microsoft held back a headline feature for this reason (see the real-world examples below).
- **Broken basics** (crashes, data loss, wrong charges).
- **Commitments already made** to a customer, if they're real ([A5.1](01-outcome-based-roadmaps-now-next-later.md) covers high-integrity commitments).

Put these in a separate lane at the top, then score everything else. Mixing them in makes scores meaningless, because a legal item will be forced to "win" anyway.

### 5. Dependencies and sequencing

Scores treat each idea as independent. Real work isn't. A new payments screen may depend on an API the platform team hasn't built yet. A delighter may only make sense after a basic is fixed.

Before committing, draw the dependencies. Sometimes a low-scoring "enabler" (say, cleaning up the biller database) must go first because three high-scoring ideas depend on it. SAFe's cost of delay explicitly includes **opportunity enablement** for this reason ([SAFe WSJF](https://framework.scaledagile.com/wsjf/)).

### 6. How it changes by company and product type

- **Early-stage startup:** too little data for good RICE. Prioritise by riskiest assumption and learning speed; use ICE for quick tests.
- **Growth-stage B2C (India and elsewhere):** RICE shines because reach data is rich. Watch festival cycles, salary-day spikes and city tiers; reach for a feature can be very different in Tier-1 vs Tier-2 cities.
- **B2B SaaS:** reach in "users" misleads. Count **accounts** or **revenue (ARR) affected**. One enterprise customer can matter more than 1,000 free users. Be careful, though: building only for the largest customer can turn the product into custom software.
- **Marketplaces:** each idea affects two sides (buyers and sellers, riders and drivers). Score impact on both, and watch for ideas that help one side by hurting the other.
- **AI features:** effort includes evaluation, data and ongoing model costs, not just build time. Confidence should be lower until you've run evals ([B3.1](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md), [B5.1](../../part-b/05-strategy-and-business/01-ai-pricing-and-unit-economics.md)).

### 7. Kano in practice: the survey is harder than it looks

Running a proper Kano survey takes care:

- Ask about **benefits users understand**, not technical features. "Bills appear automatically when they're due" beats "biller API integration".
- You need enough responses per segment. Delighters for new users can be basics for power users.
- Results go stale. Re-run every year or two, because categories drift downwards.

Many teams use a lighter version: in interviews, ask "how would you feel if we removed this?" That one question separates must-bes from nice-to-haves surprisingly well.

### 8. The politics: frameworks are also communication tools

Frameworks are as much about **getting agreement** as about getting the answer. A shared scoring sheet:

- shows stakeholders their request was considered fairly
- moves arguments from people to assumptions
- creates a record for "why didn't we do X?" three months later

But beware **framework theatre**: teams that fiddle with numbers until the score matches a decision already made. If you notice that, say so. It's better to write "we're doing this for strategic reasons" openly than to fake a score. Saying no to the items below the line is its own skill, covered in [A5.3](03-managing-the-backlog-and-saying-no.md) and [A11.4](../11-stakeholder-management-and-com/04-handling-conflict-and-saying-no.md).

## Real-world examples (2023 onwards)

!!! example "Zomato, November 2024: a problem with huge reach gets a feature"
    On 10 November 2024, Zomato launched **Food Rescue**. CEO Deepinder Goyal said that over **4 lakh "perfectly good orders"** were being cancelled every month, even though Zomato's cancellation policy gives no refund. With Food Rescue, a cancelled order pops up for customers within **3 km** of the delivery partner carrying it, at a discounted price. It shows for a few minutes only, to keep food fresh. Ice cream, shakes and other perishables are excluded. The money goes to the original customer and the restaurant; Zomato said it would keep nothing except government taxes ([Business Today](https://www.businesstoday.in/latest/corporate/story/zomato-launches-food-rescue-feature-to-combat-food-waste-453225-2024-11-10)).

    **PM lesson:** the case for the feature started with **reach**: a measured, monthly number of affected orders. It also shows impact on more than one party (the customer who cancelled, the restaurant, the nearby buyer, food waste), which is typical for marketplaces. And note the guardrails built into the design (short window, no perishables, Zomato not profiting), so the feature doesn't accidentally encourage cancellations.

!!! example "Microsoft, June 2024: when security outranks a launch feature"
    Microsoft announced **Recall**, an AI feature that takes regular snapshots of your screen so you can search your past activity, as a headline feature of its new Copilot+ PCs launching on 18 June 2024. After a backlash from security researchers, it first made Recall off by default. Then, on 13 June, it said Recall would **not ship with the PCs at launch**. It would go first to its Windows Insider testing programme to "seek additional feedback", with added protections such as decrypting snapshots only after the user signs in with Windows Hello ([SecurityWeek](https://www.securityweek.com/microsoft-delaying-recall-feature-to-improve-security/)). SecurityWeek noted the work would be guided by Microsoft's Secure Future Initiative, unveiled in November 2023.

    **PM lesson:** however well a feature scored on reach and marketing impact, a security risk moved it out of the "launch" set. That's the "not everything should be scored" lane in action: trust and safety act as a hard constraint, not one factor among many. It also shows the cost of prioritising launch dates over must-be qualities (here, privacy) and fixing it later, in public.

## Common mistakes

!!! warning "Watch out for"
    - **Scoring without a goal.** "Impact" on what? Without one named outcome, every score is apples vs oranges.
    - **Guessing reach** when analytics could tell you. Reach is the one input you can usually measure.
    - **80% confidence on everything.** Tie confidence to the type of evidence, or drop it.
    - **Effort from the PM alone.** Get estimates from engineering and design, as a range.
    - **Treating the ranked list as the decision.** Always do a sanity check for strategy, dependencies and balance.
    - **Calling everything a Must.** If Musts are more than ~60% of capacity, you have no cushion and will miss the date.
    - **Forgetting the Kano decay.** Last year's delighter may be this year's basic, and missing it now hurts.
    - **Never checking estimates afterwards.** Without comparing predicted and actual impact, the team never gets better at scoring.

## Common questions

**Which framework is best?**
None is best for everything. RICE for comparing features with different reach; ICE for many small experiments; MoSCoW for a fixed-date release; Kano for understanding how features affect satisfaction; cost of delay when timing matters. Most strong teams use two or three together.

**Should I show RICE scores to stakeholders?**
Yes, along with the inputs. The inputs are the interesting part. A sales leader who disagrees will usually challenge reach or impact, which is a much better conversation than "why is my feature not on the list?"

**What if leadership overrides the scores?**
Sometimes they should: they may know about strategy, deals or risks you don't. Ask what they know, and write the reason down. If overrides happen all the time, the problem is upstream: goals or strategy aren't clear enough for the scores to reflect them.

**How often should we re-prioritise?**
Score big items quarterly, with a light monthly check. Growth teams using ICE often re-score weekly. Re-prioritise immediately when something big changes: a competitor launch, a new regulation, a test result.

**Can I use these for bugs and tech debt?**
Partly. Severe bugs are must-be fixes and go in their own lane. For smaller bugs and tech debt, a simple "user impact × frequency" sort works better than full RICE. Many teams reserve a fixed share of capacity for debt ([A7.4](../07-execution-and-delivery/04-working-with-engineers-estimates-and-tech-debt.md)).

**Can AI do the prioritising for me?**
AI tools can help summarise feedback, estimate reach from data and draft scores. But the judgement on goals, confidence and trade-offs stays with you. Early research suggests people use AI rankings as a second opinion rather than an authority (see Research happening now).

## In the interview

!!! question "In the interview"
    **How it's tested:** prioritisation questions appear in product sense and execution rounds. Common forms: "You have these five features and one quarter, what do you build?", "How do you prioritise your roadmap?", or "Tell me about a time you had to say no."

    **Sample question:** *"You're the PM for a food delivery app. Sales wants a restaurant analytics dashboard, support wants better order-issue reporting, and growth wants a referral programme. You can do one this quarter. Which and why?"*

    **Outline of a strong answer:**

    1. **Clarify the goal:** what's the company optimising for this quarter? Customer retention, restaurant retention, or new users?
    2. **Name the users and problems** behind each request, not the features.
    3. **Check for broken basics:** if order issues are causing churn, that's a must-be and may win outright.
    4. **Estimate RICE roughly, out loud:** "Order issues hit maybe 5% of orders, which at our scale is large; impact on retention is high; confidence is medium from support data; effort is moderate."
    5. **Mention timing:** is anything time-critical (a festival season, a competitor move)?
    6. **Decide, and say what you'd say no to and how** you'd keep the other teams on board.
    7. **Name the metric and guardrail** you'd use to know it worked.

    Interviewers listen for a clear goal, structured trade-offs, honest uncertainty, and a decision. Reciting the RICE formula alone isn't enough; *applying* it with rough numbers is.

## Research happening now

!!! info "Research happening now"
    - **Do people follow AI's priority rankings? (Chalmers University, PROFES 2025 conference, published December 2025).** Amna Pir Muhammad, Richard Berntsson Svensson and Irum Inayat asked participants to rank requirements for two hypothetical projects, then showed them rankings from a large language model (LLM) and let them revise. Most kept their original decisions, treating the LLM as a cognitive aid rather than an authority; their confidence rose and perceived effort fell ([Chalmers research page](https://research.chalmers.se/en/publication/549630)). *Status: peer-reviewed conference paper; small controlled study, so treat as early evidence.*
    - **Prioritisation is the top challenge for many product teams (Atlassian State of Product 2026).** Atlassian surveyed 700 product people at companies with 500–10,000 employees in the US, Germany and France. 39% named prioritising features as their most significant challenge, 49% said they lack time for strategic planning and roadmaps, and 77% were not using AI to manage shifting priorities ([report PDF](https://dam-cdn.atl.orangelogic.com/AssetLink/iv3u81ou0u70gsy04ia61oci00d0h0je.pdf)). *Status: vendor survey (Atlassian sells product-planning tools); not peer-reviewed.*
    - **How often frameworks get overridden (ProductPlan, 2026).** ProductPlan's [State of Product Management Report 2026](https://www.productplan.com/ebooks/the-state-of-product-management-report-2026), based on 250 product leaders, headlines that over 60% of prioritisation frameworks are overridden by leadership escalations. *Status: vendor report behind a sign-up form; method not shown on the public page, so treat the number as indicative only.*

## Try it yourself (25 minutes)

Pick an app you use weekly (a food app, a UPI app, a learning app). Imagine you're its PM and your goal is "more weekly active users who complete the main task".

1. Write down 5 improvement ideas from your own experience or app reviews.
2. For each, classify it with Kano (must-be, performance, delighter, indifferent).
3. RICE-score them with rough numbers. State where each number came from.
4. Apply MoSCoW for one quarter with a capacity of 4 person-months.
5. Write one sentence for each "Won't" explaining why.

??? success "Check your answer"
    Check your work against this list:

    - [ ] You named **one goal** and used it for every impact score.
    - [ ] Any **broken must-be** (crash, failed payment, wrong data) went to the top, outside the scores.
    - [ ] **Reach** is a count over a fixed period, with a stated source or assumption.
    - [ ] **Confidence** levels match the evidence (a hunch is ≤50%).
    - [ ] **Effort** is in person-months and includes design and testing, not just coding.
    - [ ] Musts are **≤60%** of the 4 person-months (≤2.4), with something in Could as a cushion.
    - [ ] Every **Won't** has a reason a stakeholder would accept.
    - [ ] You noticed at least one place where the score and your gut disagreed, and named the assumption behind it.

    Example: for a UPI app, "payment stuck in pending with no status" is a must-be fix; "spend insights by category" is a performance feature with medium reach; "custom themes" is likely indifferent for most users.

## How this connects

- [A5.1 Outcome-based roadmaps: Now/Next/Later](01-outcome-based-roadmaps-now-next-later.md): frameworks rank work *within* the problems and outcomes on your roadmap.
- [A5.3 Managing the backlog and saying no](03-managing-the-backlog-and-saying-no.md): what to do with everything below the line.
- [A4.3 OKRs and goal setting](../04-strategy-and-vision/03-okrs-and-goal-setting.md): the goal that defines "impact" in every score.
- [A2.3 Assumption testing, prototypes and MVPs](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md): how to raise confidence cheaply before committing.
- [A8.2 North Star metric and metric trees](../08-product-metrics/02-north-star-metric-and-metric-trees.md): a metric tree shows which input each idea moves.

## Go deeper

- **Article:** [Intercom: RICE, simple prioritization for product managers](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/). The original explanation of RICE from the team that created it.
- **Article:** [Itamar Gilad: ICE scores](https://itamargilad.com/ice-scores/). How to use ICE properly, with evidence-based confidence, and its limits.
- **Guide:** [Agile Business Consortium: What is MoSCoW prioritisation?](https://www.agilebusiness.org/resource/what-is-moscow-prioritization/). The official DSDM guidance, including the 60% Must rule.
- **Reference:** [SAFe: Weighted Shortest Job First](https://framework.scaledagile.com/wsjf/). Cost of delay and WSJF as used in large organisations.
- **Background:** [Kano model](https://en.wikipedia.org/wiki/Kano_model). The categories, the question pair and the evaluation table, with references to Kano's 1984 paper.
- **Book:** [*Product Roadmaps Relaunched*](https://www.oreilly.com/library/view/product-roadmaps-relaunched/9781491971710/) by Lombardo, McCarthy, Ryan and Connors. Has a full chapter on prioritisation methods tied to outcomes.
- **Listen:** [Breakout Growth Podcast: Prioritizing high-impact growth experiments with ICE](https://the-breakout-growth-podcast.castos.com/episodes/growth-snack-prioritizing-high-impact-growth-experiments-with-ice). Sean Ellis's own podcast episode on ICE, per its title and description.

## Key takeaways

- Frameworks don't decide for you; they **make your guesses visible** so the team can debate assumptions, not opinions.
- **RICE** = Reach × Impact × Confidence ÷ Effort. Measure reach; tie confidence to evidence; get effort from the team.
- **ICE** is the fast version for many small experiments. **MoSCoW** sorts work for a fixed deadline: keep Musts ≤60%.
- **Kano**: fix broken basics first, improve performance steadily, add delighters, and remember delighters decay into basics.
- **Cost of delay / WSJF** matters when value shrinks with time: do short, valuable, time-critical work first.
- Keep **legal, security and broken basics** in their own lane; don't make them compete on score.
- Compare **estimates with actual results** each quarter. That's how scoring gets better.

## Updates

*No updates yet.*
