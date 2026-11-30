---
id: A5.3
title: "Managing the backlog and saying no"
last_reviewed: 2026-12-01
---

# A5.3 Managing the backlog and saying no

## In one line

A backlog is a short, ordered list of options, not a warehouse of promises; keeping it small and honest, and saying a clear, kind "no" to most requests, is how a team protects its focus.

## Why this matters

Every product team gets far more requests than it can build: from customers, sales, support, leaders, and its own engineers. Where do they all go? Usually into the backlog. And if nobody manages it, the backlog grows into hundreds or thousands of items that nobody reads.

A messy backlog quietly costs you. Planning meetings drag. Important problems hide under old ideas. Stakeholders think "it's in the backlog" means "it's coming". This chapter shows you how to keep a backlog useful, and how to say no in a way that keeps trust, because saying no well is one of the most important (and least taught) PM skills.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Backlog** | The team's ordered list of work it *might* do next: features, fixes, improvements, experiments. |
| **Backlog item** | One entry in that list, often written as a user story, bug or task. |
| **Refinement (grooming)** | Regular time spent clarifying, splitting, estimating and re-ordering upcoming items. |
| **Triage** | Quickly sorting new incoming requests: what is it, is it a duplicate, and roughly when (if ever) will we act? |
| **DEEP** | A checklist for a healthy backlog: Detailed appropriately, Estimated, Emergent, Prioritised. |
| **Stale item** | An item nobody has touched for months. Its context is probably out of date. |
| **Backlog bankruptcy** | Closing or archiving most of a backlog at once and starting fresh. |
| **WIP (work in progress) limit** | A cap on how many things a team works on at the same time. |

## The idea, simply

!!! tip "Analogy: the family fridge"
    Picture the fridge at home. Every day, someone puts in a small steel dabba of leftovers: a bit of sabzi, half a bowl of dal, some chutney "for later". Adding is easy. Nobody ever takes anything out.

    After a month, you open the fridge and can't find the fresh milk. Half the dabbas are spoiled. Cooking dinner takes twice as long because you have to dig through everything first. Someone finally does the big clean-out, throws away most of it, and nobody misses any of it.

    A backlog behaves exactly like that fridge. Adding an item feels free. But every item kept costs a little attention, and old items quietly go bad. The fix is the same as at home: **put in less, check regularly, throw out without guilt.**

### 1. What a backlog is, and what it isn't

The [Scrum Guide (2020)](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf) describes the product backlog as "an emergent, ordered list" of what's needed to improve the product. Two words matter:

- **Emergent:** it keeps changing as you learn. It's never "done".
- **Ordered:** items have a sequence. The top is clear and ready; the bottom is rough.

It helps to separate three things people often mix up (see also [A5.1](01-outcome-based-roadmaps-now-next-later.md)):

| | Roadmap | Backlog | Release plan |
|---|---|---|---|
| **Answers** | Which problems and outcomes, roughly when? | Which pieces of work, in what order? | What ships in this release, on what date? |
| **Audience** | Leaders, stakeholders, customers | The product team | Team, support, marketing |
| **Detail** | Low | Medium to high at the top, low at the bottom | High |
| **Is it a promise?** | Direction, not dates | **No.** It's a list of options | Yes, for the near term |

The most important line in that table: **a backlog is not a promise.** An item in it means "we've noted this", not "we'll build this". Much stakeholder frustration comes from people believing otherwise.

### 2. Why backlogs bloat

Backlogs grow for understandable reasons:

| Reason | What happens |
|---|---|
| **Adding is free, deleting feels rude** | "Let's just log it" is easier than "we won't do this". |
| **It's a place to park conflict** | Putting a request "in the backlog" avoids saying no in the meeting. |
| **Many sources** | Support, sales, users, leaders and engineers all add, but only the PM removes. |
| **Fear of losing ideas** | "What if we need it later?" |
| **Tools make it easy** | Ticketing tools let anyone create items with one click. |

And bloat has real costs:

