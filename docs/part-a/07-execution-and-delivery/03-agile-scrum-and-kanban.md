---
id: A7.3
title: "Agile, Scrum and Kanban"
last_reviewed: 2026-12-05
---

# A7.3 Agile, Scrum and Kanban

## In one line

Agile means building in small steps and changing course as you learn; Scrum gives that a fixed rhythm of short sprints, and Kanban gives it a steady flow by limiting how much work is in progress at once.

## Why this matters

Almost every software team you'll join says it is "agile". In practice, that word can mean anything from a calm, fast-learning team to a stressful treadmill of meetings and ticket counts.

As a PM, you sit right in the middle of this system:

- You set the **sprint goal** or decide what gets pulled next.
- You attend (or run) the planning, review and retro meetings.
- You're the person leaders ask "when will it be ready?"
- You're the one who notices when the team is busy but nothing reaches users.

Knowing how Scrum and Kanban actually work, and *why*, lets you use them well, fix them when they go wrong, and avoid the common trap of following the rituals while missing the point.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Agile** | A way of working that values small, frequent deliveries, working software and quick response to change. Set out in the 2001 Agile Manifesto. |
| **Scrum** | A framework for agile work in fixed-length cycles called sprints, with three accountabilities, five events and three artifacts. |
| **Sprint** | A fixed period of one month or less (usually two weeks) in which the team turns ideas into a usable increment. |
| **Product Owner (PO)** | The Scrum accountability for maximising product value and ordering the backlog. Often the PM. |
| **Scrum Master** | The Scrum accountability for helping the team use Scrum well and removing blockers. A coach, not a boss. |
| **Kanban** | A way of managing work as a continuous flow: make the work visible, limit work in progress, and improve flow. |
| **WIP (work in progress) limit** | A cap on how many items can be "started but not finished" at once, in a column or for the whole board. |
| **Cycle time** | How long one item takes from "started" to "finished". |
| **Throughput** | How many items the team finishes per week (or another period). |
| **Retrospective** | A regular meeting where the team looks at *how* it works and picks something to improve. |

## The idea, simply

!!! tip "Analogy: two ways to run a kitchen"
    Imagine two kitchens.

    The first is a **wedding caterer**. Every two weeks they have a big event. They plan the menu together, cook to that plan, serve it, then sit down afterwards: what went well, what ran late, what to change next time. The rhythm is fixed. That's **Scrum**.

    The second is a busy **dosa counter**. Orders arrive all day. Each order slip goes on a rail. The cook has room for only four dosas on the tawa, so they never start a fifth until one is served. The tawa space is a **work-in-progress limit**. The owner watches one thing: how long a customer waits from slip to plate. That's **Kanban**.

    Both kitchens are good. Both learn and improve. They just suit different kinds of work. And both fail the same way: if the cook starts twenty dosas at once, everything burns.

Let's build the idea up.

### 1. Why agile exists

Before agile, most software was built in a **waterfall**: gather all requirements, then design everything, then build everything, then test, then release. Each stage might take months. The problem was simple: you only found out if users wanted the product, and whether it worked, right at the end. By then, the market had moved and fixing anything was expensive.

