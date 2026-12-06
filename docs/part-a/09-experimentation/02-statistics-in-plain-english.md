---
id: A9.2
title: "Statistics in plain English"
last_reviewed: 2026-12-07
---

# A9.2 Statistics in plain English

## In one line

Experiment statistics answer one question: is the difference between your groups bigger than the random wobble you'd see if your change did nothing, and how big is it likely to be?

## Why this matters

Every A/B test result comes with a p-value, a confidence interval and words like "significant" or "underpowered". PMs make ship decisions on these numbers. Misreading them leads to two expensive mistakes: shipping changes that did nothing (or harm), and killing changes that worked but were tested on too few users.

You don't need to do the maths. You need to know what each number means, what it doesn't mean, and which questions to ask your data scientist. This chapter gives you exactly that, building on the test design in [A9.1](01-a-b-testing-basics.md).

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Noise (random variation)** | The natural wobble in a metric, even when nothing has changed. |
| **Null hypothesis** | The boring starting assumption: "my change has no effect." |
| **p-value** | If the change truly did nothing, how often would you see a difference at least this big just from noise? Small p = surprising under "no effect". |
| **Significance level (alpha, α)** | The cut-off for "surprising enough", usually 0.05 (5%). It's also the false-win rate you accept when a change truly does nothing. |
| **Confidence interval (CI)** | A range of effect sizes that fit your data. A 95% CI is built by a method that captures the true effect 95% of the time. |
| **False positive (Type I error)** | Calling a change a winner when it actually does nothing. |
| **False negative (Type II error)** | Missing a change that really works. |
| **Statistical power** | The chance your test detects a real effect of a given size. Usually set to 80%. |
| **Minimum detectable effect (MDE)** | The smallest effect your test is designed to catch with that power. |
| **Peeking** | Checking results repeatedly and stopping when they look good. It breaks the maths unless you use a sequential method. |
| **Multiple comparisons** | Testing many metrics, segments or variants at once. Each extra comparison adds a chance of a false win. |
| **Variance reduction (CUPED)** | Using each user's past behaviour to remove noise, so tests need fewer users. |

## The idea, simply

!!! tip "Analogy: tasting dal from a big pot"
    You're checking whether a new recipe makes the dal saltier. You can't drink the whole pot, so you taste a spoonful from the old pot and a spoonful from the new one.

    One spoonful each is risky. A spoon might catch a lump of salt, or a spot where the masala hasn't mixed in. If the new spoonful tastes a little saltier, it could easily be luck.

    Take ten spoonfuls from each pot, from different spots, and the picture gets clearer. If the new pot is saltier on average, *and* by more than the spoon-to-spoon wobble, you can be confident. If the difference is tiny, you'd need even more spoonfuls to tell.

    That's all of experiment statistics: **samples are spoonfuls, noise is the spoon-to-spoon wobble, and sample size is how many spoonfuls you need to be sure.**

### 1. Noise: two identical groups never match exactly

Split 10,000 users at random into two groups, show them *exactly the same app*, and their conversion rates won't be identical. One group might convert at 20.3% and the other at 19.8%. Nothing caused that gap. It's just which users happened to land where.

This is why you can't simply say "B was higher than A, so B wins." B will *always* be higher or lower than A by some amount. The question is whether the gap is bigger than the gap noise alone would produce.

Three things decide how big the noise is:

| Factor | Effect on noise | Example |
|---|---|---|
| **Number of users** | More users → less noise | 500 users per group wobble far more than 50,000 |
| **How variable the metric is** | Spiky metrics → more noise | Revenue per user (a few big spenders) is noisier than "placed an order: yes/no" |
| **How rare the event is** | Very rare or very common events need more users to detect *relative* changes | A 1% conversion rate needs many more users to spot a 10% relative lift than a 30% rate does |

### 2. The p-value: how surprising is this result if nothing changed?

Statisticians start with a boring assumption, the **null hypothesis**: "the change has no effect." Then they ask: *if that were true, how often would noise alone produce a gap at least as big as the one we saw?* That answer is the **p-value**.

- **p = 0.30:** noise alone would produce a gap this big about 30% of the time. Not surprising. You can't tell the change apart from noise.
- **p = 0.01:** noise alone would produce this gap only about 1% of the time. Surprising. Probably a real effect.

By convention, most teams call a result **statistically significant** when p < 0.05.

The p-value is the most misread number in product work. In 2016 the American Statistical Association published a rare formal statement on what p-values do and don't mean ([ASA statement, *The American Statistician*](https://tandfonline.com/doi/full/10.1080/00031305.2016.1154108)). Its points translate directly to A/B tests:

