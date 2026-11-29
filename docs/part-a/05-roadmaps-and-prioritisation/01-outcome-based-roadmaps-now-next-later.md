---
id: A5.1
title: "Outcome-based roadmaps: Now/Next/Later"
last_reviewed: 2026-11-30
---

# A5.1 Outcome-based roadmaps: Now/Next/Later

## In one line

A good roadmap shows the problems you'll solve and the results you expect, in rough order of time, with honest confidence levels, instead of a list of features with dates you can't keep.

## Why this matters

The roadmap is the document more people read than anything else a PM writes. Leaders use it to judge your strategy, sales uses it to make promises, and engineers use it to guess what's coming. A feature list with dates turns every one of those readers into a source of pressure to ship things on time, whether or not they work. An outcome-based roadmap keeps the conversation on what matters: which problems, why now, and how you'll know it worked.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Roadmap** | A shared picture of where the product is heading and in what rough order, used to align people. Not a project plan. |
| **Timeline roadmap** | The classic version: features on a calendar, often as bars across months or quarters (a Gantt-style chart). |
| **Outcome-based roadmap** | A roadmap whose items are problems to solve or results to achieve (a change in user behaviour), not features. |
| **Now / Next / Later** | Three time horizons instead of dates: being worked on, coming soon, and further out. More certain on the left, more open on the right. |
| **Theme** | A named group of related problems or opportunities, such as "make refunds painless". Themes sit on the roadmap; features sit under them. |
| **Initiative** | A bet the team will make to move an outcome. One theme can hold several initiatives. |
| **High-integrity commitment** | Marty Cagan's term for a date the team promises only after enough discovery to be confident. Rare, and kept. |
| **Confidence level** | A label showing how sure the team is about an item (for example high, medium, low). |

## The idea, simply

!!! tip "Analogy: planning a family road trip"
    Imagine driving from Bengaluru to Goa with your family. You could plan it like a train timetable: "Reach Chitradurga 9:40, Hubballi 12:15, Goa 5:30." Then a tyre punctures near Davanagere and the whole plan is "late". Everyone is stressed, and the plan no longer tells you anything useful.

    Or you could plan it the way experienced drivers do. **Now:** get out of the city before traffic and reach the highway. **Next:** lunch somewhere around Hubballi. **Later:** the ghat road into Goa, and we'll decide on the exact route based on weather. You still know where you're going and why. You're precise about the next hour and relaxed about the details far ahead, because you'll know more by then.

    The destination is the outcome. Now, Next and Later are the horizons. That's an outcome-based roadmap.

### 1. What a roadmap is for (and what it isn't)

A roadmap answers three questions for people outside the team:

1. **Where are we going?** (the vision and the outcomes)
2. **What are we working on, and in what order?** (the priorities)
3. **How sure are we?** (the confidence)

It is **not** a release plan, a sprint backlog or a contract. Those are delivery tools. They need dates, owners and task lists. A roadmap needs direction and order.

When teams mix the two, the roadmap turns into a promise list. Here's how the three documents differ:

| Document | Main question | Typical horizon | Unit | Audience |
|---|---|---|---|---|
| **Roadmap** | What problems, in what order, and why? | 3–12 months | Themes, outcomes, bets | Leaders, sales, partners, the team |
| **Release plan** | What ships when? | Weeks to a quarter | Releases, features | Engineering, marketing, support |
| **Backlog** | What do we build next? | Days to weeks | Stories, tasks | The team |

