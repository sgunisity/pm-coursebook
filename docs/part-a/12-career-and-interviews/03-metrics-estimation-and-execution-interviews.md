---
id: A12.3
title: "Metrics, estimation and execution interviews"
last_reviewed: 2026-12-13
---

# A12.3 Metrics, estimation and execution interviews

## In one line

Analytical PM interviews test whether you can define what success looks like, find out why a number moved, weigh trade-offs with numbers, and estimate unknown quantities from sensible assumptions, all while thinking out loud in a clear structure.

## Why this matters

Almost every PM loop has at least one analytical round, and Indian companies are especially fond of "guesstimates". These rounds aren't maths exams. They test the judgement you use every week as a PM: choosing the right metric, not panicking when a dashboard turns red, and making a call when two goals pull in opposite directions. The skills transfer directly to the job.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Success metric** | The number that tells you if a product or feature is doing its job for users and the business. |
| **Guardrail (counter) metric** | A number you watch to make sure improving one thing isn't quietly harming another. |
| **Metric drop (root cause) question** | "Metric X fell 10%. What do you do?" You find whether it's real, where it's coming from and why. |
| **Segmenting** | Splitting a number by platform, region, user type, etc. to see where a change is concentrated. |
| **Guesstimate / Fermi estimate** | Estimating an unknown number by breaking it into smaller pieces you can reasonably guess. |
| **Top-down vs bottom-up** | Starting from a big total and narrowing down, vs building up from units (people, stores, trips). |
| **Trade-off question** | "Feature A raises revenue but lowers engagement. Do you launch?" Tests how you weigh competing goals. |
| **Sanity check** | A quick second calculation or comparison that tells you if your answer is in the right range. |

## The idea, simply

!!! tip "Analogy: the family doctor"
    You go to a family doctor with a fever. A bad doctor hears "fever" and writes a prescription.

    A good doctor first checks the thermometer is working. Then asks: since when? Anyone else at home sick? Any travel? She narrows it down: the whole family has it, so it's probably something you all ate or caught, not your old knee injury. She orders one or two tests, not twenty. Then she decides, and tells you what to watch for ("if it's not down in three days, come back").

    Metrics interviews want the second doctor. Check the data is real, narrow it down by asking where and when, form a few hypotheses, test the likely ones, decide, and name what you'll watch next.

    Estimation is the same doctor guessing your weight before you step on the scale: not magic, just breaking it into height, build and age, then checking against the scale.

### 1. Three families of analytical questions

| Family | Typical prompts | What it really tests |
|---|---|---|
| **Metrics** | "How would you measure success for WhatsApp Channels?" · "Daily orders dropped 8%. Why?" | Choosing meaningful metrics; structured diagnosis |
| **Estimation** | "How many UPI payments happen in India each day?" · "Estimate the market for EV chargers in Pune." | Breaking down the unknown; sensible assumptions; comfort with numbers |
| **Execution / trade-offs** | "Ads raise revenue 5% but cut time spent 2%. Launch?" · "Your launch is two weeks late. What do you do?" | Prioritising under pressure; weighing goals; making a call |

