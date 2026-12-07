---
id: A9.3
title: "Experiment pitfalls and culture"
last_reviewed: 2026-12-08
---

# A9.3 Experiment pitfalls and culture

## In one line

Most experiments don't win and many results mislead, so strong teams build habits that make tests trustworthy and count what they learn, not just what they win.

## Why this matters

You now know how an A/B test works ([A9.1](01-a-b-testing-basics.md)) and how to read its statistics ([A9.2](02-statistics-in-plain-english.md)). In real companies, tests rarely fail because someone got a formula wrong. They fail because of rushed design, a broken split, a lucky early peek, a cherry-picked segment, or a boss who had already decided.

As a PM, you sit in the middle of all of this. You write the hypothesis, you push for the launch, and you present the result to leaders. This chapter shows you the traps at each stage, and how to build a team culture where honest results beat confident opinions.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **HiPPO** | "Highest Paid Person's Opinion": deciding by seniority instead of evidence. |
| **Win rate** | The share of experiments whose change clearly improved the main metric without hurting anything important. |
| **Learning rate** | The share of experiments that produced a valid, decision-ready result: a win, a caught harm, or a well-powered "no difference". |
| **Winner's curse** | Tests picked *because* they won tend to show a bigger effect than the true one. |
| **Self-selection bias** | Comparing people who chose to use a feature with people who didn't. The groups differed before the feature, so the gap isn't caused by it. |
| **Segment fishing** | Slicing a flat result by city, device or age until some slice "wins" by chance. |
| **Experimentation maturity** | How far a company has come, from a few hand-run tests to testing most changes safely and cheaply. |
| **Experiment review** | A short, regular meeting where tests are checked before launch and read together after. |

## The idea, simply

!!! tip "Analogy: the restaurant that tries new dishes"
    A busy restaurant in Bengaluru adds a new dish to the menu every week. Most don't sell. A few become favourites. Some even put off regulars, who stop ordering their usual thali.

    A careless owner counts only the hits and boasts, "Our new dishes always work!" A wise owner keeps a notebook. Each week she writes down what she tried, how many plates sold compared with a normal week, what regulars said, and what she'll never try again. She serves the new dish to only half the tables at first. And she doesn't let her loudest cousin decide the menu.

    The notebook, the half-the-tables rule and the "no cousin vetoes" rule are her **experiment culture**. The failed dishes aren't waste. They're how she learned what her customers want.

Let's build the idea up.

### 1. Most ideas don't work, and that's normal

The first surprise for new PMs is how few ideas win. Ron Kohavi, Diane Tang and Ya Xu collect the evidence in the first chapter of [*Trustworthy Online Controlled Experiments*](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/701E908D3B64F6948FDCE242465B1862/9781108724265c1_3-25.pdf/introduction-and-motivation.pdf):

| Company or source | Reported success of ideas |
|---|---|
| Microsoft (2009 study) | About one third of ideas improved the metric they were meant to improve |
| Bing and Google (well-optimised areas) | About 10–20% for some measures |
| Slack (monetisation experiments) | About 30% positive |
| Netflix | Considers about 90% of what it tries to be wrong |
| Spotify (2025, two main orgs) | About 12% win rate ([Spotify Engineering](https://engineering.atspotify.com/2025/9/spotifys-experiments-with-learning-framework)) |

**Why it works this way.** Mature products are already tuned. The easy wins were taken years ago. And people are poor judges of their own ideas: the same chapter quotes a practitioner who could guess test outcomes only about a third of the time. That's why the book lists, as a core tenet of experiment culture, that a company *accepts it is poor at judging the value of ideas*.

**How to recognise a team that hasn't accepted this:**

- Every roadmap item is expected to "win".
- A flat result is treated as the PM's failure.
- Leaders ask "why did your test fail?" instead of "what did we learn?"

**What it means for you:** plan for most bets to be flat or negative. A test that stops a bad idea from shipping is a success, not a failure.

### 2. Pitfalls when designing a test

Many tests are doomed before the first user sees them.

| Pitfall | What it looks like | Fix |
|---|---|---|
| **No decision attached** | "Let's test it and see what happens." | Write down, before launch: "If X, we ship; if Y, we stop." |
| **Underpowered** | 2,000 users a week, hoping to detect a 1% lift | Size the test first ([A9.2](02-statistics-in-plain-english.md)). If you can't reach power, test a bolder change or don't A/B test. |
| **Wrong primary metric** | Measuring clicks on a banner instead of orders | Pick a metric close to user value, with guardrails ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)). |
| **Too many variants** | Six button colours at once | Each extra variant splits traffic and adds false-positive chances. Two or three is usually enough. |
| **Wrong unit** | Randomising sessions when the change affects a user's whole week | Randomise at the level where the effect lives ([A9.1](01-a-b-testing-basics.md)). |
| **Testing a tiny tweak** | Changing one word of microcopy on a low-traffic screen | Bundle into a bigger, bolder change, or ship it without a test if it's a cheap two-way door. |