*Product Roadmaps Relaunched* (Lombardo, McCarthy, Ryan and Connors, 2017) puts it simply: a roadmap is a strategic communication tool about direction and value, not a list of output ([O'Reilly book page](https://www.oreilly.com/library/view/product-roadmaps-relaunched/9781491971710/)).

### 2. Why the classic timeline roadmap breaks

The timeline roadmap looks tidy. Features sit in neat bars across Q1, Q2, Q3. Leaders love it because it looks like certainty. The trouble is that the certainty is fake. Four things go wrong.

1. **Most ideas don't work as planned.** Discovery research keeps showing that a large share of ideas fail to deliver the value expected (see [A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)). A timeline locks you into ideas before you've tested them.
2. **Estimates far ahead are guesses.** A team can estimate next month's work fairly well. Work six months out depends on things nobody knows yet.
3. **Dates become the goal.** Once a date is public, the team is judged on hitting it, not on whether the feature moved anything. This is the build trap from [A2.4](../02-problem-discovery/04-outcomes-over-outputs-escaping-the-build-trap.md).
4. **Every delay looks like failure.** Changing a plan because you learned something is good practice. On a timeline, it looks like slipping.

| Timeline roadmap says… | What it really means | Outcome roadmap says instead… |
|---|---|---|
| "Wallet feature, Q2" | We guessed a solution and a date | "Now: cut failed payments at checkout (8% → 4%)" |
| "Chatbot, July" | Someone senior wants a chatbot | "Next: help users resolve refund questions without calling (contacts −30%)" |
| "Loyalty programme, Q4" | Placeholder for an idea | "Later: raise 90-day repeat rate among new users" |

### 3. The Now / Next / Later format

Janna Bastow, co-founder of ProdPad and Mind the Product, created the Now-Next-Later roadmap. She has written that she wanted a roadmap a stakeholder could read in about ten seconds, without false precision ([ProdPad](https://www.prodpad.com/blog/invented-now-next-later-roadmap/)). In a reply on that post she says the first version, sketched in 2012, used the labels "Current / Near term / Future", and an early customer suggested the shorter words that stuck.

The three columns mean:

| Column | What's in it | Level of detail | Confidence |
|---|---|---|---|
| **Now** | Work the team is actively doing | Clear problem, chosen solution, defined scope | High |
| **Next** | What follows once "Now" is done | Clear problem, a few possible solutions, light scope | Medium |
| **Later** | Known problems worth solving one day | Problem only; solutions are open | Low |

Two details make the format work.

- **Detail fades from left to right.** "Now" cards are well specified. "Later" cards are just problem statements. That's honest: you'll know more by the time you get there.
- **Columns don't have to be the same size.** It's fine to have three items in Now and twelve in Later. Bastow also advises that each team agree what its horizons mean in practice (for example Now = this six weeks), because "a horizon with no shared definition just becomes a vaguer timeline" ([ProdPad](https://www.prodpad.com/blog/invented-now-next-later-roadmap/)).

```mermaid
flowchart LR
    N["NOW<br/>~next 6 weeks<br/>problem + solution<br/>high confidence"] --> X["NEXT<br/>~1–3 months<br/>problem + options<br/>medium confidence"]
    X --> L["LATER<br/>~3–12 months<br/>problem only<br/>low confidence"]
    L -. "learning moves cards<br/>left, right or off" .-> N
```
<p class="caption">Cards move leftwards as they get closer and better understood. Learning can also push a card back, or remove it altogether. That's the format working, not failing.</p>

### 4. What goes on a card: problems and outcomes, not features

The biggest shift isn't the three columns. It's what you write on each card. Bastow's advice is to "prioritize problems, not ideas": log the problem first, then attach ideas and experiments to it ([ProdPad](https://www.prodpad.com/blog/invented-now-next-later-roadmap/)).

A good card has five parts:

1. **Problem or opportunity:** who struggles with what, in plain words.
2. **Outcome:** the behaviour change you expect, with a from → to number if you have one (see the outcome statements in [A2.4](../02-problem-discovery/04-outcomes-over-outputs-escaping-the-build-trap.md)).
3. **Link to an objective:** which company goal or OKR it serves ([A4.3](../04-strategy-and-vision/03-okrs-and-goal-setting.md)).
4. **Current bets:** the ideas or experiments you're trying (only for Now and maybe Next).
5. **Confidence:** high, medium or low.

| Feature card (avoid) | Outcome card (use) |
|---|---|
| "Build a referral programme" | "New users in Tier-2 cities rarely invite friends. Outcome: invites per new user 0.1 → 0.3. Bets: referral reward test, WhatsApp share sheet." |
| "Add dark mode" | "Night-time readers drop off after 10 pm. Outcome: late-night session length +15%. Bets: dark mode, larger fonts." |
| "Launch order tracking v2" | "Customers call support to ask where orders are. Outcome: 'where is my order' contacts −40%. Bets: proactive SMS, live map." |

Notice that the outcome card leaves room to change the solution. If the referral reward test flops, you try another bet under the same card. The roadmap doesn't change, because the problem hasn't.

### 5. Themes: grouping problems so the roadmap tells a story

A roadmap with 30 separate cards is hard to read. Grouping cards into **themes** makes it readable. A theme is a customer need or business area, such as "trust in payments" or "first-week success".

*Product Roadmaps Relaunched* lists five primary components every roadmap needs ([O'Reilly, chapter 2](https://www.oreilly.com/library/view/product-roadmaps-relaunched/9781491971710/ch02.html)):

1. **Product vision:** where you're going ([A4.1](../04-strategy-and-vision/01-vision-and-mission.md)).
2. **Business objectives:** the measurable goals the roadmap serves.
3. **Themes:** the customer needs or problems you'll address.
4. **Timeframes:** broad horizons rather than exact dates.
5. **Disclaimer:** a plain note that the roadmap can and will change.

It adds optional **secondary** components for readers who need more: features and solutions, confidence, stage of development, target customers and product areas. The point is that features are optional extras, not the core.

### 6. Where the roadmap sits in the strategy stack

A roadmap is the bridge between strategy and the backlog. If the layers above it are weak, no format will save it.

```mermaid
flowchart TD
    V["Vision: where we're going<br/>(A4.1)"] --> S["Strategy: the few bets that get us there<br/>(A4.2)"]
    S --> O["Objectives / OKRs: outcomes this quarter<br/>(A4.3)"]
    O --> R["Roadmap: problems & themes<br/>in Now / Next / Later"]
    R --> B["Backlog: stories & tasks<br/>(A5.3, A7.2)"]
    D["Discovery: what we learn<br/>(A2.1)"] -.-> R
```
<p class="caption">The roadmap translates strategy into an order of problems. Discovery feeds it from the side, which is why it must be allowed to change.</p>

You can check this with one question: **"Can every card on the roadmap be traced to an objective?"** If a card can't, either the objective is missing or the card shouldn't be there.

### 7. Roadmaps change, and that's the point

An outcome roadmap is a living document. Three things move cards:

- **Learning from discovery:** an experiment shows a problem is smaller than you thought, so it moves to Later or off the board.
- **Results:** an outcome is reached, so the card leaves Now and the next one moves up.
- **The world changes:** a competitor launches, a regulator sets a deadline, a new AI model makes a hard thing easy.

The goal isn't a roadmap that never changes. It's one that changes **for stated reasons**, with a short changelog so readers can see why. "We moved 'smart reorder' from Next to Later because the test showed only 4% of users reorder the same basket" builds trust. A silent change destroys it.

## Framework(s)

### Now-Next-Later roadmap (Janna Bastow, ProdPad, first sketched 2012)

Source: [Why I invented the Now-Next-Later roadmap (ProdPad)](https://www.prodpad.com/blog/invented-now-next-later-roadmap/) and [ProdPad's glossary entry](https://www.prodpad.com/glossary/now-next-later-roadmap/).

**Steps:**

1. **Start from objectives.** List the 2–4 objectives or OKRs the product serves this year.
2. **Gather problems, not features.** Pull problems from discovery, data, support and sales. Rewrite every feature request as the problem behind it.
3. **Group into themes.** Cluster related problems under 3–6 themes.
4. **Agree what the horizons mean.** For example Now = current six weeks, Next = the following quarter, Later = beyond.
5. **Place cards by priority and readiness.** The most valuable, best-understood problems go in Now. Use a prioritisation method to order them ([A5.2](02-prioritisation-frameworks-rice-ice-moscow-kano.md)).
6. **Write outcomes and confidence on each card.** Add bets only where you have them.
7. **Add the disclaimer and a changelog.**
8. **Review on a rhythm.** Update monthly; re-plan with leaders quarterly.

**When to use:** most product teams, most of the time. It works especially well where uncertainty is high: new products, AI features, consumer apps.

**When not to (or not alone):** when real external dates exist, such as a regulatory deadline, a festival-season launch, or a contract with a customer. Keep Now-Next-Later for the direction, and add those few dated items as explicit commitments (see below).

### Theme-based roadmap (Lombardo, McCarthy, Ryan and Connors, 2017)

Source: [*Product Roadmaps Relaunched*](https://www.oreilly.com/library/view/product-roadmaps-relaunched/9781491971710/).

Organise the roadmap around customer needs ("themes") tied to business objectives, using broad timeframes and a disclaimer. Features appear only as optional detail. It fits neatly with Now-Next-Later: themes become rows, horizons become columns.

**When to use:** larger products with several teams, where leaders need to see how work maps to goals.

**When not to:** a tiny team with one goal may not need themes at all. A simple list of three problems in priority order is enough.

### Product vision + strategy + team objectives + high-integrity commitments (Marty Cagan, SVPG)

Source: *Inspired* (2nd ed., 2017), in the chapter "The Alternative to Roadmaps", and the SVPG article [Team Objectives – Commitments](https://svpg.com/team-objectives-commitments) (March 2020).

Cagan argues that most roadmaps are lists of features and dates that set teams up to fail. His alternative is to give each team a clear vision, a strategy and **objectives** (problems to solve, measured by key results). Then, only where a real deadline exists, the team makes a **high-integrity commitment**. It does enough discovery first to know the solution is valuable, usable, feasible and viable, so it can estimate with confidence. Cagan writes that these commitments should be "the exception and not the rule" ([SVPG](https://svpg.com/team-objectives-commitments)).

**When to use:** empowered product teams with outcome goals ([A0.2](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md)).

**When not to:** companies still run as feature teams may need a transition step. A Now-Next-Later roadmap with outcome cards is often that step.

## Diagram

![A wireframe of a Now/Next/Later roadmap board with three columns, theme rows, outcome cards with confidence labels, and a dated commitment marker](../../assets/A5.1/now-next-later-board.svg)
<p class="caption">Notice how the cards get shorter from left to right: Now has a bet and a target, Later has only a problem. The one dated item is flagged as a commitment, not hidden among guesses.</p>

## Worked example

You're the new PM for a bus-ticketing app. It sells intercity bus tickets across South and West India and earns a commission on each booking. Your head of product hands you last year's roadmap: 14 features in bars across four quarters. Only 5 of the 14 shipped on time, and nobody can say which ones moved the business. Your job: rebuild it as an outcome-based Now/Next/Later roadmap.

**Step 1: Start from the objectives.** The company has two goals this year:

- **O1:** grow repeat bookings (the business is spending heavily to acquire users who book once and vanish)
- **O2:** cut the cost of support

**Step 2: Find the outcomes and baselines.** You pull the numbers with your analyst.

| Metric | Baseline | Where it comes from |
|---|---|---|
| First-time bookers per quarter | 3,00,000 | Bookings data |
| % who book again within 90 days (repeat rate) | 22% | Cohort table ([A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md)) |
| Extra trips per repeat customer per year | 2.5 | Cohort table |
| Net commission per trip | ₹60 | Finance |
| "Where's my refund?" contacts per month | 45,000 | Support tool |
| Cost per support contact | ₹35 | Support finance |

**Step 3: Turn the old features into problems.** You go through the 14 features and ask "what problem was this meant to solve?"

| Old feature | Problem behind it | Theme |
|---|---|---|
| Wallet | Refunds take 5–7 days to reach the bank, so users don't trust cancelling | Refund trust |
| Refund tracker | Users can't see refund status, so they call | Refund trust |
| Loyalty points | New users have no reason to come back | Second trip |
| Saved passengers | Re-entering details for family is slow | Second trip |
| Live bus tracking | Users at the pickup point don't know if the bus is late | Trip-day confidence |
| Chatbot | Too many support calls (no specific problem stated) | *(needs discovery)* |
| 8 others | Mixed; 3 had no clear problem at all | Dropped or parked |

Three features had no problem anyone could name. They come off the roadmap. That alone frees roughly a fifth of last year's planned capacity.

**Step 4: Size each theme's prize** ("what is it worth?").

- **Second trip (O1).** Target: repeat rate 22% → 28%. That's 6 points × 3,00,000 = **18,000 extra repeat customers per quarterly cohort**. Each brings 2.5 trips × ₹60 = ₹150 a year. So each cohort adds about ₹27 lakh a year; four cohorts a year add about **₹1.08 crore a year** once the change is in place.
- **Refund trust (O2, and it helps O1).** Target: refund contacts −40%. That's 18,000 fewer contacts a month × ₹35 = ₹6.3 lakh a month, or about **₹75 lakh a year** in support cost. Users who trust refunds may also book again more readily, but you don't count that yet, because you have no evidence.
- **Trip-day confidence.** No baseline yet. You park it in Later until you've measured how often late buses cause complaints.

**Step 5: Place the cards.**

| Horizon | Card (problem → outcome) | Current bets | Confidence |
|---|---|---|---|
| **Now** | Refund status is invisible → refund contacts 45k → 27k/month | Refund status page + proactive SMS at each step | High |
| **Now** | New users don't book a second trip → 90-day repeat rate 22% → 25% (first step) | Saved passengers; "book return trip" prompt on the ticket | Medium |
| **Next** | Refunds are slow → median refund time 6 days → 1 day | Instant refund to UPI (needs payment-partner work) | Medium |
| **Next** | Repeat rate 25% → 28% | Route reminders before festivals; first-repeat-trip offer test | Low–medium |
| **Later** | Users at pickup don't know if the bus is late | Problem only; needs operator GPS data | Low |
| **Later** | Support volume overall | Discovery first: what are the top 5 reasons people call? | Low |

Notice what happened to the chatbot. It became a discovery question under "support volume", because nobody yet knows which contacts it could solve.

**Step 6: Mark the one real date.** The payment partner has told you its instant-refund API goes live for merchants on 1 March, and your festive marketing campaign for Holi starts on 10 March. That's a real external deadline. After a two-week feasibility spike with engineering, the team makes one **high-integrity commitment**: instant UPI refunds live by 8 March. It's marked separately on the roadmap with a date. Everything else stays dateless.

**Step 7: Compare old and new.**

| | Old timeline roadmap | New outcome roadmap |
|---|---|---|
| Items | 14 features | 6 problem cards in 3 themes |
| Dates | 14 | 1 (a commitment) |
| Items tied to an objective | Unclear | 6 of 6 |
| Value estimate | None | ~₹1.08 crore/yr (repeat) + ~₹75 lakh/yr (support), stated as targets |
| What counts as success | "Shipped on time" | Repeat rate and refund contacts moved |

**Step 8: Set the rhythm.** You review the roadmap with the team every two weeks, update it for stakeholders monthly with a three-line changelog, and re-plan with leadership each quarter alongside the OKRs.

**What is it worth?** Together the two themes aim at roughly **₹1.8 crore a year** in extra commission and saved support cost. Those are targets, not promises. If the "book return trip" prompt doesn't lift repeat rate in four weeks, you swap the bet and keep the card. The roadmap stays the same; the solution changes.

## Going deeper: nuances and trade-offs

### 1. When dates are real: deadlines vs guesses

Outcome roadmaps don't ban dates. They ban *fake* dates. Some dates are real and should be on the roadmap:

- **Regulatory deadlines:** a central bank, payments network or data-protection rule that takes effect on a fixed day (see [B4.3](../../part-b/04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md) for how AI and data laws create these).
- **Seasonal moments:** Diwali, the IPL, exam results, a Big Billion Days-style sale. Missing the window means waiting a year.
- **Contracts and partners:** a B2B customer's go-live, a partner's API launch.
- **Dependencies between teams:** a platform team promising a capability another team needs, which Cagan names as a classic case ([SVPG](https://svpg.com/team-objectives-commitments)).

The test is simple: **"What actually happens if this slips by two weeks?"** If the answer is "someone is disappointed", it's a guess dressed as a deadline. If the answer is "we break the law" or "we miss Diwali", it's real. Make real dates high-integrity commitments: do discovery first, estimate with engineers, and track them separately.

### 2. One roadmap, different views for different readers

Different people need different things from the same roadmap.

| Reader | What they need | What to show |
|---|---|---|
| **Leadership** | Is the plan aimed at our goals? | Themes, outcomes, objectives, big bets, risks |
| **Sales and customer success** | What can I tell customers? | Problems being solved, broad horizons, no dates except commitments |
| **Engineering and design** | What's coming so we can plan? | Now and Next in detail, dependencies, technical bets |
| **Customers (if public)** | Are you working on my problem? | Problems in plain language, Now/Next/Later, a disclaimer |

Keep **one source of truth** and produce views from it. Separate roadmaps for each audience drift apart within weeks, and then someone quotes the wrong one.

### 3. B2B and the sales-promise problem

B2B products face extra pressure. A big prospect asks "will you have SSO by June?" and a salesperson wants a yes. If the roadmap has dates, they'll be quoted in contracts.

What experienced B2B PMs do:

- **Share problems and horizons, not dates.** "Enterprise sign-in is in Next" is honest. "June" isn't, unless it's a commitment.
- **Make a few commitments deliberately.** If a large deal really depends on a feature, treat it as a high-integrity commitment, with discovery and an estimate first, and accept the trade-off openly.
- **Give sales a clear script** and a contact for exceptions, rather than leaving them to guess.
- **Use the disclaimer every time.** *Product Roadmaps Relaunched* includes it as a primary component, not fine print ([O'Reilly, chapter 2](https://www.oreilly.com/library/view/product-roadmaps-relaunched/9781491971710/ch02.html)).

### 4. How roadmaps change with company stage

| Stage | What the roadmap looks like | Typical mistake |
|---|---|---|
| **Pre-product-market fit** | A short list of problems and experiments; Now is two to four weeks | Planning a year of features before you know what works ([A4.4](../04-strategy-and-vision/04-product-market-fit.md)) |
| **Growing startup** | Now/Next/Later with 3–5 themes linked to OKRs | Letting the loudest customer set the roadmap |
| **Scale-up, many teams** | One roadmap per team, rolled up into a product-area view; dependencies flagged | Each team's roadmap uses different horizons, so the roll-up is meaningless |
| **Large enterprise** | Portfolio roadmaps by business line, with formal commitments to partners and regulators | Timeline roadmaps return because finance budgets by project |

At large companies, annual budgeting often pulls teams back to timeline roadmaps. A practical compromise is to budget by **team and theme**, not by feature. Then the money stays steady while the solutions change.

### 5. Public roadmaps: trust vs flexibility

Some companies publish their roadmaps. GitHub launched a [public roadmap](https://github.blog/news-insights/product-news/announcing-the-github-public-roadmap/) in July 2020 as a [GitHub repository](https://github.com/github/roadmap), so customers can see what's planned and when it might ship. Many SaaS tools offer public "ideas and roadmap" boards.

| Benefit | Cost |
|---|---|
| Customers feel heard; fewer "is this coming?" tickets | Every public item becomes a promise in customers' eyes |
| Feedback on priorities before you build | Competitors can see your direction |
| Builds a reputation for openness | Removing an item looks like breaking a promise |

If you go public, show problems and horizons, keep the disclaimer prominent, and post a short note whenever something moves. Never publish dates you wouldn't defend as commitments.

### 6. Roadmap theatre and how to spot it

Some teams adopt the Now/Next/Later format but keep the old habits. Watch for these signs:

- **Every card is still a feature**, just without a date ("Now: wallet").
- **Horizons are secretly quarters** ("Next" means Q2, and leadership tracks it that way).
- **Nothing ever moves** to Later or off the board. A roadmap that never drops an item isn't learning.
- **Outcomes are written but never checked.** Nobody looks at whether the repeat rate actually moved.
- **The roadmap is rebuilt from scratch each quarter**, so there's no history of why things changed.

The fix is the same in each case: attach a measurable outcome to every card, and review those outcomes on a fixed rhythm with the people who set the goals.

### 7. AI products and the speed trap

AI tools make building faster, which makes output-based roadmaps more tempting and more dangerous. Atlassian's [State of Product 2027](https://www.atlassian.com/software/jira/product-discovery/resources/state-of-product-2027) report says AI helps teams ship faster, but customers don't see value any sooner. In [SD Times' coverage](https://sdtimes.com/product-development/product-teams-share-their-thoughts-on-ai-work-in-new-atlassian-state-of-product-2007-report/) (October 2026), 80% of respondents said they ship faster. More output doesn't mean more outcome.

AI features also add their own uncertainty to a roadmap:

- **Quality is a percentage, not a yes/no** ([B0.1](../../part-b/00-foundations/01-what-makes-ai-products-different.md)). "Ship the AI assistant" is meaningless; "AI resolves 40% of refund questions with under 2% wrong answers" is a card.
- **Feasibility often isn't known until you run evals** ([B3.1](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md)). Keep AI bets at low or medium confidence until the eval results are in.
- **New model releases can move Later items into Now overnight**, or make a planned feature pointless. Review AI roadmaps more often.

### 8. How experienced PMs actually use the roadmap

- They **write the "why now" for each Now card** in one sentence, so anyone can challenge it.
- They **keep Now small**: usually no more than one or two cards per team, so work actually finishes.
- They **say no on the roadmap**, by listing a few things they're deliberately not doing this half ([A5.3](03-managing-the-backlog-and-saying-no.md)).
- They **use the roadmap in conversation**, not as a slide to present once. The value is in the discussion about order and trade-offs.
- They **keep a short changelog** under the roadmap, so trust grows each time a change is explained.

## Real-world examples (2023 onwards)

!!! example "Apple, March 2025: the cost of announcing features before they're ready"
    At its developer conference in June 2024, Apple showed a more personal Siri that could understand your personal context and take action inside and across apps. On 7 March 2025, Apple said these features would "take us longer than we thought to deliver" and that it expected to roll them out "in the coming year" ([TechCrunch](https://techcrunch.com/2025/03/07/ai-powered-more-personalized-siri-is-delayed/)). In February 2026, the first iOS 26.4 beta still arrived without them ([MacRumors](https://www.macrumors.com/2026/02/17/ios-26-4-no-new-siri-features/)).

    **PM lesson:** a public demo of an AI feature is a dated commitment, whatever the slide says. Apple announced a solution before its quality was proven. The outcome-roadmap way would have been to share the problem publicly ("Siri should understand your context") and announce the solution only once evals showed it worked. For AI features especially, confidence should be earned in testing before it's spent in public.

!!! example "Ola Electric, 2025: public delivery dates that kept moving"
    Ola Electric unveiled its Roadster series of electric motorcycles at its annual event in August 2024. In April 2025, the company told stock exchanges that Roadster X deliveries would start that month. On 30 April it said deliveries would now begin in May 2025, with no clear reason given ([Inc42](https://inc42.com/?p=512067); [BikeDekho](https://www.bikedekho.com/news/ola-roadster-x-deliveries-delayed-once-again-17970)). The delay came while regulators were questioning the company's February sales numbers, which had included 1,395 Roadster X bookings. Its shares were down more than 43% for the year ([Inc42](https://inc42.com/?p=512067)).

    **PM lesson:** once a date reaches customers and investors, every slip costs trust, and counting promises as progress makes it worse. Hardware has more real deadlines than software, but the rule is the same: commit publicly only to dates you've earned through enough testing and certification work, and report progress in outcomes customers can see (bikes delivered), not bookings.

## Common mistakes

!!! warning "Watch out for"
    - **Renaming quarters as Now/Next/Later.** If "Next" still means "Q2 or you're late", nothing has changed.
    - **Feature cards with no problem or outcome.** The roadmap can't adapt if the card *is* the solution.
    - **Too much in Now.** Ten Now items means nothing finishes. Keep it to what the team can actually work on.
    - **No link to objectives.** Cards that can't be traced to a goal are opinions with a place on a slide.
    - **Silent changes.** Moving cards without a note destroys trust faster than missing a date.
    - **Different roadmaps for different audiences.** They drift apart and someone quotes the wrong one.
    - **Hiding real deadlines.** Regulatory and seasonal dates do exist. Mark them as commitments instead of pretending they don't.
    - **Never checking outcomes.** Writing "+15%" on a card is pointless if nobody measures it after launch.

## Common questions

**Does an outcome roadmap mean we never give dates?**
No. It means dates are rare and earned. Use dates for real deadlines, after discovery and an engineering estimate, and treat them as high-integrity commitments.

**My CEO wants a timeline. What do I do?**
Start by asking what decision the timeline is for: budget, a launch, a board meeting? Often a Now/Next/Later view plus two or three committed dates answers the real need. Show it side by side with the old version once, using a case like the worked example above.

**How far ahead should "Later" go?**
Usually 6–12 months. Beyond that, the vision does the job ([A4.1](../04-strategy-and-vision/01-vision-and-mission.md)). If "Later" has 40 cards, it's become a wish list; trim it to the problems you'd really pick up next.

**How is the roadmap different from OKRs?**
OKRs say what outcomes matter this quarter. The roadmap shows which problems you'll tackle, in what order, to reach those outcomes and the ones after. Each Now card should serve an OKR ([A4.3](../04-strategy-and-vision/03-okrs-and-goal-setting.md)).

**Which tool should I use?**
Any tool works: a slide, a spreadsheet, a whiteboard or a roadmap tool like ProdPad, Productboard or Jira Product Discovery. The content matters far more than the software. Pick whatever your stakeholders will actually open.

**How often should it change?**
Cards in Now change when bets succeed or fail, which might be every few weeks. Themes should be stable for a quarter or more. If themes change every month, the strategy is unclear ([A4.2](../04-strategy-and-vision/02-good-strategy-vs-bad-strategy-the-kernel.md)).

## In the interview

!!! question "In the interview"
    **How it's tested:** roadmap questions appear in product strategy and execution rounds. Interviewers check whether you think in problems and outcomes, how you handle stakeholders who want dates, and how you trade off competing goals.

    **Sample question:** *"You've just joined as PM for a food-delivery app's restaurant-partner app. Build a roadmap for the next 12 months."*

    **Outline of a strong answer:**

    1. **Clarify the goal:** what does the company want from restaurant partners this year: more restaurants, better uptime, faster order acceptance, more ad revenue?
    2. **Name the users and their problems:** small restaurant owners (missed orders during rush hour, confusing payouts), chains (multi-outlet management).
    3. **Pick 2–3 themes linked to objectives:** for example "never miss an order", "payout clarity", "grow sales with ads".
    4. **Lay out Now/Next/Later with outcomes:** Now: order-missed rate 6% → 3%; Next: payout-related tickets −50%; Later: ad adoption among small restaurants.
    5. **Show confidence and what you'd learn first:** which bets are tested and which need discovery.
    6. **Handle dates:** name any real deadline (a festival season, a regulatory change) and treat it as a commitment.
    7. **Say how you'd review it:** monthly updates, quarterly re-plans, outcomes checked after each launch.

    Interviewers listen for problems before features, measurable outcomes, a clear order with reasons, and a realistic view of uncertainty.

    **A common follow-up:** *"Sales says a big client will sign only if feature X ships by June. What do you do?"* A strong answer explores the client's real problem, checks whether X solves it, sizes the deal against what you'd delay, and if it's worth it, makes a deliberate commitment after an estimate, rather than a hopeful yes.

## Research happening now

!!! info "Research happening now"
    - **Faster shipping, not faster value (Atlassian, October 2026).** Atlassian's [State of Product 2027](https://www.atlassian.com/software/jira/product-discovery/resources/state-of-product-2027) surveyed about 1,000 product professionals. It reports that 86% agree deciding what to build matters more than ever, and that AI is helping teams ship faster without customers seeing value sooner ([SD Times summary](https://sdtimes.com/product-development/product-teams-share-their-thoughts-on-ai-work-in-new-atlassian-state-of-product-2007-report/)). *Status: vendor survey; full report gated, not peer-reviewed.*
    - **Engineers left out of roadmapping (Atlassian, September 2025).** The first edition, State of Product 2026, surveyed over 1,000 product professionals in the US and Europe. It found that 80% of teams don't involve engineers in ideation, problem definition or roadmap creation, and 49% say they lack time for strategic planning and roadmap work ([Mind the Product summary](https://www.mindtheproduct.com/inside-atlassians-state-of-product-2026-key-takeaways/)). *Status: vendor survey, not peer-reviewed.*
    - **Prioritisation overridden from above (ProductPlan, 2026).** ProductPlan's [State of Product Management Report 2026](https://www.productplan.com/ebooks/the-state-of-product-management-report-2026), based on 250 product leaders, claims on its landing page that over 60% of prioritisation frameworks are overridden by leadership escalations. *Status: vendor report; figure from marketing copy, not independently checked.*

## Try it yourself (25 minutes)

Take any product you know well: your own, or a public app like a UPI app or a news app. Write down five features you'd expect to see on its roadmap. Then:

1. Rewrite each feature as the **problem** behind it.
2. Group the problems into **2–3 themes**.
3. Give each card an **outcome** (metric, from → to) and a **confidence** level.
4. Place the cards in **Now, Next and Later**, with at most two in Now.
5. Identify any item that has a **real** deadline, and explain why it's real.

??? success "Check your answer"
    Check your roadmap against this list:

    - Every card starts with a user or business **problem**, not a solution.
    - Every card has a **measurable outcome**, or says "needs discovery" if you don't have a baseline yet.
    - **Now** has at most two cards, each with a bet and high or medium confidence.
    - **Later** cards are problems only, with low confidence.
    - Each card links to a **theme**, and each theme to a goal.
    - Any dated item passes the test "what happens if this slips two weeks?" with a real consequence.
    - You have a one-line **disclaimer**: "This roadmap shows our current priorities and will change as we learn."

    Example (UPI app): Feature "spending insights" → problem "users don't know where their money goes each month" → theme "money confidence" → outcome "monthly users who view a spending summary 5% → 15%" → Next, medium confidence.

## How this connects

- [A4.3 OKRs and goal setting](../04-strategy-and-vision/03-okrs-and-goal-setting.md): the outcomes every roadmap card should serve.
- [A2.4 Outcomes over outputs](../02-problem-discovery/04-outcomes-over-outputs-escaping-the-build-trap.md): why feature-and-date roadmaps lead to the build trap, and how to write outcome statements.
- [A5.2 Prioritisation frameworks](02-prioritisation-frameworks-rice-ice-moscow-kano.md): how to decide the order of cards within and across columns.
- [A5.3 Managing the backlog and saying no](03-managing-the-backlog-and-saying-no.md): how roadmap cards turn into backlog items, and how to keep requests off the roadmap.
- [A2.1 Continuous discovery](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md): the source of the learning that moves cards between columns.

## Go deeper

- **Book:** [*Product Roadmaps Relaunched*](https://www.oreilly.com/library/view/product-roadmaps-relaunched/9781491971710/) by C. Todd Lombardo, Bruce McCarthy, Evan Ryan and Michael Connors. The most complete guide to theme-based, outcome-focused roadmaps and how to get buy-in for them.
- **Book:** [*Inspired*](https://svpg.com/books/product-is-hard-svpg-box-set) by Marty Cagan. See the chapter "The Alternative to Roadmaps" for the case against feature roadmaps and the idea of high-integrity commitments.
- **Article:** [Why I invented the Now-Next-Later roadmap](https://www.prodpad.com/blog/invented-now-next-later-roadmap/) by Janna Bastow (ProdPad). The origin story and practical rules from the format's creator.
- **Article:** [The birth of the modern roadmap](https://www.prodpad.com/blog/the-birth-of-the-modern-roadmap/) (ProdPad). How roadmaps moved from timelines to horizons.
- **Article:** [Team Objectives – Commitments](https://svpg.com/team-objectives-commitments) by Marty Cagan. When and how to make the rare dated promise.
- **Podcast:** [Mapping Out Now, Next, and Later with Janna Bastow](https://melissaperri.substack.com/p/mapping-out-now-next-and-later-with-332) on Melissa Perri's *Product Thinking*. An episode on using the format in practice, from its creator.
- **Example:** [GitHub public roadmap](https://github.com/github/roadmap). A real public roadmap you can browse to see how a large company presents direction to customers.

## Key takeaways

- A roadmap is a **communication tool about direction and value**, not a project plan or a promise list.
- **Now / Next / Later** replaces fake dates with honest horizons: detail and confidence fade from left to right.
- Put **problems and outcomes on cards**, not features. Solutions are bets that can change under the same card.
- Group cards into **themes** and trace every card to an **objective**.
- Keep **dates for real deadlines** only, and make them high-integrity commitments after discovery.
- Change the roadmap **for stated reasons**, with a short changelog. Learning is the point.
- AI makes shipping faster, not value faster. **Measure outcomes**, not output.

## Updates

*No updates yet.*
