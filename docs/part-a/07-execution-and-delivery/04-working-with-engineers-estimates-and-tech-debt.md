---
id: A7.4
title: "Working with engineers: estimates and tech debt"
last_reviewed: 2026-12-06
---

# A7.4 Working with engineers: estimates and tech debt

## In one line

An estimate is a range with a confidence level, not a promise, and technical debt is a loan with interest; your job is to make both visible so the team can make honest trade-offs together.

## Why this matters

Two conversations cause more friction between PMs and engineers than almost anything else:

- **"When will it be done?"** Leaders want a date. Engineers know the honest answer is "it depends". If you push for false certainty, you get padded estimates, broken promises and a team that stops trusting you.
- **"We need time to fix the tech debt."** Engineers see the code slowing them down. PMs see a roadmap that never seems to move. If you can't weigh debt against features in the same currency, one side always loses, and the product suffers either way.

Getting these two conversations right is a big part of being a PM engineers want to work with. It also protects your roadmap ([A5.1](../05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md)), your launch dates ([A7.5](05-launches-and-release-management.md)) and your credibility with leaders.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Estimate** | A best guess of how much effort or time some work will take, usually as a range. |
| **Forecast** | A prediction of *when* work will finish, based on how fast the team has actually delivered before. |
| **Commitment** | A promise to deliver by a date. It should be made rarely, and only after the risky unknowns are understood. |
| **Cone of uncertainty** | The idea that estimates are very wide at the start of a project and narrow as you learn more. |
| **Planning fallacy** | Our habit of underestimating how long our *own* tasks will take, even when we know similar tasks ran late. |
| **Three-point estimate** | Asking for a best case, most likely case and worst case instead of one number. |
| **Technical debt (tech debt)** | Shortcuts or outdated design in code and systems that make future changes slower, riskier or costlier. |
| **Interest (on tech debt)** | The extra time and pain the team pays *every* time it works near that debt: slower changes, bugs, incidents. |
| **Refactoring** | Improving the internal structure of code without changing what it does for users. |
| **Migration** | Moving from an old system, library or platform to a new one. |

## The idea, simply

!!! tip "Analogy: the auto-rickshaw fare and the home loan"
    Ask an auto driver in Bengaluru, "How long to the airport?" A good driver says, "Forty-five minutes, maybe an hour and a half if Hebbal is jammed." That's an honest estimate: a range, with the main risk named. A driver who says "exactly 47 minutes" is either guessing or showing off.

    Now think of a home loan. Borrowing lets you move in years earlier. That's a good deal if you planned it, know the EMI and can pay it. It becomes a disaster if you keep borrowing, forget about the EMI and one day find most of your salary going to interest.

    Estimates are the auto fare: honest ranges with named risks. Technical debt is the home loan: useful when chosen on purpose, dangerous when ignored.

Let's build both ideas up, one step at a time.

### 1. Estimates, forecasts and commitments are different things

Most arguments about estimates come from mixing up three different questions.

| Word | Question it answers | Who owns it | Example |
|---|---|---|---|
| **Estimate** | "How big is this?" | Engineers who will do the work | "This is 2–4 weeks of work for two engineers." |
| **Forecast** | "Given our real pace, when is it likely to finish?" | The team, using its own delivery data | "70% likely by 15 March, 90% likely by 29 March." |
| **Commitment** | "Will you promise a date?" | Team and PM together, with leadership | "We commit to 29 March, because the RBI deadline is 1 April." |
| **Target** | "When would we *like* it?" | Business or leadership | "Sales wants it before Diwali." |

