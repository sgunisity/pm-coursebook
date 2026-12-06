---
id: A9.1
title: "A/B testing basics"
last_reviewed: 2026-12-07
---

# A9.1 A/B testing basics

## In one line

An A/B test splits users at random into groups that see different versions of your product, so you can tell whether *your change*, and not luck or the season, caused a metric to move.

## Why this matters

Most product ideas don't work. Large companies that test everything report that only a minority of their ideas improve the metrics they were meant to improve. Without a test, you can't tell a winning idea from a lucky week, and you ship both.

An A/B test is the closest thing a PM has to proof. It turns arguments ("I think users will love it") into evidence ("users who got it ordered 5% more"). It also protects you: a test catches the change that quietly hurts revenue or trust before it reaches every user. This chapter covers how a test works and how to design one. [A9.2](02-statistics-in-plain-english.md) explains the statistics, and [A9.3](03-experiment-pitfalls-and-culture.md) covers the traps and the culture around testing.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **A/B test (online controlled experiment)** | Users are split at random into groups; each group sees a different version; you compare a metric between groups. |
| **Control (A)** | The group that sees the current product. Your baseline. |
| **Treatment or variant (B)** | The group that sees the change you're testing. A test can have several variants (A/B/C/n). |
| **Randomisation** | Deciding which group each user joins by chance, like a coin flip, so the groups are alike in every other way. |
| **Unit of randomisation** | The "thing" you flip the coin for: a user, a device, a session, a store or a city. |
| **Primary metric (OEC)** | The one metric that decides if the change wins. Ron Kohavi and colleagues call it the *Overall Evaluation Criterion*. |
| **Guardrail metric** | A metric that must *not* get worse, such as crashes, refunds or page load time. |
| **Minimum detectable effect (MDE)** | The smallest change your test is set up to reliably spot. Smaller effects need more users. |
| **Statistical significance** | A check that the difference between groups is unlikely to be just random noise. Explained in [A9.2](02-statistics-in-plain-english.md). |
| **Sample ratio mismatch (SRM)** | When the groups end up with a different split from the one you set (say 52/48 instead of 50/50). A sign the test is broken. |
| **A/A test** | A test where both groups get the *same* product. It checks that your testing system is fair. |

## The idea, simply

!!! tip "Analogy: two signboards at a chai stall"
    Ramesh runs a chai stall near a college. He wonders whether a new signboard, "Kadak chai, ₹15", will sell more than his old one, "Chai ₹15".

    **Option 1:** Use the old board this week and the new board next week. But next week has exams, it might rain, and a samosa stall might open next door. If sales rise, was it the board?

    **Option 2:** Every morning, Ramesh flips a coin. Heads, the new board goes up; tails, the old one. After a few weeks, he compares average sales on "heads" days with "tails" days. Rain, exams and the samosa stall now hit both kinds of days equally, because the coin doesn't know about any of them. Any steady difference left over is the signboard.

    Option 2 is an A/B test. The coin flip is the whole trick.

Let's build the idea up.

### 1. What an A/B test is, and why the coin flip matters

In an A/B test, you:

1. Take the users who could see your change.
2. Assign each one *at random* to control (A) or treatment (B).
3. Show each group its version, at the same time.
4. Compare a metric you chose in advance.

Randomisation is what makes this powerful. With enough users, the two groups are alike in every way you can measure (city, phone, age, spending) *and* every way you can't (mood, intent, whether they just got paid). So if the groups end up behaving differently, the only systematic difference left is your change. That lets you talk about **cause**, not just **correlation**.

Here's why that matters. Without a test, you see patterns like these:

| What you notice | The tempting conclusion | What might really be going on |
|---|---|---|
| Users who use the wishlist spend 2× more | "Push everyone to use the wishlist" | Keen shoppers both use wishlists *and* spend more. The wishlist may cause nothing. |
| Orders rose 8% the week we launched the new home page | "The new home page works" | It was salary week, or an IPL final, or marketing ran a campaign. |
| Users who turned on notifications retain better | "Force notifications on" | People who already love the app are the ones who turn notifications on. |

An A/B test cuts through all three. You don't compare people who *chose* something with people who didn't. You compare two groups that differ only because a coin said so.

### 2. Why "before vs after" fools you

The most common alternative to a test is a before/after comparison: launch to everyone, then compare this month with last month. It feels natural, but many things change at the same time as your launch.

| Hidden cause | How it fools a before/after comparison |
|---|---|
| **Seasonality** | Diwali, Durga Puja, exam season, monsoon and IPL evenings all shift behaviour. A launch in October "wins" against September. |
| **Salary-day cycles** | Spending in India often rises in the first days of the month. A launch on the 1st looks great. |
| **Other launches** | Five other teams shipped changes in the same week. |
| **Marketing and pricing** | A campaign brings in a different kind of user. |
| **Competitors** | A rival's outage or sale moves your numbers. |
| **Random noise** | Metrics wobble week to week even when nothing changes ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)). |

