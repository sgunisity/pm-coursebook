---
id: A7.5
title: "Launches and release management"
last_reviewed: 2026-12-06
---

# A7.5 Launches and release management

## In one line

Separate shipping code from turning features on, grow exposure in small stages with checks agreed in advance, and always know how you'll switch it off.

## Why this matters

Launch day is when months of discovery and delivery meet real users, real traffic and real money. It's also when the most visible failures happen: apps that crash in front of millions, payments that go through twice, features pulled within days.

As a PM, you usually own the launch decision: *when* it goes out, *to whom*, *how fast* and *what counts as success or failure*. Engineers own much of the machinery, but the trade-offs between speed, risk and business timing are yours to make with them. This chapter gives you the vocabulary and the plan to make launches boring in the best way.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Deploy** | Putting new code onto servers or into an app build. Users may not see anything yet. |
| **Release** | Making a change available to users (some or all of them). |
| **Launch** | The business moment around a release: announcements, marketing, sales and support readiness. |
| **Feature flag (feature toggle)** | A switch in the code that turns a feature on or off for chosen users without a new deploy. |
| **Staged rollout (phased release)** | Releasing to a small percentage of users first, then growing step by step. |
| **Canary release** | Sending a small slice of real traffic to the new version first, like the canary miners once used to detect gas. |
| **Dark launch** | Running new code in production without showing it to users, to test load and correctness. |
| **Rollback / roll forward** | Rollback: go back to the old version. Roll forward: fix the problem with a new change instead. |
| **Blast radius** | How many users (or how much money) a problem can affect before you catch it. |
| **Go/no-go** | A short, explicit decision meeting or checklist before a release proceeds. |
| **Launch tier** | A label (Tier 1, 2, 3) for how big a launch is, which decides how much launch effort it gets. |
| **Hypercare** | A period right after launch when the team watches metrics and support closely and fixes issues fast. |

## The idea, simply

!!! tip "Analogy: opening a new restaurant branch"
    A smart restaurant owner doesn't open a new branch with a full house on day one. First the kitchen is built and tested (that's **deploy**). Then comes a **soft opening**: friends and family only, a small menu, cooks watching every plate. Next, open to walk-ins on weekdays. Only when the kitchen copes do they run the big newspaper ad and the Saturday-night rush (that's **launch**).

    And they always know where the main gas valve is. If something catches fire, they don't argue about it; they turn it off. That's your **kill switch**.

Software launches work the same way. Let's build up the pieces.

### 1. Deploy, release and launch are three different moments

New teams treat "shipping" as one event. Experienced teams split it into three:

| Moment | What happens | Who mainly owns it | Can happen… |
|---|---|---|---|
| **Deploy** | Code goes to production, hidden behind a flag | Engineering | Many times a day |
| **Release** | Feature switched on for some or all users | PM and engineering together | Gradually, over days |
| **Launch** | Announcement, marketing, sales and support push | PM with marketing, sales, support | Once, when it's stable |

Feature flags are what make this split possible. Pete Hodgson's widely used guide on [Martin Fowler's site](https://martinfowler.com/articles/feature-toggles.html) describes how flags let teams merge and deploy unfinished work safely, then release it separately.

**Why this matters to you:**

- **Engineering can deploy small changes often,** which is safer than one huge deploy.
- **You choose release timing** for business reasons: avoid a festive sale weekend, wait for a partner bank, line up with a marketing campaign.
- **The launch announcement waits until the feature is proven** on real users. You never announce something that falls over an hour later.

### 2. Not every launch deserves the same effort: launch tiers

A bug-fix release and a new product line need very different amounts of planning. **Launch tiers** match the effort to the impact. Pragmatic Institute's [article on launch tiers](https://www.pragmaticinstitute.com/resources/articles/product/prioritize-product-launch-resources-with-launch-tiers/) (by Jim Semick) describes three:

| Tier | What it is | Example | Typical launch work |
|---|---|---|---|
| **Tier 1** | Big, strategic, rare: new product, new market, major pricing change | A fintech app launching credit cards | Full plan, exec sign-off, PR and marketing, sales and support training, staged rollout, war room |
| **Tier 2** | Meaningful improvement to an existing product | New "split bill" feature in a payments app | In-app announcement, help article, support briefing, staged rollout |
| **Tier 3** | Small or maintenance change | Faster search, bug fixes, copy changes | Release note; normal staged rollout; no special push |

A key point from that article: **development effort doesn't decide the tier; business and market impact do.** A one-line pricing change can be Tier 1. A six-month backend migration might be Tier 3 for customers (if done well, they shouldn't notice).