A **target** is a wish. An **estimate** is a size. A **forecast** is a probability. A **commitment** is a promise. Steve McConnell, in [*Software Estimation: Demystifying the Black Art*](https://www.oreilly.com/library/view/software-estimation-demystifying/0735605351/) (2006), makes this same separation between targets, estimates and commitments. Mixing them causes real damage. When a leader's *target* gets written down as the team's *estimate*, the team is blamed for "missing" a number it never chose.

Your job as PM is to keep the words straight in every conversation. When someone says "the estimate is Diwali", gently ask: "Is that a target, or did the team estimate it?"

### 2. Why software estimates are so often wrong

Engineers aren't bad at estimating because they're careless. Software work is hard to estimate for structural reasons:

- **Most of the work is new.** If it had been done before, you'd reuse it. New work hides surprises.
- **Unknown unknowns.** A payment gateway's sandbox behaves differently from production. An old library doesn't support the new Android version. Nobody knew until they looked.
- **Scope grows as you learn.** Once real users or designers see the first version, they find missing states and edge cases ([A7.2](02-user-stories-and-acceptance-criteria.md)).
- **Interruptions.** Incidents, support tickets and meetings eat time that the estimate assumed was free.
- **The planning fallacy.** Psychologists Daniel Kahneman and Amos Tversky named this in 1979: people underestimate their own tasks even when they know similar past tasks overran ([background](https://en.wikipedia.org/wiki/Planning_fallacy)). Optimism isn't a character flaw. It's how human brains plan.

Notice that only the last one is about people. The rest are about the work itself.

| If you see… | …the likely cause is | What helps |
|---|---|---|
| Every estimate overruns by a similar amount | Planning fallacy, hidden interruptions | Use past actuals, not fresh guesses |
| Estimates are fine for small items, wild for big ones | Unknown unknowns in big work | Break work down; run a spike first |
| Estimates grow after design review | Scope discovered late | Story-map edge cases before estimating ([A6.2](../06-product-design-and-ux/02-user-story-mapping.md)) |
| One team always "late", another always "early" | Different padding habits, not different skill | Compare forecasts with actuals, not estimates with each other |

### 3. The cone of uncertainty: estimates narrow as you learn

Early in a project, you simply don't know enough to estimate precisely. As you design, build and test, the range narrows. This is called the **cone of uncertainty**. Barry Boehm described the pattern in the early 1980s, and McConnell popularised it for software teams ([Construx explainer](https://www.construx.com/blog/the-cone-of-uncertainty/)). In McConnell's version, an estimate made at the very first idea stage can be off by a factor of four in either direction: anywhere from a quarter to four times the real effort.

```mermaid
flowchart LR
    A["Idea<br/>0.25x to 4x"] --> B["Problem agreed<br/>~0.5x to 2x"]
    B --> C["Design done<br/>~0.8x to 1.25x"]
    C --> D["Mostly built<br/>narrow range"]
```
<p class="caption">The range narrows only because you did work that removed unknowns. Waiting does not narrow it; learning does. (Ranges are McConnell's commonly cited illustrations, not laws.)</p>

Two lessons follow:

- **Don't ask for a precise date at the idea stage.** Ask for a rough size ("small, medium or large?") and the biggest unknowns.
- **Re-estimate at milestones.** Each time the team learns something big, update the range and tell stakeholders.

A healthy caution: the exact numbers in the cone come from illustrations and older studies. Laurent Bossavit's critique, [*The Leprechauns of Software Engineering*](https://leanpub.com/read/leprechauns/leanpub-auto-chapter-2-the-cone-of-uncertainty), argues the data behind them is thinner than people assume. The *shape* of the idea is useful. Treat the exact multipliers as rough.

### 4. Ways to estimate, from fast to careful

Teams use several methods. None is "correct"; each suits a different decision.

| Method | How it works | Good for | Watch out for |
|---|---|---|---|
| **T-shirt sizes** | S / M / L / XL, agreed quickly | Roadmap-level choices, early sizing | Sizes mean different things to different people; write down rough ranges ("M = 2–4 weeks") |
| **Story points** | Relative size compared with past stories ([A7.3](03-agile-scrum-and-kanban.md)) | Sprint planning within one team | Comparing teams' points; treating points as hours |
| **Ideal days / hours** | "Uninterrupted, this takes 3 days" | Small, well-understood tasks | Real days are never ideal; multiply by a focus factor |
| **Three-point estimate** | Best case (O), most likely (M), worst case (P) | Risky items, deadlines | People anchor on the most likely number |
| **Reference class** | "Similar projects took X" | Big projects, new teams | Choosing a reference class that flatters you |
| **Throughput forecast** | Count finished items per week and project forward | "When will it be done?" for a set of work | Needs similar-sized items and some history |

**The three-point estimate** deserves a closer look because it's simple and powerful. A common way to combine the three numbers is the **PERT formula**, developed in the late 1950s for the US Navy's Polaris missile programme:

> Expected = (O + 4M + P) ÷ 6

Say an engineer estimates a new UPI refund flow: best case 6 days, most likely 10 days, worst case 22 days. Expected = (6 + 40 + 22) ÷ 6 ≈ 11.3 days. Notice it's *higher* than the "most likely" 10 days. That's because the worst case is far away. Most real work has a long tail like this: things rarely go much faster than planned, but they can go much slower.

The real value of a three-point estimate isn't the formula. It's the conversation it starts: *"What would have to happen for this to take 22 days?"* The answer usually names the riskiest unknown, which you can then test early.

**Reference class forecasting** comes from the same Kahneman and Tversky research. Bent Flyvbjerg later applied it to big projects ([PMI summary](https://www.pmi.org/learning/library/nobel-project-management-reference-class-forecasting-8068)). Instead of building an estimate from the inside ("first we'll do A, then B…"), you look at the outside view: "How long did the last five similar migrations take us?" The outside view is usually more pessimistic, and usually more accurate.

### 5. Forecasting from real delivery data

Here's the most practical idea in this chapter. If your team tracks how many items it finishes each week (its **throughput**, see [A7.3](03-agile-scrum-and-kanban.md)), you can forecast without asking anyone to guess.

1. Break the work into roughly similar-sized items (stories, not epics).
2. Look at the last 8–12 weeks of throughput: for example 7, 5, 9, 6, 8, 4, 7, 6, 8, 5 items per week.
3. Run many simulated futures. In each, pick a random past week's throughput for each future week until the work is finished. This is called a **Monte Carlo forecast**. Spreadsheets and Kanban tools can do it.
4. Report the result as probabilities: "50% chance in 8 weeks, 85% chance in 9 weeks."

Practitioners such as Daniel Vacanti have popularised this approach in the Kanban community ([Scrum.org on probabilistic forecasting](https://www.scrum.org/resources/blog/create-faster-and-more-accurate-forecasts-using-probabilities)). It works because it uses what the team *actually did*, including interruptions, sick days and surprise bugs, rather than what anyone hoped.

**Why "85%" and not "average"?** An average date is one you'll miss about half the time. If the date matters, quote a higher-confidence date and explain the trade-off.

### 6. Fixed time, variable scope: the appetite approach

There's another way to handle the "when" question: flip it. Instead of asking "how long will this take?", decide "how much time is this worth?", and then shape the work to fit.

Basecamp's [*Shape Up*](https://basecamp.com/shapeup/1.2-chapter-03) calls this the **appetite**: a fixed time budget (for example, 2 weeks or 6 weeks) chosen by how valuable the problem is. The team then cuts scope, not quality, to finish inside it.

| Estimate-first thinking | Appetite-first thinking |
|---|---|
| "Build the full referral programme. How long?" | "Referrals are worth 3 weeks to us. What's the best version we can ship in 3 weeks?" |
| Date moves when scope grows | Scope moves; date holds |
| PM negotiates the date | PM and engineers negotiate the scope |

This works well when the date matters more than the exact feature list, which is more often than people think. It pairs naturally with good slicing ([A6.2](../06-product-design-and-ux/02-user-story-mapping.md)).

### 7. What technical debt is (and isn't)

Ward Cunningham, one of the authors of the Agile Manifesto, coined the "debt" metaphor in a 1992 experience report about a financial product called WyCash ([Martin Fowler's summary](https://martinfowler.com/bliki/TechnicalDebt.html)). The idea: shipping code that matches your *current* understanding is like borrowing money. It lets you move faster now. But if you never go back and update the code as your understanding improves, you keep paying **interest**: every future change in that area takes longer and breaks more easily.

Technical debt is **not** just "bad code". Google researchers Ciera Jaspan and Collin Green surveyed engineers and found ten kinds of debt that slow teams down, in this order of how often they were reported ([summary](https://newsletter.getdx.com/p/measuring-and-managing-tech-debt); [paper page](https://research.google/pubs/defining-measuring-and-managing-technical-debt/)):

1. Migrations needed or in progress
2. Missing documentation
3. Poor testing
4. Code quality and design
5. Dead or abandoned code
6. Code that has degraded over time
7. Teams lacking expertise
8. Unstable dependencies
9. Poorly executed or abandoned migrations
10. Gaps in the release process

Notice that several of these are about **people and process**, not just code. A team that has lost the one engineer who understood the billing system has debt, even if the code is fine.

**What it looks like from the PM's chair:**

| Symptom you notice | Possible debt behind it |
|---|---|
| "Small" changes in one area always take 3x longer | Tangled design in that module |
| The same kind of bug keeps coming back | Poor tests; no safety net |
| Releases need a "hero" engineer to be online | Release-process gaps; knowledge in one head |
| Engineers avoid touching a certain service | Fragile, undocumented legacy code |
| On-call pages every weekend | Old infrastructure, missing monitoring |
| Two systems doing the same job | A migration started and never finished |

### 8. Good debt, bad debt: the quadrant

Not all debt is a mistake. Martin Fowler's [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) (2009) sorts debt along two lines:

- **Deliberate or inadvertent:** did the team *know* it was taking a shortcut?
- **Reckless or prudent:** was it a sensible trade-off, or careless?

**Prudent, deliberate** debt is often a smart business call: "We'll hard-code the three launch cities so we can catch the festive season, and build the city config screen in January." That's borrowing on purpose, with a plan to repay.

**Prudent, inadvertent** debt is normal and unavoidable: "Now that we've built it, we understand how it *should* have been designed." Every good team creates this as it learns.

The two reckless boxes are the ones to prevent. The diagram below shows all four.

### 9. Interest is what matters, not the size of the debt

Here's the key idea for prioritising debt. **Debt you never touch costs almost nothing.** An ugly old admin screen used twice a year is debt, but it charges little interest. A messy checkout service that every team changes every week charges interest daily.

So ask about debt the way a bank would:

| Question | Why it matters |
|---|---|
| **What is the interest?** Hours lost per sprint, incidents per month, bugs per release | This is the ongoing cost of *not* fixing it |
| **How often do we touch this area?** | High-traffic code compounds interest fastest |
| **What is the principal?** Effort to fix | The one-time cost |
| **What is the risk if we don't pay?** Outage, security hole, compliance breach, losing the one expert | Some debt can call in the loan suddenly |
| **Is it getting worse?** | Debt that grows with every feature needs action sooner |

When you put debt in these terms, it stops being "engineering's wish list" and becomes a business decision you can weigh against features, using the same cost-of-delay thinking as any other backlog item ([A5.2](../05-roadmaps-and-prioritisation/02-prioritisation-frameworks-rice-ice-moscow-kano.md)).

## Frameworks

### Framework 1: The honest-date conversation (estimate → forecast → commit)

This combines ideas from McConnell's [*Software Estimation*](https://www.oreilly.com/library/view/software-estimation-demystifying/0735605351/) (2006), three-point estimating (PERT, 1950s) and probabilistic forecasting from the Kanban community ([Scrum.org](https://www.scrum.org/resources/blog/create-faster-and-more-accurate-forecasts-using-probabilities)). There's no single inventor; the steps below are this book's synthesis.

**Step 1: Name the question.** Is this a target, an estimate request, a forecast or a commitment? Say which one out loud.

**Step 2: Size it roughly first.** T-shirt size at the idea stage. Ask: "What are the two or three biggest unknowns?"

**Step 3: Buy down the biggest unknown.** Run a short spike (a time-boxed investigation, often 1–3 days) or a prototype on the riskiest part before anyone gives a date.

**Step 4: Break it down and estimate as a range.** Stories from the story map; three-point estimates for anything risky.

**Step 5: Forecast from real throughput.** Add a scope buffer for what you'll discover (look at how much past projects grew). Report two dates: a 50% date and an 85% date.

**Step 6: Commit only where a date truly matters**, and choose the high-confidence date. Marty Cagan calls these "high-integrity commitments": made after enough discovery to know what you're promising ([A5.1](../05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md)).

**Step 7: Re-forecast at milestones** and share changes early. Bad news on day 10 is a plan change. Bad news on day 59 is a crisis.

**When to use:** any time a date leaves the team: roadmaps, launch plans, sales or partner commitments, regulatory deadlines.

**When not to:** for small, routine work inside a sprint. There, the team's normal sprint planning is enough. Don't turn every two-day ticket into a forecasting exercise.

### Framework 2: The technical debt register and interest test

This builds on Cunningham's debt metaphor (1992), Fowler's [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) (2009) and practical guidance from technical-debt research, such as Marion Wiese's [practitioner guide](https://arxiv.org/abs/2601.11430) (2026, preprint).

**Step 1: Make debt visible.** Keep a **debt register**: a separate issue type in the same backlog tool the team already uses. Each item gets an owner.

**Step 2: Describe each item in business terms.** What it is; where it lives; the **interest** (time lost, incidents, bugs, support cost); the **principal** (effort to fix, as a three-point estimate); the **risk** if never paid; and a **review date**.

**Step 3: Classify it.** Which quadrant? Deliberate debt should have been logged when it was taken on. Reckless debt points to a process gap worth fixing.

**Step 4: Prioritise by interest and risk, not by size or by who complains loudest.** High interest + frequently touched + growing = act now. Low interest + rarely touched = leave it, and say so.

**Step 5: Choose a repayment style** (see Going deeper §3): a steady capacity share, "pay as you touch it", or a dedicated project for the big ones.

**Step 6: Review regularly**, for example monthly, alongside the roadmap. Close items that are paid, re-rate the rest.

**When to use:** every product team with code older than a few months, which is every team.

**When not to:** don't build a heavy debt bureaucracy for a two-person startup still searching for product-market fit ([A4.4](../04-strategy-and-vision/04-product-market-fit.md)). There, much of the code may be thrown away; a short shared list is enough.

## Diagram

![A 2x2 grid: reckless vs prudent across the top, deliberate vs inadvertent down the side, with an example and a PM move in each box](../../assets/A7.4/tech-debt-quadrant.svg)
<p class="caption">Prudent debt (right) is a normal part of building products. Your job is to keep the reckless column empty and to make deliberate debt visible, with an owner and a repay date.</p>

```mermaid
flowchart TD
    A["Debt item found"] --> B{"Interest high?<br/>(time lost, incidents)"}
    B -- No --> C{"Risk of sudden<br/>failure?"}
    C -- No --> D["Leave it. Log it,<br/>review in 6 months"]
    C -- Yes --> E["Plan a fix this quarter"]
    B -- Yes --> F{"Do we touch this<br/>area often?"}
    F -- Yes --> G["Fix now: put it in<br/>the next sprint"]
    F -- No --> E
```
<p class="caption">A simple triage for debt. Notice that "ugly" isn't on the chart. Interest, frequency and risk decide; looks don't.</p>

## Worked example

You're the PM for the claims team at a health-insurance app. The team has 6 engineers, works in 2-week sprints and has tracked its throughput for 10 weeks. Two things land on your desk on the same Monday:

- **Leadership:** "When can we launch real-time cashless claim tracking? Sales wants a date for hospital partners."
- **Your tech lead:** "The old claim-status sync job is killing us. We need to rewrite it."

### Part A: The date question

**Step 1: Name the question.** Sales wants a *commitment* to partners. That's the highest bar, so you'll need a forecast, not a guess.

**Step 2: Break it down.** The story map for claim tracking has **40 stories**. Looking back, your last three projects grew by about 25% after work started (edge cases, review feedback). So plan for about **50 stories**.

**Step 3: Look at real throughput.** Stories finished per week over the last 10 weeks: 7, 5, 9, 6, 8, 4, 7, 6, 8, 5. The average is 6.5.

**Step 4: Forecast.** A naive forecast says 50 ÷ 6.5 ≈ 7.7 weeks. You run a simple Monte Carlo simulation instead (20,000 simulated futures, each week's pace picked at random from the 10 real weeks):

| Scope | 50% likely by | 85% likely by | 95% likely by |
|---|---|---|---|
| 40 stories (no growth) | 7 weeks | 7 weeks | 8 weeks |
| 50 stories (with growth) | 8 weeks | 9 weeks | 9 weeks |

**Step 5: Add what the history doesn't show.** Integration with each hospital's system is new territory. You run a 3-day spike on the first hospital's API before committing. It works, but their test environment is only available on weekdays. The tech lead adds a week of risk.

**Step 6: The answer you give.** "We're 85% confident of 10 weeks from today, which is mid-February. We'll commit to partners for **1 March**, which gives us a buffer for hospital-side delays. We'll re-forecast after the first hospital goes live in week 5."

That's an honest date: a range, a confidence level, a named risk and a checkpoint.

### Part B: The debt question

**Step 1: Measure the interest.** Your team has 6 engineers × 10 working days = **60 engineer-days per sprint**. Over the last 6 sprints, unplanned work (incidents, urgent fixes) used about **22%** of that, or about 13 engineer-days a sprint. The tech lead tags each incident and finds that **60%** of unplanned work traces back to the sync job.

| Item | Value |
|---|---|
| Unplanned work per sprint | ~13.2 engineer-days |
| Share caused by the sync job | 60% |
| **Interest paid per sprint** | **~8 engineer-days** |
| Wrong-status support calls per month | ~1,200 |
| Cost per support call (assumption) | ₹60 |
| **Support cost per month** | **~₹72,000** |

**Step 2: Estimate the principal.** Three-point estimate for rewriting the sync job: best 10, most likely 16, worst 30 engineer-days. PERT expected: (10 + 64 + 30) ÷ 6 ≈ **17 engineer-days**.

**Step 3: What is it worth?** The tech lead expects the rewrite to remove about 75% of the sync-related incidents.

| | Calculation | Result |
|---|---|---|
| Engineer-days saved per sprint | 8 × 75% | 6 |
| Payback period | 17 ÷ 6 | ~3 sprints (6 weeks) |
| Engineer-days saved per year | 6 × 26 sprints | ~156 (about 70% of one engineer's working year) |
| Value of time saved (assume ₹10,000 per engineer-day, fully loaded) | 156 × ₹10,000 | ~₹15.6 lakh |
| Support cost saved per year | ₹72,000 × 12 × 75% | ~₹6.5 lakh |
| **Total yearly value** | | **~₹22 lakh, for a one-time ~₹1.7 lakh of effort** |

**Step 4: Interact the two decisions.** Here's the clever part. The sync job sits right next to claim tracking: the new feature reads claim status from it. Building on top of it means paying interest *during* the project, and adding more code that depends on the bad design.

| Option | Claim tracking at 85% confidence | Notes |
|---|---|---|
| A: Build tracking first, rewrite later | ~10 weeks | Keeps paying ~8 engineer-days a sprint; new code builds on the bad job |
| B: Rewrite first, then build | ~11–12 weeks | About 2 weeks later, but faster afterwards and a sturdier base for tracking |
| C: Rewrite the parts tracking needs, inside the project | ~10–11 weeks | "Pay as you touch it"; rest of the job fixed next quarter |

You recommend **Option C**, with the 1 March partner date unchanged (it already had buffer). The full rewrite is logged in the debt register with an owner and a review date for April.

**Step 5: Tell the story to leadership in one slide.** "We're paying about 13% of our team's capacity as interest on one old system, plus ₹72,000 a month in support calls. Fixing the part tracking needs costs about 2 weeks, pays back in 6 weeks, and makes the 1 March date *safer*, not riskier."

Notice that you never said "tech debt is important". You showed the interest, the principal and the payback, in the same terms as any feature.

## Going deeper: nuances and trade-offs

### 1. Estimates as information vs estimates as pressure

An estimate is only useful if people feel safe giving an honest one. The moment estimates are used to judge people ("you said 5 days, it took 8"), engineers start padding. Padded estimates feel safe, but they hide real information and slow everyone down. It can also go the other way: under pressure, people give the number the boss wants to hear.

Healthy habits:

- **The people doing the work estimate it.** The PM never estimates engineering effort on the team's behalf. Marion Wiese's [practitioner guide](https://arxiv.org/abs/2601.11430) makes the same point: the product owner shouldn't give the estimate.
- **Never "negotiate down" an estimate.** You can negotiate *scope* ("what if we drop the PDF export?"), not the size of the same work.
- **Compare forecasts with actuals as a team**, to calibrate, not to blame.
- **Ask about confidence, not just size:** "How sure are you, and what would change your mind?"

Some practitioners go further, under the banner of **#NoEstimates**: skip effort estimates and forecast from throughput instead. Ron Jeffries, an early Extreme Programming leader who may have introduced story points, has written that he regrets how they are now used ([Story Points Revisited](https://ronjeffries.com/articles/019-01ff/story-points/Index.html), 2019). This is a live debate. A sensible middle path: estimate roughly for *decisions* (is this worth doing?), and forecast from data for *dates*.

### 2. Who needs what kind of answer

Different audiences need different precision. Matching the answer to the audience saves a lot of meetings.

| Audience | What they need | Give them |
|---|---|---|
| The team, this sprint | What to build next | Sprint plan, story-level estimates |
| Your manager, this quarter | Is the plan realistic? | Forecast ranges, top risks |
| Leadership, this year | Where are we investing? | Outcome roadmap, rough sizes ([A5.1](../05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md)) |
| Sales or a partner | A date they can promise | A high-confidence commitment, made rarely |
| A regulator or legal deadline | A guaranteed date | Fix the date, cut scope, start early |

### 3. How teams actually repay debt

There's no single right way. Most mature teams mix these:

| Approach | How it works | Good for | Risk |
|---|---|---|---|
| **Capacity share** | A fixed slice of every sprint (many teams pick somewhere around 10–25%) goes to debt and maintenance | Steady, ongoing debt | Slice quietly gets eaten by features; protect it |
| **Pay as you touch it** | When a feature passes through an area, fix that area's debt as part of the work | High-traffic code | Estimates must include it; don't hide it |
| **Dedicated project** | A planned migration or rewrite with its own goal and owner | Big structural debt | Long projects can stall half-done |
| **Cool-down time** | Free time between cycles for fixes and cleanup, as in *Shape Up*'s cool-down ([Shape Up](https://basecamp.com/shapeup)) | Small, scattered fixes | Becomes "more feature time" under pressure |
| **Fix-it weeks** | Whole team or company focuses on debt for a week | Morale, many small items | Doesn't solve structural problems |

The Wiese guide adds a useful rule of thumb: teams under heavy customer pressure benefit from a *fixed* quota, because otherwise debt work always loses the weekly argument.

**Rewrite or refactor?** Engineers sometimes want to throw everything away and start again. Full rewrites are tempting but risky: the old system holds years of hidden business rules and edge cases, and the business must keep running while you rebuild. Prefer step-by-step replacement (move one piece at a time, keep both running, switch over gradually) unless the old platform is truly at its end of life.

### 4. You can't measure debt with one number

It would be convenient to have a "debt score". The Google team tested **117 different metrics** from engineering logs to see if any predicted where engineers *felt* debt was hurting them. None did well ([summary](https://newsletter.getdx.com/p/measuring-and-managing-tech-debt)). Google kept relying on a quarterly engineer survey instead.

What works better in practice:

- **Tag incidents and unplanned work** by the system that caused them (as in the worked example).
- **Ask engineers regularly** which areas slow them down most.
- **Track lead time for changes** in specific areas ([A7.3](03-agile-scrum-and-kanban.md)).
- **Count support tickets** that trace back to a system.

Industry surveys suggest the cost is large. Stripe's [Developer Coefficient](https://stripe.com/files/reports/the-developer-coefficient.pdf) survey (2018, older but widely cited) reported developers spending a big share of their week on maintenance such as debugging and refactoring rather than new work. Treat such survey figures as rough signals, not precise truths.

### 5. Debt looks different by stage and business

- **Pre-product-market-fit startup:** take on prudent debt freely. Speed of learning matters more than clean code, and much of it will be thrown away. But keep a short list, and fix anything that touches money or personal data properly.
- **Scaling startup:** debt from the early days starts charging heavy interest. This is often when teams need a dedicated migration or two.
- **Enterprise and regulated (banks, insurers, airlines):** legacy systems are often decades old and deeply connected. Debt here is also a *risk* question: outages, security and audit findings. In India, payments and lending products work under RBI and NPCI rules, so a fragile system is a compliance risk as well as an engineering one.
- **B2B:** customer-specific hacks ("just for this one client") are a common debt source. Every special case is a loan.
- **Zerodha's approach** is an interesting Indian example of debt discipline: its CTO Kailash Nadh has written about a small team that prefers simple, boring technology and rewrites components when performance or maintainability demands it ([Zerodha Tech blog, 2021](https://zerodha.tech/blog/being-future-ready-with-common-sense/)).

### 6. Half-finished migrations are the most expensive debt

Notice that migrations appear twice in Google's list: "needed or in progress" (most reported) and "poorly executed or abandoned". A migration that stops at 80% leaves you running **two** systems: double the maintenance, double the knowledge needed, and confusing behaviour for users.

What PMs can do:

- **Treat a migration as a product with an outcome** ("all claims served from the new service; old one switched off by 30 June"), not as background engineering work.
- **Plan the last 20% explicitly.** The final customers, edge cases and reports are always the hardest.
- **Make "switch off the old system" the finish line**, not "the new system works".

### 7. Debt isn't only in code

- **Product debt:** features almost nobody uses that still need testing, support and translation. Removing them is a form of repayment ([A2.4](../02-problem-discovery/04-outcomes-over-outputs-escaping-the-build-trap.md)).
- **Design debt:** inconsistent screens and one-off components ([A6.5](../06-product-design-and-ux/05-working-with-designers-and-design-systems.md)).
- **Data debt:** event tracking nobody trusts, duplicated metric definitions ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)).
- **Knowledge debt:** one person who understands a critical system. Pairing and documentation are the repayment.

### 8. AI coding tools change both estimates and debt

AI coding assistants can make writing code much faster for some tasks. That changes the estimation conversation: the slow parts shift towards understanding requirements, reviewing code, testing and integrating. Don't assume "AI means everything is 3x faster"; ask the team where the time actually goes now. Measured studies have found real speed-ups and real slow-downs depending on the task ([B6.1](../../part-b/06-the-ai-pm-role/01-ai-pm-careers-teams-and-using-ai-in-your-own-pm.md)).

AI can also add debt quickly. Code that nobody on the team fully understands is knowledge debt from day one. Early research (see "Research happening now" below) suggests that a meaningful share of issues introduced by AI-written code stay in codebases long after they're added. Google's DORA research describes AI as an *amplifier* of a team's existing habits ([DORA 2025 report](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)): teams with good tests and reviews benefit, teams without them pile up problems faster.

## Real-world examples (2023 onwards)

!!! example "Southwest Airlines, 2023: paying the bill for years of deferred technology"
    Over the 2022 holidays, Southwest's operation collapsed. The US Department of Transportation later counted **16,900 cancelled flights** and **more than two million stranded passengers**. In February 2023, [The Dallas Morning News](https://dallasnews.com/business/airlines/2023/02/08/southwest-airlines-december-meltdown-came-after-years-of-tech-failures) reported that crew-scheduling software had also failed in earlier disruptions, that pilot and flight-attendant unions had warned for years (including in 2015 and 2021) that systems needed updating, and that Southwest said it planned to spend $1.3 billion on IT upgrades that year. On 18 December 2023 the DOT announced a record [$140 million civil penalty](https://www.transportation.gov/briefing-room/dot-penalizes-southwest-airlines-140-million-2022-holiday-meltdown), and said Southwest would pay more than $750 million in total for the meltdown.

    **PM lesson:** debt in a rarely stressed system can look cheap for years, then "call in the loan" all at once. The interest wasn't only engineering time: it was customer trust, regulatory penalties and compensation. When engineers or frontline staff repeatedly flag a fragile system, the question to ask is "what happens on our worst day?", not "how much does it slow us down on a normal day?" Note that the DOT's announcement focuses on customer-service failures; the link to scheduling technology comes from news reporting and union statements.

!!! example "Air India, December 2023: retiring legacy infrastructure as a deliberate programme"
    After its privatisation, Air India announced on 5 December 2023 that it had moved all its computing workloads to the cloud and [closed its historic data centres in Mumbai and Delhi](https://www.airindia.com/in/en/newsroom/press-release/air-india-moves-entire-it-infrastructure-to-cloud--closes-histor.html). The migration covered several mainframes and hundreds of servers. Air India said it would save nearly $1 million a year net, and that staff who had run the old data centres were retrained and took part in the move.

    **PM lesson:** paying down infrastructure debt works best as a named programme with a clear finish line ("data centres closed"), a business case (yearly savings, faster change) and a plan for the people who held the old knowledge. "Switch off the old thing" was the outcome, not "the new thing works".

## Common mistakes

!!! warning "Watch out for"
    - **Treating an estimate as a promise.** Then punishing people when reality differs. You'll get padded numbers from then on.
    - **Turning a leader's target into "the estimate".** Keep target, estimate, forecast and commitment separate.
    - **Asking for a precise date at the idea stage.** The cone of uncertainty is widest there.
    - **Single-number dates.** Always share a range and a confidence level.
    - **Negotiating estimates down instead of scope.** The work doesn't shrink because you asked nicely.
    - **Calling all debt "bad code".** Some debt was a smart trade-off; some is people and process, not code.
    - **Prioritising debt by size or noise.** Prioritise by interest, frequency of change and risk.
    - **Hiding debt work inside feature estimates without saying so,** or the opposite: a debt slice that silently disappears every sprint.

## Common questions

**Should a PM ever give an engineering estimate?**
No. You can give a *target* ("this is worth about 3 weeks to us") or ask for a range. The people doing the work estimate the work.

**How much capacity should go to tech debt?**
There's no universal number. Many teams reserve somewhere between 10% and 25% of each sprint for debt and maintenance, and adjust it based on the measured interest. If unplanned work is already eating 25% of capacity, a debt slice is likely to pay for itself.

**Leadership insists on one date. What do I do?**
Give the high-confidence date, and explain what would make it earlier ("if the hospital API works first time, we could be two weeks sooner"). One date is fine if it's chosen honestly.

**Are story points useful?**
For a team planning its own sprints, they can be. They're not useful for comparing teams, and they're not a date. Many teams now forecast from throughput instead ([A7.3](03-agile-scrum-and-kanban.md)).

**Is a full rewrite ever the right call?**
Sometimes: when the platform is truly obsolete, insecure or unsupported. But prefer gradual replacement, set a hard finish line and protect the business during the switch.

**How do I explain debt to a non-technical CEO?**
In money and risk: "We lose about 13% of the team's time every sprint to this system, plus ₹72,000 a month in support. Fixing it costs two weeks and pays back in six." Then show what happens on a bad day.

## In the interview

!!! question "In the interview"
    **How it's tested:** execution and "working with engineering" questions, and behavioural questions ("tell me about a time a project slipped"). Interviewers want to see that you respect engineers' judgement, think in trade-offs and can communicate uncertainty to leaders.

    **Sample question:** *"Your engineering lead wants to spend the whole next quarter on technical debt. Sales wants three new features for a big client. What do you do?"*

    **Outline of a strong answer:**

    1. **Don't pick a side immediately.** Understand both requests: what is the debt, and what problem do the features solve for the client?
    2. **Quantify the debt's interest:** incidents, time lost per sprint, risk of a serious failure, how often the team touches that code.
    3. **Quantify the features' value:** contract size, deadline, whether all three are truly needed or one solves the core problem.
    4. **Look for overlap:** can some debt be paid in the areas the features touch ("pay as you touch it")?
    5. **Propose a mix with numbers:** for example, a protected share of capacity for the highest-interest debt, plus the most valuable feature with a forecast date, and the other two scoped down or sequenced.
    6. **Agree success measures and a review point:** unplanned work down from 22% to 10%; feature live by a date; revisit in six weeks.
    7. **Communicate it** to both sides with the trade-off stated openly.

    Interviewers listen for curiosity about the engineering view, numbers instead of opinions, and a plan that doesn't simply say "features always win" or "debt always wins".

    **Another common form:** *"Leadership wants a feature by a fixed date, and engineering says it will take twice as long. What do you do?"* Strong answers separate target from estimate, explore scope cuts and slicing, find the riskiest unknown, and offer options with confidence levels rather than squeezing the estimate.

## Research happening now

!!! info "Research happening now"
    - **Does AI-written code leave debt behind? (March 2026, revised October 2026).** Researchers including David Lo studied about 302,600 AI-authored commits across 6,299 GitHub repositories, covering five AI coding assistants ([arXiv: *Debt Behind the AI Boom*](https://arxiv.org/abs/2603.28592)). Between 7.5% and 14.8% of each assistant's commits introduced at least one issue (mostly "code smells", signs of poor design), and 22.7% of tracked issues were still present in the latest version of the code. *Status: preprint, not peer-reviewed; based on static analysis of public repositories.*
    - **A practical guide to managing tech debt (March 2026).** Marion Wiese turned research with three industry teams into a [step-by-step guide](https://arxiv.org/abs/2601.11430): appoint a debt manager, add a debt issue type to the existing tracker, record interest and repayment effort, and set review dates. *Status: preprint, based on a small number of teams.*

## Try it yourself (20 minutes)

Your team's throughput over the last 8 weeks was: 4, 6, 5, 3, 6, 5, 4, 7 stories per week. A new feature has 30 stories, and past projects grew about 20% after starting. Separately, an old notifications service causes about 5 engineer-days of unplanned work every 2-week sprint. Fixing it is estimated at best 6, most likely 10, worst 20 engineer-days, and should remove about 80% of that work.

1. What's a rough forecast for the feature (average pace)? Is it a 50% or a high-confidence date?
2. What would you tell a sales leader who wants a date?
3. Calculate the PERT estimate for the fix and its payback in sprints.
4. Would you fix the notification service now? What else would you want to know?

??? success "Check your answer"
    1. Scope with growth: 30 × 1.2 = 36 stories. Average throughput = 40 ÷ 8 = 5 per week. 36 ÷ 5 ≈ **7.2 weeks**. That's roughly a **50% date**, because it uses the average. Slow weeks (3–4 stories) would push it towards 9–10 weeks.
    2. Something like: "About 7 weeks if things go as usual; we'd commit to 10 weeks for anything you promise a customer. We'll update you after the first third is built." A range, a confidence level and a checkpoint.
    3. PERT: (6 + 4 × 10 + 20) ÷ 6 = 66 ÷ 6 = **11 engineer-days**. Savings per sprint: 5 × 80% = 4 engineer-days. Payback: 11 ÷ 4 ≈ **2.75, so about 3 sprints (6 weeks)**.
    4. Probably yes, especially if the new feature touches notifications. You'd also want to know: does the service risk a serious failure (missed payment reminders, regulatory messages)? How often does the team change it? Is anyone the only person who understands it? Can the fix be split so the part the new feature needs comes first?

    Check that you gave ranges, not single dates, and that your debt case used interest and payback rather than "the code is messy".

## How this connects

- [A7.3 Agile, Scrum and Kanban](03-agile-scrum-and-kanban.md): throughput, cycle time and story points, the raw material for forecasts.
- [A6.2 User story mapping](../06-product-design-and-ux/02-user-story-mapping.md): slicing work so it can be estimated and so scope can flex.
- [A5.1 Outcome-based roadmaps](../05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md): where confidence levels and high-integrity commitments show up for leaders.
- [A5.2 Prioritisation frameworks](../05-roadmaps-and-prioritisation/02-prioritisation-frameworks-rice-ice-moscow-kano.md): cost of delay for weighing debt against features.
- [A7.5 Launches and release management](05-launches-and-release-management.md): turning a forecast date into a safe launch.

## Go deeper

- **Book:** [*Software Estimation: Demystifying the Black Art*](https://www.oreilly.com/library/view/software-estimation-demystifying/0735605351/) by Steve McConnell (2006). The classic on targets vs estimates vs commitments, the cone of uncertainty and practical estimation techniques.
- **Book:** [*Shape Up*](https://basecamp.com/shapeup) by Ryan Singer (Basecamp). Free online; the source of "appetite" and fixed-time, variable-scope work.
- **Article:** [Martin Fowler: Technical Debt](https://martinfowler.com/bliki/TechnicalDebt.html) and [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html). Short, clear explanations of the metaphor and its four kinds.
- **Paper:** [Jaspan & Green: Defining, Measuring, and Managing Technical Debt](https://research.google/pubs/defining-measuring-and-managing-technical-debt/) (Google). The ten kinds of debt and why no single metric captures it.
- **Article:** [Ron Jeffries: Story Points Revisited](https://ronjeffries.com/articles/019-01ff/story-points/Index.html). A thoughtful critique of how points get misused, from someone present at their birth.
- **Article:** [PMI: From Nobel Prize to project management](https://www.pmi.org/learning/library/nobel-project-management-reference-class-forecasting-8068) by Bent Flyvbjerg. Why the outside view beats inside-out estimates.
- **Guide:** [Marion Wiese: A Practical Guide to Establishing Technical Debt Management](https://arxiv.org/abs/2601.11430). A hands-on process for running a debt register.

## Key takeaways

- **Target, estimate, forecast and commitment are four different things.** Keep the words straight and most estimate fights disappear.
- **Estimates are ranges that narrow as you learn.** Don't demand precision at the idea stage; buy down the biggest unknown first.
- **Forecast from real throughput** and share a 50% and an 85% date. Commit only where a date truly matters.
- **Negotiate scope, never the size of the same work.** Fixed time with flexible scope is often the best deal.
- **Technical debt is a loan.** Prudent, deliberate debt can be smart; reckless debt should be prevented.
- **Prioritise debt by interest, frequency of change and risk,** expressed in time, money and incidents, not in "the code is ugly".
- **Make debt visible and owned:** a register, a repayment style and a finish line for every migration.

## Updates

*No updates yet.*