An A/B test handles all of these at once, because control and treatment both live through the same festival, the same salary day and the same competitor sale. Their *difference* cancels the shared noise.

### 3. The anatomy of a test

Every A/B test has the same seven parts. If one is missing, the test isn't designed yet.

| Part | Question it answers | Example: "show delivery fee on the cart page" |
|---|---|---|
| **Hypothesis** | What do we believe, and why? | Showing the fee early reduces surprise at checkout, so more carts become orders. |
| **Variants** | What exactly does each group see? | A: fee shown only at payment. B: fee shown in the cart, with "Add ₹60 for free delivery". |
| **Unit** | Who or what gets the coin flip? | Logged-in user (so a person sees the same version on every visit). |
| **Population** | Which users are eligible? | Users who open a cart with at least one item, all cities, Android and iOS. |
| **Split** | What share goes to each group? | 50/50. |
| **Metrics** | What decides the result, and what must not break? | Primary: orders per cart user. Guardrails: average order value, cancellations, support contacts. |
| **Duration** | How long will it run? | At least 14 days (two full weeks), set *before* starting. |

You'll often write these parts in a one-page **experiment brief** before any code is written. The [template in the appendix](../../appendix/templates.md) has a ready-made version.

### 4. Writing a good hypothesis

A hypothesis is a bet you can lose. A good one names the change, the users, the metric, the expected size of the effect and the *reason* you believe it. The reason matters most: if the test fails, it tells you which belief was wrong.

A useful pattern: **"If we [change] for [users], then [metric] will [rise/fall] by about [amount], because [reason]."**

| Weak hypothesis | Strong hypothesis |
|---|---|
| "The new checkout will be better." | "If we cut checkout from 3 screens to 1 for returning users, payment completion will rise by about 2 points, because session recordings show 30% of drop-offs happen on screen 2." |
| "Users will like dark mode." | "If we offer dark mode to night-time readers, minutes read per session after 10 pm will rise by about 5%, because support tickets mention eye strain." |
| "Let's test a bigger button." | "If we make 'Reorder' visible on the home screen for users with 3+ past orders, repeat orders in 14 days will rise by about 3%, because users currently need 4 taps to find past orders." |

This builds on the XYZ hypotheses from [A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md). The difference is that an A/B test uses live users and real behaviour, so it comes *later*, once an idea is worth building.

### 5. Choosing metrics: one decider, a few guardrails

A test can measure hundreds of metrics, but only a few should make the decision. Agree them before the test starts, or people will hunt through the results for whichever number looks good.

- **Primary metric (the decider).** One metric, close to user value, that can move within the test's time frame. "Orders per cart user" beats "revenue this quarter".
- **Secondary metrics.** Numbers that help explain *why* the primary moved (for example, "% of users who saw the free-delivery nudge and added an item").
- **Guardrails.** Things that must not get worse. Pick them by asking, *"What's the worst way this change could win?"*
- **Quality checks.** Tests of the test itself, like the sample ratio check (Section 1 of Going deeper).

| If your change pushes… | …also guard |
|---|---|
| Clicks on a recommendation carousel | Orders and returns (are people clicking but not buying?) |
| Sign-up completion | Fraud and fake accounts; week-1 activation |
| Push notification opens | Opt-outs, uninstalls |
| Ad revenue | Session length, return visits, page speed |
| Checkout speed | Payment failures, order accuracy |

