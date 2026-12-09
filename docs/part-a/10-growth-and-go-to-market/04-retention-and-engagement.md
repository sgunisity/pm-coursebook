---
id: A10.4
title: "Retention and engagement"
last_reviewed: 2026-12-10
---

# A10.4 Retention and engagement

## In one line

Retention is whether people keep coming back; engagement is how much they do when they're here; and both grow when your product delivers value at the rhythm of the user's real need, not when you nag them harder.

## Why this matters

Every growth plan quietly assumes people stay. If they don't, you are filling a leaking bucket: each rupee spent on acquisition buys users who vanish. Retention is also the clearest sign of product-market fit, the main driver of lifetime value, and the thing that makes referrals, ads and subscriptions work. As a PM, you will be asked to "improve retention" more often than almost any other goal, and this chapter shows you how to turn that vague ask into specific levers.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Retention** | The share of users who are still active after a period of time (breadth: *how many stay*). |
| **Engagement** | How often and how deeply active users use the product (depth: *how much they do*). |
| **Natural frequency** | How often a user genuinely needs your product: daily (messaging), weekly (groceries), monthly (bill payments), yearly (tax filing). |
| **Churn** | Users or customers who stop being active or stop paying. Voluntary churn is a choice; involuntary churn is an accident, like a failed payment. |
| **Resurrection (reactivation)** | A user who had gone inactive comes back. |
| **Habit** | A behaviour done with little conscious thought, usually in response to a cue. |
| **Power user curve (L30)** | A chart of how many users were active on 1, 2, 3 … 30 days in a month. |
| **Stickiness** | DAU ÷ MAU: what share of monthly users show up on a typical day. |

## The idea, simply

!!! tip "Analogy: the chai stall at the bus stop"
    Picture two chai stalls near a busy bus stop. The first one runs a loud ₹5-off offer every morning. Hundreds of people try it once. Most never return, because the chai is average and the queue is slow.

    The second stall has no offer. But the chai is good, it's ready by the time your bus is due, and the owner remembers you take less sugar. Every weekday morning, the same 200 people come back. Some also buy a samosa. A few bring a colleague.

    The first stall is good at **acquisition**. The second is good at **retention** (the same people come back) and **engagement** (they buy more each visit). Only the second one has a business. And notice *why* people return: not because of a reminder, but because the stall fits a real daily need, the morning commute, better than anything else.

Product retention works the same way. Let's build it up.

### 1. Retention and engagement are two different questions

Retention asks: *of the people who started, how many are still here?* It's a yes-or-no per user. Engagement asks: *for those still here, how much are they using it?* Reforge describes these as breadth and depth, and argues you need both ([Reforge](https://www.reforge.com/blog/retention-engagement-growth-silent-killer)).

They can move in opposite directions. That's why you need both numbers.

| What you see | What it might mean |
|---|---|
| Retention up, engagement flat | More people stay, but only use one small part of the product. Good start, weak moat. |
| Retention flat, engagement up | A loyal core is using you more, but you aren't keeping new people. Watch new-user cohorts. |
| Engagement up, retention down | Your heaviest users love a feature that confuses or annoys everyone else. |
| Both up | The product is delivering more value per user. Celebrate, then check it's not a one-off campaign. |

Depth matters for money. More depth means more orders, more ad views or more seats in use. It also builds a moat: a team whose whole workflow lives in your tool doesn't leave easily.

### 2. Measure at the product's natural frequency

The most common retention mistake is measuring at the wrong rhythm. Nobody pays electricity bills daily. Nobody should need to open a tax-filing app weekly.