In 2001, seventeen software practitioners met in Utah and wrote the **[Manifesto for Agile Software Development](https://agilemanifesto.org/)**. It has four value statements:

| We value… | …over |
|---|---|
| Individuals and interactions | Processes and tools |
| Working software | Comprehensive documentation |
| Customer collaboration | Contract negotiation |
| Responding to change | Following a plan |

The manifesto adds that the items on the right still have value; the items on the left matter more. It also lists [twelve principles](https://agilemanifesto.org/principles.html), such as delivering working software frequently and having business people and developers work together daily.

Notice what the manifesto **doesn't** say: there are no sprints, no stand-ups, no story points. Those come from specific methods (Scrum, XP, Kanban) that teams use to put the values into practice. This matters, because many teams adopt the rituals and forget the values.

**Waterfall vs agile, in one table:**

| | Waterfall | Agile |
|---|---|---|
| When users see something | At the end | Every few weeks, or every day |
| When you learn you're wrong | Late, expensively | Early, cheaply |
| Plans | Fixed up front | Updated as you learn |
| Risk | Piles up until launch | Spread out over many small releases |
| Works best when | Requirements are truly fixed and well understood (e.g. a bridge) | You're unsure what users need or how to build it (most software) |

### 2. The heart of it: short feedback loops

Under all the vocabulary, agile is about one thing: **shortening the time between doing something and learning whether it worked.**

Scrum calls this **empiricism**: making decisions from what you observe. The [Scrum Guide](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf) names three pillars: **transparency** (everyone can see the real state of the work), **inspection** (you look at it often) and **adaptation** (you change course when it's off).

Good agile teams run several feedback loops at different speeds:

| Loop | Speed | Question it answers |
|---|---|---|
| Code review, automated tests | Minutes to hours | Does this code work? |
| Daily check-in | Daily | Are we on track for our goal? Is anyone blocked? |
| Sprint review / demo | Every 1–4 weeks | Is what we built useful? What next? |
| Retrospective | Every 1–4 weeks | How can we work better? |
| Release and metrics | Weeks | Did users' behaviour change? ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)) |
| Discovery | Continuous | Are we solving the right problem? ([A2.1](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md)) |

If a team is "agile" but users see nothing new for three months, the loop that matters most is broken, whatever the meetings are called.

### 3. Scrum: the parts

Scrum was created by Ken Schwaber and Jeff Sutherland in the 1990s. Their [Scrum Guide](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf), last revised in 2020, is short (well under 20 pages) and is the official definition. The 2020 version made Scrum less prescriptive, replaced the "Development Team" with one Scrum Team, and added the **Product Goal** ([revision notes](https://scrumguides.org/revisions.html)).

**The team.** One Scrum Team, typically **10 or fewer people**, with three accountabilities:

| Accountability | What they're accountable for |
|---|---|
| **Product Owner** | Maximising the value of the product; managing and ordering the Product Backlog, including the Product Goal |
| **Scrum Master** | The team's effectiveness with Scrum: coaching, removing blockers, making events useful |
| **Developers** | Building a usable increment each sprint, and its quality. "Developers" means everyone who builds: engineers, designers, testers, data people |

**The five events** (timeboxes are maximums for a one-month sprint; shorter sprints usually have shorter events):

| Event | Timebox | Purpose |
|---|---|---|
| **The Sprint** | 1 month or less | The container for all the other events. Fixed length. |
| **Sprint Planning** | Up to 8 hours | Agree *why* this sprint is valuable (the Sprint Goal), *what* can be done, and *how* |
| **Daily Scrum** | 15 minutes | Developers check progress towards the Sprint Goal and adjust the plan |
| **Sprint Review** | Up to 4 hours | Show what was built to stakeholders; decide together what to do next |
| **Sprint Retrospective** | Up to 3 hours | Look at how the team worked; pick improvements |

**The three artifacts, each with a commitment:**

| Artifact | Commitment | What it means |
|---|---|---|
| **Product Backlog** | **Product Goal** | The ordered list of everything that might be done, aimed at one longer-term goal |
| **Sprint Backlog** | **Sprint Goal** | The work chosen for this sprint, plus the single objective that gives it focus |
| **Increment** | **Definition of Done** | The usable result, which must meet the team's quality bar ([A7.2](02-user-stories-and-acceptance-criteria.md)) |

Two details that teams often forget:

- **Backlog refinement** (breaking down and clarifying upcoming items) is an ongoing activity, not one of the five events.
- During a sprint, **scope can be renegotiated** with the Product Owner as the team learns, but nothing should be changed that endangers the Sprint Goal. Only the Product Owner can cancel a sprint, and only if its goal becomes obsolete.

```mermaid
flowchart LR
    PB["Product Backlog<br/>(Product Goal)"] --> SP["Sprint Planning"]
    SP --> SB["Sprint Backlog<br/>(Sprint Goal)"]
    SB --> D["Daily Scrum<br/>(every day)"]
    D --> D
    D --> I["Increment<br/>(Definition of Done)"]
    I --> R["Sprint Review"]
    R --> RE["Retrospective"]
    RE --> PB
```
<p class="caption">A sprint is one turn of this loop. The review feeds what you learned about the product back into the backlog; the retro feeds what you learned about the team back into how you work.</p>

### 4. Where the PM fits in Scrum

Scrum doesn't mention a "product manager". In many companies, the PM plays the Product Owner role. In others, especially large enterprises and Indian IT services firms, a separate Product Owner manages the backlog while the PM focuses on strategy and discovery ([A0.3](../00-the-pm-role/03-product-vs-project-vs-program-management-types-o.md)).

Either way, here's what a strong PM does at each event:

| Event | What a strong PM does | What a weak PM does |
|---|---|---|
| **Refinement** | Brings problems and ready-ish stories with acceptance criteria; listens to engineers' ideas | Brings a pile of half-written tickets the day before planning |
| **Planning** | Proposes a clear, outcome-linked Sprint Goal; lets the team decide how much fits | Pushes for "just one more story"; sets the goal as a list of tickets |
| **Daily Scrum** | Attends sometimes, listens, answers questions quickly | Turns it into a status report to the PM |
| **Review** | Invites real stakeholders (and ideally users or support); shows usage data | Clicks through a demo nobody asked questions about |
| **Retro** | Takes part as a team member; acts on what's about them | Skips it, or treats it as the team's problem |

A good **Sprint Goal** is one sentence about an outcome, not a list: "First-time buyers can reorder their last basket in one tap" rather than "Finish tickets 412, 418, 420 and 433". The goal gives the team freedom: if a ticket turns out harder than expected, they can find another way to reach the goal.

### 5. Kanban: managing flow

**Kanban** (Japanese for "signboard" or "card") comes from the Toyota Production System. In factories, a card signalled when a station was ready to pull more parts. David J. Anderson adapted the idea for software and IT teams in the late 2000s and described it in his 2010 book *[Kanban: Successful Evolutionary Change for Your Technology Business](https://www.projectmanagement.com/books/461881/kanban--successful-evolutionary-change-for-your-technology-business)*.

Today, a short, free **[Kanban Guide](https://kanbanguides.org/english/)** by Daniel Vacanti, John Coleman and others (latest version May 2025) defines Kanban by three practices:

1. **Define and visualise the workflow.** Draw your columns (e.g. Ready → In design → In build → In review → Done). Agree what "started" and "finished" mean.
2. **Actively manage items in the workflow.** Limit work in progress, unblock stuck items, and pay special attention to items that are getting old.
3. **Improve the workflow.** Use data to make flow faster and more predictable.

Unlike Scrum, Kanban has **no required roles, no sprints and no fixed meetings**. You can start with whatever process you have today and improve it step by step. That's why Kanban suits teams with unpredictable incoming work: support, operations, platform teams, bug-fixing, content and growth experiments.

**The four flow metrics** the Kanban Guide asks teams to track:

| Metric | What it measures | Example |
|---|---|---|
| **WIP** | Items started but not finished | 9 items in progress right now |
| **Throughput** | Items finished per unit of time | 6 items finished last week |
| **Work item age** | How long an unfinished item has been in progress | This bug fix has been "in review" for 11 days |
| **Cycle time** | Time from start to finish of a completed item | Median 4 days; 85% done within 8 days |

The guide also suggests a **service level expectation (SLE)**: a forecast like "85% of items will finish in 8 days or less", based on past cycle times. That's a far more honest answer to "when will it be ready?" than a single date.

### 6. Why limiting work in progress works

Limiting WIP feels wrong at first. Surely starting more things means finishing more things? It doesn't. There's a simple relationship from queueing theory called **[Little's Law](https://en.wikipedia.org/wiki/Little%27s_law)**. For a stable system, on average:

> **Cycle time = WIP ÷ Throughput**

Say your team finishes **5 items a week** (throughput). If **20 items** are in progress, an average item takes 20 ÷ 5 = **4 weeks** to get through. If you cut WIP to **10**, and throughput stays the same, an average item takes **2 weeks**. Same team, same effort, and each item reaches users twice as fast.

In practice it's often even better, because high WIP *lowers* throughput too:

- **Context switching:** people juggling five things lose time every time they switch.
- **Waiting:** items sit in queues ("waiting for review", "waiting for QA") while people start something new.
- **Late surprises:** half-finished work hides problems until the end.

| Symptom on your board | What's usually going on | What to try |
|---|---|---|
| Lots of items "in progress", few done | WIP too high | Set WIP limits; "stop starting, start finishing" |
| A pile-up in one column (e.g. code review) | A bottleneck | Swarm on it; limit the column before it |
| Old items nobody mentions | Hidden blocked work | Review work item age daily; escalate anything past the SLE |
| Everything is "urgent" | No clear ordering | One ordered "Ready" column; an explicit expedite lane with a limit of 1 |

The principle is the dosa counter: **four dosas served hot beat twenty half-cooked.**

### 7. Scrum, Kanban and the in-betweens

Few teams use pure Scrum or pure Kanban. Here's how the common options compare:

| | Scrum | Kanban | Scrumban (hybrid) | Shape Up |
|---|---|---|---|---|
| **Rhythm** | Fixed sprints (1–4 weeks) | Continuous flow | Continuous flow with regular planning and retros | 6-week cycles + 2-week cool-down |
| **Roles** | PO, Scrum Master, Developers | None required | Usually PO-like role | Shapers, small build teams |
| **Planning** | Each sprint | On demand, when "Ready" runs low | Regular replenishment | Betting table picks shaped pitches |
| **Change mid-cycle** | Allowed if Sprint Goal is safe | Any time, by re-ordering "Ready" | Any time | Avoided; scope is cut instead |
| **Key measure** | Sprint Goal met; velocity (for the team only) | Cycle time, throughput, WIP, age | Flow metrics | Shipped within appetite |
| **Best for** | New product work with a steady team | Unpredictable work: support, ops, platform, growth | Teams outgrowing sprints | Product teams that want fewer meetings and bigger chunks |

Shape Up, from Basecamp, is described in A7.1 ([pitches and appetite](01-prds-and-specs.md)) and in Basecamp's free [book](https://basecamp.com/shapeup). The right choice depends on your work, not on fashion. Many teams start with Scrum to build discipline, then move towards Kanban-style flow as they mature.

## Framework: choosing and tuning your delivery system

There's no single inventor of this checklist. It combines the empirical loop from the [Scrum Guide](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf) (2020) with the three practices of the [Kanban Guide](https://kanbanguides.org/english/) (2020, updated 2025). Use it when you join a team, start a new one, or feel that delivery has become painful.

**Step 1: Look at the work, not the method.** For the last month, list what the team actually did. How much was planned feature work? How much arrived unplanned (bugs, urgent requests, compliance asks)? How big were the items, and how much did their sizes vary?

**Step 2: Pick a starting rhythm.**

| If your work is mostly… | Start with |
|---|---|
| Planned product work, steady team, a goal for the next few weeks | Scrum with 2-week sprints |
| Unpredictable, interrupt-driven, many small items | Kanban |
| Planned work *plus* a steady stream of interruptions | Scrum or Kanban, with a reserved lane or capacity for interruptions |
| Larger bets where a team needs a few weeks of focus | Consider Shape Up-style cycles |

**Step 3: Make the work visible.** One board, with columns matching your real workflow. Agree what "started" means and what "done" means (the Definition of Done from [A7.2](02-user-stories-and-acceptance-criteria.md)).

**Step 4: Create focus.** In Scrum, a single outcome-linked **Sprint Goal**. In Kanban, **WIP limits** per column, plus an "expedite" lane limited to one item. Both answer the same question: *what are we not doing right now?*

**Step 5: Measure flow, not busyness.** Track cycle time, throughput, WIP and work item age. Look at how many sprint goals were met. Don't track hours worked or story points per person.

**Step 6: Inspect and adapt.** Every 2–4 weeks, hold a retrospective. Pick **one** change, try it, and check the numbers next time.

**When to use:** whenever a team builds software or digital products and needs to learn as it goes.

**When not to (or to adapt heavily):**

- **Truly fixed, well-understood work** (a regulatory reporting change with an exact spec and deadline) may need a simple plan more than sprints. Agile habits like small releases still help.
- **Hardware, physical supply chains or big-bang migrations** can't ship every two weeks. Use agile *inside* the work (prototypes, test builds, rehearsals), not as a promise of frequent releases.
- **One-person or two-person teams** need very little ceremony. A shared board and a weekly check-in may be enough.
- **Don't** adopt a framework because a larger company uses it. Copying rituals without the reasons behind them is the most common way agile fails.

## Diagram

![Side-by-side comparison: on the left, a Scrum sprint loop from planning to daily scrum to review and retro; on the right, a Kanban board with columns Ready, Build, Review and Done, showing WIP limits on each column](../../assets/A7.3/scrum-vs-kanban.svg)
<p class="caption">Scrum creates focus with a time box (the sprint); Kanban creates focus with a space box (the WIP limit). Both exist to stop teams from starting more than they can finish.</p>

## Worked example

You're the PM of the **"Bills" team at PaySathi**, a payments app. The team has 7 people: 4 engineers, 1 designer, 1 tester and you. They run 2-week Scrum sprints, but everyone feels stressed and leaders keep asking why things take so long.

**Step 1: Look at the board and the data.** You pull the last 6 sprints from your tracker:

| Measure | Value |
|---|---|
| Items in progress at any time (WIP) | About 18 |
| Items finished per week (throughput) | About 6 |
| Stories committed in planning but not finished in the sprint | 40% |
| Share of work that arrived unplanned (bugs, compliance asks from the bank partner) | 30% |
| Median cycle time | About 15 working days (3 weeks) |

Little's Law checks out: 18 ÷ 6 = 3 weeks. Items spend most of that time *waiting*, mainly for code review and for answers from the bank partner.

**Step 2: Diagnose.** Three problems stand out:

1. **Too much started at once.** Each engineer has 4–5 items open.
2. **Unplanned work isn't planned for.** 30% of capacity goes to interruptions, but sprint planning assumes 0%.
3. **Sprint goals are ticket lists.** Nobody can say what the sprint is *for*, so carrying items over feels normal.

**Step 3: Change the system (one retro at a time).**

| Change | Why |
|---|---|
| WIP limit of 8 for the whole team; review column limited to 3 | Forces finishing before starting; exposes the review bottleneck |
| Plan only about 70% of capacity; keep about 30% for unplanned work, with an expedite lane (limit 1) | Matches reality, so commitments become believable |
| One-sentence Sprint Goal tied to the quarter's outcome | Gives the team a reason to choose and to cut |
| Split stories so most take under 3 days ([A7.2](02-user-stories-and-acceptance-criteria.md)) | Smaller items flow faster and surprise less |
| Weekly 15-minute call with the bank partner's tech contact | Removes the longest wait in the system |

**Step 4: Measure again after 3 sprints.**

| Measure | Before | After |
|---|---|---|
| WIP | ~18 | ~8 |
| Throughput (items per week) | ~6 | ~7 |
| Median cycle time | ~15 working days | ~6 working days |
| Committed stories carried over | 40% | 12% |
| Sprint goals met | 1 of 6 | 5 of 6 |

Again by Little's Law, 8 ÷ 7 ≈ 1.1 weeks, which matches the new cycle time of about 6 working days. You can now give leaders a service level expectation: **"85% of items finish within 9 working days."**

*These are illustrative numbers for a realistic team. The method (measure WIP, throughput and cycle time, change one thing, measure again) is what you'd use with your own data.*

**Step 5: What is it worth?** Say the team ships about 6 user-facing improvements a quarter, and each one, once live, is worth about ₹1.5 lakh a week in extra contribution margin (from more bill payments or fewer support calls). Each now reaches users about 2 weeks earlier. That's 6 × 2 × ₹1.5 lakh = **about ₹18 lakh a quarter** of value pulled forward, with the same team and no extra hiring. On top of that, fewer carry-overs mean leaders trust the team's forecasts, which is hard to put a number on but easy to feel.

## Going deeper: nuances and trade-offs

### 1. Delivery isn't discovery: dual-track agile

Scrum and Kanban are good at building things *right*. They say little about whether you're building the *right thing*. A team can hit every Sprint Goal and still ship features nobody uses.

Many product teams therefore run **dual-track agile**: discovery (learning what to build, through interviews, prototypes and tests) runs continuously alongside delivery (building it). Jeff Patton credits Desiree Sy's 2007 paper with the phrase "dual tracks", and stresses that it means **"two tracks, not two teams"**: the same people do both kinds of work, and discovery doesn't stop at launch ([Patton, 2017](https://jpattonassociates.com/dual-track-development/)).

| Track | Goal | Pace | Typical output |
|---|---|---|---|
| Discovery | Learn fast; kill bad ideas cheaply | Days | Validated problems, tested prototypes ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)) |
| Delivery | Build well and predictably | Sprints or flow | Working, tested, released software |

As a PM, protect time for discovery in every sprint. If the backlog is only ever fed by stakeholder requests, the team is a delivery team, not a product team ([A0.2](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md)).

### 2. Velocity is for the team, not for the dashboard

**Velocity** is the number of story points a Scrum team finishes per sprint. It's useful for one thing: helping *that team* decide how much to take on next time.

It becomes harmful when it's used to compare teams, set targets or judge performance. Ron Jeffries, one of the creators of Extreme Programming, has written that comparing teams by velocity is harmful and that pressure to do "more" pushes teams to cut corners on quality and testing ([Jeffries, 2019](https://ronjeffries.com/articles/019-01ff/story-points/Index.html)). This is Goodhart's law in action ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)): reward points, and points inflate.

| Instead of… | Watch… |
|---|---|
| Velocity targets | Sprint Goals met; outcomes moved |
| Points per person | Cycle time and work item age |
| Comparing velocity across teams | Each team's own trend over time |
| "Utilisation" (everyone 100% busy) | Flow: how quickly items get to users |

### 3. Agile at scale: frameworks and their trade-offs

When dozens of teams work on one product, they need to coordinate. Frameworks such as **SAFe** (Scaled Agile Framework), **LeSS** (Large-Scale Scrum) and **Nexus** offer ways to do this, with shared planning events, roles and cadences.

They help with dependencies and alignment. The trade-off is weight: more roles, more planning and longer cycles can quietly bring back waterfall with new names. Experienced PMs look for the simplest coordination that works:

- **Reduce dependencies first:** organise teams around customer outcomes or journeys, so most work can be done inside one team (see Conway's law in the [glossary](../../appendix/glossary.md)).
- **Share a few things well:** one product goal, one roadmap ([A5.1](../05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md)), a common Definition of Done for shared code.
- **Add a framework only for problems you actually have,** and review whether each meeting still earns its place.

### 4. Agile in Indian IT services and client work

Much of India's software work is delivered by IT services firms and agencies for clients elsewhere. Agile works here, with some adjustments:

- **Contracts:** fixed-price, fixed-scope contracts fight agile's "responding to change". Time-and-materials contracts, or fixed price with a flexible scope ("fixed budget, ordered backlog"), fit better.
- **Who is the Product Owner?** Often someone at the client, many time zones away. Agree how fast they'll answer questions; slow answers are a major cause of long cycle times.
- **Time zones:** use the overlap hours for decisions and demos; push status updates to written, asynchronous channels.
- **Acceptance:** acceptance criteria and the Definition of Done often become contractual. Write them carefully ([A7.2](02-user-stories-and-acceptance-criteria.md)).

### 5. When the work doesn't fit a two-week box

Some work resists short cycles:

| Work | Why it resists | How to adapt |
|---|---|---|
| Training or tuning an AI model | Results are uncertain; runs take days | Time-box experiments with a clear question; report learning, not "done" ([B1.4](../../part-b/01-building-blocks/04-prompting-vs-rag-vs-fine-tuning-how-to-decide.md)) |
| Large data or platform migrations | Value arrives only at the end | Run old and new side by side; migrate one slice of users at a time |
| Regulated launches (banking, insurance) | Sign-offs and audits take weeks | Build in small increments behind feature flags; release when approved ([A7.5](05-launches-and-release-management.md)) |
| Hardware and devices | Manufacturing cycles take months | Use agile for software and prototypes; plan hardware with milestones |

The principle stays the same: keep feedback loops as short as the work allows, and be honest about what "done" means at each step.

### 6. Keep the ceremonies lean

Scrum's timeboxes are **maximums**, not targets. For a two-week sprint, many teams find that planning takes 1–2 hours, the review an hour and the retro 45–60 minutes. Signs that ceremonies have grown too heavy:

- The Daily Scrum is a 30-minute status report to a manager.
- Planning spends hours estimating items that won't be built for weeks.
- Reviews have no stakeholders and no decisions.
- Retros produce the same complaints every time, with no changes.

Fixes: written async updates for status, refinement in small sessions through the sprint, stakeholders invited to reviews with a clear question, and one concrete action per retro with an owner.

### 7. AI coding tools change where the bottleneck is

AI coding assistants can make *writing* code faster. But writing code was rarely the only constraint. Google's DORA research programme surveyed nearly 5,000 technology professionals for its 2025 report. It found AI adoption was now linked to higher delivery throughput, but also to rising delivery **instability**, and described AI as an "amplifier" of a team's existing strengths and weaknesses ([InfoQ, September 2025](https://www.infoq.com/news/2025/09/dora-state-of-ai-in-dev-2025)). The report stresses working in **small batches**, because large AI-generated changes make code review and safe deployment harder ([InfoQ, March 2026](https://infoq.com/news/2026/03/ai-dora-report/)).

What this means for a PM:

- **The bottleneck moves** to clear stories and acceptance criteria, code review, testing and release. Watch work item age in the review column.
- **WIP limits matter more, not less.** If AI helps people start more things, cycle time can still get worse.
- **Small stories still win.** Thin slices are easier to review, test and roll back, whoever (or whatever) writes the code.

### 8. Remote and hybrid teams

Agile was born with co-located teams and whiteboards. Distributed teams can work just as well, but they need more things written down: a clear board everyone trusts, written Sprint Goals, recorded demos, and acceptance criteria detailed enough for someone who missed the call. Protect a few hours of overlap for real conversations, and move routine status updates into writing.

## Real-world examples (2023 onwards)

!!! example "Cashfree Payments, June 2023: a leaderboard to make agile habits stick"
    Cashfree, an Indian payments company, wrote on its engineering blog about how it rolled out agile practices across teams. Coaches and program managers couldn't attend every team's meetings, and teams slipped back into old habits when they were absent. So Cashfree built a transparent leaderboard, fed by Jira automation and shown on a dashboard to teams and leaders. Each team was scored out of 5 on story descriptions and pointing, alignment of sprint goals with the quarterly plan, sticking to the sprint plan, sprint output, and retrospectives. Cashfree said it reviewed the metrics regularly to catch gaming, and rotated in new parameters as teams matured. Teams reportedly started discussing the scores in planning and stand-ups, and an engineering manager said attention to acceptance criteria and descriptions improved ([Cashfree blog, 20 June 2023](https://www.cashfree.com/blog/gamifying-agile-adoption/)).

    **PM lesson:** making practices visible can help habits spread when coaches can't be everywhere. But notice the risk Cashfree itself named: any points-based score can be gamed. Scoring "story points completed" or "adherence to plan" can push teams to pad estimates or avoid useful mid-sprint changes. If you measure agile practice, pair process scores with outcome and flow measures (cycle time, goals met, user impact), and keep rotating what you score, as Cashfree did.

!!! example "Shopify, January 2023: a 'calendar purge' of recurring meetings"
    In January 2023, Shopify's COO Kaz Nejatian told employees the company was deleting all recurring meetings with more than two people. It also made Wednesdays meeting-free, and limited meetings of more than 50 people to a six-hour window on Thursdays. Employees were urged to wait at least two weeks before adding meetings back, and to be selective. Shopify said the purge removed about 10,000 events, or more than 76,500 hours of meetings ([Fortune, 3 January 2023](https://fortune.com/2023/01/03/shopify-cutting-meetings-worker-productivity/)).

    **PM lesson:** recurring meetings, including agile ceremonies, pile up quietly. Each one made sense when it was created; together they can eat a team's week. Shopify's move was company-wide and blunt, but the principle works at team level too: every few months, list your recurring meetings, ask what decision or learning each one produces, and cut or shorten the rest. Scrum's own timeboxes are maximums, not targets.

## Common mistakes

!!! warning "Watch out for"
    - **"Agile" as a set of rituals.** Stand-ups and sprints without frequent delivery and learning are waterfall with extra meetings.
    - **Sprint Goals that are ticket lists.** A goal should be one outcome-linked sentence that lets the team make trade-offs.
    - **Ignoring unplanned work.** If 30% of capacity goes to interruptions, plan for it, or every sprint will "fail".
    - **No WIP limits.** Starting everything at once makes everything late.
    - **Using velocity as a target or comparing teams by it.** Points inflate and quality drops.
    - **The Daily Scrum as a status report to the PM or manager.** It's for the Developers to plan their day.
    - **Retros with no follow-through.** One concrete change with an owner beats ten sticky notes.
    - **Delivery-only agile.** If nobody does discovery, the team efficiently ships things nobody needs.

## Common questions

**Is the PM the Scrum Master?**
No. The Scrum Master coaches the team on Scrum and removes blockers. The PM is usually the Product Owner, or works closely with one. Combining PM and Scrum Master in one person tends to blur "what to build" with "how we work", and the team loses a neutral coach.

**Scrum or Kanban: which is better?**
Neither in general. Scrum suits planned product work with a stable team; Kanban suits unpredictable, interrupt-driven work. Many teams use a mix: sprints for planning and retros, flow and WIP limits for day-to-day work.

**How long should a sprint be?**
Two weeks is the most common choice. Shorter sprints give faster feedback but more planning overhead. Sprints longer than a month aren't Scrum, per the Scrum Guide. If two-week sprints feel too short to finish anything, your stories are probably too big.

**What do I say when leaders ask "when will it be done?"**
Give a range based on data, not a single promised date. "Based on our last 3 months, 85% of items this size finish within 9 working days" is an honest Kanban-style answer. For bigger pieces, use your throughput to forecast a range of dates ([A7.4](04-working-with-engineers-estimates-and-tech-debt.md)).

**Can we change the sprint once it has started?**
Yes, within limits. The Scrum Guide allows scope to be renegotiated with the Product Owner as the team learns, as long as the Sprint Goal isn't put at risk. If the goal itself becomes obsolete, the Product Owner can cancel the sprint and the team re-plans.

**Do we still need agile if AI writes most of the code?**
Arguably more. Faster code writing makes small batches, clear acceptance criteria, WIP limits and quick feedback more important, because problems can now pile up faster too.

## In the interview

!!! question "In the interview"
    **How it's tested:** execution and "how do you work with engineering" questions, product owner interviews and behavioural questions ("tell me about a time a sprint went wrong"). Interviewers want to see that you understand *why* the practices exist, not just their names.

    **Sample question:** *"Your team keeps missing sprint commitments, and stakeholders are losing trust. What do you do?"*

    **Outline of a strong answer:**

    1. **Get the data first:** how much is carried over, how much work arrives unplanned, WIP, cycle time, and where items wait.
    2. **Find the cause, not the culprit:** too much WIP? stories too big? unplanned work not planned for? dependencies on other teams? unclear acceptance criteria?
    3. **Fix the system with the team:** set WIP limits, keep capacity for interruptions, split stories, write a one-sentence outcome-based Sprint Goal, and remove the biggest wait (e.g. code review).
    4. **Reset expectations with stakeholders:** share ranges and service level expectations instead of fixed dates; show the trend improving.
    5. **Measure and follow up:** goals met, cycle time and carry-over over the next 3 sprints; adjust in retros.
    6. **Avoid the trap:** don't push the team to "commit harder" or raise velocity targets; that creates gaming and burnout.

    Interviewers listen for data before opinions, system fixes rather than blame, and honest communication with stakeholders.

## Research happening now

!!! info "Research happening now"
    - **AI as an amplifier of delivery systems (DORA, Google Cloud, 2025 report; coverage continuing into 2026).** DORA's *State of AI-assisted Software Development* surveyed nearly 5,000 technology professionals and ran over 100 hours of interviews. It found AI use linked to higher throughput but also to rising instability, and stresses small batches, strong review and good internal platforms to turn AI speed into better delivery ([InfoQ summary, September 2025](https://www.infoq.com/news/2025/09/dora-state-of-ai-in-dev-2025); [follow-up coverage, March 2026](https://infoq.com/news/2026/03/ai-dora-report/)). *Status: large annual industry survey; correlational, not experimental.*
    - **How agile practitioners use AI (Age of Product, February 2026).** Stefan Wolpers' *AI4Agile Practitioners Report 2026* surveyed 289 Scrum Masters, agile coaches, product owners and PMs in over 20 countries. 83% used AI tools, but 55% spent 10% or less of their working time with them, and only 15% had formal training. The most common uses were bounded tasks such as preparing retrospectives, simplifying requirements and clustering feedback ([report page](https://age-of-product.com/ai4agile-practitioners-report-2026/)). *Status: small, likely self-selected sample from the author's own channels; not peer-reviewed.*

## Try it yourself (30 minutes)

Take a team you work in (or a college project, or even your household chores for a week). List everything that's currently "in progress".

1. Draw a simple board with 4–5 columns that match how work really flows.
2. Count your **WIP** and estimate your **throughput** (items finished per week).
3. Use Little's Law to estimate the average **cycle time**.
4. Choose a WIP limit and say what would change if you stuck to it for two weeks.
5. Write a one-sentence **Sprint Goal** for the next two weeks that's about an outcome, not a list.

??? success "Check your answer"
    A sample for a PM's own work:

    - **Board:** Ideas → Ready → Doing → Waiting on others → Done.
    - **WIP:** 12 items (4 PRDs, 3 research syntheses, 5 stakeholder follow-ups). **Throughput:** about 4 a week.
    - **Cycle time:** 12 ÷ 4 = 3 weeks on average, which explains why everything feels late.
    - **WIP limit:** 5. Expected effect: the average cycle time drops towards 5 ÷ 4 ≈ 1.25 weeks, with less switching and fewer forgotten items in "Waiting".
    - **Sprint Goal:** "Engineering can start the reorder feature with no open questions" rather than "write PRD, finish research, reply to 5 emails".

    Self-check:

    - Do your columns show where work *waits*, not just where it's worked on?
    - Is your WIP limit low enough to feel uncomfortable at first?
    - Could someone outside your team tell from your goal *why* the two weeks matter?

## How this connects

- [A7.2 User stories and acceptance criteria](02-user-stories-and-acceptance-criteria.md): the units of work that flow through sprints and Kanban boards.
- [A7.4 Working with engineers: estimates and tech debt](04-working-with-engineers-estimates-and-tech-debt.md): estimating, forecasting with throughput, and making room for technical work.
- [A7.5 Launches and release management](05-launches-and-release-management.md): how increments become releases users actually see.
- [A2.1 Continuous discovery](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md): the discovery track that runs alongside delivery.
- [A5.3 Managing the backlog and saying no](../05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md): keeping the Product Backlog short, ordered and honest.

## Go deeper

- **Guide:** [The Scrum Guide (2020)](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf) by Ken Schwaber and Jeff Sutherland. The official, short definition of Scrum; read it once instead of second-hand summaries. The [revision notes](https://scrumguides.org/revisions.html) explain what changed in 2020.
- **Guide:** [The Kanban Guide](https://kanbanguides.org/english/) by Daniel Vacanti, John Coleman and others. Free and short; defines the three practices and the four flow metrics.
- **Original:** [Manifesto for Agile Software Development](https://agilemanifesto.org/) and its [twelve principles](https://agilemanifesto.org/principles.html). One page; worth rereading whenever a process starts to feel heavy.
- **Book:** [*Kanban: Successful Evolutionary Change for Your Technology Business*](https://www.projectmanagement.com/books/461881/kanban--successful-evolutionary-change-for-your-technology-business) by David J. Anderson (2010). How Kanban came to software teams.
- **Book:** [*Shape Up*](https://basecamp.com/shapeup) by Ryan Singer (Basecamp). Free online; a well-argued alternative to sprints and backlogs.
- **Article:** [Dual-track development](https://jpattonassociates.com/dual-track-development/) by Jeff Patton (2017). Why discovery and delivery are one team's work, not two teams'.
- **Article:** [Story Points Revisited](https://ronjeffries.com/articles/019-01ff/story-points/Index.html) by Ron Jeffries (2019). A creator of XP on how story points get misused.
- **Report:** [DORA 2025: State of AI-assisted Software Development](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf). The full report on how AI changes software delivery.

## Key takeaways

- **Agile** is a set of values: deliver small and often, learn from real feedback, and respond to change. Rituals without frequent delivery aren't agile.
- **Scrum** gives a fixed rhythm: sprints of a month or less, three accountabilities, five events, and three artifacts with commitments (Product Goal, Sprint Goal, Definition of Done).
- **Kanban** manages continuous flow: visualise the work, limit work in progress, and improve using cycle time, throughput, WIP and work item age.
- **Little's Law:** cycle time = WIP ÷ throughput. Starting less is the fastest way to finish sooner.
- Write **outcome-based Sprint Goals**, plan for **unplanned work**, and never use **velocity** to compare or judge teams.
- Pair delivery with **discovery** (dual-track) so you build the right things, not just build things right.
- With AI coding tools, **small batches, clear acceptance criteria and WIP limits** matter more, because problems can pile up faster.

## Updates

*No updates yet.*