- **Attention cost:** every refinement meeting re-reads items that will never be built.
- **Hidden priorities:** the important item 312 is lost among 1,000 others.
- **False hope:** a customer told "it's in the backlog" two years ago is still waiting.
- **Stale context:** an item written 18 months ago describes an old screen, old users and an old strategy.
- **Morale:** a list that only grows makes a team feel permanently behind.

Basecamp's *Shape Up* puts it bluntly: "Backlogs are a big weight we don't need to carry" ([Shape Up, Bets not backlogs](https://basecamp.com/shapeup/2.1-chapter-07)).

### 3. A healthy shape: detailed at the top, rough at the bottom

Agile coach Mike Cohn of Mountain Goat Software describes a good backlog as **DEEP** ([Make the product backlog DEEP](https://www.mountaingoatsoftware.com/blog/make-the-product-backlog-deep)):

| Letter | Meaning | In practice |
|---|---|---|
| **D**etailed appropriately | Near-term items are clear; far-off items are rough. | Don't write acceptance criteria for something 6 months away. |
| **E**stimated | Items have a rough size, so you can plan. | T-shirt sizes or points are enough. |
| **E**mergent | It changes as you learn. | Add, remove and re-order freely. |
| **P**rioritised | It's in order. | The top 1–2 sprints' worth is in a firm sequence. |

Think of it as layers, like a funnel:

| Layer | What's in it | Typical size | Detail |
|---|---|---|---|
| **Inbox** | New, untriaged requests | Whatever arrived this week | Raw |
| **Opportunities** | Problems and ideas worth keeping, linked to a goal | 20–50 | One or two lines + evidence |
| **Next up** | Shaped work for the next 1–2 cycles | 1–2 cycles of capacity | Clear problem, rough solution, estimate |
| **Ready** | Fully refined for the next sprint | ~1 sprint of capacity | Acceptance criteria, designs |
| **In progress** | Being built | Within the WIP limit | Full |

Most items should die at the inbox or opportunity layer. That's the system working, not failing.

### 4. Triage: a routine for everything that comes in

New requests arrive every day. **Triage** means handling them quickly and consistently so they don't pile up unread. A simple weekly routine (30–45 minutes):

1. **De-duplicate.** Is this the same as an existing item? Merge it and add the new evidence (e.g. "+1 from a large customer"). Repeat requests are useful signal.
2. **Classify.** Bug, usability problem, feature request, or idea?
3. **Find the problem.** Rewrite "add an Excel export" as "finance teams can't get data into their own reports". The problem might have a better solution.
4. **Link it to a goal.** Does it serve a current outcome on the roadmap? If not, it rarely moves forward.
5. **Decide one of four outcomes:** *now* (urgent bug), *next* (move into Next up), *maybe* (Opportunities, with evidence), or *no* (close it with a reason).
6. **Close the loop.** Tell the requester what happened. This is the step most teams skip, and it's the one that builds trust.

### 5. Pruning: throw things out on a schedule

Triage controls what goes in. **Pruning** controls what stays. Three common approaches:

**a) Age-based auto-close.** If nobody has touched an item for, say, 6 months, close it automatically. Linear, the issue-tracking tool, built auto-close and auto-archive into its product in 2020, saying it supports a principle of its method: "Keep a manageable backlog" ([Linear changelog](https://linear.app/changelog/2020-08-19-auto-close-and-auto-archive)). Its docs say auto-close skips issues in an active cycle or unfinished project, and closed issues can be reopened ([Linear docs](https://linear.app/docs/delete-archive-issues)).

**b) Backlog bankruptcy.** When the backlog is far gone, archive almost everything older than a cut-off date, keep only items linked to current goals, and announce it. People worry that something important will be lost. It rarely is.

**c) No central backlog at all.** Basecamp's [Shape Up](https://basecamp.com/shapeup/2.1-chapter-07), written by Ryan Singer, goes furthest. Before each six-week cycle, leaders meet at a "betting table" and consider only recent pitches (or old ones someone deliberately revives). Pitches that aren't chosen are simply dropped. Teams can keep their own lists, but there's "no one backlog or central list". The reasoning: "Really important ideas will come back to you." If customers keep raising a problem, it will resurface; if it was mentioned once, it may not have been important.

| Approach | Good for | Watch out for |
|---|---|---|
| Auto-close by age | Busy teams with many incoming tickets | Notify requesters so it doesn't feel like being ignored |
| Backlog bankruptcy | A one-off reset of a badly bloated list | Keep a read-only archive; explain why |
| No central backlog (Shape Up) | Small, senior teams with fixed cycles | Needs strong habits for catching repeat signals |

### 6. Saying no is part of the job

If your backlog is honest, most requests won't be built. So you'll say "no" or "not now" far more than "yes". That's not a failure of the PM; it is the job. Focus is what lets a small team do a few things well.

There are several kinds of no, and choosing the right one matters:

| Kind of no | When | How it sounds |
|---|---|---|
| **Not now** | Good idea, wrong time | "This matters, but our goal this quarter is X. Let's look again in the July planning." |
| **Not this way** | Right problem, wrong solution | "I hear the problem is reconciling payouts. Rather than a custom report, can we test a CSV export first?" |
| **Not us** | Someone else owns it | "That's the payments platform team's area. I'll introduce you to their PM." |
| **No** | Doesn't fit our strategy or users | "We've decided not to build this. Here's why, and here's a workaround." |

Each "no" is stronger with three parts:

1. **The reason**, linked to the goal or strategy, not to your preference.
2. **What you're doing instead**, so it's clear the no protects something.
3. **What would change your mind**, e.g. "if five more enterprise customers ask, or if churn data shows this is why people leave".

### 7. Saying no to different people

The principles are the same, but the conversation changes with the person:

| Person | What they usually need | What helps |
|---|---|---|
| **Customer** | To feel heard and have a way forward | Thank them, explain honestly, offer a workaround, don't promise a date you can't keep |
| **Sales** | To win or keep a deal | Ask how many deals and how much revenue; separate "one big customer" from "a pattern"; offer to join the customer call |
| **Executive** | Confidence that priorities serve the business | Show the trade-off: "if we do this, we drop X, which moves Y"; ask what they know that you don't |
| **Your own engineers** | Time for tech debt and craft | Reserve a fixed share of capacity, so it isn't a fight every sprint |
| **Yourself** | Not to chase every shiny idea | Write it in the Opportunities list with evidence, then leave it |

The hardest no is often to a senior leader's idea. You don't have to win every time. But you should make the cost visible. "Yes, and here's what we'll drop" is a respectful way of saying no to the *hidden* request, which is "do everything". Handling deeper conflict is covered in [A11.4](../11-stakeholder-management-and-com/04-handling-conflict-and-saying-no.md).

## Framework: Bets, not backlogs (Shape Up) + the weekly backlog routine

**Where it comes from.** Ryan Singer described Basecamp's way of working in [*Shape Up*](https://basecamp.com/shapeup), a free online book published by Basecamp (now 37signals) in 2019. Its chapter "Bets, Not Backlogs" replaces the central backlog with a **betting table** before each **six-week cycle**, followed by a **two-week cool-down** for bug fixes, small tasks and the next round of betting ([chapter](https://basecamp.com/shapeup/2.1-chapter-07)). The DEEP checklist and Scrum's backlog refinement come from the agile world ([Scrum Guide 2020](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf)).

Most teams don't adopt Shape Up fully. The routine below borrows its main idea (only bet on recent, shaped work; let the rest go) and fits it to a normal sprint-based team.

```mermaid
flowchart TD
    R["New request"] --> D{"Duplicate?"}
    D -->|Yes| M["Merge + add evidence"]
    D -->|No| G{"Serves a current goal?"}
    G -->|No| N["Close with reason,<br/>tell requester"]
    G -->|Yes| U{"Urgent bug<br/>or must-be?"}
    U -->|Yes| NOW["Now: fix lane"]
    U -->|No| O["Opportunities list<br/>(as a problem)"]
    O --> B["Betting / planning:<br/>pick for next cycle?"]
    B -->|Picked| NX["Next up → Ready"]
    B -->|Not picked| A["Ages out unless<br/>it comes back"]
```
<p class="caption">Every request ends in one of a few clear places, and every closed request gets a reply. Notice how few paths lead to "Next up".</p>

**Step 1: Set the shape.** Decide the layers (inbox, opportunities, next up, ready) and a maximum size for each. For example: no more than 50 opportunities, and no more than 2 cycles of work in Next up.

**Step 2: Triage weekly.** 30–45 minutes. De-duplicate, classify, rewrite as a problem, link to a goal, decide (now / next / maybe / no), and reply to the requester.

**Step 3: Bet each cycle.** At planning, look only at Next up and at recent, well-evidenced opportunities. Choose what to commit to using your prioritisation method ([A5.2](02-prioritisation-frameworks-rice-ice-moscow-kano.md)).

**Step 4: Refine just in time.** Add acceptance criteria and designs only for items in the next sprint or two. Detail written too early goes stale.

**Step 5: Prune on a schedule.** Auto-close anything untouched for 6 months (adjust to your pace). Once a quarter, skim the Opportunities list and close what no longer fits the strategy.

**Step 6: Track backlog health.** A few simple numbers: total open items, % older than 6 months, median time from request to first reply, and % of requesters who got a reply.

**When to use:** any team that receives requests from outside: almost all product teams, especially B2B products and platform teams.

**When not to (or adapt):**

- **Regulated work** (finance, health, government) may require you to keep a record of every requirement. Archive rather than delete, and keep an audit trail.
- **Bug trackers** for critical systems shouldn't auto-close security or data issues. Exclude them from auto-close rules.
- **Very early startups** often don't need a formal backlog at all; a short list and lots of user conversations are enough.

## Diagram

![A funnel of backlog layers from a wide inbox down to a narrow in-progress layer, with arrows showing items leaving to a closed box at each layer](../../assets/A5.3/backlog-funnel.svg)
<p class="caption">A healthy backlog narrows sharply. Most items should leave at the top two layers, and every exit comes with a reply to the person who asked.</p>

## Worked example

You're the PM for a payroll and HR app used by about **3,000 small and mid-sized Indian businesses**. Your team ships roughly **45 backlog items a quarter**. You've just joined, and the backlog has **1,240 open items**.

**Step 1: Measure the mess.**

| Measure | Value |
|---|---|
| Open items | 1,240 |
| New items arriving per quarter | ~120 |
| Items completed per quarter | ~45 |
| Not updated in 6+ months | 62% (~770) |
| Obvious duplicates | ~15% (~185) |
| Weekly refinement meeting | 90 minutes × 6 people = 9 person-hours |

At 45 items a quarter, clearing 1,240 items would take **over 27 quarters (about 7 years)**, and that's if *nothing new* arrived. Since 120 arrive each quarter and only 45 leave, the backlog grows by about 75 items every quarter. It can never be "worked through". It can only be managed.

**Step 2: Merge duplicates.** Merge the ~185 duplicates into their originals, keeping the evidence ("asked for by 14 customers"). **1,240 → 1,055.**

**Step 3: Close stale items not tied to a goal.** After merging, about 650 items are stale. You check them against this year's two goals (faster monthly payroll runs; fewer compliance errors). About 30 clearly serve a goal; you keep those. You close the other **620** with a standard note: "Closed in backlog clean-up, December 2026. Reopen with new evidence if still needed." **1,055 → 435.**

**Step 4: Re-sort the rest into layers.**

| Layer | Items | What you did |
|---|---|---|
| Bug queue (separate, severity-based) | 120 | Moved out of the feature backlog |
| Opportunities | 260 items grouped into **38 problem statements** | e.g. 22 items about salary revisions became one problem: "HR admins can't apply mid-month salary changes without manual fixes" |
| Next up | 40 | Shaped and estimated for the next 2 sprints… |
| Ready | 15 | …of which 15 are fully refined |
| **Total** | **435** | |

**Step 5: Communicate.** You send one note to sales and support listing what was closed and how to reopen it. About 90 closed items came from 64 customer accounts; support sends those customers a short, honest note with any available workaround.

**Step 6: Handle a real "no".** Sales asks for **custom payslip layouts** for one 2,000-employee customer worth about ₹18 lakh a year. You check: two other customers have asked in two years. You respond with a "not this way":

- **Reason:** custom layouts per customer would add ongoing work to every future compliance change.
- **Instead:** add the company logo and three configurable fields to the standard payslip (about 1 sprint), which also helps other customers.
- **What would change my mind:** if 10 or more accounts ask, or if this customer's renewal is clearly at risk because of it.

Sales takes the offer to the customer, who accepts the configurable version.

**Step 7: What is it worth?**

| Benefit | Estimate |
|---|---|
| Refinement meeting cut from 90 to 45 minutes | 4.5 person-hours a week ≈ **~58 person-hours a quarter** |
| Planning focus | 38 problems to choose from instead of 1,240 items |
| Time to first reply on new requests | from "often never" to **within 1 week** (new target) |
| Ongoing customisation work avoided | No custom-layout branch to maintain through every rule change |

You track four health numbers each month: open items (target under 500), % older than 6 months (target under 20%), median days to first reply (target 7), and % of requesters who got a reply (target 95%).

## Going deeper: nuances and trade-offs

### 1. The fear of losing a good idea

The biggest objection to pruning is "what if we delete something important?" Three answers:

- **Important problems come back.** If users really struggle with something, it shows up again in tickets, interviews and data. *Shape Up* argues exactly this ([chapter](https://basecamp.com/shapeup/2.1-chapter-07)).
- **Closing isn't deleting.** Archived items can be searched and reopened.
- **The bigger risk is the opposite:** important items being invisible among hundreds of stale ones.

The real loss is usually *evidence*, not ideas. So when you merge or close, keep the evidence (who asked, how often, why) attached to the problem.

### 2. Backlog vs feedback repository

Many teams mix two different things:

- a **feedback repository**: every customer request, quote and complaint, kept for research
- a **backlog**: the short list of work the team might actually do

Keep them separate. The repository can be big and searchable (tagged by problem and customer). The backlog stays small. During discovery you mine the repository for patterns; you don't plan from it directly ([A2.1](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md)).

### 3. "Not now" can become a polite lie

"Not now" is kind, but if it really means "never", it erodes trust over time. People keep waiting. Sales keeps telling customers it's coming.

A good rule: **only say "not now" if there's a real condition under which you'd say yes.** Name it ("after we finish the GST work in Q2", "if 10 more accounts ask"). Otherwise say "no" clearly, with the reason. Most people respect a clear no more than a vague maybe.

### 4. Saying no to a big customer in B2B

In B2B, one large customer can be a big share of revenue. Their requests carry real weight. But building custom features for each large customer slowly turns a product into a services business, with every special case adding maintenance cost.

Questions that help:

- **Is it a pattern?** How many other customers have the same problem (even if they asked differently)?
- **Can we solve it generally?** Often a configurable option serves the big customer and others.
- **What's the real risk?** Is the renewal truly at risk, or is this a negotiation tactic? Ask the account manager directly.
- **Who pays for the upkeep?** Some companies charge for custom work, or offer it through partners, to keep the core product clean.

### 5. Work in progress: the backlog's hidden twin

A team can have a tidy backlog and still be stuck, because it's working on too many things at once. Every half-finished item is like an open browser tab: it slows everything. Kanban-style teams set a **WIP limit**, such as "no more than 3 items in progress per pod" ([A7.3](../07-execution-and-delivery/03-agile-scrum-and-kanban.md)).

Saying no to *starting* new work until current work is done is as important as saying no to new requests.

### 6. Killing features already shipped

Saying no also applies to things you've already built. Old features keep costing: bugs, support, testing, design constraints. Yet removing them is rare because a few users love them.

A sensible process:

1. **Measure usage** and support cost.
2. **Talk to the users** who still depend on it.
3. **Announce early** and offer a migration or alternative.
4. **Remove in stages:** hide it from new users, then turn it off.

The real-world examples below show companies saying no to their own bets: sometimes after a few months, sometimes after ten years.

### 7. How it changes by team and company type

- **Platform and internal-tools teams:** most requests come from other teams. A public intake form, published triage rules and service-level targets ("we reply within 5 working days") save many arguments.
- **Consumer apps with millions of users:** individual requests matter less than patterns. App reviews, support themes and analytics replace one-by-one triage.
- **B2B products:** requests come with names and revenue attached. Track requests per account, but decide on patterns.
- **Startups:** you'll say no to almost everything outside your core use case. That focus is often what makes the product work at all ([A4.4](../04-strategy-and-vision/04-product-market-fit.md)).
- **Indian enterprise and government buyers** often expect detailed feature checklists in tenders. You may need a clear, written "supported / roadmap / not planned" list. Being honest in that list avoids costly promises later.

### 8. AI is changing triage, not judgement

Tools now use large language models to suggest duplicates, labels and owners for incoming issues, and to summarise feedback into themes (see Research happening now). That can take a lot of the grind out of Step 2. But the decisions that matter (does this serve our goal? should we say no? how do we tell the customer?) still need a person who understands the strategy. Treat AI suggestions as a first draft and check them, especially when they merge things that only look similar.

## Real-world examples (2023 onwards)

!!! example "Zomato, 2024–2025: saying no to its own experiments"
    Zomato has repeatedly shut down its own bets. On 22 August 2024, CEO Deepinder Goyal announced that **Intercity Legends**, which delivered famous dishes from 10 cities, was shutting down immediately after "two years of trying" and "not finding product market fit". It had already been paused in April 2024 and relaunched in a new form in July ([Business Today](https://www.businesstoday.in/tech-today/news/story/zomato-shuts-down-inter-city-delivery-service-legends-over-lack-of-product-market-fit-says-ceo-deepinder-goyal-442670-2024-08-22)). In May 2025, Goyal said Zomato was shutting **Quick** (15-minute food delivery) and **Everyday** (home-style meals). For Quick, he said they "did not see any incrementality in demand" and saw no path to profit without hurting customer experience; Everyday did not show enough return at its small scale ([Business Today](https://www.businesstoday.in/markets/stocks/story/shutting-down-zomato-quick-everyday-ceo-deepinder-goyal-gives-reasons-for-subdued-nov-growth-474376-2025-05-01)).

    **PM lesson:** saying no includes saying no to your *own* shipped work. Each shutdown cited a clear test (product-market fit, incremental demand, return on investment), which made the decision explainable. Notice too the pause-and-relaunch of Legends before the final close: a "not this way" that became a "no" when the evidence didn't change.

!!! example "Apple, February 2024: a ten-year bet set down"
    On 27 February 2024, Bloomberg reported (and NPR and others relayed) that Apple had cancelled its electric car effort, known internally as Project Titan, **after about 10 years of development**. Roughly **2,000 employees** had worked on it; hundreds were to move to AI work, with layoffs expected for others. Apple declined to comment, and NPR noted it had not independently confirmed the cancellation ([NPR](https://www.npr.org/2024/02/27/1234315814/apple-cancels-electric-car)).

    **PM lesson:** the sunk-cost trap ("we've spent ten years and billions, we must finish") is strongest for the biggest bets. Moving people to a higher priority shows the real purpose of saying no: it frees capacity for something that matters more. On a smaller scale, every PM faces the same question about a long-running feature: *knowing what we know now, would we start this today?* If not, stop.

## Common mistakes

!!! warning "Watch out for"
    - **Treating the backlog as a promise.** Telling people "it's in the backlog" when it will never be built.
    - **Keeping everything "just in case".** A huge backlog hides the important items and wastes refinement time.
    - **Refining too far ahead.** Detailed stories for work six months away go stale before anyone builds them.
    - **Logging solutions, not problems.** "Add a button" loses the user need behind it; rewrite requests as problems.
    - **Closing items silently.** Pruning without telling requesters feels like being ignored.
    - **Saying "not now" when you mean "no".** It keeps people waiting and erodes trust.
    - **Saying no without a reason or alternative.** A bare no sounds like a personal preference.
    - **Building one-off features for each big customer** until the product becomes custom software.

## Common questions

**How big should a backlog be?**
There's no magic number, but a useful check is: *could the team realistically do the top items in the next 2–3 cycles?* Beyond that, items should be rough opportunities, not detailed stories. Many teams aim for one or two quarters of work in total.

**Who is allowed to add to the backlog?**
Usually anyone can submit to an *inbox* or request form, but only the PM (with the team) decides what enters the ordered backlog. That keeps the input open and the list honest.

**Isn't deleting user requests disrespectful to users?**
Ignoring them silently is disrespectful. Closing with a clear reply, keeping the evidence in your feedback repository and reopening if the need comes back is respectful and honest.

**How do I say no to my boss?**
Show the trade-off rather than refusing: "We can do this. It means dropping X, which was going to move Y by Z. Which matters more right now?" Often your manager knows something you don't; sometimes they'll realise the cost is too high. Either way, the decision becomes shared.

**How much time should refinement take?**
The Scrum Guide doesn't set a fixed amount. Many teams spend about an hour or two a week. If refinement feels endless, the backlog is probably too big or too detailed too early.

**What's the difference between triage and prioritisation?**
Triage is fast sorting of *new* requests (is it real, a duplicate, ours, urgent?). Prioritisation is the deeper ordering of the shortlisted work ([A5.2](02-prioritisation-frameworks-rice-ice-moscow-kano.md)).

## In the interview

!!! question "In the interview"
    **How it's tested:** mostly in behavioural rounds ("Tell me about a time you said no to a stakeholder", "...pushed back on a senior leader") and execution rounds ("Your team's backlog has 800 items and keeps growing. What do you do?").

    **Sample question:** *"Tell me about a time you said no to an important stakeholder."*

    **Outline of a strong answer (STAR, with a product twist):**

    1. **Situation:** who asked, what they wanted, and why it mattered to them (e.g. a sales head needing a feature for a large renewal).
    2. **Task:** what goal your team was committed to, and the capacity you had.
    3. **Action:** how you understood the underlying problem, what data you gathered (how many other customers, revenue at risk), the alternative you offered, and how you made the trade-off visible.
    4. **Result:** what was decided, the outcome with numbers if possible, and the relationship afterwards.
    5. **Reflection:** what you'd do differently.

    Interviewers listen for respect for the stakeholder, a decision anchored in goals and evidence, an alternative rather than a flat refusal, and a relationship that survived. Avoid stories where you "won" by overruling someone.

    **For the backlog question:** measure it, merge duplicates, close stale items with a reply, separate bugs, group requests into problems, set size limits and a weekly triage, and track a few health numbers. Mention that you'd tell stakeholders before closing items.

## Research happening now

!!! info "Research happening now"
    - **Unplanned work and missing metrics (Product Focus survey, March 2026).** Product Focus surveyed 677 product people in 40 countries (mostly Europe) between October 2025 and January 2026. 60% said they frequently spend time on unplanned work, 34% have no clear primary metric, and 33% report weak or missing company strategy. PMs reporting weak strategy were more likely to lack a primary metric (44% vs 29%) ([report PDF](https://www.productfocus.com/wp/wp-content/uploads/2026/03/Product-Focus-Industry-Survey-Report-2026.pdf)). *Status: industry survey by a PM training firm; not peer-reviewed.* Without a clear goal, saying no is much harder.
    - **AI-assisted triage in issue trackers (Linear, August–September 2025).** Linear launched **Triage Intelligence**, which uses search, ranking and LLM reasoning to flag duplicates, link related issues and suggest labels and assignees, each with a short explanation. The team says automation will arrive "gradually and with control", with users opting in ([Linear blog, 3 Sep 2025](https://linear.app/now/how-we-built-triage-intelligence)). *Status: product launch, offered as a technology preview; no accuracy figures published.*
    - **Prioritising requirements from app reviews (arXiv preprint, 2026).** Researchers from the University of Cincinnati and others proposed *iReFeed*, which groups requirements by topics found in app-store user feedback to help prioritise them, and reported it beat the earlier ReFeed method on 94 cases from Discord, Word, Webex and Zoom. The paper also tests whether LLMs can spot dependencies between requirements ([arXiv 2603.28677](https://arxiv.org/abs/2603.28677)). *Status: preprint, not peer-reviewed.*

## Try it yourself (25 minutes)

Take any list of pending work you have access to: your team's backlog, a college project's to-do list, or even a list of personal "someday" tasks. If you have none, use the list of 12 requests below for a food-ordering app.

1. Count the items and note how many are older than 3 months.
2. Merge duplicates and rewrite three items as problems instead of solutions.
3. Decide for each: now / next / maybe / no.
4. Write a short "no" message for one item, with a reason, an alternative and what would change your mind.

Sample requests: dark mode · split bill · "add Excel export of orders" · schedule orders for later · bug: coupon not applying on iOS · "make the menu load faster" · group ordering for offices · "export my order history" · rate the delivery partner separately · loyalty points · "menu is slow on Android" · Hindi menu translation.

??? success "Check your answer"
    - [ ] You spotted duplicates: "Excel export of orders" and "export my order history"; "make the menu load faster" and "menu is slow on Android".
    - [ ] The **coupon bug** went to **now** (a broken basic that costs money and trust).
    - [ ] Menu speed became a **problem** ("users wait too long for menus on slower phones"), likely **next**.
    - [ ] Fewer than half of the items ended up in now or next. Most were maybe or no.
    - [ ] Your "no" message named the **goal** it protects, offered an **alternative or workaround**, and stated a **condition** for reconsidering.
    - [ ] You wrote "no" rather than "not now" for at least one item you honestly don't expect to build.

## How this connects

- [A5.2 Prioritisation frameworks](02-prioritisation-frameworks-rice-ice-moscow-kano.md): how to order the shortlist that survives triage.
- [A5.1 Outcome-based roadmaps](01-outcome-based-roadmaps-now-next-later.md): the roadmap sets the goals that every triage decision checks against.
- [A11.4 Handling conflict and saying no](../11-stakeholder-management-and-com/04-handling-conflict-and-saying-no.md): deeper techniques for difficult stakeholder conversations.
- [A7.3 Agile, Scrum and Kanban](../07-execution-and-delivery/03-agile-scrum-and-kanban.md): sprints, refinement and WIP limits in the delivery process.
- [A2.4 Outcomes over outputs](../02-problem-discovery/04-outcomes-over-outputs-escaping-the-build-trap.md): why a backlog full of features is a symptom of the build trap.

## Go deeper

- **Book (free online):** [*Shape Up*](https://basecamp.com/shapeup) by Ryan Singer. Read "Bets, Not Backlogs" for the strongest case against big backlogs.
- **Guide:** [The Scrum Guide 2020](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf). The short, official definition of the product backlog and refinement.
- **Article:** [Mike Cohn: Make the product backlog DEEP](https://www.mountaingoatsoftware.com/blog/make-the-product-backlog-deep). The DEEP checklist explained by its populariser.
- **Docs:** [Linear: auto-close and auto-archive](https://linear.app/docs/delete-archive-issues). A concrete example of automated backlog pruning rules.
- **Book:** [*Escaping the Build Trap*](https://www.oreilly.com/library/view/escaping-the-build/9781491973783/) by Melissa Perri. Why feature-request backlogs pull teams away from outcomes.
- **Listen:** [The Changelog #357: Shaping, betting and building](https://changelog.com/podcast/357). An interview episode about Shape Up, per its page.

## Key takeaways

- A backlog is an **ordered list of options, not a list of promises**. Say so to stakeholders.
- Keep it **DEEP**: detailed at the top, rough at the bottom, estimated, emergent and prioritised.
- **Triage weekly**: merge duplicates, rewrite requests as problems, link to goals, decide, and **always reply**.
- **Prune on a schedule**: auto-close stale items, declare backlog bankruptcy when needed. Important ideas come back.
- Choose the right kind of no (**not now, not this way, not us, no**) and give a reason, an alternative and a condition for yes.
- Say no to **starting** too much at once, and to old features and bets that no longer earn their keep.
- Measure backlog health: size, age, time to first reply, and % of requesters answered.

## Updates

*No updates yet.*