Experienced teams also keep a short list of company-wide guardrails (crashes, app load time, payment success) that *every* test checks automatically. Spotify, for example, runs certain critical business metrics as "deterioration" checks in all its experiments ([Spotify Engineering, 2024](https://engineering.atspotify.com/2024/3/risk-aware-product-decisions-in-a-b-tests-with-multiple-metrics)).

### 6. The unit of randomisation: what you flip the coin for

The unit is whatever gets assigned to A or B. It changes what users experience and what you can measure.

| Unit | When to use it | Watch out for |
|---|---|---|
| **User (logged in)** | Most product changes. Each person sees one version everywhere. | Needs a stable user ID. |
| **Device or cookie** | Logged-out users, such as a website's landing page. | One person on two devices may see both versions. |
| **Session or page view** | Tiny, invisible changes like ranking tweaks. | A user who sees the layout change on every visit gets confused. |
| **Store, restaurant or seller** | Seller-side tools, such as a new dashboard for restaurant partners. | Far fewer units, so you need bigger effects or longer tests. |
| **City or region, or time slot** | Changes that spill between users, like delivery-fee rules or driver incentives in a marketplace. | Very few units. Covered in Going deeper, Section 3. |

A simple rule: **randomise at the level where the experience must stay consistent, and where users don't affect each other.** A pricing change randomised per session would show a user ₹30 delivery fee in the morning and ₹45 in the evening. That breaks trust and pollutes the result.

**Who is in the test?** Include only users who could actually notice the change. If you're changing the cart page, analyse users who opened a cart. Counting everyone who opened the app adds millions of people the change can't affect, which hides the effect in noise. This idea is called **triggering**.

### 7. How long, and how many users

Two forces decide how long a test runs.

**Enough users to see the effect.** Small effects need big samples. A rough rule from statistician Evan Miller: the users you need *per group* is about 16 × (variance) ÷ (effect size)². For a conversion rate *p*, variance is *p* × (1 − *p*). So to detect a 1-point rise on a 20% conversion rate, you need about 16 × 0.2 × 0.8 ÷ 0.01² ≈ **25,600 users per group** ([Evan Miller](https://www.evanmiller.org/how-not-to-run-an-ab-test.html)). Halve the effect you want to detect, and you need *four times* as many users. [A9.2](02-statistics-in-plain-english.md) explains why.

**Enough time to cover normal cycles.** Even if you hit the sample size in two days, run for **at least one full week, ideally two**. Weekend users behave differently from weekday users. A Monday-to-Wednesday test only tells you about Monday-to-Wednesday users.

Then **set the duration before you start, and don't stop early because the result looks good.** Checking every day and stopping at the first "significant" result is called **peeking**. Evan Miller's simulation shows that this can push the chance of a false win from the intended 5% to over 26% ([Evan Miller](https://www.evanmiller.org/how-not-to-run-an-ab-test.html)). There are proper ways to look early (sequential tests), covered in [A9.2](02-statistics-in-plain-english.md).

### 8. Reading the result: three outcomes, three decisions

At the end, a test usually lands in one of three places.

| Outcome | What it means | Typical decision |
|---|---|---|
| **Clear win** | Primary metric up beyond noise; guardrails fine | Ship to everyone. Keep watching the metric after launch. |
| **Clear loss** | Primary metric down, or a guardrail broken | Don't ship. Find out *why*: the reason is often the most useful learning. |
| **Flat (inconclusive)** | No difference you can tell apart from noise | The change doesn't move this metric by the MDE or more. Ship only if there's another good reason (simpler code, legal need), and say so honestly. |

Expect lots of losses and flat results. In a 2017 *Harvard Business Review* article, Ron Kohavi and Stefan Thomke reported that only about 10–20% of experiments at Google and Bing produced positive results, and that at Microsoft overall roughly a third were positive, a third flat and a third negative ([HBR article, via ExP](https://web-docs.stern.nyu.edu/executive/The%20Surprising%20Power%20of%20Online%20Experiments.pdf)). That isn't failure. Each flat or negative result is a bad idea you *didn't* ship to every user.

The same article tells the story of a small Bing change to how ad headlines were displayed. The idea sat in the backlog as low priority for more than six months. When an engineer finally tested it, revenue rose 12%, which the article estimates at over $100 million a year in the US alone, with no harm to user-experience metrics. **PM lesson:** your intuition about which ideas matter is weaker than you think. Cheap tests let the evidence decide.

### 9. What you can't (or shouldn't) A/B test

A/B testing is powerful but not universal. Use something else when:

- **There aren't enough users.** A B2B tool with 40 customers can't produce a reliable result. Use interviews, usability tests and staged rollouts instead ([A1.2](../01-understanding-users-user-sense/02-user-research-methods-and-interviews.md), [A7.5](../07-execution-and-delivery/05-launches-and-release-management.md)).
- **The change is a one-way door.** A rebrand, a new pricing model for all customers or a policy change can't sensibly be shown to half your users.
- **The effect takes months to appear.** A test can't easily measure whether a new loyalty programme changes behaviour over a year. Use long-term holdouts (Going deeper, Section 2).
- **Testing would be unfair or harmful.** Withholding a safety fix or giving some users a worse price without good reason (Going deeper, Section 5).
- **You don't know what to build yet.** Testing two weak ideas against each other only tells you which weak idea is less weak. Discovery comes first ([A2.1](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md)).

```mermaid
flowchart TD
    Q1{"Enough eligible users<br/>to detect the effect<br/>in 1–4 weeks?"} -->|No| R1["Use research,<br/>staged rollout,<br/>before/after with care"]
    Q1 -->|Yes| Q2{"Can you show it to<br/>only some users,<br/>fairly and safely?"}
    Q2 -->|No| R2["Launch with a holdout<br/>or a city-level test"]
    Q2 -->|Yes| Q3{"Does the effect show<br/>within a few weeks?"}
    Q3 -->|No| R3["A/B test + long-term<br/>holdout group"]
    Q3 -->|Yes| R4["Run a standard<br/>A/B test"]
```
<p class="caption">Ask three questions before reaching for an A/B test: enough users, fair to split, and fast enough to show an effect.</p>

## Framework: the trustworthy experiment lifecycle

The most complete practical guide is ***Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing*** by Ron Kohavi, Diane Tang and Ya Xu, published by [Cambridge University Press](https://www.cambridge.org/core/books/trustworthy-online-controlled-experiments/D97B26382EB0EB2DC2019A7A7B518F59) in 2020. The authors led experimentation at Microsoft, Google and LinkedIn. The steps below follow the lifecycle the book describes, in this chapter's own words.

**Step 1: Start from a decision and a hypothesis.** What will you do differently depending on the result? Write the hypothesis in the "If… then… because…" form.

**Step 2: Choose the primary metric, guardrails and quality checks.** One decider. Two to four guardrails. Automatic checks like the sample ratio test.

**Step 3: Choose the unit, the eligible population and the split.** Randomise users unless you have a reason not to. Trigger the analysis on users who could see the change.

**Step 4: Size the test.** Pick the smallest effect worth detecting (the MDE), calculate the sample size, and turn it into a duration in full weeks.

**Step 5: Check the plumbing.** Make sure events fire correctly in both variants ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)). Teams with a new platform often run an A/A test first.

**Step 6: Ramp up gently, then run.** Start at a small share (say 1–5%) for a day to catch crashes, then go to the full split. Don't change the variants mid-test.

**Step 7: Check that the test is valid before reading results.** Is the split what you set (no SRM)? Did the guardrails hold? Any bugs?

**Step 8: Analyse and decide.** Read the primary metric and its confidence interval ([A9.2](02-statistics-in-plain-english.md)). Ship, iterate or stop.

**Step 9: Write it down.** A short experiment report: hypothesis, result, decision and what you learned. Over time this library becomes one of the team's most valuable assets.

**When to use it:** any change to a product with enough traffic where you can't be confident of the effect: ranking, layout, onboarding, notifications, pricing displays, recommendation models.

**When not to:** see Section 9 above. Also don't test changes that are obviously right and low-risk (fixing a typo, a clear bug fix). Testing everything slows teams down, and the test itself costs engineering and analysis time.

## Diagram

![A diagram showing eligible users split at random into control and treatment groups, each measured on a primary metric and guardrails, then compared](../../assets/A9.1/ab-test-anatomy.svg)
<p class="caption">The coin flip happens once per user. Everything after it, including the festival, the weather and the competitor's sale, hits both groups equally, so the difference between them is the effect of your change.</p>

## Worked example

You're the PM for checkout at a grocery delivery app. Support tickets and app reviews keep mentioning "surprise delivery fees". Today, the delivery fee (₹30 under ₹199, free above) appears only on the payment screen. You want to show it in the cart instead, with a nudge: "Add ₹40 more for free delivery."

**Step 1: The decision and hypothesis.**

- **Decision:** ship the fee-in-cart design to everyone, or keep the current flow.
- **Hypothesis:** "If we show the delivery fee and the free-delivery gap in the cart for all cart users, orders per cart user will rise by about 1 point (from 20% to 21%), because fewer people will abandon at payment when the fee surprises them."

**Step 2: Metrics.**

| Role | Metric | Why |
|---|---|---|
| **Primary** | Orders per cart user (share of users who open a cart and place an order within the same day) | Closest to user value and moves within days |
| Secondary | Share of cart users who add an item after seeing the nudge | Explains *how* the change works |
| Guardrail | Average order value (AOV) | The nudge might change basket size, in either direction |
| Guardrail | Cancellation rate | Are people ordering and then regretting it? |
| Guardrail | Cart page load time | The fee calculation adds a server call |
| Quality | Sample ratio check | Is the 50/50 split really 50/50? |

**Step 3: Unit, population, split.** Unit: logged-in user, so a person sees the same cart on every visit. Population: users who open a cart with at least one item. Split: 50/50.

**Step 4: Size it.**

- Baseline: 20% of cart users order.
- Smallest effect worth detecting (MDE): 1 point (20% → 21%). Anything smaller wouldn't justify the engineering work.
- Users needed per group (Evan Miller's rule): 16 × 0.20 × 0.80 ÷ 0.01² ≈ **25,600**. Total ≈ 51,200.
- Eligible cart users per day: about 8,000. So you'd have enough users in about 6–7 days.
- Round up to full weeks: **run for 14 days**. That covers two weekends and the 1st of the month (salary day), so both groups see a normal mix of days.

**Step 5: Plumbing check.** Engineering confirms that the `cart_viewed` and `order_placed` events fire in both versions, with the variant name attached. You ramp to 5% of users for one day: no crashes, cart load time unchanged.

**Step 6: Results after 14 days.**

| | Control (A): fee at payment | Treatment (B): fee in cart |
|---|---|---|
| Cart users | 56,120 | 55,880 |
| Orders placed | 11,224 | 11,791 |
| **Orders per cart user** | **20.0%** | **21.1%** |
| Average order value | ₹412 | ₹415 (difference within noise) |
| Cancellation rate | 2.1% | 2.1% |
| Cart load time (median) | 640 ms | 650 ms |

**Step 7: Is the test valid?** The split was 56,120 vs 55,880 out of 112,000: a difference of 240 users. A sample ratio check (a chi-square test, explained in [A9.2](02-statistics-in-plain-english.md)) gives p ≈ 0.47, so this is normal random wobble, not a broken split. No bugs were reported.

**Step 8: Read the result.**

- The difference is **+1.1 points** (21.1% − 20.0%), a **5.5% relative** rise.
- The experimentation tool reports a 95% confidence interval of roughly **+0.6 to +1.6 points**. In plain words, the true effect is very likely somewhere between those two numbers, and very unlikely to be zero ([A9.2](02-statistics-in-plain-english.md) explains what this means precisely).
- Guardrails held. AOV didn't drop, so users aren't ordering smaller baskets. Load time rose 10 ms, which is acceptable.

**Step 9: What is it worth?**

| | Cautious (low end, +0.6 pts) | Central (+1.1 pts) |
|---|---|---|
| Extra orders per day (× 8,000 cart users) | 48 | 88 |
| Contribution margin per order (from finance) | ₹45 | ₹45 |
| Extra margin per day | ₹2,160 | ₹3,960 |
| **Extra margin per year (× 365)** | **≈ ₹7.9 lakh** | **≈ ₹14.5 lakh** |

The engineering cost was about two developer-weeks, so even the cautious case pays back within months. There's a second benefit the numbers don't show: hiding fees until the last step is close to the "drip pricing" pattern regulators dislike ([A1.4](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md)). Showing them early is fairer *and*, this test shows, good for business.

**Step 10: Decide and write it down.** Ship to 100%. Keep a 5% holdout for four more weeks to check that the effect lasts after the novelty wears off. Write a half-page report: hypothesis, result with interval, guardrails, decision and one learning ("price surprises cause abandonment; look for other surprises in the flow").

## Going deeper: nuances and trade-offs

### 1. Twyman's law, A/A tests and broken splits

Kohavi and colleagues often quote **Twyman's law**: any figure that looks interesting or unusual is probably wrong. If a small button change lifts revenue 30%, suspect a bug before you celebrate.

Two checks catch most broken tests:

- **Sample ratio mismatch (SRM).** If you set 50/50 and get 52/48 on a large sample, something is assigning, logging or dropping users unevenly. Maybe the new version crashes on some phones, so those users never get counted. Microsoft's experimentation team reports that about 6% of its A/B tests have an SRM, and LinkedIn found SRMs in about 10% of tests that only included users meeting a condition. Microsoft flags an SRM when the check's p-value is below 0.0005 ([Microsoft Research, 2020](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/)). If you see an SRM, **don't trust the result**, however good it looks. Fix the cause and rerun.
- **A/A tests.** Split users into two groups that see the *same* thing. About 5% of metrics should look "significant" just by chance (that's what a 5% significance level means). Far more than that means your system or your statistics are broken.

### 2. Novelty, learning and long-term effects

Users react to *change*, not just to the new design.

- **Novelty effect:** a shiny new feature gets clicks because it's new. The lift fades in a few weeks.
- **Primacy (change-aversion) effect:** regular users are slower at first with a new layout, so it looks worse, then recovers once they learn it.

How to check: plot the treatment effect day by day. If it shrinks steadily, it may be novelty. If it grows, users may be learning. Comparing **new users** (who have no old habit) with **existing users** also helps.

For changes whose effects take months (loyalty programmes, notification volume, ad load), teams keep a **long-term holdout**: a small group, often 1–5%, that doesn't get the change for a quarter or more. It costs a little, but it's the only honest way to measure slow effects such as users getting tired of notifications.

### 3. Marketplaces and network effects: when users affect each other

Randomising users assumes one user's version doesn't affect another user's experience. Statisticians call this the *no interference* assumption. In marketplaces it often fails.

- **Food and grocery delivery:** if treatment users get a faster-delivery promise, they may take more delivery partners, so control users wait longer. Treatment looks great partly because it *steals* from control.
- **Ride-hailing:** a driver incentive given to some drivers changes where all drivers go.
- **Social apps:** a new sharing feature for treatment users changes what control users see in their feeds.

Common fixes:

| Approach | How it works | Trade-off |
|---|---|---|
| **Cluster (geo) tests** | Randomise whole cities or zones, not users | Few units, so you need larger effects or longer tests |
| **Switchback tests** | Flip a whole city between A and B every hour or so | Works for short-lived effects like pricing and dispatch rules |
| **Budget-split tests** | Give each group its own separate share of supply (drivers, ad budget) | More engineering work |

If you're a PM in a two-sided marketplace, ask your data scientist early: "Could treatment users take something that control users would otherwise get?"

### 4. Pricing and fee experiments

Price tests are some of the most valuable and most sensitive tests you can run.

- **Fairness and trust:** two neighbours seeing different prices for the same item can feel unfair, and screenshots travel fast. Many companies test *price displays* (how fees are shown) more freely than *prices*, and test real prices by city, time or new customers only.
- **Long-term effects:** a higher fee may cut orders only a little this week, but slowly push users to a rival. Short tests overstate the gain. Long holdouts help.
- **Rules:** consumer protection and competition rules apply to pricing. In India, the 2023 dark-patterns guidelines name drip pricing ([A1.4](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md)). Involve legal before any pricing test.

The Zomato platform-fee case below shows how a company can roll out a fee step by step and learn as it goes. [A10.3](../10-growth-and-go-to-market/03-pricing-and-monetisation.md) covers pricing in depth.

### 5. Ethics and consent

Most A/B tests are harmless: two layouts, two button labels. Users agreed to the product changing when they accepted the terms. But some tests touch people's emotions, money or safety. A useful bar: **would you be comfortable if the users in the worse group found out exactly what you tested?**

Ask these before any sensitive test:

- Could the worse version cause real harm (financial loss, missed medicine, a safety risk)?
- Are you testing on vulnerable groups (minors, people in debt, patients)?
- Would a reasonable user be upset to learn about it?

If the answer to any is yes, get a review from legal, trust and safety, or an ethics group, and consider another method. Kohavi, Tang and Xu's book has a full chapter on ethics in experimentation.

### 6. Low traffic and B2B products

With a few hundred customers, a classic A/B test usually can't detect anything but huge effects. Options:

- **Test bigger changes.** A 30% effect needs about 100 times fewer users than a 3% effect, because the needed sample shrinks with the *square* of the effect.
- **Pick a more sensitive metric.** A metric that moves fast and often (feature usage this week) needs fewer users than one that moves rarely (contract renewals).
- **Use the account as the unit.** In B2B, users in the same company influence each other, so randomise companies.
- **Combine methods.** Staged rollouts, before/after with a comparison group, and lots of customer conversations. Be honest that the evidence is weaker.

### 7. Building a testing habit: platforms and speed

Teams that test well do it *often*, because each test is cheap. The HBR article reported that Microsoft, Amazon, Booking.com, Facebook and Google each ran more than 10,000 online controlled experiments a year ([HBR via NYU Stern](https://web-docs.stern.nyu.edu/executive/The%20Surprising%20Power%20of%20Online%20Experiments.pdf)). That speed comes from an **experimentation platform**: shared tools for assigning users, logging, computing metrics and checking for SRM automatically.

Most companies buy one (Statsig, Optimizely, Eppo, LaunchDarkly, and analytics tools like Amplitude) or build one when they're large. Indian companies have written about building their own. Meesho, for example, describes an in-house A/B service used across teams, from login flows to supplier tools ([Meesho tech blog](https://meesho.io/blog/how-meeshos-dedicated-a-b-infra-enables-us-to-experiment-and-scale-new-feature)). As a PM, you don't build the platform. But you should know what it checks automatically and what it doesn't. Feature flags ([A7.5](../07-execution-and-delivery/05-launches-and-release-management.md)) are usually how variants are switched on and off.

### 8. A/B tests for AI features

AI features add a twist. Before an A/B test, you need **evals**: offline tests that check whether the AI's answers are good enough to show anyone ([B3.1](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md)). Evals tell you *is it good?*; an A/B test tells you *does it change behaviour?* You need both.

Three AI-specific points:

- **Cost is a guardrail.** A new model may lift answer quality but double the cost per conversation. Track cost per successful task ([B3.2](../../part-b/03-quality/02-ai-product-metrics-and-production-monitoring.md)).
- **Outputs vary.** The same prompt can give different answers, which adds noise. Larger samples help.
- **Quick thumbs-up rates mislead.** Users may "like" answers that flatter them. Pair satisfaction with outcome metrics such as task completion and return visits.

## Real-world examples (2023 onwards)

!!! example "Zomato, August 2023: testing a platform fee step by step"
    In early August 2023, Zomato began charging a flat **₹2 "platform fee"** per food order to select users. Swiggy had started a ₹2 fee in April 2023. A Zomato spokesperson told Inc42 the fee was "in an experiment phase right now, and we may or may not scale" ([Inc42](https://inc42.com/buzz/zomato-takes-a-leaf-out-of-swiggys-playbook-pilots-platform-fee-of-inr-2-per-order)). By 24 August 2023, Inc42 reported that Zomato had extended the fee to more users, including Zomato Gold members who were first exempt, and raised it to ₹3 for some users in Tier II cities, while saying it was "still in the experiment stage" ([Inc42](https://inc42.com/?p=411739)).

    **PM lesson:** fees are a classic case for careful testing. Starting small, expanding by segment and changing the amount let a company watch order volumes and complaints before committing everywhere. The public reports don't say whether this was a randomised A/B test or a city-by-city rollout, so read it as "staged testing", not as a textbook experiment. It also shows the trust risk of price tests: users noticed different fees, and the press covered it within days.

!!! example "OpenAI and Statsig, September 2025: experimentation as core infrastructure"
    On 2 September 2025, OpenAI announced it was acquiring **Statsig**, an experimentation platform for A/B testing, feature flags and real-time decisions. Statsig's founder, Vijaye Raji, became OpenAI's CTO of Applications. OpenAI said Statsig "has already played a central role in how we ship and learn quickly" ([OpenAI](https://openai.com/index/vijaye-raji-to-become-cto-of-applications-with-acquisition-of-statsig/)). Bloomberg reported the deal at about $1.1 billion ([Bloomberg](https://www.bloomberg.com/news/articles/2025-09-02/openai-to-buy-product-testing-startup-statsig-for-1-1-billion)).

    **PM lesson:** even for the company building frontier AI models, evaluating ideas on real users is treated as core infrastructure, important enough to buy outright. Evals check model quality; experiments check whether users are better off. Fast-moving AI products need both.

## Common mistakes

!!! warning "Watch out for"
    - **No hypothesis, just "let's see what happens".** You'll learn nothing from a flat result.
    - **Picking the primary metric after seeing the results.** With dozens of metrics, something always looks good by chance.
    - **Stopping the test the day it looks significant.** Peeking inflates false wins. Set the duration in advance.
    - **Running for less than a full week.** Weekday and weekend users differ.
    - **Ignoring a sample ratio mismatch** because the result is exciting.
    - **Counting users who never saw the change,** which buries the effect in noise.
    - **Randomising users in a marketplace** where treatment and control compete for the same drivers, slots or stock.
    - **Treating "flat" as "failed" and hiding it.** Write it up; it stops someone else rebuilding the same idea.

## Common questions

**What's the difference between an A/B test and a staged rollout?**
A staged rollout ([A7.5](../07-execution-and-delivery/05-launches-and-release-management.md)) increases exposure step by step to catch bugs safely. An A/B test compares groups to *measure an effect*. You can do both at once: roll out to 50%, keep 50% as control, and compare.

**How many variants can I test at once?**
As many as you like in theory (A/B/C/D), but each extra variant needs as many users as the first, and more comparisons mean more chance of a false win ([A9.2](02-statistics-in-plain-english.md)). Two or three is typical.

**Can two tests run on the same users at the same time?**
Yes, and big companies do it all the time. Because each test is randomised separately, their effects usually average out. Problems arise only when two tests change the same thing (say, two teams both changing the checkout button). Platforms let you make such tests mutually exclusive.

**What if the result is "significant" but tiny?**
Statistical significance says the effect is probably real; it doesn't say it's worth anything. Turn the effect into money or user value, as in the worked example, and compare it with the cost of building and maintaining the change.

**Should I A/B test a bug fix?**
Usually not. But for risky fixes, such as a rewrite of payment code, a short test or staged rollout with guardrails catches surprises.

**Who decides whether to ship: the PM or the data scientist?**
The PM decides, using the data scientist's analysis. Agree the decision rule *before* the test ("ship if the primary metric rises and no guardrail falls"), so the result decides, not the loudest voice.

## In the interview

!!! question "In the interview"
    **How it's tested:** A/B testing shows up in metrics and execution rounds, often as "How would you test this feature?" or "Your test result looks strange; what do you do?" Interviewers check that you can design a clean test, choose sensible metrics and spot a broken one.

    **Sample question:** *"Swiggy wants to add a 'Repeat last order' button to the home screen. How would you test it?"*

    **Outline of a strong answer:**

    1. **Goal and hypothesis:** "If we show 'Repeat last order' to users with at least two past orders, orders per user in 14 days will rise, because reordering currently takes several taps."
    2. **Variants and unit:** control (no button) vs treatment (button). Randomise by user, so a person always sees the same home screen.
    3. **Eligible users:** only users with past orders; others can't use the button.
    4. **Metrics:** primary: orders per eligible user in 14 days. Secondary: button taps, reorders. Guardrails: AOV (are people reordering smaller baskets?), new-restaurant discovery (are we killing exploration?), cancellations.
    5. **Size and duration:** state the baseline and the MDE, estimate users per group and run at least two full weeks.
    6. **Validity checks:** sample ratio, novelty effect (plot the effect by day), and a marketplace check: will extra reorders overload popular restaurants?
    7. **Decision rule:** ship if orders rise and guardrails hold; if discovery drops, consider showing the button only at certain times.

    Strong candidates mention guardrails and validity checks without being asked.

## Research happening now

!!! info "Research happening now"
    - **Can AI agents predict A/B test results? (Amazon researchers, August 2026).** Stefan Hut and Lorenzo Masoero tested whether AI agents given user profiles could simulate the outcome of 67 past marketing A/B tests. Without calibration, simulated effects were too large and close to random for launch decisions; calibrating with real pre-test data greatly reduced the error. They conclude the simulator isn't yet useful for launch decisions without calibration ([arXiv 2608.02345](https://arxiv.org/pdf/2608.02345)). *Status: preprint, not peer-reviewed.*
    - **An AI assistant for experiment analysis at Meta (November 2026).** A Meta team described an LLM agent that helps employees retrieve, check and diagnose A/B test results, while humans keep the launch decision. Most usage was simple retrieval of results, and in some sessions the agent suggested "p-hacking" moves such as removing unfavourable days, so the team audits sessions and separates exploration from launch decisions ([arXiv 2611.04515](https://arxiv.org/html/2611.04515)). *Status: preprint, industry experience report.*

## Try it yourself (25 minutes)

Pick an app you use often. Choose one small change you'd like to make (a button, a message, a default setting). Write a one-page experiment brief with:

1. The decision the test will inform
2. A hypothesis in the "If… then… because…" form
3. Variants, unit of randomisation and eligible users
4. One primary metric, one secondary metric and two guardrails
5. Baseline, MDE and a rough sample size using 16 × p × (1 − p) ÷ MDE²
6. Duration in full weeks
7. Your decision rule

??? success "Check your answer"
    Use this checklist:

    - [ ] The decision is concrete ("ship to everyone or not"), not "learn more".
    - [ ] The hypothesis has a reason you could prove wrong.
    - [ ] The unit keeps each user's experience consistent.
    - [ ] Eligible users are only those who could notice the change.
    - [ ] The primary metric can move within the test period.
    - [ ] Each guardrail answers "what's the worst way this could win?"
    - [ ] The sample size uses the right baseline. For example, a 10% baseline with a 1-point MDE: 16 × 0.1 × 0.9 ÷ 0.01² = 14,400 users per group.
    - [ ] The duration is at least one full week, and you've said you won't stop early.
    - [ ] The decision rule was written *before* the results.

## How this connects

- [A9.2 Statistics in plain English](02-statistics-in-plain-english.md): p-values, confidence intervals, power and sample size behind every test.
- [A9.3 Experiment pitfalls and culture](03-experiment-pitfalls-and-culture.md): the traps that make results lie, and how teams build a testing habit.
- [A8.1 Metric basics](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md): how to choose primary metrics and counter metrics.
- [A2.3 Assumption testing, prototypes and MVPs](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md): cheaper tests that come before an A/B test.
- [A7.5 Launches and release management](../07-execution-and-delivery/05-launches-and-release-management.md): feature flags and staged rollouts that A/B tests run on.

## Go deeper

- **Book:** [*Trustworthy Online Controlled Experiments*](https://www.cambridge.org/core/books/trustworthy-online-controlled-experiments/D97B26382EB0EB2DC2019A7A7B518F59) by Ron Kohavi, Diane Tang and Ya Xu (Cambridge University Press, 2020). The standard practical guide, written by people who ran experimentation at Microsoft, Google and LinkedIn.
- **Article:** [The Surprising Power of Online Experiments](https://exp-platform.com/hbr-the-surprising-power-of-online-experiments/) by Ron Kohavi and Stefan Thomke (*Harvard Business Review*, 2017). The business case for testing, with the Bing headline story.
- **Article:** [How Not To Run an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) by Evan Miller. A short, classic explanation of why peeking breaks tests, plus a sample-size rule of thumb.
- **Article:** [Diagnosing sample ratio mismatch in A/B testing](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/) (Microsoft Research). Causes of broken splits and how to find them.
- **Podcast:** [The ultimate guide to A/B testing, with Ronny Kohavi](https://www.lennysnewsletter.com/p/the-ultimate-guide-to-ab-testing) (Lenny's Podcast, July 2023). A long conversation with the co-author of the standard book, aimed at PMs.
- **Article:** [Risk-aware product decisions in A/B tests with multiple metrics](https://engineering.atspotify.com/2024/3/risk-aware-product-decisions-in-a-b-tests-with-multiple-metrics) (Spotify Engineering, 2024). How a large company combines success metrics and guardrails into one ship rule.

## Key takeaways

- An A/B test assigns users **at random** to versions, so the difference between groups is caused by your change, not by seasons, marketing or luck.
- Before/after comparisons are fooled by festivals, salary days and other launches; a test cancels them out.
- Every test needs a **hypothesis, variants, unit, eligible users, split, metrics and a fixed duration**, written down first.
- Use **one primary metric** to decide, **2–4 guardrails** to protect, and automatic **quality checks** such as sample ratio.
- **Most ideas don't win.** At Google and Bing, only about 10–20% of experiments were positive. Flat and negative results are useful learning.
- Run for **full weeks**, don't stop early, and distrust results that look too good (**Twyman's law**).
- Know when *not* to A/B test: too few users, one-way doors, slow effects, unfair splits, or marketplaces where groups interfere.

## Updates

*No updates yet.*