The test for good design is simple. Could a colleague read your brief and predict exactly what you'll do with each possible result? If not, the test isn't ready.

### 3. Pitfalls while the test runs

Even a well-designed test can be broken while it runs.

| Pitfall | Why it misleads | Fix |
|---|---|---|
| **Peeking and stopping early** | Daily results bounce. Stop on a lucky day and you "win" by chance ([A9.2](02-statistics-in-plain-english.md)). | Fixed duration in full weeks, or a proper sequential method. |
| **Broken split (sample ratio mismatch)** | A 50/50 test ends at 52/48. Something, such as a crash or bot traffic, is removing users from one side. | Check the split daily; treat a mismatch as "invalid", not "interesting". |
| **Changing the test mid-way** | A bug fix in one variant on day 5 means the first 5 days measured a different product. | Restart the clock, or analyse only after the change. |
| **Outside events** | A Diwali sale, an IPL final or a payment outage hits during the test. | Randomisation protects the comparison, but the effect may not repeat in a normal week. Note it and consider a re-run. |
| **Logging gaps** | The new screen forgets to fire the "order_placed" event on Android. | Run an A/A or check event counts per variant before trusting any metric. |

### 4. Pitfalls when reading the result

This is where most damage happens, because it's where people *want* an answer.

**The winner's curse.** Suppose ten tests each have a small true effect. Random noise pushes some results up and some down. The ones that cross the "significant" line are mostly the ones noise pushed *up*. So the winners you pick will, on average, look bigger than they really are. Airbnb's data scientists showed this in a [2017 post](https://medium.com/airbnb-engineering/selection-bias-in-online-experimentation-c3d67795cceb): in a toy example, three winning tests showed a combined 8.6% lift, while their true combined effect was 6%.

**Segment fishing.** The overall test is flat, so someone slices it 20 ways. "It won for iOS users in Pune aged 25–34!" With 20 slices at a 5% false-positive rate, you expect about one fake winner by chance alone. Treat any segment you didn't plan in advance as a new hypothesis to test, not a result to ship.

**Users vs non-users.** "People who used our new feature converted 30% more than people who didn't." This isn't an A/B test. People who *choose* to try a feature are often keener buyers already. The gap may have existed before the feature. Only random assignment removes this **self-selection bias**.

**Twyman's law and too-good results.** Any figure that looks interesting or different is usually wrong ([A9.1](01-a-b-testing-basics.md)). A 40% lift from a colour change is almost always a bug.

**Novelty and primacy.** A shiny new design can win for a week because it's new (*novelty effect*). An unfamiliar design can lose for a week because regulars are confused (*primacy effect*). Look at the effect over time, not just the total.

| Claim you hear | The question to ask |
|---|---|
| "It won by 9%!" | Is that the estimate or the cautious end of the confidence interval? Did we expect a lift this size? |
| "It won in the Tier-2 segment." | Did we plan that segment before the test? How many segments did we look at? |
| "Feature users convert more." | Was it randomised, or did users choose? |
| "This quarter's wins add up to +15%." | What does the long-term holdout say? |

### 5. Pitfalls after the decision

A test isn't finished when you ship.

- **Adding up wins.** Each win's estimate carries the winner's curse, and wins can overlap. Teams that sum their wins usually overstate total impact. The cure is a **holdout**: a small group of users kept on the old product for months, so you can measure the real combined effect ([A9.1](01-a-b-testing-basics.md)).
- **Forgetting what you learned.** Without a record, a new PM re-runs the same failed idea a year later.
- **Leaving flags forever.** Every finished experiment leaves code paths behind. Remove the losing branch ([A7.5](../07-execution-and-delivery/05-launches-and-release-management.md)).
- **Punishing flat results.** If PMs are judged by wins, they stop testing risky ideas, or stop testing at all.

The full map of these traps is in the [Diagram](#diagram) section below.

### 6. What an experiment culture actually is

"Culture" sounds vague. In practice it's a few observable habits.

*Trustworthy Online Controlled Experiments* names three tenets of a company that experiments well:

1. It wants to make data-driven decisions and has agreed an **overall evaluation criterion** (OEC), the main metric that decides tests.
2. It invests in **infrastructure and checks** so results can be trusted.
3. It **accepts that it is poor at judging ideas**.

The book also tells a famous story. In 2012, a Bing employee suggested a small change to how ad headlines were shown. It sat in the backlog for months because nobody rated it. When an engineer finally tested it, revenue rose 12%, worth over $100 million a year in the US. No senior opinion would have picked it.

That's the real enemy: the **HiPPO**. A strong experiment culture doesn't remove leaders' judgement. Leaders still choose strategy, set the OEC and decide what's worth testing. But on "will this change help users?", the data informs the HiPPO, rather than the HiPPO overruling the data.

| Weak culture | Strong culture |
|---|---|
| Leader decides, test "confirms" | Decision rule agreed before the test |
| Only wins are presented | Wins, losses and flats are all shared |
| PMs rated on number of wins | Teams rated on learning and outcomes |
| Each team builds its own test scripts | One shared, trusted platform |
| Results live in slides | Results live in a searchable log |

### 7. Win rate vs learning rate

If wins are rare, what should a team aim for? Spotify's answer, published in [September 2025](https://engineering.atspotify.com/2025/9/spotifys-experiments-with-learning-framework), is the **"Experiments with Learning" (EwL)** rate. It counts an experiment as a learning when it gives a valid, decision-ready result:

```mermaid
flowchart TD
    A["Experiment ends"] --> B{"Passed health checks?<br/>(split, logging)"}
    B -- No --> X1["Invalid: no learning"]
    B -- Yes --> C{"Ran to plan?"}
    C -- "No, stopped early" --> X2["Aborted: no learning"]
    C -- Yes --> D{"Result?"}
    D -- "Success metric up,<br/>nothing harmed" --> L1["Win: learning"]
    D -- "Something got<br/>significantly worse" --> L2["Regression caught: learning"]
    D -- "Flat, and powered<br/>to see the effect" --> L3["Confident 'no': learning"]
    D -- "Flat, but<br/>underpowered" --> X3["Unpowered: no learning"]
```
<p class="caption">Only the three outcomes labelled "learning" count. A flat result counts only if the test was big enough to have seen the effect.</p>

Spotify reported an average learning rate of about **64%** (ranging from 16% to 76% across teams), against a win rate of about **12%**. In other words, most of what Spotify learns comes from tests that *didn't* win.

**Why this is a better target:** it rewards the things a team controls. You can't control whether users like your idea. You can control whether your test is healthy, properly sized and run to plan.

### 8. How experiment cultures grow

Few companies start with thousands of tests. Aleksander Fabijan and colleagues described an **Experimentation Evolution Model** at ICSE 2017 ([Microsoft Research](https://www.microsoft.com/en-us/research/?p=670959)). It tracks growth along technical, organisational and business lines. Practitioners usually summarise its stages as **Crawl → Walk → Run → Fly**:

| Stage | What it looks like (summary) | The PM's focus |
|---|---|---|
| **Crawl** | A few tests, set up by hand by one data person | Prove one test changed a real decision |
| **Walk** | A shared tool, standard metrics, a handful of teams testing | Agree the OEC and guardrails |
| **Run** | Most teams test significant changes; reviews are routine | Pre-registration, experiment review, learning log |
| **Fly** | Testing is the default for most changes, cheap and self-serve | Speed, holdouts, and protecting long-term metrics |

A later Microsoft paper, [*It takes a flywheel to fly*](https://www.microsoft.com/en-us/research/articles/it-takes-a-flywheel-to-fly-kickstarting-and-keeping-the-a-b-testing-momentum/) (Fabijan, Arai, Dmitriev and Vermeer, 2020), says growth comes from a loop of five steps: run more tests to support more decisions, measure the value they add, raise interest by sharing results, invest in the platform and data quality, and lower the *human* cost of each test.

Booking.com is often cited as a company that spread testing to everyone. Its 2017 paper, [*Democratizing online controlled experiments at Booking.com*](https://arxiv.org/abs/1710.08217), names four supports: a central repository of successes and failures, a shared code library, close monitoring of data quality, and safeguards so anyone can own an experiment end to end.

## Framework: the experiment review and the learning log

There's no single inventor of "experiment culture". This framework combines three published sources:

- the **trust checks** in Kohavi, Tang and Xu's [*Trustworthy Online Controlled Experiments*](https://www.cambridge.org/core/books/trustworthy-online-controlled-experiments/D97B26382EB0EB2DC2019A7A7B518F59) (2020)
- Spotify's **Experiments with Learning** outcome categories ([2025](https://engineering.atspotify.com/2025/9/spotifys-experiments-with-learning-framework))
- Microsoft's **A/B testing flywheel** ([2020](https://www.microsoft.com/en-us/research/articles/it-takes-a-flywheel-to-fly-kickstarting-and-keeping-the-a-b-testing-momentum/))

**Step 1: Pre-register the test.** Before any code ships, write the [experiment brief](../../appendix/templates.md#experiment-brief) and [decision rule card](../../appendix/templates.md#test-sizing-and-decision-rule-card). Name the decision, the primary metric, the guardrails, the size and the read date. This one step defeats peeking, segment fishing and HiPPO overrides, because the rule was agreed before anyone saw the answer.

**Step 2: Hold a 15-minute pre-launch review.** A peer PM or analyst checks: is it powered? Is the unit right? Is there a marketplace or interference risk? Are the events logged in both variants? Reviews catch most "invalid" and "unpowered" tests while they are still cheap to fix.

**Step 3: Watch health, not results, while it runs.** Check the split and the event counts daily. Don't look at the primary metric unless you planned a sequential method.

**Step 4: Read out against the rule.** On the read date, apply the decision rule as written. Report the estimate, the confidence interval and the guardrails. If you want to dig into segments, label them "exploratory".

**Step 5: Classify the outcome.** Use the six categories from Section 7: win, regression caught, powered flat (all learning); invalid, aborted, unpowered (no learning). Write one line on *why* any non-learning test failed.

**Step 6: Log it.** Add the test to a searchable learning log: hypothesis, result, decision, one-line learning, link to the readout. Losses and flats go in too. This is your team's version of Booking.com's central repository.

**Step 7: Review the portfolio each quarter.** Look at the learning rate, the reasons tests didn't produce learning, and the long-term holdout. Compare the holdout's real combined effect with the sum of claimed wins.

**When to use:** any team running more than a handful of A/B tests a quarter, and any team whose results leaders don't fully trust.

**When not to:** a two-person startup with a few hundred users. There, most learning comes from talking to users and watching behaviour ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)). Keep a simple log, but don't build a review process for tests you can't run yet.

```mermaid
flowchart LR
    A["Run more tests<br/>for more decisions"] --> B["Measure the value<br/>tests add"]
    B --> C["Share results to<br/>raise interest"]
    C --> D["Invest in platform<br/>and data quality"]
    D --> E["Lower the human<br/>cost per test"]
    E --> A
```
<p class="caption">Microsoft's A/B testing flywheel: each turn makes the next test cheaper and more trusted. Notice that step 5 is about people's time, not tools.</p>

## Diagram

![Four columns showing pitfalls at the design, run, read and after stages of an experiment](../../assets/A9.3/experiment-pitfall-map.svg)
<p class="caption">Most traps are about people and process, not maths. Use the map as a checklist in experiment review; "Winner's curse" is highlighted because it fools even careful teams.</p>

## Worked example

You're the PM for growth at an exam-prep app for government job aspirants. Users get a free trial and then buy a paid plan. The app earns about **₹48 crore a year** (₹4 crore a month). Your team ran **40 experiments** last quarter. Leadership asks: "How much did experimentation add, and is it worth the effort?"

**Step 1: Classify every test.** You go through the log and put each test into one of Spotify's six buckets.

| Outcome | Count | Counts as learning? |
|---|---|---|
| Win (paid conversion up, no guardrail harmed) | 5 | Yes |
| Regression caught (something got significantly worse) | 7 | Yes |
| Powered flat (no effect, big enough to have seen one) | 12 | Yes |
| Unpowered flat | 9 | No |
| Invalid (sample ratio mismatch or logging bug) | 4 | No |
| Aborted (stopped early) | 3 | No |
| **Total** | **40** | **24 learning** |

- **Win rate:** 5 ÷ 40 = **12.5%**
- **Learning rate:** 24 ÷ 40 = **60%**

**Step 2: Check the claimed wins against the holdout.** The five winning tests reported lifts in paid conversion of 1.2%, 0.9%, 2.1%, 0.8% and 1.5%. Added up, that's **+6.5%**. But you kept 5% of users on the old product all quarter. Comparing everyone else with that holdout shows a real combined lift of **+3.9%** (95% confidence interval: +1.8% to +6.0%).

The 2.6-point gap is what you'd expect from the winner's curse, plus some overlap between wins.

**Step 3: What is it worth?**

| Item | Calculation | Yearly value |
|---|---|---|
| Real gain from wins (holdout) | 3.9% × ₹48 crore | **≈ ₹1.87 crore** |
| What the "sum of wins" would have claimed | 6.5% × ₹48 crore | ≈ ₹3.12 crore (overstated by ≈ ₹1.25 crore) |
| Harm avoided by catching regressions | 7 tests, planned to ship. Cautiously assume −0.5% each: 3.5% × ₹48 crore | **≈ ₹1.68 crore** |
| Cost of non-learning tests | 16 tests × about ₹2 lakh of team time each | ≈ ₹32 lakh wasted |

So experimentation added about ₹1.9 crore a year in real gains and protected about ₹1.7 crore. The regressions caught are worth almost as much as the wins. Leadership never sees that number unless you count it.

**Step 4: Find the cheapest improvement.** Sixteen tests taught you nothing. You read the one-line reasons:

| Reason | Count | Fix |
|---|---|---|
| Too few users for the effect hoped for | 9 | Size every test in pre-launch review; drop or bundle tiny tweaks |
| Split broken by a new app version | 3 | Daily split check; don't release app versions mid-test |
| Event missing on Android | 1 | Event-count check per variant in the first 48 hours |
| Stopped early because "it looked good" | 3 | Decision rule card signed before launch |

**Step 5: Set next quarter's goal.** You aim to cut non-learning tests from 16 to 10, raising the learning rate to about **75%**, near the top of Spotify's reported range. That frees about 6 × ₹2 lakh = ₹12 lakh of team time and, more importantly, gives six more decisions you can trust.

**Step 6: Present it honestly.** Your quarterly slide shows three numbers: the learning rate, the holdout-measured gain, and the harm avoided. It does not show "+6.5% from wins".

## Going deeper: nuances and trade-offs

### 1. Don't turn win rate (or learning rate) into a target

By Goodhart's law ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)), any number you reward gets gamed. Reward win rate and teams test safe, tiny changes they already know will win, or redefine "win" after the fact. Reward learning rate alone and teams might run many easy, well-powered but pointless tests.

Use these rates as **health checks**, not performance scores. Pair them with a question about ambition: "How many of this quarter's tests could have changed our roadmap?" Counting the *number* of experiments has the same problem. What matters is whether tests change decisions.

### 2. Speed vs rigour: when not to test

A strong experiment culture is not "test everything". Testing has costs: build two versions, wait two weeks, analyse.

| Situation | Better approach |
|---|---|
| Bug fixes, legal changes, accessibility fixes | Just ship. You'd ship them whatever the result. |
| Cheap, reversible changes on a small screen | Ship with monitoring and a flag; roll back if guardrails move ([A7.5](../07-execution-and-delivery/05-launches-and-release-management.md)). |
| Low traffic (most B2B products) | Use customer interviews, pilots and before/after with care ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)). |
| Big strategic bets (new business line) | Test the riskiest assumptions cheaply first; an A/B test can't tell you if a new market exists. |
| Changes users will notice and compare (pricing) | Test carefully, with legal and ethics review ([A9.1](01-a-b-testing-basics.md)). |

Experienced PMs ask, "What's the cost of being wrong, and how quickly would we know?" If both are low, ship and watch.

### 3. Short-term wins, long-term costs

Many tests run for two to four weeks. Some changes win in that window but hurt later:

- **More notifications** raise opens this week and raise opt-outs and uninstalls over months.
- **Aggressive discounts** lift conversion now and train users to wait for discounts.
- **Clickbait-style headlines** raise clicks now and erode trust later.

Defences include long-term holdouts, guardrails for slow-moving harms (opt-outs, refund rates, complaints) and re-checking big wins after a few months. When you can't wait, some teams use **surrogate metrics**: short-term signals shown in past data to predict long-term outcomes. These are only as good as the evidence that they predict, so re-validate them regularly.

### 4. Running many tests on the same users

A busy app may have dozens of tests live at once, and every user is in several. Usually this is fine: randomisation spreads each test's users evenly across the others. Problems arise when two tests change the **same screen or the same thing**. For example, one test changes the price display while another changes the checkout button. Then the effects can interact.

Common practice:

- Put tests that touch the same area in **mutually exclusive layers**, so no user sees both.
- Keep a shared calendar of live tests by screen.
- For big launches, check the main result separately for users in and out of other major tests.

### 5. Build vs buy the platform

Early on, a spreadsheet and a data analyst are enough. As tests grow, companies need a platform: assignment, feature flags, metric pipelines, health checks and readouts.

- **Buy:** experimentation tools are now part of larger data and developer platforms. Datadog announced it had acquired the experimentation company Eppo in [May 2025](https://www.datadoghq.com/newsroom/press-releases/datadog-acquires-eppo-to-expand-its-ai/), combining feature flags and experiments with product analytics. OpenAI's acquisition of Statsig is covered in [A9.1](01-a-b-testing-basics.md).
- **Build:** some Indian companies build their own to handle local needs. Meesho's engineering blog describes an [in-house A/B service](https://meesho.io/blog/how-meeshos-dedicated-a-b-infra-enables-us-to-experiment-and-scale-new-feature) that can randomise by entities such as catalogues and pin codes, not just users. That matters when you want to test a change by region.

The PM's question isn't "which tool?" but "what's our biggest bottleneck: setup time, trust in results, or analyst time?"

### 6. Ethics, consent and trust

Users rarely know they're in a test. Most tests are harmless (a new layout). Some aren't. Changes to prices, fees, credit limits, health information or content shown to vulnerable users deserve extra review.

- **Ask: would users feel tricked if they found out?** If yes, rethink the test.
- **Dark patterns are not "just a variant".** In India, the Central Consumer Protection Authority's 2023 guidelines on dark patterns apply whether or not a design was A/B tested ([A1.4](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md)). A variant that wins by using false urgency is a legal risk, not a win.
- **Keep harm stop-rules.** Pre-agree that a test stops at once if complaints or failed payments cross a line.

### 7. Culture by company stage and type

| Context | What a healthy culture looks like |
|---|---|
| **Early startup** | Few users, so few A/B tests. Learning comes from interviews, prototypes and fast iteration. The "culture" is honesty about what didn't work. |
| **Scale-up consumer app** (Indian food, commerce, fintech) | Many tests; the risks are peeking, segment fishing and festival weeks. Invest in a shared platform and review. |
| **Large B2B SaaS** | Low traffic per feature. Test onboarding and pricing pages, where traffic is high; use pilots and customer advisory boards elsewhere. |
| **Marketplaces** | Buyer and seller tests interfere. Use city, time or store-level designs ([A9.1](01-a-b-testing-basics.md)). Review culture must include ops teams. |

### 8. AI changes the economics of testing

AI coding tools make it much cheaper to build variants. That's good: you can test bolder ideas faster. But more tests means more chances of false positives and more pressure to "find" a win. Discipline (pre-registration, power, logs) matters more, not less.

AI features also add new traps. Their output varies from one run to the next, so an online test should come *after* offline evals have shown the feature is good enough ([B3.1](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md)). And be careful with published "best practices". A [2026 replication by Kohavi and seven co-authors](https://arxiv.org/abs/2512.24521) tested a claim from a 2023 academic study that rounded buttons raised click-through by 55%. Three large A/B tests with about 2–3 million users each found an effect around 0.2%, which the authors attribute to the winner's curse in the original, low-powered study.

## Real-world examples (2023 onwards)

!!! example "Spotify, September 2025: measuring learning, not just wins"
    Spotify's engineering team published its [Experiments with Learning framework](https://engineering.atspotify.com/2025/9/spotifys-experiments-with-learning-framework). An experiment counts as "learning" if it is valid and decision-ready: a win, a regression caught, or a neutral result with enough power. Tests that fail health checks, stop early or lack power don't count. Spotify reported an average learning rate of about 64%, varying from 16% to 76% between teams, and a win rate of about 12% in the two organisations that run about 80% of its experiments. The post argues that most learning doesn't come from wins, and that catching regressions is itself a major success.

    **PM lesson:** if your team is judged only on wins, about nine in ten tests will feel like failures. Track what you control instead (test health and power), and make the value of caught regressions visible. The wide 16–76% range also shows that test quality is mostly a team habit, not luck.

!!! example "Flipkart Labs, January 2024: a promising feature and a comparison to read carefully"
    [Entrepreneur India](https://india.entrepreneur.com/en-in/news-and-trends/how-continuous-experimentation-has-kept-this-e-commerce/467821) described how Flipkart Labs tries immersive shopping ideas such as 3D views, virtual worlds and a Skin Analyzer for beauty products. Ravi Krishnan, Head of Flipkart Labs, spoke about validating 3D and AR features "at a very granular level" before scaling. The article reported a 21% increase in conversions for users of the Skin Analyzer compared with non-users.

    **PM lesson:** the culture here is healthy: try bold ideas in a lab, validate small, then scale. But read the number with care. The article doesn't say how it was measured. A "users vs non-users" gap can include **self-selection**: shoppers who take a skin test may already be more serious buyers. To know how much of the 21% the feature *caused*, you'd randomly offer the analyser to some shoppers and not others, then compare whole groups. When you present such numbers to leaders, say which kind of comparison it is.

## Common mistakes

!!! warning "Watch out for"
    - **Calling a flat result a failure.** A powered flat result is a confident "no", and it saved you from building more on a dead end.
    - **Shipping a segment win you didn't plan.** Re-test it as a new hypothesis first.
    - **Adding up wins for the quarterly review.** Use a holdout to measure the real combined effect.
    - **Letting the HiPPO change the rule after the result.** Agree the decision rule before launch, in writing.
    - **Treating "feature users vs non-users" as proof.** Without random assignment, it's correlation, not cause.
    - **Ignoring invalid tests.** A sample ratio mismatch means the result is untrustworthy, however good it looks.
    - **Running tests no one will act on.** If no result would change your plan, don't spend two weeks of traffic on it.
    - **Keeping no record.** A lost learning is a test you'll pay for twice.

## Common questions

**What's a "good" win rate?**
There's no universal target. Published figures range from about 10% to about a third, depending on how mature the product is. A very high win rate can be a warning sign: the team may be testing only safe tweaks or calling wins loosely.

**My leader wants to ship a variant that lost. What do I do?**
Show the result against the agreed rule, the cautious end of the confidence interval, and the guardrails. Ask what evidence would change their mind. Leaders can overrule data for strategic reasons, but the decision and its reason should be written down.

**Should we test everything?**
No. Test changes where you're genuinely unsure and the cost of being wrong is real. Ship bug fixes, legal changes and cheap reversible tweaks with monitoring.

**How many tests can one team run at a time?**
As many as your traffic can power and your team can review properly. Two well-powered tests beat six underpowered ones. Tests touching the same screen should be kept apart.

**How do I build experiment culture if I'm not senior?**
Start with your own team: pre-register every test, share every result (including losses) in a short weekly note, and keep a learning log. Culture spreads when others see it working.

## In the interview

!!! question "In the interview"
    **How it's tested:** execution and analytics rounds often give you a test result and ask what you'd do. Interviewers look for scepticism about too-good results, awareness of the winner's curse and self-selection, and the judgement to ship, kill or re-test. Senior roles may also ask how you'd build an experimentation culture.

    **Sample question:** *"Your team ran an A/B test on a new home screen. Overall it's flat, but it won by 8% for new users in Tier-2 cities. Your VP wants to launch it to that segment. What do you do?"*

    **Outline of a strong answer:**

    1. **Check validity first:** was the split healthy, was logging correct in both variants, and did the test run its planned duration?
    2. **Ask if the segment was planned:** if it was one of many slices examined after the fact, the 8% may be chance (segment fishing) and is likely inflated (winner's curse).
    3. **Look at the confidence interval** for that segment and whether the overall flat result was well powered.
    4. **Propose a follow-up test** targeted at new Tier-2 users, with the segment pre-registered and sized properly.
    5. **Consider guardrails and cost:** is the variant expensive to maintain? Does it hurt other segments?
    6. **Close with process:** suggest the team pre-registers key segments in future, and logs this as a learning either way.

## Research happening now

!!! info "Research happening now"
    - **High-powered replication of a famous design claim (2026).** Ron Kohavi, Jakub Linowski, Lukas Vermeer, Andrew Gelman, Guido Imbens and co-authors re-tested a 2023 consumer-research finding that rounded shapes on web pages raised click-through rates by 55%. Three A/B tests with 1.9–2.8 million users each found lifts of 0.16–0.73%, none significant, with a combined estimate around 0.2%. They argue the original was underpowered and inflated by the winner's curse. [arXiv listing](https://arxiv.org/abs/2512.24521). *Status: published in Econ Journal Watch, March 2026 (per the listing).*
    - **Learning rate as a team metric (2025).** Spotify's [Experiments with Learning](https://engineering.atspotify.com/2025/9/spotifys-experiments-with-learning-framework) framework (September 2025) proposes measuring the share of valid, decision-ready experiments instead of wins alone. *Status: industry practice from one company; not yet a shared standard.*
    - **Experimentation joining larger platforms (2025).** Datadog's [acquisition of Eppo](https://www.datadoghq.com/newsroom/press-releases/datadog-acquires-eppo-to-expand-its-ai/) (May 2025) and OpenAI's acquisition of Statsig ([A9.1](01-a-b-testing-basics.md)) show experiment tools merging with analytics and AI platforms. *Status: ongoing market shift; effects on teams still unclear.*

## Try it yourself (20 minutes)

Here are ten experiment summaries from a food-delivery app. Classify each as **win**, **regression caught**, **powered flat**, **unpowered flat**, **invalid** or **aborted**. Then calculate the win rate and the learning rate.

1. New restaurant cards: orders +1.8% (significant), guardrails fine.
2. Bigger "Reorder" button: flat, sized to detect 1%, CI −0.3% to +0.4%.
3. Tip prompt after delivery: split ended 53/47 because of an app crash in B.
4. Free-delivery banner: orders +0.6% (not significant); sized only for a 3% effect.
5. Shorter checkout: refunds rose significantly; orders flat.
6. Veg filter on top: stopped on day 3 because "it looked great".
7. New search ranking: orders +1.1% (significant), delivery time unchanged.
8. Dark mode default: flat, well powered.
9. Push notification at 7 pm: orders +2%, but opt-outs rose significantly.
10. Coupon wallet redesign: flat; only 1,500 users per group.

??? success "Check your answer"
    - **Win:** 1, 7 → 2 tests
    - **Regression caught:** 5 (refunds up), 9 (opt-outs up; a guardrail regressed, so it isn't a win) → 2 tests
    - **Powered flat:** 2, 8 → 2 tests
    - **Unpowered flat:** 4, 10 → 2 tests
    - **Invalid:** 3 (sample ratio mismatch) → 1 test
    - **Aborted:** 6 → 1 test

    **Win rate:** 2 ÷ 10 = 20%. **Learning rate:** (2 + 2 + 2) ÷ 10 = 60%.

    Self-check: did you count test 9 as a win? Under the Spotify rule, a test with a significant guardrail regression isn't a win. Did you see that four of the ten (3, 4, 6, 10) were fixable in a pre-launch review or by sticking to the plan?

## How this connects

- [A9.1 A/B testing basics](01-a-b-testing-basics.md): the anatomy of a test and the quality checks this chapter builds on.
- [A9.2 Statistics in plain English](02-statistics-in-plain-english.md): power, peeking and multiple comparisons, the maths behind many pitfalls.
- [A8.1 Metric basics](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md): choosing primary metrics and guardrails, and Goodhart's law.
- [A2.3 Assumption testing, prototypes and MVPs](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md): cheaper ways to learn when you can't A/B test.
- [A7.5 Launches and release management](../07-execution-and-delivery/05-launches-and-release-management.md): feature flags, staged rollouts and cleaning up after a test.

## Go deeper

- **Book:** [*Trustworthy Online Controlled Experiments*](https://www.cambridge.org/core/books/trustworthy-online-controlled-experiments/D97B26382EB0EB2DC2019A7A7B518F59) by Ron Kohavi, Diane Tang and Ya Xu. The standard guide; chapter 1 on culture and success rates is a [free PDF](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/701E908D3B64F6948FDCE242465B1862/9781108724265c1_3-25.pdf/introduction-and-motivation.pdf).
- **Article:** [Spotify: Beyond winning, the Experiments with Learning framework](https://engineering.atspotify.com/2025/9/spotifys-experiments-with-learning-framework) (2025). Clear definitions you can adopt directly.
- **Article:** [Airbnb: Selection bias in online experimentation](https://medium.com/airbnb-engineering/selection-bias-in-online-experimentation-c3d67795cceb) (2017). The winner's curse, with a worked toy example.
- **Paper:** [It takes a flywheel to fly](https://www.microsoft.com/en-us/research/articles/it-takes-a-flywheel-to-fly-kickstarting-and-keeping-the-a-b-testing-momentum/) (Microsoft, 2020). How companies grow from a few tests to many.
- **Paper:** [Democratizing online controlled experiments at Booking.com](https://arxiv.org/abs/1710.08217) (2017). How one company let anyone run trustworthy tests.
- **Podcast:** [Experimentation Masters: Aleksander Fabijan on the experimentation flywheel](https://www.buzzsprout.com/1813089/episodes/15180766-ep018-aleksander-fabijan-the-experimentation-flywheel-growing-a-b-testing-momentum-at-scale). An episode on growing A/B testing momentum at scale, per its title.

## Key takeaways

- **Most ideas don't win.** Published success rates range from about 10% to a third. Plan for it.
- Pitfalls hit at every stage: **design** (no decision, no power), **run** (peeking, broken splits), **read** (winner's curse, segment fishing, self-selection) and **after** (summing wins, no record).
- **Pre-register the decision rule.** It defeats peeking, fishing and HiPPO overrides in one step.
- Measure **learning rate** alongside win rate. Caught regressions and confident "no"s are real value.
- Use a **long-term holdout** to measure the true combined effect of your wins.
- Culture is habits: **review, share every result, keep a learning log**, and lower the human cost of each test.
- Don't test everything. Match rigour to **the cost of being wrong**.

## Updates

*No updates yet.*