Ask: *how often does the user have the problem we solve?* Then measure "active" at that rhythm. Reforge gives the example of a social app whose monthly users looked healthy, while daily use, the rhythm that actually mattered, showed weakness ([Reforge](https://www.reforge.com/blog/retention-engagement-growth-silent-killer)).

| Product | Natural frequency | Sensible "active" metric |
|---|---|---|
| Messaging, short video, language practice | Daily | DAU, days active per week |
| Groceries, food delivery | Several times a month | Weekly or monthly ordering users, orders per user per month |
| UPI bill payments, credit card payments | Monthly | Monthly payers; % who pay on time each cycle |
| B2B project tool | Every workday | Weekly active users per paying team (WAU per seat) |
| Travel booking, insurance | A few times a year | Repeat purchase within 12 months; share of trips booked with you |

If you force a monthly product into a daily metric, you'll be tempted to add junk reasons to open the app. That inflates the number without adding value. Pick the honest rhythm and grow within it.

### 3. Retention is three problems, not one

Users leave for different reasons at different times. It helps to split retention into three windows and treat each as its own problem.

| Window | Rough timing | Main question | Typical levers |
|---|---|---|---|
| **Early** | First session to about day 7 | Did they reach value fast? | Onboarding, setup, first success ("aha moment"), removing friction |
| **Middle** | Weeks 2 to about 8 | Is a routine forming? | Triggers, reminders that match real need, progress, personalisation |
| **Late** | Month 3 onwards | Does the value keep growing? | New use cases, depth, stored value, quality, price fairness |

The early window is the most fragile. Duolingo's retention lead has said that keeping users through their first seven days greatly improves their long-term odds ([Lenny's Podcast, Dec 2024](https://lennysnewsletter.com/p/behind-the-product-duolingo-streaks)). That's why so much retention work is really activation work: helping new users get to the "aha" quickly.

Treating the windows separately stops you from applying the wrong fix. A push notification won't save a user who never understood the product. A better onboarding won't save a two-year customer who outgrew you.

### 4. Users move between states, and you can count the moves

Instead of one retention number, think of every user as being in a **state** today, and moving between states over time. Duolingo's data science team built a "growth model" with seven daily states ([Duolingo blog, Feb 2023](https://blog.duolingo.com/growth-model-duolingo/)):

| State | Meaning |
|---|---|
| **New** | Using the product for the first time today |
| **Current** | Active today, and also active in the past week |
| **Reactivated** | Active today, last active 8–30 days ago |
| **Resurrected** | Active today, last active more than 30 days ago |
| **At-risk WAU** | Active in the past week, but not today |
| **At-risk MAU** | Active in the past month, but not the past week |
| **Dormant** | Inactive for 30 days or more |

Each day, a share of users moves from one state to another. Those shares are **transition rates**. The most important one turned out to be the **current user retention rate (CURR)**: the share of current users who stay current. When Duolingo simulated improving each rate by the same small amount, raising CURR had the biggest effect on daily users. A team focused on it ran experiments, confirmed CURR could be moved, and daily users grew again ([Duolingo blog](https://blog.duolingo.com/growth-model-duolingo/)).

Why does this work? Because states turn a fuzzy goal into separate, ownable problems:

- New → current is an **onboarding** problem.
- Current → current is a **habit and value** problem.
- At-risk → current is a **"catch them before they slip"** problem.
- Dormant → resurrected is a **win-back** problem.

Each can have its own team, metric and experiments.

### 5. Habits: why some products get used without thinking

Some products are used out of habit. You feel bored, and your thumb opens an app before you've decided to. Nir Eyal's **Hook Model**, from his book [*Hooked*](https://www.penguinrandomhouse.com/books/317898/hooked-by-nir-eyal/9781591847786) (2014), describes a four-step loop that products repeat until a habit forms:

1. **Trigger.** Something prompts the action. At first it's *external* (a notification, an email, a friend's message). Over time it becomes *internal*: a feeling or situation, like boredom, uncertainty or "it's 9 pm and I haven't practised".
2. **Action.** The simplest thing the user does expecting a reward: open, scroll, search, tap "start lesson". The easier the action, the more often it happens.
3. **Variable reward.** The payoff isn't the same every time. A new message, a surprising video, a leaderboard jump. Variability keeps people curious.
4. **Investment.** The user puts something in that makes the next round better: data, followers, a streak, saved preferences, playlists, content. This **stored value** loads the next trigger and makes leaving costlier.

Here's how it maps onto products you know:

| Product type | Internal trigger | Action | Variable reward | Investment |
|---|---|---|---|---|
| Short-video app | Boredom | Open and scroll | What's the next video? | Likes and follows that tune the feed |
| Language app | "I should practise" guilt at night | One 3-minute lesson | XP, league position, streak milestone | The streak itself, progress through the course |
| Stock investing app | Market-news anxiety | Check portfolio | Up or down today? | Watchlists, SIPs set up |
| Team chat tool | "Did anyone reply?" | Open the channel | Who said what | Message history, integrations |

Two cautions matter. First, the Hook Model describes how habits form; it doesn't make a weak product valuable. Habits form around things that genuinely help. Second, the same mechanics can exploit people. We return to this in "Going deeper".

### 6. Engagement has three dials: frequency, breadth and depth

When people say "engagement", they usually mean one of three things. Naming which one you want stops vague goals.

| Dial | Question | Example metric | Example lever |
|---|---|---|---|
| **Frequency** | How often do they come? | Days active per month; orders per user per month | Better timing of reminders; faster repeat flows ("reorder") |
| **Breadth** | How many use cases do they use? | Number of features or services used per user | Cross-sell a second service at the right moment |
| **Depth** | How intensely do they use the core thing? | Minutes learning per active day; items per order | Better recommendations; bigger baskets |

Breadth is a strong retention driver for "super apps". Swiggy says more than 35% of its transacting users used more than one of its services in FY26 ([Inc42, Jul 2026](https://inc42.com/buzz/over-35-of-swiggy-users-try-multiple-services-but-order-frequency-slips/)). Each extra service is another reason to stay. But breadth can also mask problems, as you'll see in the real-world examples.

A handy way to *see* engagement is the **power user curve**. Andrew Chen popularised it in a 2018 essay, crediting Facebook's growth team for the "L30" name ([Andrew Chen](https://andrewchen.com/power-user-curve/)). You count how many of this month's users were active on exactly 1 day, 2 days, and so on up to 30. A "smile" shape, with a bump at the right, means a group of users has a daily habit. A curve that drops sharply from day 1 means most use is occasional. For weekly products, use an L7 version (days active in a week) instead.

![Two power user curves: a smile shape with a bump of daily users on the right, and a left-skewed shape where most users are active one day a month](../../assets/A10.4/power-user-curve.svg)
<p class="caption">Look at the right edge. A bump there (A) means a daily habit exists; its absence (B) is fine only if your product's natural frequency is low.</p>

### 7. Churn comes in two kinds, and one of them is a bug

**Voluntary churn** is a decision: the user didn't get enough value, found something better, or no longer has the problem. **Involuntary churn** is an accident: a card expired, a UPI AutoPay mandate failed, an OTP never arrived. The user wanted to stay and you lost them anyway.

| Churn type | Typical causes | Fixes |
|---|---|---|
| Voluntary, early | Never reached value; confusing setup | Activation work, better onboarding |
| Voluntary, late | Value plateaued; price felt unfair; competitor | New use cases, quality, pricing review, save offers |
| Voluntary, "graduated" | Problem solved (got the job, passed the exam) | Accept it; earn referrals; offer the next goal |
| Involuntary | Failed payments, expired cards, broken renewals | Retry logic, reminders before renewal, backup payment method, grace periods |

For subscription products, involuntary churn is often the cheapest retention win, because the user already decided to stay. Always split churn into these two before choosing a fix.

### 8. Where these ideas come from

Retention thinking grew out of several streams. Subscription and telecom businesses have measured churn for decades. Consumer internet growth teams (Facebook, LinkedIn, Pinterest) popularised cohort curves, "aha moments" and the L30 chart in the 2000s and 2010s. Behavioural science, and books like *Hooked*, added the habit lens. Most recently, companies like Duolingo published how they model user states and run hundreds of retention experiments. Teams in India adopted the same toolkit for food delivery, quick commerce, fintech and ed-tech, often with a stronger focus on frequency because order values are small.

## Framework: The user-state growth model + the Hook Model

Use two tools together. The **growth model** tells you *where* users are leaking. The **Hook Model** helps you design *what to build* for the leak you choose.

**1. The user-state growth model** (published by Duolingo's data science team in February 2023, which credits it with helping grow daily users about 4x since 2019; [Duolingo blog](https://blog.duolingo.com/growth-model-duolingo/)).

Steps:

1. **Define "active"** at your natural frequency (a lesson completed, an order delivered, a payment made). Opening the app is rarely enough.
2. **Assign every user a state** each day (or week, for slower products): new, current, reactivated, resurrected, at-risk, dormant.
3. **Calculate the transition rates** between states, for example new-user retention (NURR), current-user retention (CURR), reactivation and resurrection rates.
4. **Simulate.** Improve each rate by the same small amount in a spreadsheet and see which moves your active users most. This picks your focus.
5. **Give the chosen rate an owner** and run experiments against it.
6. **Re-run the model** every quarter. As your user mix changes, the most valuable rate changes too.

**When to use it:** consumer or prosumer products with enough users to see stable rates (thousands of actives at least), and a clear definition of "active".

**When not to:** very early products (you need activation and fit first, see [A4.4](../04-strategy-and-vision/04-product-market-fit.md)), low-frequency products where a daily model is meaningless (use monthly or yearly states), and B2B products where the account, not the user, is the real unit (model accounts and revenue instead).

**2. The Hook Model** (Nir Eyal, *Hooked*, 2014). Steps: pick the internal trigger your users feel; make the action as easy as possible; make the reward genuinely useful and a little variable; ask for a small investment that improves the next round. Use it to design the middle window. Don't use it to manufacture compulsion in products that don't improve users' lives. A simple test: would you be comfortable explaining the loop to your users, and would they say it helps them?

## Diagram

```mermaid
flowchart LR
    N[New] -->|NURR| C[Current]
    C -->|CURR| C
    C --> AW[At-risk WAU]
    AW -->|back within the week| C
    AW --> AM[At-risk MAU]
    AM -->|reactivation| C
    AM --> D[Dormant]
    D -->|resurrection| C
```
<p class="caption">Every arrow is a rate you can measure and own; the loop on "Current" (CURR) is usually the biggest lever because most daily users sit there.</p>

## Worked example

**Scenario.** You are the PM for *BoloEnglish* (a made-up app), which helps college students in Tier-2 Indian cities practise spoken English with short AI-guided conversations. The CEO says: "Growth has stalled. Should we double the marketing budget?" You build a simple monthly growth model before answering.

**Step 1: Define "active".** A user is active in a month if they complete at least one practice conversation. Just opening the app doesn't count. The natural frequency is daily or near-daily, but you start with a monthly model because the data team can build it this week.

**Step 2: Count the starting states.** This month: 2,00,000 current users (active last month and this month) and 50,000 new users. About 8,00,000 past users are dormant.

**Step 3: Measure the transition rates** from the last six months of data:

| Rate | Meaning | Today |
|---|---|---|
| New users per month | First-time users | 50,000 |
| NURR (new-user retention) | New users still active next month | 30% |
| CURR (current-user retention) | Active users still active next month | 80% |
| Resurrection rate | Dormant users who come back in a month | 2.0% |

The model each month is simple: *next month's retained users = new users × NURR + (current + resurrected users) × CURR*. Resurrected users = dormant pool × resurrection rate. Everyone who doesn't stay joins the dormant pool.

**Step 4: Simulate.** You run the model 12 months forward. With today's rates, monthly active users (MAU) end at about **2,46,000**: basically flat, which matches the "stalled" feeling. Then you improve each lever by the same *relative* amount, 10%, one at a time:

| Lever (10% relative improvement) | New value | MAU after 12 months | Change vs today's path |
|---|---|---|---|
| Nothing changes | — | ~2,46,100 | — |
| More new users | 55,000 / month | ~2,61,100 | +6.1% |
| NURR | 30% → 33% | ~2,52,600 | +2.6% |
| Resurrection rate | 2.0% → 2.2% | ~2,56,500 | +4.2% |
| **CURR** | **80% → 88%** | **~3,34,900** | **+36.1%** |

Why does CURR win so clearly? Because current users are most of MAU. A small improvement in the rate at which they stay compounds every month on the largest group. New users, by contrast, are a small stream and most of them leave anyway. This is the same pattern Duolingo described.

**Step 5: What is it worth?** Assume blended revenue (subscriptions plus a few ads) of ₹25 per MAU per month.

| Option | Extra MAU at month 12 | Extra revenue at month 12 | Ongoing cost |
|---|---|---|---|
| +10% new users via marketing | ~14,965 | ~₹3.7 lakh / month | 5,000 extra installs × ₹150 cost per install = ₹7.5 lakh / month |
| CURR 80% → 88% | ~88,763 | ~₹22.2 lakh / month | One product squad for two quarters, plus some AI usage cost |

At these assumptions, extra marketing loses money every month: it spends ₹7.5 lakh to earn ₹3.7 lakh. The CURR programme, if it works, earns about six times more per month by month 12 and keeps compounding.

**Step 6: Turn CURR into work.** "Raise CURR" is still too vague for a squad. You look at what current users who *stay* do differently from those who *slip*. Suppose you find three things:

1. Stayers practise in the evening, between 8 and 10 pm; slippers have no fixed time.
2. Stayers have set a goal ("interview in 6 weeks"); slippers haven't.
3. Slippers usually miss two days in a row before disappearing.

Each finding becomes a hypothesis and an experiment (see [A9.1](../09-experimentation/01-a-b-testing-basics.md)):

| Hypothesis | Experiment | Primary metric | Guardrail |
|---|---|---|---|
| A chosen practice time builds a routine | Ask users to pick a daily time; remind only then | 4-week CURR | Notification opt-outs |
| Goals give a reason to return | Add goal setup ("job interview", "college viva") with a plan | 4-week CURR | Onboarding completion |
| A soft safety net prevents the two-day slide | One free "rest day" per week that protects progress | 4-week CURR | Lessons per active day |

**Step 7: Answer the CEO.** "Doubling marketing would mostly buy users who leave. A 10% relative improvement in keeping our current users is worth about six times more per month by next December. I'd like one squad on CURR for two quarters, with three experiments already lined up, and a review at the end of Q1."

This is a model, not a forecast. Real rates interact (better onboarding can raise CURR later, for example), and dormant users don't come back forever. But even a rough model changes the conversation from "spend more" to "which leak do we fix first".

## Going deeper: nuances and trade-offs

### 1. Streaks and gamification: powerful, and easy to overdo

Streaks (a count of consecutive days you've done something) are one of the strongest retention tools we know. Duolingo found that letting a single lesson extend the streak, instead of requiring a full daily goal, raised day-14 retention by 3.3% and daily learners on a streak by 10.5% in an A/B test ([Duolingo blog](https://blog.duolingo.com/improving-the-streak)). Its retention team has run over 600 streak experiments ([Lenny's Podcast](https://lennysnewsletter.com/p/behind-the-product-duolingo-streaks)). Duolingo's weekly leaderboards also lifted day-7 retention by 2% and time spent learning by about 17% ([Lenny's Newsletter, Apr 2024](https://www.lennysnewsletter.com/p/the-secret-to-duolingos-growth)).

But streaks cut both ways. Research by Alixandra Barasch and Jackie Silverman in the *Journal of Consumer Research* found that people persist more when an intact streak is highlighted, and *less* when a broken streak is highlighted, especially when they blame themselves. Offering a way to repair the streak softened the drop ([INSEAD Knowledge, 2022](https://knowledge.insead.edu/marketing/consumer-streaks-are-motivating-key-keeping-them-alive)).

PM rules of thumb:

| If you add… | Also design… |
|---|---|
| A daily streak | A way to protect or repair it (freeze, rest day, weekly streak) |
| A leaderboard | Fair leagues, so beginners aren't crushed by power users |
| Badges and XP | A check that they track real progress, not just taps |

Watch for the moment the streak becomes the goal and learning (or saving, or exercising) becomes the side effect. That's when engagement numbers rise and value falls.

### 2. Notifications: a budget you spend, not a free lever

Push notifications are the easiest retention lever to pull and the easiest to ruin. Research using more than 200 push campaigns on a large US offers app found pushes raise same-day engagement, even with merchants not mentioned in the message. But responses diminish with repeated exposure, and very high frequency may reduce engagement, which the authors call attentional saturation ([Information Systems Research](https://pubsonline.informs.org/doi/10.1287/isre.2024.0917)).

Think of user attention as a budget. Every useless notification spends some of it, and an opt-out or uninstall closes the account for good.

| Bad pattern | Better pattern |
|---|---|
| Same "We miss you!" blast to everyone at noon | Remind at the time *this user* usually acts |
| Five promos a day | One message only when there's something new and relevant |
| Measuring only same-day opens | Also measuring opt-outs, uninstalls and 30-day retention |

### 3. Retention by friction is not retention

Some companies "retain" users by making it hard to leave: hidden cancel buttons, guilt-trip wording, auto-renewals nobody was told about. That inflates the metric and destroys trust. In India it can also be illegal. The Central Consumer Protection Authority's Guidelines for Prevention and Regulation of Dark Patterns (2023) list 13 banned patterns, including subscription traps, confirm shaming and forced action. In June 2025 it advised platforms to self-audit within three months, and it has since acted against several Indian apps for patterns like basket sneaking and confirm shaming ([Bar & Bench](https://www.barandbench.com/law-firms/view-point/from-nudge-to-notice-what-indias-dark-pattern-orders-mean-for-digital-business)).

A useful test: if you made cancelling as easy as signing up, would your retention survive? If not, you have a value problem, not a retention problem.

### 4. More engagement isn't always better

For many products, the best outcome is *less* time in the app. A tax tool, a payments app or an AI assistant that finishes your task in one step should get *fewer* actions per user as it gets better. Mixpanel's 2026 benchmarks note that AI products in North America see fewer actions per user, which often goes with higher task completion, and that in fintech and AI, success can show up as falling activity when automation replaces manual steps ([Mixpanel, Feb 2026](https://mixpanel.com/blog/digital-analytics-benchmarks-2026)).

So pair engagement metrics with outcome metrics:

| Instead of only… | Also track… |
|---|---|
| Minutes per day | Tasks completed; goals reached |
| Sessions per user | Repeat use of the core action at the natural frequency |
| Messages sent to the AI | Share of conversations that solved the problem (see [B3.2](../../part-b/03-quality/02-ai-product-metrics-and-production-monitoring.md)) |

### 5. Averages hide the mix

When a product grows fast, average engagement often falls, because new users are less engaged than loyal ones. That's the **mix effect** (also covered in [A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md)). Before you panic about a falling average frequency, split it by cohort (when users joined) and by segment (city, service, plan). If every cohort is as engaged as before, nothing is broken; you just have more new people. If older cohorts are also slipping, something is wrong.

### 6. B2B retention is about accounts and revenue

In B2B (software sold to businesses), the user isn't the buyer, and the account is what renews. Track three layers:

- **User engagement:** weekly active users per account, and which features they use.
- **Logo retention:** the share of customer accounts that renew.
- **Net revenue retention (NRR):** revenue this year from last year's customers ÷ their revenue last year. Above 100% means expansion (more seats, higher plans) outweighs churn and downgrades.

Low user engagement inside an account is an early warning that the account won't renew. Many B2B teams build a "health score" combining usage, support tickets and stakeholder changes (for example, the champion who bought the tool has left).

### 7. Monetisation and retention pull against each other

Every paywall, ad or upsell is a small tax on the experience. Push too hard and retention falls; push too little and the business can't pay for itself. Duolingo said in its Q3 2025 shareholder letter that it is "prioritizing user growth over monetization" in the experiments it launches ([SEC filing, Nov 2025](https://www.sec.gov/Archives/edgar/data/1562088/000162828025049514/q3fy25duolingo9-30x25share.htm)). The lesson: decide explicitly which one wins when an experiment helps revenue but hurts retention, and write that rule down before results arrive (see [A10.3](03-pricing-and-monetisation.md)).

### 8. Resurrection: worth doing, with care

Dormant users are a large, cheap pool: they already know you. A good win-back gives them a genuine reason to return, such as a new feature that fixes why they left, a new season, or a change in their life ("exam season is back"). It fails when it's just a discount or a nag. Before you build win-back campaigns, check *why* people went dormant; if they left because the product didn't work for them, bring them back only once it does. Otherwise you'll lose them a second time, and that second loss is usually permanent.

## Real-world examples (2023 onwards)

!!! example "Duolingo: choosing user growth over short-term revenue (Nov 2025)"
    **What happened.** In its Q3 2025 shareholder letter, Duolingo reported 50.5 million daily active users, up 36% year on year, and 135.3 million monthly active users, up 20%. Daily users growing faster than monthly users means more of the monthly base is using the app every day. In the same letter the company said it was shifting towards longer-term work, "prioritizing user growth over monetization" in the A/B tests it launches, and investing more in teaching quality ([SEC filing](https://www.sec.gov/Archives/edgar/data/1562088/000162828025049514/q3fy25duolingo9-30x25share.htm)).

    **The PM lesson.** Duolingo treats daily engagement as the engine of the business and is willing to say so publicly, even when it means slower revenue experiments. It also shows the value of a written tie-break rule: when a test helps revenue but hurts growth, teams know which way to lean.

!!! example "Swiggy: more users, lower frequency (FY26, reported Jul 2026)"
    **What happened.** Swiggy's average monthly transacting users rose 33.1% to 23.5 million in FY26, and more than 35% of transacting users used multiple Swiggy services. But average platform frequency fell to 4.07 orders per user per month, from 4.43 in FY25 and 4.48 in FY24 ([Inc42, Jul 2026](https://inc42.com/buzz/over-35-of-swiggy-users-try-multiple-services-but-order-frequency-slips/)). Inc42 read this as the many new users not ordering as often as existing ones; Swiggy pointed to a "cross-pollination effect" between services growing its user base.

    **The PM lesson.** Breadth (users trying more services) and growth (more users) can rise while average frequency falls. Before deciding engagement is "dropping", split frequency by cohort and by service. The fall could be healthy dilution from new users, or real weakening among loyal ones, and those need very different responses. Public numbers don't tell you which; internal cohort data would.

## Common mistakes

!!! warning "Common mistakes"
    - **Measuring at the wrong rhythm.** Using DAU for a monthly product, or MAU for a daily one, and drawing the wrong conclusion.
    - **Counting "opened the app" as active.** Define active by the core value action (lesson done, order delivered, payment made).
    - **Treating retention as one number.** Early, middle and late retention have different causes and fixes.
    - **Reaching for notifications first.** They are the easiest lever and the easiest to burn; fix value and timing before volume.
    - **Ignoring involuntary churn.** Failed renewals are users who wanted to stay. Fix payments before building save offers.
    - **Celebrating engagement that doesn't serve the user.** More minutes can mean confusion or compulsion, not value.
    - **Retaining by friction.** Hidden cancel flows and guilt-trip copy boost the metric briefly, damage trust and can break India's dark-pattern rules.
    - **Reading averages without cohorts.** Fast growth drags down averages even when nothing is broken.

## Common questions

**Is DAU/MAU (stickiness) a good engagement metric?**
It's a useful rough signal for daily products. For weekly or monthly products, it will look "low" even when things are healthy. Use it alongside the power user curve and at your natural frequency.

**What's a "good" retention rate?**
It depends on category, price and frequency. The most reliable signal is shape, not level: a cohort curve that flattens instead of sliding to zero (see [A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md)). Compare against your own past cohorts first, and published benchmarks for your category second.

**Should a retention team own notifications?**
Often yes, because notifications are a shared resource. One owner can set a budget per user per week, decide priorities between teams, and track opt-outs. Without an owner, every team sends "just one more".

**Is habit-forming design ethical?**
It can be. A habit that helps users reach their own goals (learning, saving, exercising) is good product work. A habit that serves only your metrics, especially for children or vulnerable users, is not. Ask whether users would thank you for the habit a year from now.

**How do retention and activation differ?**
Activation is the first moment of value; retention is coming back for more. In practice, early retention is mostly decided by activation, which is why the two teams work closely.

**How long before a retention change shows up?**
Early signals (day-1, day-7) show within a couple of weeks. Effects on 30- or 90-day retention take one to three months. Plan experiments and reviews to match.

## In the interview

!!! question "In the interview"
    Retention questions are very common in product sense, metrics and execution rounds. You may be asked to improve retention for a known app, to diagnose a drop in engagement, or to pick the right engagement metric.

    **Sample question:** "Our meditation app's 30-day retention has been flat for a year. How would you improve it?"

    **Outline of a strong answer:**

    1. **Clarify.** Which users (new or existing)? What's "active" (a session completed?) Any recent changes? What's the business model?
    2. **Set the natural frequency.** Meditation is ideally daily, but many people use it a few times a week, so measure weekly practice days as well as 30-day retention.
    3. **Split retention into windows and states.** Look at where users leak: never completing a first session, falling off in weeks 2–4, or lapsing after months.
    4. **Pick one leak with evidence.** For example: "Users who set a reminder time in week 1 retain much better; only a fifth do it."
    5. **Propose 2–3 solutions** for that leak (reminder setup in onboarding, short "busy day" sessions, a weekly streak instead of daily), and choose one with a reason.
    6. **Define metrics.** Primary: 30-day retention of new cohorts. Secondary: practice days per week. Guardrails: notification opt-outs, uninstalls, subscription cancellations.
    7. **Mention risks and ethics.** Avoid guilt-based copy; make cancelling easy.

    Strong candidates use the language of states and transition rates, separate voluntary and involuntary churn, and remember guardrails.

## Research happening now

!!! info "Research happening now"
    - **Time to value and "less is more" engagement (Mixpanel, February 2026).** Mixpanel's State of Digital Analytics benchmarks, based on more than 22 billion user actions across eight industries and four regions, report that early retention gaps are widening in e-commerce, payments and mobile gaming, that shorter time to value goes with compounding retention, and that AI and fintech products can show success through *falling* activity ([Mixpanel](https://mixpanel.com/blog/digital-analytics-benchmarks-2026)). *Status: industry report from Mixpanel customer data, not peer-reviewed; exact figures are in a gated report.*
    - **AI-written push notifications (arXiv, December 2025).** A team of researchers described *PushGen*, a system that uses a language model to write push notifications and a reward model to pick the best one, and reported it performs comparably to human-written notifications and runs at industrial scale ([arXiv:2512.14490](https://arxiv.org/abs/2512.14490v1)). It raises a PM question: if every message can be personalised cheaply, what stops volume from growing until users tune out? *Status: preprint, not peer-reviewed.*

## Try it yourself (25 minutes)

Pick an app you use at least weekly (food delivery, UPI, a learning app, a news app).

1. Write its **natural frequency** and a good definition of "active".
2. Map its **Hook**: internal trigger, action, variable reward, investment.
3. Name the **three retention windows** and one likely reason people leave in each.
4. Pick the **one transition** (new → current, current → current, at-risk → current, dormant → resurrected) you'd focus on, and say why.
5. Propose **one experiment** for it, with a primary metric and a guardrail.

??? success "Check your answer"
    Example for a food delivery app:

    - **Natural frequency:** a few times a month. **Active:** at least one delivered order in the month.
    - **Hook:** trigger "hungry and tired at 9 pm"; action: open and reorder; variable reward: offers and new restaurants; investment: saved addresses, favourites, membership.
    - **Windows:** early: first order arrives late or cold; middle: no routine forms beyond weekends; late: membership feels poor value, or a competitor is faster.
    - **Focus:** current → current (monthly users who stay monthly), because most orders come from repeat users.
    - **Experiment:** a one-tap "reorder your usual" on the home screen at the user's usual ordering time. Primary: orders per monthly user. Guardrails: cancellations, delivery time, complaints.

    Check yourself: did you define active by value, not app opens? Did you pick one transition, not "improve retention"? Does your guardrail protect users, not just revenue?

## How this connects

- [A8.5 Funnels, cohorts and retention curves](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md): how to measure retention properly; this chapter is how to improve it.
- [A10.2 Product-led growth and growth loops](02-product-led-growth-and-growth-loops.md): retained users power every growth loop; activation is the hinge.
- [A10.3 Pricing and monetisation](03-pricing-and-monetisation.md): the tension between charging more and keeping users.
- [A4.4 Product-market fit](../04-strategy-and-vision/04-product-market-fit.md): a flattening retention curve is the clearest sign of fit.
- [A9.1 A/B testing basics](../09-experimentation/01-a-b-testing-basics.md): how to prove a retention idea works, with guardrails.

## Go deeper

- **Book:** [*Hooked*](https://www.penguinrandomhouse.com/books/317898/hooked-by-nir-eyal/9781591847786) by Nir Eyal. The Hook Model in full, with many consumer examples.
- **Article:** [Duolingo: Meet the Growth Model](https://blog.duolingo.com/growth-model-duolingo/). Duolingo's own explanation of user states and why it focused on CURR.
- **Article:** [Duolingo: Improving the streak](https://blog.duolingo.com/improving-the-streak). A clear write-up of one retention experiment and its results.
- **Article:** [How Duolingo reignited user growth](https://lennysnewsletter.com/p/how-duolingo-reignited-user-growth) by Jorge Mazal on Lenny's Newsletter. A guest post on how Duolingo restarted growth, with sections on streaks, leaderboards and push notifications.
- **Podcast:** [Behind the product: Duolingo streaks](https://lennysnewsletter.com/p/behind-the-product-duolingo-streaks), Lenny's Podcast with Jackson Shuttleworth (Dec 2024). Lessons from 600+ streak experiments.
- **Article:** [The Power User Curve](https://andrewchen.com/power-user-curve/) by Andrew Chen. How to draw and read the L30 chart.
- **Article:** [Reforge: Retention + engagement, growth's silent killer](https://www.reforge.com/blog/retention-engagement-growth-silent-killer). Breadth vs depth and natural frequency.

## Key takeaways

- **Retention is breadth** (how many stay); **engagement is depth** (how much they do). Track both.
- Measure "active" by the **core value action** at your product's **natural frequency**.
- Split retention into **early, middle and late** windows; each has different causes and fixes.
- Model users as **states and transitions**. Improving how well you keep current users (CURR) is often the biggest lever.
- Habits form when a product reliably solves a recurring need: **trigger, action, variable reward, investment**.
- Treat notifications as a **budget**, streaks as a tool that needs a safety net, and **friction-based retention** as a trap (and, in India, a legal risk).
- Separate **voluntary and involuntary churn**, and read averages **by cohort** before you panic.

## Updates

*No updates yet.*