Agreeing the tier early saves arguments later. Marketing knows whether to book a campaign. Support knows whether to staff up. Leadership knows whether to expect a go/no-go meeting.

### 3. The menu of release strategies

There are several ways to put a change in front of users. Most launches combine two or three.

| Strategy | How it works | Best for | Watch out for |
|---|---|---|---|
| **Big bang** | Everyone gets it at once | Tiny changes; legal deadlines that require it | Biggest blast radius; nowhere to hide |
| **Internal first (dogfooding)** | Employees use it before customers | Catching obvious bugs, getting fast feedback | Employees aren't typical users (better phones, better networks) |
| **Beta / early access** | Opt-in users who want to try new things | Gathering feedback on rough features | Enthusiasts are more forgiving than normal users |
| **Staged (percentage) rollout** | 1% → 5% → 25% → 50% → 100% | Most consumer features | Must check health at each step, not just wait |
| **Canary release** | A small share of servers or traffic gets the new version first | Backend and infrastructure changes | Needs good automatic monitoring |
| **Dark launch** | New code runs silently alongside the old, results compared, nothing shown | Risky backend rewrites, load testing | Extra cost; watch for side effects like sent messages |
| **Segment-first** | One city, one user type, one platform first | Ops-heavy features (delivery, payments) | That segment may not represent others |
| **A/B test** | Random split; compare against a control group | Measuring impact, not just safety ([A9.1](../09-experimentation/01-a-b-testing-basics.md)) | Needs enough users and a clear metric |

Notice the difference between a **staged rollout** and an **A/B test**. A staged rollout asks "is it safe?" and grows towards 100%. An A/B test asks "is it better?" and holds a fixed split until you have an answer. You can do both: run an A/B test at 50/50 during the rollout, then go to 100% if the result is good.

In India, **segment-first by city** is especially common for operations-heavy products. A grocery or mobility company might launch a new delivery promise in one city's few zones first, because the hard part is the riders, stores and suppliers, not the app screen.

### 4. Feature flags: the PM's most useful release tool

A feature flag is an *if* statement controlled from a dashboard: "if this user is in the rollout group, show the new checkout; otherwise show the old one." Hodgson's guide describes four kinds, and it helps to know which one you're asking for:

| Flag type | What it's for | How long it lives | Example |
|---|---|---|---|
| **Release flag** | Hide unfinished or not-yet-launched work | Days to weeks; delete after launch | New onboarding flow |
| **Experiment flag** | Split users for an A/B test | Length of the experiment | Two pricing page designs |
| **Ops flag (kill switch)** | Turn off a feature fast if it misbehaves or overloads systems | Can be long-lived | Turn off recommendations during a traffic spike |
| **Permission flag** | Give certain users access | Long-lived | Premium features, beta programme, one enterprise client |

**What flags give you:**

- **A fast way back.** Turning a flag off takes seconds. Rebuilding and redeploying takes much longer, and for mobile apps it can take days.
- **Precise targeting.** Employees only; 1% of Android users in Pune; customers on the new plan.
- **Calm launches.** The release can happen on a Tuesday morning when everyone is at work, not at midnight.

**What flags cost:** every flag is a little bit of [technical debt](04-working-with-engineers-estimates-and-tech-debt.md). Old flags nobody removes make code harder to understand and test. Good teams give every release flag an owner and an expiry date, and make "remove the flag" part of the launch's definition of done.

### 5. Mobile apps play by different rules

On the web, a server change reaches everyone instantly and can be undone instantly. Mobile apps are different: once a user installs a version, you can't take it back.

App stores offer staged rollouts to help:

- **Apple's App Store** offers a [phased release](https://www.developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases) for automatic updates over seven days: 1%, 2%, 5%, 10%, 20%, 50%, then 100%. You can pause it for up to 30 days in total. Anyone can still update manually during that time.
- **Google Play** lets you [release updates as a staged rollout](https://support.google.com/googleplay/android-developer/answer/6346149) to a percentage of users and halt it if problems appear.

What experienced mobile teams do:

- **Ship the code dark, turn it on with a server-side flag.** The app update carries the feature switched off; you release it later, gradually, and can turn it off without a new app version.
- **Keep a forced-update path** for serious bugs: a way to tell old versions "please update to continue".
- **Release on a regular train** (for example, weekly or fortnightly). Features that miss the train wait for the next one. This makes releases routine instead of dramatic.
- **Watch crash rates by app version** during each stage.

### 6. Launch readiness: the checklist and the go/no-go

Google's [*Site Reliability Engineering*](https://sre.google/sre-book/reliable-product-launches/) book has a chapter on how Google launches reliably at scale, sometimes **up to 70 launches a week**. It describes a role called the Launch Coordination Engineer, who checks launches against a [launch checklist](https://sre.google/sre-book/launch-checklist/) covering areas such as:

- architecture and dependencies
- capacity planning and load testing
- failure modes (what happens when a dependency is down?)
- client behaviour (will millions of phones retry at the same moment?)
- rollout planning

You don't need Google's scale to use the idea. A PM's version of readiness covers both technology and people:

| Area | Question to answer before launch |
|---|---|
| **Quality** | Have the acceptance criteria and edge cases passed ([A7.2](02-user-stories-and-acceptance-criteria.md))? |
| **Scale** | Has it been load-tested for the expected peak (and a bit more)? |
| **Monitoring** | Are dashboards and alerts in place for success metrics and guardrails? |
| **Way back** | Is there a kill switch? Has someone actually tested turning it off? |
| **Support** | Do support agents have a briefing, help articles and an escalation path? |
| **Sales / partners** | Do they know what's launching, when, and what not to promise? |
| **Legal / compliance** | Are disclosures, consent screens and regulatory approvals done? |
| **Comms** | Are release notes, in-app messages and announcements ready (and scheduled *after* the feature is stable)? |
| **People** | Who's on call during launch? Who decides to roll back? |

The **go/no-go** is where you walk through this list, quickly, with the owners present. Its purpose isn't ceremony. It's to make one explicit decision with named owners instead of drifting into launch because the date arrived.

### 7. Decide success, guardrails and kill criteria *before* you launch

The worst time to decide what "bad" looks like is in the middle of an incident, when everyone is stressed and hoping it will recover. Write it down in the launch plan, next to the success metrics from your PRD ([A7.1](01-prds-and-specs.md)).

| Type | What it answers | Example for a new checkout |
|---|---|---|
| **Success metric** | Is it working for users and the business? | Checkout completion rate up from 62% to 65% |
| **Guardrail metrics** | Are we breaking something? | Payment failure rate, refunds, page load time, support contacts |
| **Rollback triggers** | When do we stop without debate? | Payment failure rate above 2% for 15 minutes; any double charge |
| **Pause triggers** | When do we hold and investigate? | Completion down more than 1 point at any stage |

Agreeing triggers in advance takes the ego out of rollback. Turning a feature off isn't a failure. It's the plan working.

### 8. After launch: hypercare, review and clean-up

Launch day isn't the finish line.

- **Hypercare (first days or weeks):** daily check of metrics, support tickets and app reviews; a short channel where support can flag issues straight to the team.
- **Announce when stable.** For Tier 1 and 2, time the big announcement after the rollout reaches 100% without problems.
- **Post-launch review:** a blameless look at what went well and what didn't, a few weeks in. Did it hit the success metric? What would you do differently next time?
- **Clean up:** remove release flags, delete old code paths, update help docs and the PRD's decision log.
- **Report the outcome,** not just "shipped". Leaders should hear "checkout completion rose 2.4 points" ([A2.4](../02-problem-discovery/04-outcomes-over-outputs-escaping-the-build-trap.md)).

## Framework: The staged launch plan

This framework combines Google's launch practices from the [SRE book](https://sre.google/sre-book/reliable-product-launches/) (2016), Pete Hodgson's [feature toggle categories](https://martinfowler.com/articles/feature-toggles.html) and Pragmatic Institute's [launch tiers](https://www.pragmaticinstitute.com/resources/articles/product/prioritize-product-launch-resources-with-launch-tiers/). The seven steps are this book's synthesis.

**Step 1: Set the tier.** Tier 1, 2 or 3, based on business and market impact. The tier decides how much of the rest you need.

**Step 2: Choose the release strategy.** Who sees it first (staff, beta, a city, 1%)? How will it grow? Is there an A/B test inside the rollout?

**Step 3: Write the launch metrics card.** Success metric, 2–4 guardrails, pause triggers and rollback triggers, with numbers. Name the person who can turn it off.

**Step 4: Check readiness.** Quality, scale, monitoring, kill switch tested, support, sales, legal, comms, on-call. Scale the checklist to the tier.

**Step 5: Go/no-go.** A short, explicit decision with the owners present. "No-go" is a legitimate answer.

**Step 6: Roll out in stages with gates.** At each stage, check the guardrails before growing. Pause or flag off if a trigger fires. Spend more time at low exposure, less at high.

**Step 7: Hypercare, announce, review, clean up.** Watch closely, announce when stable, hold a blameless review, remove flags and report the outcome.

**When to use:** any change users will notice, anything touching money, personal data or core flows, and any Tier 1 or 2 launch.

**When not to:** don't run a full go/no-go for every Tier 3 change. Small, frequent releases are *safer* when they flow through an automated pipeline with a standard staged rollout. Heavy process on tiny changes just encourages teams to batch them into bigger, riskier releases.

## Diagram

![A step chart showing a feature growing from staff-only to 1%, 5%, 25%, 50% and 100% of users, with a gate circle at each step and a dashed rollback arrow](../../assets/A7.5/staged-rollout.svg)
<p class="caption">Each circle is a gate: grow only when the guardrails pass. Notice how much time is spent at low exposure, where a bug can reach only a few people.</p>

```mermaid
flowchart TD
    A["Stage running"] --> B{"Rollback trigger<br/>hit?"}
    B -- Yes --> C["Flag off now.<br/>Tell support. Investigate."]
    B -- No --> D{"Pause trigger<br/>hit?"}
    D -- Yes --> E["Hold at this stage.<br/>Find the cause."]
    E --> A
    D -- No --> F{"Minimum time and<br/>sample reached?"}
    F -- No --> A
    F -- Yes --> G["Grow to next stage"]
```
<p class="caption">The decision at every gate. Writing this down before launch means nobody has to argue about it at 11 p.m.</p>

## Worked example

You're the PM at an Indian e-commerce app. Your team has built **instant refunds to UPI** for returns and cancellations. Today, refunds take 5–7 days, and customers keep contacting support to ask where their money is.

**The baseline:**

| Item | Value |
|---|---|
| Orders per day | 2,00,000 |
| Share refunded (returns + cancellations) | 8% |
| **Refunds per day** | **16,000** |
| Average refund | ₹900 |
| Refunds that lead to a "where's my refund?" contact | 12% → 1,920 contacts a day |
| Cost per support contact | ₹45 |
| **Support cost of slow refunds** | **~₹86,400 a day** |

**Step 1: Set the tier.** It touches money and every returning customer, and marketing wants to promote it. That's **Tier 2**, with Tier 1-level care on the payment risk.

**Step 2: What is it worth?** You expect instant refunds to cut "where's my refund?" contacts by about 70%.

- Contacts avoided: 1,920 × 70% ≈ 1,344 a day
- Saving: 1,344 × ₹45 ≈ **₹60,500 a day**, or about **₹2.2 crore a year**, before counting happier customers who buy again.

**Step 3: What could go wrong, and how big is the blast radius?** The scariest bug is a **duplicate refund**: paying the same customer twice. Worst case, if every refund in a day were duplicated:

| Exposure | Refunds per day | Money at risk per day (× ₹900) |
|---|---|---|
| 1% | 160 | ₹1.44 lakh |
| 5% | 800 | ₹7.2 lakh |
| 25% | 4,000 | ₹36 lakh |
| 100% | 16,000 | **₹1.44 crore** |

That table is the argument for a staged rollout. A bug caught at 1% is an awkward afternoon. The same bug at 100% is a board-level incident.

**Step 4: Write the launch metrics card.**

| Type | Metric | Threshold |
|---|---|---|
| Success | "Where's my refund?" contacts per 1,000 refunds | Down from 120 to below 50 |
| Guardrail | Refund failure rate | Baseline 0.3%; pause above 0.5% |
| Guardrail | Reconciliation mismatches (refunds not matching the ledger) | Pause above 0.1% |
| Rollback trigger | Any confirmed duplicate refund | Flag off immediately |
| Rollback trigger | Refund failure rate above 2% for 15 minutes | Flag off; refunds fall back to the old flow |

Owner who can turn it off: the on-call engineer *or* you, no approval needed.

**Step 5: Plan the stages.** You avoid the week of the big festive sale and schedule the start for a Tuesday.

| Days | Exposure | Approx. refunds per day | Gate to pass before growing |
|---|---|---|---|
| 1–2 | Staff only | ~20 | Every refund checked by hand against the ledger |
| 3–4 | 1% | 160 | Zero duplicates; failure rate under 0.5% |
| 5–6 | 5% | 800 | Same, plus support contacts falling |
| 7–9 | 25% | 4,000 | Same, plus load on the payment partner within limits |
| 10–11 | 50% | 8,000 | Same, across all major banks |
| 12 | 100% | 16,000 | Then hypercare for two weeks |

**Step 6: What staging costs.** Going straight to 100% would have saved about ₹60,500 a day from day 1. The staged plan delivers, on average, roughly a quarter of that over the first 12 days (about 2.9 "full days" of savings instead of 12). So staging costs about 9 days × ₹60,500 ≈ **₹5.5 lakh** in delayed savings. Compare that with a single day of an undetected duplicate-refund bug at full exposure: up to **₹1.44 crore**. Staging is cheap insurance.

**Step 7: What actually happens.** At the 5% stage, the refund failure rate climbs to **0.9%**, above your 0.5% pause trigger. You hold at 5% (no debate, it's in the plan). The team finds that failures are concentrated on refunds to one bank, where the payment partner's API times out during the evening peak. Engineering adds retries with backoff for that route, and the partner raises a limit. Two days later the failure rate is back to 0.3%, and the rollout resumes.

**Step 8: Launch and review.** Marketing announces "instant refunds" only after two stable days at 100%. Three weeks later, contacts per 1,000 refunds have dropped from 120 to 41. The post-launch review records the bank-timeout lesson, the release flag is removed, and the ops kill switch is kept as a long-lived flag.

Notice what made this work: the money-at-risk table, triggers written before launch, and a pause that cost two days instead of a crisis.

## Going deeper: nuances and trade-offs

### 1. Some things can't be rolled back

A flag can hide a screen, but it can't un-send an SMS, un-pay a refund or un-delete data. Before launch, ask: **"What does this change do that a flag can't undo?"**

| Irreversible effect | How teams make it safer |
|---|---|
| Messages, emails, push notifications sent | Send to staff first; rate-limit; double-check templates and audiences |
| Money moved | Small caps per transaction at first; reconciliation checks at every stage |
| Database changes | "Expand, then contract": add new fields alongside old ones, switch reading, remove old fields only later |
| Mobile app versions installed | Ship features switched off; keep a forced-update path |
| Public announcements | Announce after stable, not before |

When you can't roll back, you **roll forward**: fix fast with a new change. That's only safe if your team can release a fix quickly, which is another reason small, frequent releases matter ([A7.3](03-agile-scrum-and-kanban.md)).

### 2. Configuration changes are releases too

Many big outages come not from new features but from settings, rules or data files pushed to production quickly, often all at once. On 18 November 2025, Cloudflare's network failed to deliver much of its traffic for over two hours after a configuration file changed. In its follow-up plan, Cloudflare committed to send configuration changes through the same gated, health-checked rollout as software ([Cloudflare blog](https://blog.cloudflare.com/fail-small-resilience-plan/)).

PM lesson: pricing rules, eligibility rules, feature-flag targeting, ML model swaps and prompt changes in AI features are all releases. They deserve the same staged care.

### 3. Timing: India's calendar matters

Launch timing is a business decision, not just an engineering one.

- **Peak events:** IPL matches, Big Billion Days and Great Indian Festival sales, Diwali, New Year's Eve. Many companies run a **code freeze** before and during peaks: only critical fixes go out.
- **Money rhythms:** salary days, month-end, tax-filing deadlines and market hours all change traffic. A trading app shouldn't release a risky change during market hours.
- **Day and time:** prefer early in the week, during working hours, when the whole team and partners (banks, logistics firms) are reachable. Friday-evening launches leave nobody around for the weekend.
- **Partners:** payments and lending launches often depend on banks, NPCI or other partners being ready and available. Their schedules become your schedule.

### 4. B2B launches need more warning

Business customers have trained staff, written processes and sometimes contracts that describe how the product works. A surprise change can break their workflow.

- **Give notice:** release notes in advance, sometimes weeks ahead for big changes.
- **Offer admin control:** let customer admins switch the new version on when they're ready, within a window ("new invoicing is opt-in until 1 April, then default").
- **Brief customer success and sales** so they can prepare key accounts.
- **Watch account-level metrics,** not just user-level ones. One unhappy enterprise customer can matter more than a thousand individual users.

### 5. AI features need an extra layer of launch care

AI features behave differently on real users than in testing, because real users ask things no test set predicted. When Google rolled out AI Overviews in Search in May 2024, odd answers went viral within days. Google's head of Search wrote that the feature had been red-teamed and tested, but that "nothing quite like having millions of people using the feature" revealed new kinds of searches, and listed fixes such as better detection of nonsensical queries ([Google blog, 30 May 2024](https://blog.google/products/search/ai-overviews-update-may-2024/)).

For AI launches, add:

- **Evals before each stage,** with pass thresholds ([B3.1](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md)).
- **Slower ramps and narrower first audiences** (for example, low-risk topics first).
- **Live monitoring of quality, not just uptime** ([B3.2](../../part-b/03-quality/02-ai-product-metrics-and-production-monitoring.md)).
- **A fast way to restrict when and where the AI responds,** not only an all-or-nothing switch.

### 6. Soft launch vs hard launch

A **soft launch** releases quietly, perhaps to one city or a waitlist, and learns before telling the world. A **hard launch** goes big, with press and marketing on day one.

| | Soft launch | Hard launch |
|---|---|---|
| Good when | Uncertain demand or operations; first version | Proven product; competitive timing; big moment like a festival |
| Risk | Slower buzz; competitors may notice | Failures happen in public; capacity spikes |
| Mitigation | Clear plan to scale up | Load tests, staged backend, war room |

Many strong launches do both: soft launch to make it work, hard launch to make it known.

### 7. Release cadence: small and often beats big and rare

It feels safer to bundle changes into a big quarterly release with lots of testing. Usually the opposite is true. Big releases contain many changes, so when something breaks it's hard to tell which one did it, and rolling back undoes everything. Google's DORA research has long linked frequent, small deployments with *better* stability, not worse ([DORA 2025 report](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)).

As a PM, support this by:

- keeping stories small and vertical ([A7.2](02-user-stories-and-acceptance-criteria.md))
- separating release from launch with flags
- not demanding "everything in one big release" for marketing reasons, since the *launch* can still be one big moment even if releases were many small ones

### 8. Flag debt and launch governance

Feature flags are powerful but pile up. A codebase with hundreds of forgotten flags has many hidden combinations nobody has tested. Simple governance:

- **Every flag has an owner, a type and an expiry date.**
- **"Remove the release flag" is part of done** for the launch.
- **Review stale flags monthly** alongside the debt register ([A7.4](04-working-with-engineers-estimates-and-tech-debt.md)).
- **Restrict who can change flags in production** for sensitive features (payments, permissions), and log every change.

## Real-world examples (2023 onwards)

!!! example "JioCinema, IPL 2023: record audiences and a rough opening night"
    JioCinema streamed the 2023 IPL free for the first time. The opening weekend brought huge numbers: Viacom18 reported **16 million simultaneous streams** ([Streaming Media Blog](https://www.streamingmediablog.com/2023/04/ipl-opening-weekend.html)), and [Business Today](https://www.businesstoday.in/amp/trending/entertainment/story/ipl-2023-jiocinema-clocks-147-crore-views-and-5-crore-new-app-downloads-in-first-weekend-375821-2023-04-03) reported 147 crore views and 5 crore new app downloads in the first weekend. But on day one, ["#JioCrash" trended](https://businesstoday.in/latest/trends/story/ipl-2023-jiocrash-starts-trending-on-twitter-on-day-1-as-viewers-complain-of-buffering-issues-375662-2023-04-01) as viewers complained of buffering, app crashes and lost commentary audio.

    **PM lesson:** a launch tied to a fixed, massive event can't be staged gradually in the usual way. The match starts when it starts, and millions arrive at once. That makes everything *before* the event matter more: load testing beyond the expected peak, testing every feature (like commentary language streams), graceful degradation (lower video quality instead of crashes) and a war room ready on day one. It also shows a launch can be a business success and a quality problem at the same time; both need tracking.

!!! example "Google Cloud, June 2025: a change rolled out region by region, but without a flag"
    On 12 June 2025, a Google Cloud outage left many customers unable to use services for around three hours. According to Google's incident report, as summarised by [The Register](https://www.theregister.com/2025/06/16/google_cloud_outage_incident_report/), new quota-checking code added on 29 May had been rolled out region by region, but the faulty code path was never exercised during that rollout. On 12 June, a policy change with blank fields triggered it, the code crashed (it lacked proper error handling) and the bad data replicated globally within seconds. Google said that had the change been protected by a feature flag, the problem would have been caught in staging.

    **PM lesson:** a staged rollout only protects you if the risky path is actually *used* during the early stages. Ask "what will exercise the new code at 1%?" Also, data and configuration that replicate everywhere instantly bypass all your careful staging. Both need flags and gates.

## Common mistakes

!!! warning "Watch out for"
    - **Treating deploy, release and launch as one event.** You lose the ability to ship safely and time the announcement.
    - **Big-bang releases of risky features.** Maximum blast radius, minimum learning.
    - **No kill switch, or one nobody has tested.** Test turning it off before you need to.
    - **Deciding rollback criteria during the incident.** Write them down before launch.
    - **Announcing before it's stable.** Marketing should follow the rollout, not lead it.
    - **Launching on Friday evening or into a festive-sale peak** without a strong reason.
    - **Forgetting support and sales.** The first customer question shouldn't surprise your own support agents.
    - **Never removing release flags.** Each one is debt and a hidden combination to test.

## Common questions

**Who decides to roll back, the PM or engineering?**
Agree it in advance. Usually the on-call engineer can turn off a feature immediately if a rollback trigger fires, without waiting for anyone. The PM makes the calls on business trade-offs (pausing at 25% to investigate a small conversion drop, for example).

**How long should each rollout stage last?**
Long enough to see enough real use to judge the guardrails, and to cover different times of day and user types. For a busy consumer feature, hours to a couple of days per stage is common; for low-traffic or B2B features, it may be a week or more.

**Is a staged rollout the same as an A/B test?**
No. A staged rollout asks "is it safe?" and grows to 100%. An A/B test asks "is it better?" and holds a fixed split with a control group. You can run an A/B test inside a rollout.

**Do we need a go/no-go meeting for every release?**
No. Use it for Tier 1 and risky Tier 2 launches. Routine small releases should flow through automated checks and standard staged rollouts.

**What if the launch date is fixed by an event, like IPL or a legal deadline?**
Then release the code early behind a flag, test it on staff and small groups well before the date, load-test beyond your peak, and keep degraded modes ready. The *launch* is fixed; the *release* doesn't have to be.

## In the interview

!!! question "In the interview"
    **How it's tested:** execution questions ("how would you launch X?"), metric questions during a launch ("what would you do if…?") and behavioural questions ("tell me about a launch that went wrong").

    **Sample question:** *"You've rolled out a new checkout to 10% of users. Conversion in that group is down 2% compared with the old checkout. What do you do?"*

    **Outline of a strong answer:**

    1. **Check the rollout plan's triggers.** Is this a pause trigger? If so, hold at 10%, don't grow.
    2. **Check it's real:** sample size, confidence, novelty effects, tracking errors, whether the 10% group differs from the rest ([A8.6](../08-product-metrics/06-diagnosing-a-metric-drop.md)).
    3. **Check guardrails:** payment failures, errors, latency, crash rates. A technical fault means roll back fast.
    4. **Segment:** is the drop concentrated on one platform, bank, app version, city or new users?
    5. **Look at behaviour:** session recordings, funnel step where users drop, support tickets.
    6. **Decide:** roll back if it's a fault or a clear UX problem; fix and re-test if it's a specific segment; keep at 10% longer if the data is noisy.
    7. **Communicate:** tell stakeholders what you saw, what you decided and when you'll update them.

    Interviewers look for calm, pre-agreed criteria, data hygiene before conclusions, and a willingness to roll back without ego.

    **Another common form:** *"How would you launch [product] in India?"* Strong answers cover tiering, a segment-first or city-first rollout, timing around India's calendar, partner readiness, support in local languages, success and guardrail metrics, and a way back.

## Research happening now

!!! info "Research happening now"
    - **"Fail small": treating configuration like code (Cloudflare, December 2025 onwards).** After major outages on 18 November and 5 December 2025, both caused by configuration changes deployed globally within seconds, Cloudflare published its ["Code Orange: Fail Small"](https://blog.cloudflare.com/fail-small-resilience-plan/) plan: health-monitored, gated rollouts with automatic rollback for configuration, safer failure modes and better emergency access. It aimed to complete core parts by the end of the first quarter of 2026. *Status: company engineering plan; a public, real-world test of staged rollouts for config at internet scale.*
    - **Are release processes keeping up with AI-written code? (July 2026).** A [LeadDev and Harness study](https://www.harness.io/blog/ai-is-writing-more-code-than-ever-your-release-process-hasnt-kept-up) reported that 32% of respondents saw release sizes grow after adopting AI-generated code, only 49% had specific guardrails for it, and 52% named a lack of clear metrics as their biggest challenge. *Status: vendor survey; useful as a signal, not as settled evidence. Harness sells release tooling.*

## Try it yourself (25 minutes)

Pick a feature in an app you use, for example "pay later" at checkout in a food-delivery app. Assume 5,00,000 orders a day and that 6% of orders would use the new option, with an average value of ₹400.

1. Which launch tier is it, and why?
2. Write a launch metrics card: one success metric, three guardrails, one pause trigger and one rollback trigger.
3. Plan four to six rollout stages with exposure and a gate for each.
4. Calculate the order value going through the feature per day at 1% and at 100% exposure.
5. Name one thing a feature flag *can't* undo for this feature, and how you'd reduce that risk.

??? success "Check your answer"
    1. **Tier 1 or 2.** It touches money and credit, likely needs a lending partner and regulatory checks, and marketing will want to promote it. Tier 1 is reasonable if it's a new business line.
    2. **Example card:** success = share of eligible orders using pay-later, plus repeat orders among users who tried it. Guardrails = payment failures, defaults or late repayments, support contacts per 1,000 pay-later orders, checkout completion. Pause trigger = checkout completion down more than 1 point. Rollback trigger = any wrong charge or wrong credit-limit decision.
    3. **Example stages:** staff → 1% in one city → 5% in that city → 25% in three cities → 50% nationwide → 100%. Gates: no wrong charges, failures under the agreed limit, support contacts not rising, partner systems within load limits.
    4. Orders using it at 100%: 5,00,000 × 6% = 30,000 a day × ₹400 = **₹1.2 crore a day**. At 1%: **₹1.2 lakh a day**. That's your blast-radius argument for staging.
    5. **Credit already extended** can't be undone by a flag: the customer owes money. Reduce risk with low credit limits at first, a small eligible group, clear terms and consent screens, and checks with the lending partner at each stage.

    Check that your triggers have numbers, that someone is named to turn it off, and that the announcement comes after 100% is stable.

## How this connects

- [A7.4 Working with engineers: estimates and tech debt](04-working-with-engineers-estimates-and-tech-debt.md): forecast dates feed launch dates; flags are a form of debt.
- [A7.1 PRDs and specs](01-prds-and-specs.md): success metrics, guardrails and rollout plans start in the spec.
- [A9.1 A/B testing basics](../09-experimentation/01-a-b-testing-basics.md): testing whether a feature is *better*, often inside a rollout.
- [A8.6 Diagnosing a metric drop](../08-product-metrics/06-diagnosing-a-metric-drop.md): what to do when a guardrail moves mid-rollout.
- [A10.1 Go-to-market strategy](../10-growth-and-go-to-market/01-go-to-market-strategy.md): the market-facing side of a Tier 1 launch.

## Go deeper

- **Book chapter:** [Google SRE book, Chapter 27: Reliable Product Launches at Scale](https://sre.google/sre-book/reliable-product-launches/) and its [Launch Coordination Checklist](https://sre.google/sre-book/launch-checklist/). Free online; how Google makes frequent launches safe.
- **Article:** [Pete Hodgson: Feature Toggles (aka Feature Flags)](https://martinfowler.com/articles/feature-toggles.html). The standard guide to flag types and managing them.
- **Article:** [Pragmatic Institute: Prioritize product launch resources with launch tiers](https://www.pragmaticinstitute.com/resources/articles/product/prioritize-product-launch-resources-with-launch-tiers/). A short explanation of Tier 1, 2 and 3 launches.
- **Docs:** [Apple: Release a version update in phases](https://www.developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases) and [Google Play: staged rollouts](https://support.google.com/googleplay/android-developer/answer/6346149). How mobile staged rollouts actually work.
- **Post-mortem:** [Cloudflare: Code Orange: Fail Small](https://blog.cloudflare.com/fail-small-resilience-plan/). A frank plan for making configuration changes as safe as code releases.
- **Post-mortem:** [Google: AI Overviews, about last week](https://blog.google/products/search/ai-overviews-update-may-2024/). A rare public account of fixing an AI feature after launch.

## Key takeaways

- **Deploy, release and launch are different moments.** Feature flags let you separate them, so you can ship safely and announce at the right time.
- **Match effort to impact with launch tiers.** Business impact, not engineering effort, sets the tier.
- **Grow exposure in stages with gates,** and spend most time at low exposure, where the blast radius is small.
- **Write success metrics, guardrails, pause and rollback triggers before launch,** and name who can turn it off.
- **Know what a flag can't undo** (money, messages, data, installed app versions) and design those parts carefully.
- **Configuration, rules, model and prompt changes are releases too.**
- **Launch isn't the finish line:** hypercare, a blameless review, flag clean-up and reporting the outcome complete it.

## Updates

*No updates yet.*