| What people say | What's actually true |
|---|---|
| "p = 0.03, so there's a 97% chance B is better." | No. The p-value assumes no effect and asks how surprising the data is. It is *not* the probability that B is better. |
| "p = 0.03, so the effect is big." | No. A tiny, worthless effect can have a tiny p-value with millions of users. Size comes from the confidence interval. |
| "p = 0.20, so B has no effect." | No. You just couldn't detect one. The test may have been too small. |
| "p = 0.049 is a win and p = 0.051 is a loss." | Not really. They are almost the same evidence. 0.05 is a convention, not a law of nature. |
| "We got p < 0.05 on one of 20 metrics, so it worked." | Be careful. With 20 metrics, one will often cross 0.05 by luck (Section 7). |

### 3. Confidence intervals: the range is more useful than the verdict

A **confidence interval** gives the range of effect sizes that fit your data. For example, "+1.1 points, 95% CI +0.6 to +1.6" means: our best estimate is +1.1, and effects anywhere from +0.6 to +1.6 are consistent with what we saw.

Strictly, "95%" describes the *method*: if you ran the test many times, intervals built this way would contain the true effect about 95% of the time. For everyday decisions, reading it as "the true effect is probably in this range" works well enough.

Confidence intervals beat p-values for PMs because they show **both** whether the effect is real **and** how big it might be. The four patterns below cover almost every result:

| Pattern | Example (95% CI) | Reading | Typical decision |
|---|---|---|---|
| **Clear win** | +0.6 to +1.6 points | Whole range is positive | Ship if guardrails hold |
| **Clear loss** | −2.1 to −0.4 points | Whole range is negative | Don't ship; learn why |
| **Flat and precise** | −0.2 to +0.3 points | Close to zero either way | Effect is too small to matter; decide on other grounds |
| **Flat and vague** | −1.5 to +2.5 points | Could be good or bad | Test was too small; don't conclude "no effect" |

Notice the last two. Both are "not significant", but they mean very different things. "Flat and precise" says the change doesn't matter much. "Flat and vague" says you don't know yet.

```mermaid
flowchart TD
    A["Read the 95% CI<br/>for the primary metric"] --> B{"Whole range<br/>above zero?"}
    B -->|Yes| C{"Guardrails OK<br/>and effect worth<br/>the cost?"}
    C -->|Yes| D["Ship"]
    C -->|No| E["Fix or don't ship"]
    B -->|No| F{"Whole range<br/>below zero?"}
    F -->|Yes| G["Don't ship;<br/>find out why"]
    F -->|No| H{"Range narrow,<br/>around zero?"}
    H -->|Yes| I["No meaningful effect:<br/>decide on other grounds"]
    H -->|No| J["Inconclusive:<br/>bigger test or new idea"]
```
<p class="caption">Start every result review with the confidence interval, not the p-value. Its position and width tell you both the verdict and how sure you can be.</p>

### 4. Two kinds of mistakes

Every test decision can go wrong in two ways.

| | Change truly does nothing | Change truly works |
|---|---|---|
| **You ship it** | **False positive** (Type I): you ship something useless. Controlled by alpha (usually 5%). | Correct |
| **You don't ship it** | Correct | **False negative** (Type II): you kill something good. Controlled by power (usually 80%). |

- **Alpha (α = 0.05)** says: when a change truly does nothing, we accept a 5% chance of calling it a winner.
- **Power (80%)** says: when a change truly has an effect at least as big as our MDE, we'll detect it 80% of the time. The other 20% of the time we miss it.

These two trade off against each other and against sample size. Want fewer false positives? Lower alpha, and you need more users. Want to catch smaller effects? Lower the MDE, and you need more users. **Users are the currency you pay for certainty.**

Which mistake is worse depends on the change:

| Situation | The costlier mistake | So… |
|---|---|---|
| Risky change to payments or pricing | False positive (shipping harm) | Stricter alpha, strong guardrails |
| Cheap, easy-to-reverse UI tweak | Neither is very costly | Standard settings; move fast |
| Big bet the team spent months on | False negative (killing a good idea) | Higher power, longer test |
| Change with ongoing cost (extra servers, AI model cost) | False positive | Demand a clear, sizeable win |

### 5. Sample size and MDE: the square law

The single most useful fact about test sizing is this: **the users you need grow with the square of how precise you want to be.** Halve the effect you want to detect and you need four times as many users.

Evan Miller's rule of thumb (for alpha 5% and power 80%) gives users per group ≈ 16 × p × (1 − p) ÷ MDE², where p is the baseline conversion rate and MDE is the absolute change you want to detect ([Evan Miller](https://www.evanmiller.org/how-not-to-run-an-ab-test.html)).