Companies label these rounds differently. Meta calls its version **analytical thinking** (formerly "product execution"): a 45-minute round covering goal setting and metrics, debugging a metric change, and trade-offs. Sample prompts include defining success for an AI chat product and explaining a 10% drop in Facebook Groups usage ([IGotAnOffer, updated July 2026](https://igotanoffer.com/blogs/product-manager/facebook-execution-interview)). Razorpay has described a problem-solving round where a typical case is diagnosing a 10% dip in app conversion ([Razorpay](https://razorpay.com/unfiltered/how-we-hire-product-managers-and-what-to-expect-in-your-pm-interviews-at-razorpay/)).

### 2. "How would you measure success?"

The trap is to list ten metrics. A strong answer moves from **why the product exists** to **what users do** to **which few numbers prove it**. Interview-prep guides often teach this as **GAME**: Goals, Actions, Metrics, Evaluation ([IGotAnOffer](https://igotanoffer.com/blogs/product-manager/facebook-execution-interview)).

| Step | Question | Example: UPI AutoPay (automatic recurring payments) in a payments app |
|---|---|---|
| **Goals** | Why does this exist, for users and the business? | Users: never miss a bill. Business: more habitual, recurring payments through our app. |
| **Actions** | What do users do when it's working? | Set up a mandate; payments succeed each month; users don't cancel. |
| **Metrics** | Which numbers capture those actions? | **Success:** monthly successful AutoPay payments. **Inputs:** mandate set-up completion rate; payment success rate. **Guardrails:** mandate cancellations, complaints about unexpected debits. |
| **Evaluation** | What are the weaknesses of these metrics? How would you check? | Raw payment count can rise just because big billers join. Also track success *per active mandate* and set-up rate by biller type. |

**Rules of thumb:**

- **One primary metric, a few inputs, one or two guardrails.** That's usually 4–6 numbers in total.
- **Prefer metrics users would agree show value** (successful payments, not screen views). See [A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md) and [A8.2](../08-product-metrics/02-north-star-metric-and-metric-trees.md).
- **Always say what could go wrong with your metric.** That's the "evaluation" step, and it's where strong candidates stand out.

### 3. "Metric X dropped. What do you do?"

This is the most common analytical question. It tests whether you can stay calm and narrow down a messy problem. Guides call this **DEC** (Define, Explore, Conclude) or similar; [A8.6](../08-product-metrics/06-diagnosing-a-metric-drop.md) covers a fuller six-step version. In an interview, this sequence works:

```mermaid
flowchart TD
    A["Clarify the metric<br/>definition, size, timing"] --> B{"Is the drop real?<br/>tracking, logging, dashboards"}
    B -- "No: data bug" --> F["Fix the data,<br/>tell stakeholders"]
    B -- "Yes" --> C["Internal or external?<br/>releases, outages vs festivals, rivals"]
    C --> D["Segment it<br/>platform, region, user type"]
    D --> E["Walk the funnel<br/>which step broke?"]
    E --> G["Rank hypotheses,<br/>test the top 2"]
    G --> H["Fix, then watch<br/>a guardrail"]
```
<p class="caption">Notice the order: rule out a data problem first, then go from broad (internal vs external) to narrow (segment, funnel step). Most candidates jump straight to the last box.</p>

| Step | Questions to ask out loud | Example: "Daily food orders dropped 8% yesterday" |
|---|---|---|
| **Clarify** | How is the metric defined? How big is the drop vs normal ups and downs? Sudden or gradual? | Orders placed (not delivered); usual daily swing is ±3%, so 8% is unusual; sudden. |
| **Is it real?** | Any tracking change, app release or logging bug? Do other sources agree? | Payment-gateway data shows the same drop, so it's real. |
| **Internal vs external** | Did we ship anything? Outage? Festival, weather, competitor offer, regulation? | No release. Heavy rain in two cities. A rival ran a 50%-off campaign. |
| **Segment** | Which platform, city, user group, restaurant type? | Drop concentrated in Mumbai and Pune; other cities flat. |
| **Funnel** | Where in the journey did people stop? | App opens normal; "restaurant available" rate fell, so fewer could order. |
| **Hypothesise and test** | What are the 2–3 likely causes? What data proves each? | Rain → fewer delivery partners online → many restaurants shown as "unavailable". Check rider log-ins by city. |
| **Act and watch** | Fix, communicate, and what will you monitor? | Rain surge incentives for riders; monitor delivery times and cancellations as guardrails. |

**The single best habit:** say "Before I look for causes, I'd confirm the drop is real" out loud. Interviewers listen for it.

### 4. Trade-off questions

"Showing ads in Stories raises revenue 5% but cuts time spent by 2%. Do you launch?" There's no right answer, but there's a right way to reason:

1. **Go back to the goal.** What is the company optimising for right now: long-term engagement, revenue, a specific strategic bet?
2. **Put both sides in one unit if you can.** E.g. "What is 2% time spent worth in future revenue? If lower engagement reduces future ad inventory by more than 5%, it's a loss."
3. **Separate short-term from long-term.** A 2% drop in time spent might hide a bigger long-term drop in retention. Ask for (or propose) a longer holdout test ([A9.3](../09-experimentation/03-experiment-pitfalls-and-culture.md)).
4. **Look inside the average.** Is the 2% drop spread evenly, or are new users hit much harder? Hurting new users is usually worse.
5. **Set a guardrail and decide.** "I'd launch to 10%, with a guardrail: if 4-week retention falls by more than 0.5 points, we roll back."

| If you push… | …also watch |
|---|---|
| Revenue per user | Retention, complaints, uninstalls |
| Notifications sent | Opt-outs, app uninstalls |
| Delivery speed | Rider safety incidents, order accuracy |
| Sign-up conversion | Fraud rate, early churn |

### 5. Estimation questions (guesstimates)

Estimation questions are named after the physicist **Enrico Fermi**, famous for quick, reasonable guesses. His classic puzzle asked how many piano tuners work in Chicago. You can't know it, but you can break it down: people → households → pianos → tunings per year → tunings one tuner can do ([Plus Magazine](https://plus.maths.org/content/art-guessing)). Fermi reportedly estimated the strength of the first atomic bomb test by dropping scraps of paper and watching how far the blast carried them; his guess was within a factor of two of the measured value.

**Why it works:** each small guess may be off, but if you're careful, the errors often partly cancel and you land in the right order of magnitude.

The structure that works in interviews:

| Step | What to do | Example: "Daily UPI payments in India" |
|---|---|---|
| **1. Clarify** | What exactly are we counting? Which time period and geography? | All UPI transactions (person-to-person and to merchants), per day, India. |
| **2. Choose an approach** | Top-down (from population) or bottom-up (from shops, trips)? | Top-down from smartphone users, then by usage segment. |
| **3. Write the formula** | Say it before you calculate. | Users × share using UPI × payments per user per day, by segment. |
| **4. Make assumptions out loud** | Round numbers; give a reason for each. | "Urban heavy users pay for chai, auto, groceries: about 4 a day." |
| **5. Calculate** | Show your maths; round as you go. | See the worked example. |
| **6. Sanity-check** | Compare with a second method or a known fact. | Compare with NPCI's published daily average, or cross-check with value per payment. |

**Top-down vs bottom-up:**

| | Top-down | Bottom-up |
|---|---|---|
| **Starts from** | A big total (population, households) | Units of supply or use (stores, riders, seats) |
| **Good for** | Consumer products, market sizes | Supply-limited things: restaurants, clinics, chargers |
| **Risk** | Easy to over-count; misses capacity limits | Easy to miss whole segments |
| **Example** | Pizzas sold in Bengaluru per day from population | Pizzas from number of outlets × orders per outlet |

Using both and comparing is the strongest sanity check. This is the same skill as market sizing in [A3.1](../03-market-research/01-market-sizing-tam-sam-som.md).

### 6. Doing maths out loud without stress

Interviewers aren't testing arithmetic. They are testing whether you stay organised.

- **Round aggressively.** Say "about 65 crore smartphone users", not "64.7 crore". Exact figures only slow you down.
- **Know lakh/crore conversions cold**, especially if you interview with global companies:

| Indian | International |
|---|---|
| 1 lakh | 100,000 |
| 10 lakh | 1 million |
| 1 crore | 10 million |
| 100 crore | 1 billion |
| 1 lakh crore | 1 trillion |

- **Write numbers down** on the whiteboard or doc as you go, with units.
- **Give a range at the end** ("roughly 70–90 crore a day") and say which assumption moves it most.
- **Check your units.** Per day vs per month errors are the most common slip.

### 7. Execution questions: prioritising and deciding under pressure

Execution questions put you in a messy situation and ask what you'd do:

| Prompt | What a strong answer does |
|---|---|
| "Engineering says the launch will slip two weeks. What do you do?" | Understands why; separates must-have from nice-to-have scope; checks if a date is truly fixed (a festival, a regulatory deadline); proposes options (cut scope, staged rollout, move date) with trade-offs; communicates early ([A7.5](../07-execution-and-delivery/05-launches-and-release-management.md)). |
| "You have three features and capacity for one. Which do you build?" | Ties each to the goal; estimates impact and effort with numbers; considers risk and dependencies; decides and says what's deferred ([A5.2](../05-roadmaps-and-prioritisation/02-prioritisation-frameworks-rice-ice-moscow-kano.md)). |
| "Your A/B test shows +3% conversion but −1% average order value. Ship?" | Converts both to revenue or margin; checks significance and segments; considers long-term effects; decides with a guardrail ([A9.2](../09-experimentation/02-statistics-in-plain-english.md)). |
| "A key stakeholder wants a feature you think is wrong." | Shows how you'd understand their goal, bring data, offer alternatives, and escalate jointly if needed ([A11.4](../11-stakeholder-management-and-com/04-handling-conflict-and-saying-no.md)). |

The common pattern: **clarify the goal, lay out options, quantify, decide, and say what you'd watch.**

## Frameworks

### Fermi estimation

**Who and when:** named after physicist Enrico Fermi (1901–1954), known for quick order-of-magnitude estimates such as the "piano tuners in Chicago" problem ([Plus Magazine](https://plus.maths.org/content/art-guessing)).

**Steps:** clarify what's being counted → choose top-down or bottom-up → write the formula → state each assumption with a reason → calculate with round numbers → sanity-check with a second method or known fact → give a range and the most sensitive assumption.

**When to use:** guesstimates in interviews; sizing an idea before building ([A3.1](../03-market-research/01-market-sizing-tam-sam-som.md)); checking if a number someone gives you is plausible.

**When not to:** when real data exists and the decision is big. In real work, an estimate tells you whether it's worth looking up the real number, not that you can skip it.

### GAME and DEC (interview-prep structures)

**Who:** widely taught by PM interview-prep guides for Meta-style analytical rounds ([IGotAnOffer](https://igotanoffer.com/blogs/product-manager/facebook-execution-interview)); not from a single academic source.

- **GAME** for "define success": **G**oals (user and business) → **A**ctions (what users do when it works) → **M**etrics (primary, inputs, guardrails) → **E**valuation (weaknesses of those metrics).
- **DEC** for "metric dropped": **D**efine (clarify the metric and the change) → **E**xplore (real or not, internal vs external, segments, funnel) → **C**onclude (likely cause, fix, what to watch).

**When to use:** as checklists so you don't skip the evaluation of your own metrics, or the "is it real?" check. **When not to:** as a script to recite. As with CIRCLES ([A12.2](02-product-sense-and-design-interviews-circles.md)), interviewers want your reasoning, not the acronym.

## Diagram

![An estimation tree. The top box is UPI payments per day. It splits into smartphone users times share using UPI, giving monthly UPI users. That splits into three segments: heavy users at 4 payments a day, regular users at 1.5 a day, and light users at 0.3 a day. The three results add up to about 77 crore payments a day, compared with NPCI's figure of 82.4 crore.](../../assets/A12.3/estimation-tree.svg)
<p class="caption">Break the unknown into a tree of guessable pieces, segment where behaviour differs a lot, then compare the total with a published figure. Notice that the heavy-user branch drives most of the answer, so that's the assumption to defend.</p>

## Worked example

**Prompt:** *"Estimate how many UPI payments happen in India per day."* Then a follow-up: *"Your app handles some of these. What would a 1-point improvement in payment success be worth?"*

Numbers marked *assumption* are the kind you'd state and justify out loud. They're illustrative, not official statistics.

**Step 1 — Clarify.** "All UPI transactions: people paying people and people paying merchants, across all apps, on an average day in late 2026. I'll ignore other payment methods."

**Step 2 — Approach.** "Top-down from smartphone users, segmented by how often people pay, because a Bengaluru office worker and a rural pensioner behave very differently."

**Step 3 — Formula.** Daily payments = smartphone users × share using UPI monthly × Σ (segment share × payments per day).

**Step 4 — Assumptions and maths.**

| Line | Assumption | Reason (said out loud) | Result |
|---|---|---|---|
| Smartphone users | ~65 crore (*assumption*) | Roughly half the population has a smartphone | 65 crore |
| Share using UPI in a month | 70% (*assumption*) | UPI is the default way to pay in cities, less so for some rural and older users | ~45 crore UPI users |
| **Heavy users** (urban, daily payers) | 25% of users, 4 payments/day | Chai, auto, lunch, groceries | 11.25 crore × 4 = **45 crore** |
| **Regular users** | 40% of users, 1.5 payments/day | A few payments most days | 18 crore × 1.5 = **27 crore** |
| **Light users** | 35% of users, 0.3 payments/day | About two payments a week (recharges, bills, transfers to family) | 15.75 crore × 0.3 = **~4.7 crore** |
| **Total** | | | **~77 crore payments a day** |

**Step 5 — Range and sensitivity.** "My range is roughly 60–95 crore a day. The answer is most sensitive to the heavy users' payments per day: changing 4 to 3 removes about 11 crore."

**Step 6 — Sanity check.** Now compare with real data. NPCI's figures for November 2026 showed **24.72 billion** UPI transactions in the month, an average of about **82.4 crore (824 million) a day**, worth ₹31.13 lakh crore in total ([Inc42, citing NPCI, December 2026](https://inc42.com/buzz/upi-transactions-fall-2-9-mom-to-24-72-bn-in-november/)).

| | Value |
|---|---|
| Our estimate | ~77 crore a day |
| NPCI, November 2026 | ~82.4 crore a day |
| Gap | ~7% under: well within a reasonable range |
| Average value per payment (NPCI) | ₹31.13 lakh crore ÷ 24.72 billion ≈ **₹1,260** |

The average of about ₹1,260 per payment also tells you something: a mix of many small payments (chai, autos) and fewer large ones (rent, transfers to family). That supports splitting users by behaviour.

In a real interview you won't have the NPCI number. The interviewer judges your structure and reasoning, not how close you land.

**Follow-up — what is it worth?** "Suppose our app handles 10% of UPI payments, about 8 crore a day (*assumption*). If our payment success rate improves by 1 percentage point, that's **8 lakh fewer failed payments a day**. If 20% of people who hit a failure give up or switch to another app (*assumption*), that's about **1.6 lakh payments a day kept**, or nearly **6 crore a year**. Beyond that, fewer failures mean fewer support tickets and more trust, which keeps users choosing our app."

| Line | Value |
|---|---|
| Our daily payments (*assumption*: 10% share) | ~8 crore |
| Fewer failures at +1 point success | 8 lakh a day |
| Payments kept (20% would have abandoned) | ~1.6 lakh a day |
| Payments kept per year | ~5.8 crore (≈ 1.6 lakh × 365) |

**What a strong answer adds:** "I'd check which banks or failure codes cause most failures before promising this. Some failures are on the bank's side, which we can't fix alone." That's the "evaluation" habit from GAME.

## Going deeper: nuances and trade-offs

### 1. Precision is not the point

Interviewers rarely know the "true" answer to a guesstimate either. They're scoring whether your structure is clear, your assumptions are reasonable and explained, your maths is organised, and you sanity-check. An answer that's off by 2× with great reasoning beats a lucky exact number with none.

### 2. Estimation in India: think in layers

India's averages hide huge differences: metro vs Tier-2 vs rural, income bands, language, and smartphone vs feature phone. A strong India guesstimate segments early ("I'll split by urban and rural, because usage differs a lot"), instead of applying one average to 140 crore people. It's also fine to use units Indians think in (lakh, crore) and convert at the end if the interviewer prefers millions.

### 3. Ratio metrics and the mix effect

Many metric questions involve ratios (conversion rate, average order value, success rate). A ratio can fall even when every segment is stable, simply because the *mix* of users changed: for example, a festival brings many first-time users who convert less. Always ask, "Did the mix of users change?" before blaming the product ([A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md)).

### 4. Two-sided marketplaces

In food delivery, rides or commerce, a metric drop can come from either side. Fewer orders might mean fewer customers, or fewer riders, restaurants or sellers available. In the worked metric-drop example earlier, the real cause was on the supply side (riders offline in heavy rain). Name both sides in your diagnosis.

### 5. When the metric is the problem

Sometimes a "drop" is the right outcome. A fraud fix lowers sign-ups. A clearer pricing page lowers trials but raises paid conversion. A strong candidate asks whether the metric still reflects real value, and suggests a better one if not. Pairing every metric with a guardrail is the simplest protection against chasing the wrong number ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)).

### 6. AI products need extra metrics

For AI features, interviewers increasingly expect three layers of metrics: **model quality** (e.g. precision and recall, or eval pass rates), **operational** (latency, cost per request, drift), and **trust** (how often users accept or override the AI) ([IGotAnOffer](https://igotanoffer.com/blogs/product-manager/facebook-execution-interview)). A strong answer connects them: "If cost per successful task rises faster than acceptance, the feature isn't scaling." [B3.2](../../part-b/03-quality/02-ai-product-metrics-and-production-monitoring.md) goes deeper.

### 7. What changes with seniority

| Level | Extra expectations |
|---|---|
| **APM / PM** | Clean structure; correct maths; sensible metrics; a clear decision |
| **Senior PM** | Second-order effects (mix, cannibalisation, supply side); long-term vs short-term; how to set up the experiment |
| **Group PM and above** | Portfolio thinking: which metrics the whole org should share, how teams' metrics can conflict, how to set targets and guardrails across teams |

### 8. Take-home data exercises and SQL

Some companies, especially data-heavy ones, give a dataset or a SQL question. You'll usually be judged on the same things as the live rounds: asking the right question of the data, checking its quality, segmenting, and turning results into a clear recommendation. If SQL isn't your strength, practise basic `GROUP BY`, joins and date filters; it's a common ask for PM roles in analytics-heavy teams. Lead your write-up with the answer, then the evidence ([A11.3](../11-stakeholder-management-and-com/03-writing-and-presenting-for-leaders.md)).

## Real-world examples (2023 onwards)

!!! example "Threads, July 2023: a classic 'metric dropped' case"
    Meta's Threads reached a record 100 million sign-ups in five days after its July 2023 launch. Within days, tracking firms reported falling engagement: Sensor Tower estimated time spent per user fell about 50%, from around 20 minutes to 10, and Similarweb estimated Android daily active users fell more than 25% from the July 7 peak ([NBC News](https://www.nbcnews.com/tech/tech-news/meta-threads-engagement-dropped-red-hot-debut-tracking-firms-say-rcna94256)). By late July, Threads had lost more than half its users. Mark Zuckerberg told employees the drop-off was "normal" and expected retention to grow as features such as desktop and search arrived; Chris Cox spoke of adding "retention-driving hooks" ([CNBC, July 2023](https://www.cnbc.com/2023/07/28/meta-plans-retention-driving-hooks-for-threads-as-more-than-half-of-users-leave-app.html)). By August 2025, Threads had more than 400 million monthly active users ([TechCrunch](https://techcrunch.com/2025/08/12/threads-now-has-more-than-400-million-monthly-active-users)).

    **PM lesson:** "the metric dropped" isn't a verdict. The right questions are: compared with what baseline (a launch spike is not normal usage)? Which cohort is leaving, and does a core group stay? What's the retention curve's shape ([A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md))? Those are exactly the questions an interviewer wants to hear.

!!! example "Swiggy, September 2025: a real revenue vs engagement trade-off"
    In early September 2025, Swiggy raised its platform fee to ₹15 per order, its third change in about three weeks, ahead of the festive season. Business Today estimated that at about 2 million orders a day, ₹15 could bring up to ₹3 crore a day versus about ₹2.4 crore at ₹12, roughly ₹216 crore a year more. At the time, Swiggy's quarterly net loss had doubled to ₹1,197 crore, driven by investment in Instamart. Zomato had raised its own fee from ₹10 to ₹12 ([Business Today, September 2025](https://www.businesstoday.in/latest/corporate/story/swiggy-increases-platform-fee-to-rs15-per-order-marking-3rd-rise-in-3-weeks-492357-2025-09-03)).

    **PM lesson:** this is the trade-off question in real life: more revenue per order vs the risk of fewer orders. A strong analysis puts both sides in rupees: a ₹3 increase on about 20 lakh orders is about ₹60 lakh a day. If each lost order costs, say, ₹30 in contribution (*assumption*), the hike pays off only if it loses fewer than about 2 lakh orders a day, roughly 10% of volume. It also tests city by city (as the fee already varied by city and day), and watches guardrails such as order frequency of price-sensitive users. Swiggy's later fee-free Toing app for budget users is one way companies split the trade-off by segment ([A12.2](02-product-sense-and-design-interviews-circles.md)).

## Common mistakes

!!! warning "Watch out for"
    - **Jumping to causes** before checking whether a metric drop is real (tracking bugs are common).
    - **Listing ten metrics** with no primary metric and no guardrail.
    - **Ignoring external factors** such as festivals, weather, salary days, competitor offers or regulation.
    - **Not segmenting.** An average drop often lives in one platform, city or user group.
    - **Estimating in silence.** If you don't say your assumptions and reasons, the interviewer can't give you credit.
    - **False precision** ("7,43,28,116 payments") instead of round numbers and a range.
    - **Skipping the sanity check**, or mixing up per-day and per-month units.
    - **Refusing to decide** on a trade-off question. Lay out the options, then pick one with a guardrail.

## Common questions

**Do I need to memorise statistics like India's population?**
A few anchors help (population, rough smartphone users, a city's size), but interviewers accept reasonable assumptions if you explain them. Say "I'll assume X because Y" and move on.

**How close does my guesstimate need to be?**
Usually within the right order of magnitude. Interviewers care far more about the structure and your sanity check than the final number.

**Can I use a calculator or a spreadsheet?**
Ask. Many interviews allow a notepad or calculator; some expect mental maths with rounding. Either way, write your steps down.

**How is the metrics round different from the product sense round?**
Product sense is about choosing users, problems and solutions ([A12.2](02-product-sense-and-design-interviews-circles.md)). Metrics rounds are about measuring and diagnosing. Strong product sense answers still end with metrics, and strong metrics answers still start from user value.

**What if the interviewer keeps saying "it's not that" during a metric drop?**
That's normal. They're testing whether you keep exploring systematically. Move to the next branch of your structure (another segment, another funnel step) rather than guessing randomly.

**Should I ask for data during the case?**
Yes. Say what data you'd look at and why ("I'd split by Android vs iOS"). Interviewers often give you the answer if you ask the right question.

## In the interview

!!! question "In the interview"
    **How it's tested:** a 45-minute analytical, execution or problem-solving round; guesstimates may appear in any round, especially in India. Follow-ups push on your assumptions ("why 4 payments a day?"), on what you'd do next, and on trade-offs.

    **Sample question:** *"Instagram Stories posts dropped 10% week over week. What do you do?"*

    **Outline of a strong answer:**

    1. **Clarify:** posts or posters? All regions? Sudden or gradual? What's the normal weekly swing?
    2. **Is it real?** Check logging changes, app releases, dashboard definitions, and whether other data sources agree.
    3. **Internal vs external:** recent launches (e.g. a change to the camera or a new feature competing for posts), outages, holidays, competitor events.
    4. **Segment:** platform, app version, country, new vs existing users, creators vs regular users.
    5. **Funnel:** camera opened → content captured → edited → posted. Find the step that fell.
    6. **Hypotheses:** e.g. a new app version made the post button harder to find on Android; test by comparing versions.
    7. **Act and watch:** fix or roll back; watch guardrails such as overall time spent and posts in other formats (to see if posting simply moved elsewhere).

    Interviewers listen for calm structure, the "is it real?" check, smart segmentation, and a clear next step.

## Research happening now

!!! info "Research happening now"
    - **Are AI models good at estimating? (Stanford, October 2025, preprint).** Researchers at Stanford built **FermiEval**, a benchmark of Fermi-style estimation questions, and asked large language models for confidence ranges. The models were systematically overconfident: ranges meant to contain the true answer 99% of the time did so only about 65% of the time on average. A statistical adjustment (conformal prediction) brought coverage back to about 99% ([arXiv](https://arxiv.org/html/2510.26995)). Preprint, not yet peer-reviewed. For PMs, the lesson is practical: if you use AI to help with an estimate, treat its confidence range as too narrow and do your own sanity check.

## Try it yourself (20 minutes)

Answer out loud, with a notepad and no internet:

*"Estimate how many cups of tea are sold by street-side chai stalls in Bengaluru on a weekday."*

1. Clarify what you're counting (street stalls only? all cups or only paid cups?).
2. Pick top-down (people × cups per day × share bought outside) or bottom-up (stalls × cups per stall).
3. Write the formula, then your assumptions with one reason each.
4. Calculate with round numbers.
5. Do the other method as a sanity check and compare.
6. Give a range and name your most sensitive assumption.

??? success "Check your answer"
    There's no single right number. Check your *process*:

    - **Did you define the scope** before calculating (paid cups, street stalls, weekday)?
    - **Did you segment** (e.g. office workers, students, drivers and delivery riders, residents) instead of using one average for everyone?
    - **Is every assumption explained** with a reason, not just stated?
    - **Did your two methods land within about 2–3× of each other?** If not, which assumption explains the gap?
    - **Did you give a range** and name the assumption that moves it most?
    - **Units:** cups per day, not per month, all the way through?

## How this connects

- [A8.1 Metric basics](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md): leading vs lagging, input vs output, and guardrails, the vocabulary every metrics answer needs.
- [A8.6 Diagnosing a metric drop](../08-product-metrics/06-diagnosing-a-metric-drop.md): the full six-step investigation behind "metric X dropped" questions.
- [A3.1 Market sizing: TAM, SAM, SOM](../03-market-research/01-market-sizing-tam-sam-som.md): the same estimation skills, applied to markets.
- [A9.2 Statistics in plain English](../09-experimentation/02-statistics-in-plain-english.md): for trade-off questions built on A/B test results.
- [A12.2 Product sense and design interviews (CIRCLES)](02-product-sense-and-design-interviews-circles.md): the design round that sits next to this one in most loops.

## Go deeper

- **Book:** [*Cracking the PM Interview*](https://www.crackingthepmcareer.com/authors) by Gayle Laakmann McDowell and Jackie Bavaro. Includes estimation and analytical questions with worked approaches.
- **Book:** [*Decode and Conquer*](https://lewis-lin-website.pages.dev/about) by Lewis C. Lin. Many practice questions for metrics and estimation as well as design.
- **Article:** [Meta analytical thinking (execution) interview guide](https://igotanoffer.com/blogs/product-manager/facebook-execution-interview), IGotAnOffer. Question types, sample prompts and the GAME and DEC structures (an interview-prep company, not Meta).
- **Article:** [The art of guessing](https://plus.maths.org/content/art-guessing), Plus Magazine. A short, friendly introduction to Fermi problems.
- **Paper:** [LLMs are overconfident: FermiEval](https://arxiv.org/html/2510.26995) (Stanford, 2025, preprint). Why AI-made estimates need your sanity check.

## Key takeaways

- Analytical rounds come in three families: metrics (define success, diagnose drops), estimation, and execution trade-offs.
- For "define success", go goals → user actions → a few metrics → the weaknesses of those metrics. One primary metric, a few inputs, one or two guardrails.
- For a metric drop, first check it's real, then internal vs external, then segment and walk the funnel before naming causes.
- For trade-offs, return to the goal, put both sides in one unit, think long-term, and decide with a guardrail.
- For estimates, clarify, write a formula, state assumptions with reasons, round, sanity-check and give a range.
- Interviewers score your structure and reasoning out loud, not exact answers.

## Updates

*No updates yet.*