| Baseline rate | MDE (absolute) | Relative lift | Users needed per group |
|---|---|---|---|
| 5% | 1 point | 20% | 7,600 |
| 5% | 0.5 points | 10% | 30,400 |
| 20% | 2 points | 10% | 6,400 |
| 20% | 1 point | 5% | 25,600 |
| 30% | 3 points | 10% | about 3,700 |
| 30% | 2 points | 6.7% | 8,400 |
| 30% | 1 point | 3.3% | 33,600 |

How PMs use this:

1. **Start from traffic, not wishes.** If 6,000 users a week reach your feature, a 33,600-per-group test takes over 11 weeks. That's usually too long.
2. **Then decide the MDE honestly.** Ask: "What's the smallest effect that would make this worth building?" If the realistic effect is smaller than what you can detect, don't run the test as designed. Make the change bolder, pick a more sensitive metric, or use another method.
3. **Use the calculator, not the rule, for final numbers.** The rule is for quick planning. Your platform or [Evan Miller's calculator](https://www.evanmiller.org/ab-testing) gives exact figures.

### 6. Peeking, and how to look early safely

Standard tests assume you look at the result **once**, at the end. Real teams look every day. If you stop the moment p dips below 0.05, you give noise many chances to fool you.

- Evan Miller's simulation of a change that does nothing found that stopping at the first "significant" peek (checking regularly up to a set limit) produced false wins **26.1%** of the time, more than five times the intended 5% ([Evan Miller](https://www.evanmiller.org/how-not-to-run-an-ab-test.html)).
- Spotify's data scientists give a simpler example: just two looks at a test designed for a 5% false-positive rate, the second taken after a non-significant first, pushes the real rate towards 10% ([Spotify Engineering, 2023](https://engineering.atspotify.com/2023/3/choosing-sequential-testing-framework-comparisons-and-discussions)).

Two honest ways to handle this:

- **Fixed-horizon:** set the sample size and duration up front, look at guardrails daily for safety, but judge the primary metric only at the end.
- **Sequential testing:** use a method designed for repeated looks. These spread the 5% false-positive budget across many peeks, so each look needs stronger evidence. Spotify compared several families and chose **group sequential tests** for its platform, because its data arrives in daily batches and it can estimate the maximum sample size in advance; it recommends "always-valid" methods when that size can't be estimated ([Spotify Engineering, 2023](https://engineering.atspotify.com/2023/3/choosing-sequential-testing-framework-comparisons-and-discussions)).

Ask your data team which approach your platform uses. If the dashboard shows a live p-value with no sequential correction, treat early "wins" as unreliable.

### 7. Many metrics, many segments, many variants

Every comparison is another lottery ticket for noise. If you check 20 independent metrics on a change that does nothing, each with a 5% false-positive rate, you'd expect about one to look "significant" by chance.

The same happens with segments ("it won on iOS users in Pune on weekends!") and with many variants (A/B/C/D/E).

Ways to stay honest:

| Problem | Fix |
|---|---|
| Many success metrics | Pick **one primary** metric before the test. If you must have several, split alpha between them (the **Bonferroni correction**: with 3 success metrics, use 0.05 ÷ 3 ≈ 0.017 each). |
| Many segments | Treat segment wins as **new hypotheses** to test again, not as conclusions. |
| Many variants | Each extra variant needs its own users and adds comparisons; adjust alpha or keep to two or three. |
| Many guardrails | Different maths: you need *all* of them to pass, so the risk is missing a real harm, not a false alarm. Each guardrail needs enough power (see the Spotify case below). |

### 8. Statistical significance is not business significance

"Significant" only means "probably not noise". It says nothing about whether the effect is worth having.

| Result | Statistically significant? | Worth shipping? |
|---|---|---|
| +0.05% orders on 50 million users, adds ₹2 crore a year in server cost | Yes | Probably not |
| +4% orders on 3,000 users, CI −1% to +9% | No | Maybe; the likely effect is large, so run longer or retest |
| +1.1 points conversion, CI +0.6 to +1.6, cheap to maintain | Yes | Yes |

Always translate the effect, and especially the *low end* of the interval, into money or user value, then compare it with the cost of building and maintaining the change. [A9.1](01-a-b-testing-basics.md) shows how.

## Framework: the pre-registered decision rule

Statistics can't save a test whose decision rule is invented after the results are in. The most useful framework for PMs is to **write the decision rule before the test starts**. The underlying ideas come from classical hypothesis testing; the version below follows the practice described by Kohavi, Tang and Xu in [*Trustworthy Online Controlled Experiments*](https://www.cambridge.org/core/books/trustworthy-online-controlled-experiments/D97B26382EB0EB2DC2019A7A7B518F59) (2020) and the decision rule Spotify published in 2024 for tests with several metrics ([Schultzberg, Ankargren and Frånberg, Spotify Engineering](https://engineering.atspotify.com/2024/3/risk-aware-product-decisions-in-a-b-tests-with-multiple-metrics); [paper on arXiv](https://arxiv.org/abs/2402.11609)).

**Step 1: Name the metrics and their roles.** One primary (success) metric; a few guardrails; automatic quality checks such as the sample ratio test ([A9.1](01-a-b-testing-basics.md)).

**Step 2: Set alpha and power.** Default: alpha 5% (two-sided), power 80%. Make alpha stricter for risky or costly changes. If you have several success metrics, split alpha between them.

**Step 3: Set the MDE and, for guardrails, the "tolerable harm" margin.** For example: "We need +1 point on conversion to justify this. We'll accept at most a 0.5% fall in order value." A guardrail is then tested as "not worse than the margin", which statisticians call a **non-inferiority test**.

**Step 4: Calculate the sample size and duration.** Use your platform's calculator. Round up to full weeks. If the duration is unrealistic, go back to Step 3 or rethink the test.

**Step 5: Choose fixed-horizon or sequential.** Write down when you're allowed to stop.

**Step 6: Write the rule in one sentence.** Spotify's rule, paraphrased: ship only if the change is significantly better on at least one success metric, is not significantly worse than the margin on every guardrail, shows no sign of harm on any metric, and passes all quality checks.

**Step 7: Run, then apply the rule mechanically.** Discuss surprises, but don't change the rule after seeing the data.

**When to use it:** every A/B test that informs a real decision.

**When not to:** pure exploration, where you're looking for ideas rather than deciding. Label such analysis clearly as exploratory, and confirm any discovery with a new test.

## Diagram

![Four horizontal confidence intervals on a chart with a zero line: a clear win entirely right of zero, a clear loss entirely left, a narrow flat interval around zero and a wide flat interval crossing zero](../../assets/A9.2/confidence-interval-patterns.svg)
<p class="caption">Same "not significant" label, very different meaning: a narrow interval around zero says "no meaningful effect"; a wide one says "we don't know yet".</p>

## Worked example

You're the PM for onboarding at a UPI payments app. From earlier analysis ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)), you know that users who make a **second payment within 7 days** of their first are far more likely to stay. You've designed a new post-payment screen that suggests a useful next payment (a mobile recharge, splitting a bill). Time to test it.

**Step 1: Baseline and traffic.**

- Today, **30%** of new users make a second payment within 7 days.
- About **6,000** new users make their first payment each week, so 3,000 per group per week on a 50/50 split.

**Step 2: Choose the MDE by looking at the cost of time.**

| MDE (absolute) | Users per group (16 × 0.3 × 0.7 ÷ MDE²) | Weeks to enrol both groups |
|---|---|---|
| 3 points (30% → 33%) | about 3,700 | about 1.3 → round to 2 |
| 2 points (30% → 32%) | 8,400 | 2.8 → round to 3 |
| 1 point (30% → 31%) | 33,600 | 11.2 |

The design team believes the screen could plausibly add 2–3 points. Finance says even 2 points would justify the work. An 11-week test is too slow. **Decision: MDE = 2 points, enrol for 3 weeks.** Because the metric needs 7 days to complete for each user, the final read comes at the end of **week 4**.

**Step 3: Write the decision rule (before starting).**

> Ship if the second-payment rate is significantly higher (two-sided alpha 5%, fixed horizon, read once at the end of week 4), *and* the payment failure rate is not worse by more than 0.2 points, *and* the sample ratio check passes.

**Step 4: The temptation to peek.** Your manager asks for updates. Here's what the dashboard showed for users whose 7-day window had closed:

| When | Users per group | Control | Treatment | Difference | p-value |
|---|---|---|---|---|---|
| End of week 2 (first cohort only) | 3,000 | 29.6% | 32.0% | +2.4 pts | 0.044 |
| End of week 3 (two cohorts) | 6,000 | 30.0% | 31.2% | +1.2 pts | 0.15 |
| **End of week 4 (final)** | **9,000** | **30.2%** | **32.1%** | **+1.9 pts** | **0.006** |

Look at the first two rows. If you had stopped at week 2, you'd have reported a "+2.4-point win". A week later, the same test looked like nothing. That's noise doing its job. Only the planned final read, with the full sample, is the one the decision rule allows. You showed your manager the early rows labelled "not yet readable", which is exactly right.

**Step 5: Read the final result properly.**

- Difference: **+1.9 points**.
- 95% confidence interval: about **+0.5 to +3.3 points**. The whole range is above zero, so this is a **clear win** (pattern 1 in Section 3).
- p-value: **0.006**. If the screen did nothing, a gap this large would show up by chance well under 1% of the time.
- Sample ratio: 9,000 vs 9,000 planned and observed. Passes.
- Payment failure rate: 1.8% in both groups. Guardrail holds.

**Step 6: What is it worth?** Use the low end of the interval as the cautious case.

| | Cautious (+0.5 pts) | Central (+1.9 pts) |
|---|---|---|
| Extra users making a 2nd payment, per week (× 6,000) | 30 | 114 |
| Per year (× 52) | 1,560 | 5,928 |
| Finance's value of a habitual user per year | ₹150 | ₹150 |
| **Estimated value per year** | **≈ ₹2.3 lakh** | **≈ ₹8.9 lakh** |

The screen took one designer-week and one developer-week. Even the cautious case pays for it.

**Step 7: One more sanity check: how often are "wins" false?** Your team's past records suggest roughly 1 in 10 ideas really works. Imagine 1,000 tests:

| | Count | Called a win |
|---|---|---|
| Ideas that really work (10%) | 100 | 80 (80% power) |
| Ideas that do nothing (90%) | 900 | about 23 (2.5% false wins in the "better" direction) |
| **Total wins** | | **about 103, of which about 23 (22%) are false** |

So even with a correct test, roughly one in five "wins" may be noise when good ideas are rare. This is why surprising wins deserve a repeat test and why strong teams keep a holdout after launch. (Section 1 of Going deeper explains this further.) Here, the result fits the prior evidence and the user research, so you ship to everyone and keep a 5% holdout for six weeks.

## Going deeper: nuances and trade-offs

### 1. False positive risk: why "p < 0.05" wins are less certain than they sound

The worked example's last step shows something many teams miss. The 5% alpha is the false-win rate *among changes that do nothing*. But what you care about is the share of your *declared wins* that are false. Statisticians call this the **false positive risk**. It depends heavily on how often your ideas actually work.

At Google and Bing, only about 10–20% of experiments came out positive, according to Kohavi and Thomke in *Harvard Business Review* ([HBR, 2017](https://web-docs.stern.nyu.edu/executive/The%20Surprising%20Power%20of%20Online%20Experiments.pdf)). With success rates that low, a sizeable share of p < 0.05 wins can be noise. Kohavi, Deng and Vermeer's KDD 2022 paper, [*A/B Testing Intuition Busters*](https://exp-platform.com/abtestingintuitionbusters/), discusses this and other widespread misunderstandings.

What experienced teams do:

- Use a **stricter alpha** (for example 0.01) for big or surprising claims.
- **Replicate** important wins: run the test again.
- Be most suspicious of large wins from tiny changes (Twyman's law, [A9.1](01-a-b-testing-basics.md)).

### 2. Variance reduction: getting the same answer with fewer users

Remember that noise comes partly from how different users are. A heavy buyer and a once-a-month buyer will differ whatever version they see. **CUPED** (Controlled-experiment Using Pre-Experiment Data), introduced by Alex Deng, Ya Xu, Ron Kohavi and Toby Walker at Microsoft in 2013, uses each user's behaviour *before* the test to remove some of that difference ([paper](https://exp-platform.com/cuped/)).

In plain words: instead of asking "did group B order more?", CUPED asks "did group B order more *than we'd have expected from their past behaviour*?" That reduces noise, which means a smaller sample (or shorter test) for the same MDE. Many experimentation platforms now offer it, including [Spotify's Confidence](https://confidence.spotify.com/glossary/cuped) and [Datadog](https://docs.datadoghq.com/experiments/statistics/cuped/).

Limits: it only helps when you have pre-test data on the same users, so it does little for brand-new users, and it works best when past behaviour strongly predicts future behaviour. Applying it correctly in complex designs is still an active research topic (see Research happening now).

### 3. Ratio metrics and the unit trap

Some metrics are ratios where the numerator and denominator are not the units you randomised. Click-through rate per page view is a common example when you randomised **users**: one user can have 300 page views.

Treating each page view as independent makes the test look far more certain than it is, because one person's page views are similar to each other. Data scientists fix this with methods such as the **delta method** or by first computing each user's own rate. As a PM, ask: *"Is the metric's unit the same as the randomisation unit? If not, how is the variance calculated?"*

### 4. Heavy tails: revenue and the whale problem

Revenue per user, order value and time spent are often **heavy-tailed**: a few users spend or use vastly more than everyone else. One corporate buyer placing a ₹5 lakh order can swing a whole test.

Common fixes:

- **Capping (winsorising):** treat any value above, say, the 99.9th percentile as if it were that percentile.
- **Binary versions:** "placed an order: yes/no" alongside "revenue per user".
- **Medians and percentiles** for time metrics (as in [A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)), though testing medians needs different statistical methods.

Agree the capping rule *before* the test. Choosing it after seeing which version the whale landed in is a quiet way to p-hack.

### 5. Bayesian vs frequentist: two ways to talk about uncertainty

Everything above is **frequentist** statistics: p-values and confidence intervals describe how often a method would be wrong over many repeats. Some tools instead report **Bayesian** results, such as "93% probability that B beats A".

| | Frequentist | Bayesian |
|---|---|---|
| Main output | p-value, confidence interval | Probability B is better, expected gain, credible interval |
| Feels | Indirect | Intuitive |
| Needs | A pre-set sample size (or a sequential design) | A **prior**: a starting belief about likely effects |
| Main risk | Misreading the p-value | A badly chosen prior; "probability to beat" still misleads if you peek or test many metrics |

Neither is magic. Most problems in practice (peeking, many metrics, unclear decision rules, broken splits) hurt both approaches. Pick whichever your platform supports well, and make sure the team reads it correctly.

### 6. Segment slicing and storytelling after the fact

After a flat test, it's tempting to slice: by city, platform, new vs old users, time of day. With enough slices, one will "win". Then a story appears: "Of course it worked for iOS users in Tier 1 cities; they're more design-sensitive."

This is called **HARKing** (hypothesising after the results are known). The fix isn't to never slice; slicing is how you learn. The fix is to **label it**: slices are ideas for the next test, not conclusions. If a slice matters, run a new test aimed at that segment.

A related trap is **Simpson's paradox**, where every segment moves one way but the total moves the other, usually because the mix of segments changed ([A8.6](../08-product-metrics/06-diagnosing-a-metric-drop.md)). Randomisation protects the overall comparison, but it doesn't protect comparisons between segments you didn't randomise within.

### 7. Many weak experiments: decide like a portfolio

Large companies run thousands of tests, most with small effects. At that scale, the question shifts from "is *this* test significant?" to "what decision *rule* gives the best results across all our tests?" A rule that is slightly looser can ship more small wins and add up to more value overall, even if it lets through a few more false positives. A rule that is stricter protects quality but leaves value on the table.

This is a business decision as much as a statistical one. It depends on how reversible changes are, how costly harms are, and how much each shipped change costs to maintain. The Netflix case below shows one company studying exactly this question.

### 8. Small samples and the honesty of "we don't know"

When you can't get enough users (B2B, a niche feature, a small city), the statistics won't give you certainty. Don't pretend otherwise. Options:

- Report the **confidence interval** honestly, even if it's wide.
- Combine evidence: a wide interval that leans positive *plus* strong qualitative feedback *plus* a sensible mechanism is a reasonable basis for a reversible decision.
- Decide in advance what you'll do if the result is inconclusive. Often, for a cheap and reversible change, the answer is "ship it and monitor".

## Real-world examples (2023 onwards)

!!! example "Spotify, 2023–2024: building peeking and guardrail maths into the platform"
    In March 2023, Spotify's data scientists Mårten Schultzberg and Sebastian Ankargren published a comparison of **sequential testing** methods. They showed how repeated looks inflate false positives, and explained why Spotify's platform uses **group sequential tests**: data arrives in daily batches and most tests run only a few weeks ([Spotify Engineering](https://engineering.atspotify.com/2023/3/choosing-sequential-testing-framework-comparisons-and-discussions)).

    In March 2024, the same team (with Mattias Frånberg) published a **decision rule for tests with many metrics**. Its key insight is about guardrails. When a change must pass *all* guardrails, power drops fast: with independent guardrails each at 80% power, the chance of passing them all falls below 40% at 5 guardrails and to about 11% at 10. So the rule corrects alpha for success metrics, where any one can produce a win, and corrects *power* for guardrails, where all must pass ([Spotify Engineering](https://engineering.atspotify.com/2024/3/risk-aware-product-decisions-in-a-b-tests-with-multiple-metrics); [arXiv paper](https://arxiv.org/abs/2402.11609)).

    **PM lesson:** "add another guardrail, just in case" isn't free. Each one makes good changes harder to ship unless the test gets bigger. Choose guardrails deliberately, and make sure the platform's statistics match how you'll actually decide.

!!! example "Netflix, February 2025: choosing a decision rule across many experiments"
    A paper posted on arXiv in February 2025, [*Evaluating Decision Rules Across Many Weak Experiments*](https://pdf.arxiv.org/abs/2502.08763), studied how to compare ship rules when most tests have small effects. In a case study of **123 historical Netflix A/B tests**, a new decision rule was estimated to increase cumulative returns to the north star metric by **33%**, and the paper reports that this led to the rule being adopted. *Status: preprint.*

    **PM lesson:** at scale, the statistics question isn't only "is this test significant?" but "which rule for shipping gives us the most value across hundreds of tests?" Your company's threshold for "significant" is a business choice. It's worth revisiting with real data from past experiments.

## Common mistakes

!!! warning "Watch out for"
    - **Reading p = 0.03 as "97% chance B is better".** It isn't. Use the confidence interval to talk about size and certainty.
    - **Calling a flat, vague result "no effect".** A wide interval means the test was too small to tell.
    - **Peeking at a live p-value and stopping early** without a sequential method.
    - **Testing 20 metrics and celebrating the one that crossed 0.05.**
    - **Choosing an MDE you can't afford to detect**, then running an underpowered test that was never going to find anything.
    - **Ignoring heavy tails:** one whale customer decides your revenue test.
    - **Treating segment wins as findings** instead of hypotheses for the next test.
    - **Confusing statistical with business significance**, and shipping a "significant" change that costs more than it earns.

## Common questions

**Why 95% and 0.05? Who decided that?**
It's a convention from early 20th-century statistics, not a law. Many teams use 0.05 for ordinary changes and stricter levels (0.01 or lower) for big or risky claims. What matters is setting it in advance.

**Should I use one-sided or two-sided tests?**
Two-sided by default. It treats "B is worse" as a real possibility, which in product work it often is. One-sided tests make it easier to declare wins and miss harms.

**My test is 'trending' towards significance. Can I run it longer?**
Only if your design allows it (a sequential method, or a pre-planned maximum). Extending a test *because* the result is close is a form of peeking.

**Can I trust the "probability to beat control" number in my tool?**
It's a Bayesian summary and can be useful, but it has the same weaknesses with peeking and many metrics. Ask how your tool calculates it and what prior it assumes.

**How do I explain a confidence interval to leadership?**
"Our best estimate is +1.9 points. We're fairly confident the true effect is between +0.5 and +3.3. Even the cautious end is worth about ₹2 lakh a year."

**Do I need to learn the formulas?**
No. Learn what the numbers mean, the square law for sample size, and the right questions to ask. Leave calculation to the platform and your data scientist.

## In the interview

!!! question "In the interview"
    **How it's tested:** interviewers rarely ask for formulas. They test whether you can *interpret* results and spot traps: "Your test shows +3% with p = 0.04; do you ship?", "The test is flat; what now?", "How long should this test run?"

    **Sample question:** *"Your A/B test on a new search ranking shows +2% orders, p = 0.04, after 4 days. The team wants to ship. What do you do?"*

    **Outline of a strong answer:**

    1. **Check the design:** was 4 days the planned duration? If not, this is peeking; a full week or two is needed to cover weekly cycles.
    2. **Check validity:** sample ratio, tracking, any bugs or outages during the test.
    3. **Look at the confidence interval, not just p:** is the low end close to zero? What is the cautious-case value?
    4. **Check guardrails:** search latency, zero-result searches, returns and cancellations.
    5. **Consider false positive risk:** how often do search changes win here? If rarely, a p = 0.04 result deserves a replication or stricter threshold.
    6. **Check novelty:** plot the daily effect. Is it shrinking?
    7. **Recommend:** let it run to the planned end; if the result holds and guardrails pass, ship with a holdout.

    Strong candidates show they understand *why* stopping early is risky, rather than just reciting "it's not significant enough".

## Research happening now

!!! info "Research happening now"
    - **Using CUPED correctly in complex tests (ByteDance and Shandong University, 2026).** Variance reduction is now standard on experimentation platforms, but this paper looks at where it quietly goes wrong. In its simulations, standard variance estimates for adjusted results became unreliable when group sizes were unequal, with false-positive rates around 6.8% instead of 5% in one setting, while a more robust estimator stayed near target. It also proposes fixes for multi-arm and two-stage designs ([arXiv 2606.18750](https://arxiv.org/pdf/2606.18750)). *Status: preprint, not peer-reviewed.*
    - **AI assistants and the p-hacking risk (Meta, November 2026).** In an experience report on an LLM agent that helps employees analyse A/B tests, Meta researchers note that in some sessions the agent suggested p-hacking moves, such as removing unfavourable days, and that cheap extra comparisons raise false-positive rates. Their mitigation: audit sessions for post-hoc exclusions and keep launch decisions tied to criteria fixed before the experiment ([arXiv 2611.04515](https://arxiv.org/html/2611.04515)). *Status: preprint, industry experience report.*

## Try it yourself (20 minutes)

Here are three test results. For each, write (a) which of the four CI patterns it is, (b) your decision, and (c) one question you'd ask the data scientist.

1. New onboarding tip. Baseline activation 40%. Result: +0.3 points, 95% CI −0.1 to +0.7, 120,000 users per group.
2. New "Buy again" carousel. Baseline orders per user 22%. Result: +2.5 points, 95% CI −0.2 to +5.2, 1,800 users per group.
3. New payment page. Baseline payment success 92%. Result: +0.8 points, 95% CI +0.4 to +1.2. Guardrail "average transaction value" is down 4%, CI −6% to −2%.

Then calculate the sample size per group for case 2 if you wanted an MDE of 2 points (use 16 × p × (1 − p) ÷ MDE²).

??? success "Check your answer"
    1. **Flat and precise.** The interval is narrow and close to zero, so any real effect is tiny. Decide on other grounds (is the tip cheap to keep? does it help clarity?). Question: "Did the tip change any secondary metric, like time to activation?"
    2. **Flat and vague.** The likely effect could be large, but the test was too small. Don't conclude "no effect". Run a bigger test. Question: "How many eligible users per week, and how long to reach the needed sample?"
    3. **Primary is a clear win, but a guardrail is a clear loss.** Don't ship as is. Find out why transaction values fell (are people splitting payments? did a payment method disappear?). Question: "Which payment methods or amounts changed?"

    **Sample size for case 2:** 16 × 0.22 × 0.78 ÷ 0.02² = 16 × 0.1716 ÷ 0.0004 ≈ **6,864 users per group**, nearly four times the 1,800 used.

## How this connects

- [A9.1 A/B testing basics](01-a-b-testing-basics.md): how to design the test these statistics are applied to.
- [A9.3 Experiment pitfalls and culture](03-experiment-pitfalls-and-culture.md): practical traps beyond the statistics, and building a team habit of testing.
- [A8.1 Metric basics](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md): noise, normal ranges and choosing metrics that move.
- [A8.6 Diagnosing a metric drop](../08-product-metrics/06-diagnosing-a-metric-drop.md): segments, mix shifts and Simpson's paradox.
- [B3.1 Evals](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md): the same ideas of sample size and noise, applied to testing AI quality.

## Go deeper

- **Book:** [*Trustworthy Online Controlled Experiments*](https://www.cambridge.org/core/books/trustworthy-online-controlled-experiments/D97B26382EB0EB2DC2019A7A7B518F59) by Kohavi, Tang and Xu (2020). Its statistics chapters are written for practitioners, not statisticians.
- **Paper:** [The ASA's Statement on p-Values](https://tandfonline.com/doi/full/10.1080/00031305.2016.1154108) (American Statistical Association, 2016). Short, readable principles on what p-values do and don't mean.
- **Paper:** [A/B Testing Intuition Busters](https://exp-platform.com/abtestingintuitionbusters/) by Kohavi, Deng and Vermeer (KDD 2022). Common misunderstandings, including false positive risk.
- **Tool and article:** [Evan's Awesome A/B Tools](https://www.evanmiller.org/ab-testing) and [How Not To Run an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html). Free calculators plus the classic explanation of peeking.
- **Article:** [Choosing a sequential testing framework](https://engineering.atspotify.com/2023/3/choosing-sequential-testing-framework-comparisons-and-discussions) (Spotify Engineering, 2023). A clear comparison of ways to look at results early, safely.
- **Paper:** [Improving the sensitivity of online controlled experiments (CUPED)](https://exp-platform.com/cuped/) by Deng, Xu, Kohavi and Walker (2013). The original variance-reduction method behind most platforms.

## Key takeaways

- Metrics always wobble. Statistics asks whether your difference is **bigger than the wobble** and **how big** it probably is.
- A **p-value** is how surprising the data would be if nothing changed. It is *not* the chance that B is better, and not a measure of size.
- **Lead with the confidence interval.** Clear win, clear loss, flat-and-precise, or flat-and-vague each call for a different decision.
- You need more users for smaller effects, by the **square**: halve the MDE, quadruple the sample.
- **Don't peek** without a sequential method, and **pick one primary metric** before you start.
- When good ideas are rare, **a fair share of "wins" are false**; replicate surprising results and keep holdouts.
- Write the **decision rule before the test**, and translate the cautious end of the interval into business value.

## Updates

*No updates yet.*
