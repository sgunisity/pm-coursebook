---
id: A7.2
title: "User stories and acceptance criteria"
last_reviewed: 2026-12-05
---

# A7.2 User stories and acceptance criteria

## In one line

A user story is a small promise to have a conversation about one user need, and its acceptance criteria are the agreed checks that tell everyone when that need is truly met.

## Why this matters

Your PRD ([A7.1](01-prds-and-specs.md)) says *what problem* you're solving and *why*. But engineers don't build a PRD in one go. They build it in small pieces, a few days at a time. User stories are those pieces.

If the pieces are badly cut, a lot goes wrong:

- Work takes three sprints instead of one, because a "story" was really a whole project.
- Engineers build the wrong thing, because the story said *what* to build but not *why*.
- Testers and engineers argue at the end about whether something is "done".
- The bugs users find are always the same kind: the empty state, the slow network, the second attempt, 29 February.

Good stories and acceptance criteria fix this. They're one of the most everyday skills a PM uses, and one of the most visible. Your engineers will judge you by the quality of your stories long before they see your strategy.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **User story** | A short description of something a user needs, written from their point of view, small enough to build in a few days. |
| **Acceptance criteria (AC)** | The specific conditions a story must meet to be accepted as done. They are testable: each one is clearly pass or fail. |
| **Epic** | A big piece of work that's too large for one sprint. It gets split into many stories. |
| **Definition of Done (DoD)** | The quality checklist that applies to *every* story (code reviewed, tested, tracked, accessible). Acceptance criteria are specific to *one* story. |
| **Given / When / Then** | A way of writing a test scenario: the starting situation, the action, and the expected result. |
| **INVEST** | A checklist for good stories: Independent, Negotiable, Valuable, Estimable, Small, Testable. |
| **Vertical slice** | A story that cuts through every layer (screen, logic, data) to deliver something a user can actually use, however small. |
| **Spike** | A short, time-boxed piece of research to answer a question the team can't estimate yet. It produces knowledge, not a feature. |

## The idea, simply

!!! tip "Analogy: ordering at a tailor"
    You walk into a tailor's shop in Lajpat Nagar and say, "I need a kurta for my sister's wedding next month. Something I can sit cross-legged in for three hours."

    That sentence is a **user story**. It says who you are, what you want and *why*. It doesn't say "use 2.5 metres of cotton-silk with a 4-inch side slit". The tailor knows more about cloth than you do. The *why* (sitting cross-legged for three hours) lets them make good choices you'd never think of.

    Then comes the **conversation**. The tailor asks about colour, sleeve length, pockets. They take your measurements.

    Finally, the **trial**. Before you pay, you try it on and check: does it fit at the shoulders? Can I sit down comfortably? Is it ready by the 14th? Those checks are the **acceptance criteria**. Everyone agreed on them *before* the stitching started, so there's no argument at the end.

Software stories work the same way. Let's build the idea up.

### 1. What a user story is (and isn't)

A user story is **a short note about a user need, written so that it starts a conversation**. It's not a specification. It's a placeholder for a discussion between the people who understand the need (you, design, users) and the people who'll build it (engineering, QA).

The idea comes from **Extreme Programming (XP)**, an agile method Kent Beck and colleagues developed in the late 1990s. In XP, the customer wrote each need on an index card. The card was small on purpose: you can't write a 40-page spec on a 3×5 card, so you're forced to talk.

Ron Jeffries, one of XP's creators, described a story in 2001 as three Cs ([Jeffries, 2001](https://ronjeffries.com/xprog/articles/expcardconversationconfirmation)):

| C | What it is | What it's for |
|---|---|---|
| **Card** | A short written token: a title and a sentence or two. | Planning, ordering, tracking. A reminder, not the full detail. |
| **Conversation** | The discussion between product, design, engineering and QA. | Where the real detail and shared understanding come from. |
| **Confirmation** | The acceptance tests agreed for the story. | How everyone knows the story is done and works. |

Most teams today keep the "card" in a tool like Jira, Linear or Azure DevOps. The rule still holds: **the card is the least important of the three Cs.** A perfect card with no conversation fails. A scruffy card with a great conversation usually works.

**What a story isn't:**

| Not a story | Why | What to do instead |
|---|---|---|
| "Build the payments module" | Too big; no user, no value | It's an epic. Split it. |
| "Add a Redis cache" | A technical task, not a user need | Make it a task under a story (e.g. "search results load in under 1 second"). |
| "Fix the UI" | Vague; nobody can test it | Say which screen, which problem, for whom, and how you'll know it's fixed. |
| A 6-page document with every pixel decided | It's a spec in disguise; no room to negotiate | Link to the design and PRD; keep the story about the need and the checks. |

### 2. The three-part template: who, what, why

The best-known way to write a story is:

> **As a** [type of user], **I want** [some goal] **so that** [some reason].

This template was developed by agile coach Rachel Davies at Connextra, a UK company, in the early 2000s, and Mike Cohn popularised it in his 2004 book *User Stories Applied* ([Cohn on why the template works](https://www.mountaingoatsoftware.com/blog/why-the-three-part-user-story-template-works-so-well); [book page](https://www.mountaingoatsoftware.com/books/user-stories-applied)).

Each part does a job:

| Part | Its job | Weak version | Strong version |
|---|---|---|---|
| **Who** | Keeps the team thinking of a real person and context | "As a user…" | "As a first-time investor on a ₹500 SIP…" |
| **What** | States the goal, not the button | "I want a dropdown of banks" | "I want to set up my monthly payment without leaving the app" |
| **Why** | Lets the team choose the best way to deliver it | "so that I can pay" | "so that I don't miss a SIP date and lose my rupee-cost averaging" |

The **why** is the most valuable part, and the most often skipped. Cohn gives the example of a spell-checker: if the reason is "so that I don't send emails with typos", a checker that underlines words *as you type* serves the goal better than one you run at the end. Without the *why*, engineers have to guess, and their guess may be good engineering but the wrong product.

Two things to know about the template:

- **It's a tool, not a law.** Some stories read awkwardly in it. Cohn himself says he now often writes "I need" or "I must" instead of "I want", because some things (like a strong password rule) aren't things users *want* ([source](https://www.mountaingoatsoftware.com/blog/why-the-three-part-user-story-template-works-so-well)).
- **"As a user" is a smell.** If you can't name a more specific type of user, you probably don't know who the story is for yet. Go back to your personas and jobs ([A1.3](../01-understanding-users-user-sense/03-personas-and-jobs-to-be-done.md)).

**A close cousin: the job story.** Some teams prefer a format that starts from the *situation* rather than the *person*: "**When** [situation], **I want to** [motivation], **so I can** [expected outcome]." For example: "When my salary hasn't arrived by the 3rd, I want to move my SIP date, so I can avoid a bounced auto-debit charge." Job stories come from the Jobs-to-be-Done world ([A1.3](../01-understanding-users-user-sense/03-personas-and-jobs-to-be-done.md)). They work well when the same person behaves very differently in different situations. Use whichever helps your team think more clearly; don't mix both styles on one board.

### 3. INVEST: what a good story looks like

In 2003, Bill Wake published a six-letter checklist for good stories, **INVEST** ([Wake, 2003](https://xp123.com/?p=67)). It's still the most widely used quality test.

| Letter | Means | Quick test | Fix if it fails |
|---|---|---|---|
| **I**ndependent | Can be built and released in (almost) any order | "Can we ship this without waiting for story X?" | Combine tightly linked stories, or cut along a different line |
| **N**egotiable | Captures the need; details are worked out together | "Does it dictate the solution?" | Remove design and tech instructions; keep the goal and checks |
| **V**aluable | Matters to a user or customer | "Who would notice if we shipped only this?" | Merge with the story that gives it value, or rewrite as a vertical slice |
| **E**stimable | The team understands it well enough to size it | "Can engineers give a rough size?" | Clarify, or run a spike first |
| **S**mall | Fits comfortably in a sprint (ideally a few days) | "Can it be done in under half a sprint?" | Split it (see below) |
| **T**estable | Everyone can tell if it works | "Can we write acceptance criteria for it?" | Make the vague words measurable |

INVEST is a checklist, not a scoring system. Some stories will bend one letter. Stories inside a new product often aren't fully *Independent*, for example. That's fine, as long as you bend it knowingly.

### 4. Acceptance criteria: how we'll know it's done

Acceptance criteria are the **Confirmation** in the three Cs. They turn "I want to set up a SIP" into a list of checks that are clearly pass or fail.

Good acceptance criteria are:

- **Testable:** a tester can say yes or no without asking you.
- **About behaviour, not implementation:** "the user sees their next debit date" rather than "call the getMandate API".
- **Complete for the risky cases:** they cover what happens when things go wrong, not only the happy path.
- **Short:** usually 3–8 per story. If you need 15, the story is probably too big.
- **Agreed before work starts:** written by the PM, sharpened with engineering and QA during refinement.

There are two common styles.

**Style 1: a rules list.** Simple bullet points. Fast to write; good for straightforward stories.

> **Story:** As a first-time investor, I want to choose my SIP date, so that the debit lands just after my salary.
>
> - User can choose any date from 1 to 28.
> - The default is the 5th.
> - The screen shows the next debit date in words ("Next debit: 5 January").
> - If the chosen date is within 3 days, the first debit happens next month, and the screen says so.
> - Works in English and Hindi.

**Style 2: scenarios in Given / When / Then.** Each scenario describes one example of behaviour. This format was developed by Daniel Terhorst-North and Chris Matts as part of **behaviour-driven development (BDD)**, and Martin Fowler describes it as a way of "specifying a system's behaviour using examples" ([Fowler, 2013](https://martinfowler.com/bliki/GivenWhenThen.html)).

```text
Scenario: Date too close to today
  Given today is 3 March
  And the user chooses the 5th as their SIP date
  When they confirm the SIP
  Then the first debit is scheduled for 5 April
  And the screen says "Your first debit is on 5 April because 5 March is too soon"
```

- **Given** sets up the starting situation.
- **When** is the one action being tested.
- **Then** is the result everyone can check.

Scenarios take longer to write, but they're much harder to misunderstand. Some teams turn them straight into automated tests using tools like Cucumber.

**Which style when?**

| Situation | Better style |
|---|---|
| Simple UI change, low risk | Rules list |
| Money, dates, limits, permissions, anything with "if" in it | Given / When / Then |
| Team uses automated BDD tests | Given / When / Then |
| Early discovery, idea still changing | A few rules; add scenarios once it settles |

You can mix them: a short rules list, plus scenarios for the tricky bits.

### 5. Where to look for the acceptance criteria you've missed

Most bugs that reach users aren't in the happy path. They live in the cases nobody wrote down. Here's a checklist to run on every story with real risk:

| Category | Question to ask | Example criterion |
|---|---|---|
| **Empty and first-time states** | What does a brand-new user see? | "With no saved addresses, the screen shows 'Add your first address'." |
| **Errors and failures** | What if the network, bank or partner fails? | "If the bank doesn't respond in 30 seconds, show 'Payment pending' and do not charge again." |
| **Limits and boundaries** | What are the min, max, and just-over cases? | "₹1,00,000 is allowed; ₹1,00,001 shows the limit message." |
| **Dates and time** | Month ends, 29 Feb, time zones, midnight | "A SIP on the 31st is not allowed; dates stop at 28." |
| **Repeats and retries** | What if the user taps twice or comes back? | "Tapping 'Pay' twice creates one payment." |
| **Permissions and roles** | Who can and can't do this? | "A family member added as 'viewer' cannot cancel the SIP." |
| **Devices and networks** | Low-end Android, 3G, small screens | "The screen loads in under 3 seconds on a 2 GB RAM phone on 3G." |
| **Language and accessibility** | Hindi, long words, screen readers | "All labels are read correctly by TalkBack." ([A6.4](../06-product-design-and-ux/04-usability-heuristics-and-accessibility.md)) |
| **Tracking** | How will we know it's used? | "Event `sip_date_chosen` fires with property `date`." |
| **Rules from outside** | Regulators, payment networks, app stores | "Auto-debit is only attempted outside peak hours set by the payment network." |

You don't need a criterion for every row on every story. But you should *ask* every row on every story that touches money, identity or data.

### 6. Epics, stories and tasks: the hierarchy

Work usually sits in three or four levels:

```mermaid
flowchart TD
    I["Initiative / outcome:<br/>more first-time investors<br/>stay invested"] --> E1["Epic: SIP setup"]
    I --> E2["Epic: SIP reminders"]
    E1 --> S1["Story: choose SIP date"]
    E1 --> S2["Story: set up auto-debit"]
    E1 --> S3["Story: see SIP summary"]
    S2 --> T1["Task: mandate API call"]
    S2 --> T2["Task: pending-state screen"]
```
<p class="caption">Stories sit in the middle: big enough to matter to a user, small enough to build in days. Tasks are how engineers split a story; users never see them.</p>

| Level | Who it's for | Typical size | Written by |
|---|---|---|---|
| **Initiative / outcome** | Leadership | A quarter or more | PM with leadership |
| **Epic** | Product team | Several sprints | PM |
| **Story** | Product team, users | 1–5 days | PM, with the team |
| **Task / sub-task** | Engineers | Hours | Engineers |

The PM owns the top three levels. Engineers own tasks. A common mistake is a PM writing tasks ("create the database table"): it takes the *how* away from the people best placed to decide it.

### 7. Splitting stories: thin slices, not layers

A big story is the most common problem in delivery. Big stories are hard to estimate, hide risk, and often finish at the very end of a sprint (or not at all).

The key rule: **split vertically, not horizontally.**

- A **horizontal** split cuts by technical layer: "build the API", "build the screen", "write the tests". None of these is usable on its own. You only find out if it all works at the very end.
- A **vertical** split cuts by *user value*: each slice goes through every layer and does something real, however small. You can demo it, test it and learn from it.

Think of a layered cake. A horizontal slice gives you only sponge, or only cream. A vertical slice gives you a little of every layer in one bite. That's what users eat.

Agile coach Richard Lawrence of Humanizing Work has published some of the most widely used story-splitting patterns ([episode: how to split a user story](https://the-humanizing-work-show.castos.com/episodes/175-how-to-split-a-user-story)). Here are the most useful ones, with examples:

| Split by… | Big story | Thinner slices |
|---|---|---|
| **Workflow steps** | "User can buy insurance" | Get a quote → fill details → pay → receive policy (each its own story) |
| **Simple first, then variations** | "Pay with any method" | UPI first; then cards; then net banking |
| **Business rules** | "Apply discount codes" | Flat ₹ off first; then % off; then first-order-only rules |
| **Data types or sources** | "Import contacts" | From phone contacts first; then from a CSV |
| **Happy path, then errors** | "Book a cylinder refill" | Successful booking first; then "agency closed", "payment failed" |
| **Defer performance** | "Search 50 lakh products in 200 ms" | Correct results first; then fast results |
| **Manual first, automate later** | "Auto-approve refunds under ₹500" | Ops team approves from a simple list; automation next |
| **Spike first** | "Use the new bank partner's API" | 2-day spike to test the API; then real stories |

Ron Jeffries suggests a simple stopping rule: keep slicing until each story needs only **one acceptance test**, a trick he credits to Neil Killick ([Jeffries, Story Points Revisited](https://ronjeffries.com/articles/019-01ff/story-points/Index.html)). Few teams go that far, but it's a useful direction.

**Where stories come from.** Story mapping ([A6.2](../06-product-design-and-ux/02-user-story-mapping.md)) is the best way to find the stories for a whole journey and to choose a thin first release. This chapter is about what happens next: writing each card well enough to build.

## Framework: Card, Conversation, Confirmation in practice

The three Cs come from Ron Jeffries in [2001](https://ronjeffries.com/xprog/articles/expcardconversationconfirmation). INVEST comes from Bill Wake in [2003](https://xp123.com/?p=67). Given / When / Then comes from behaviour-driven development, developed by Daniel Terhorst-North and Chris Matts in the mid-2000s ([Fowler](https://martinfowler.com/bliki/GivenWhenThen.html)). Together they make a simple, repeatable way to go from "an idea in the PRD" to "a story the team can build this week".

**Step 1: Start from the slice, not a blank page.** Take the next release slice from your story map ([A6.2](../06-product-design-and-ux/02-user-story-mapping.md)) and the outcome from your PRD ([A7.1](01-prds-and-specs.md)). Every story should trace back to both. If it doesn't, ask why it's on the board.

**Step 2: Write the card.** One title, plus who / what / why. Keep it to two or three lines. Link the design and PRD rather than copying them in.

**Step 3: Draft the acceptance criteria.** Write the happy path first. Then run the checklist from section 5 (empty states, errors, limits, dates, retries, permissions, devices, language, tracking, outside rules). Use Given / When / Then for anything with money, dates or "if".

**Step 4: Hold the conversation.** Before the sprint, sit down for 15–30 minutes with at least one engineer and one tester. Many teams call this a "three amigos" session (product, engineering, testing). A good format is **example mapping**, introduced on the [Cucumber blog](https://cucumber.io/blog/example-mapping-introduction) by Matt Wynne. You lay out four kinds of card:

- the **story** itself
- the **rules** it must follow
- concrete **examples** of each rule
- **questions** nobody can answer yet

If the questions pile up, the story isn't ready. If the rules pile up, it's too big: split it.

**Step 5: Run the INVEST check.** Especially *Small* and *Testable*. Split anything bigger than about half a sprint.

**Step 6: Agree it's "ready".** The team agrees the story is clear enough to start. Some teams use a short "definition of ready" checklist (has AC, has design, no open questions, fits in a sprint). Use it as a reminder, not a gate, or it turns into a mini-waterfall.

**Step 7: Build, then confirm against the criteria.** When the story is built, check every criterion, ideally in a short demo. A story is accepted only when it meets **its own acceptance criteria *and* the team's Definition of Done**.

```mermaid
flowchart LR
    A["Story map slice<br/>+ PRD outcome"] --> B["Card:<br/>who / what / why"]
    B --> C["Draft acceptance<br/>criteria"]
    C --> D["Conversation:<br/>example mapping"]
    D -->|too many rules| B
    D --> E["INVEST check<br/>& ready"]
    E --> F["Build"]
    F --> G["Confirm: AC +<br/>Definition of Done"]
```
<p class="caption">The loop back from the conversation to the card is normal: good conversations often split one story into two or three.</p>

**When to use:** for any team that builds in short cycles (Scrum, Kanban or anything in between, see [A7.3](03-agile-scrum-and-kanban.md)). It works for consumer apps, B2B software, internal tools and APIs.

**When not to (or when to lighten it):**

- **Tiny fixes and copy changes:** a one-line bug ticket with a screenshot and "expected vs actual" is enough.
- **Pure discovery work:** while you're still testing whether a problem is worth solving ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)), write experiments, not stories.
- **Very small, co-located teams:** a founder and two engineers at one table may need only a title and a quick chat. Add structure when misunderstandings start costing you rework.
- **Heavily regulated or contractual work** may need *more* than stories: formal requirements, traceability and sign-off. Stories can still organise the work, but they won't be the whole record.

## Diagram

![A user story card with the front showing who, what and why, the back showing acceptance criteria as rules and scenarios, and a Definition of Done strip that applies to every story](../../assets/A7.2/story-card-anatomy.svg)
<p class="caption">Notice the split: the front of the card is about value, the back is about checks, and the Definition of Done strip is the same for every story.</p>

## Worked example

You're the PM at **BasketBuddy**, a grocery app working with neighbourhood kirana stores in Bengaluru and Hyderabad. Research shows many users buy almost the same basket every week. Your PRD's goal is to raise **repeat orders per user**. The design team has mocked up a "Reorder your usual" feature.

**Step 1: The starting epic.** The first draft in the backlog reads:

> "Reorder feature: users can reorder previous baskets with substitutions, scheduling and smart suggestions."

Engineering sizes it at about **3 sprints (6 weeks)**. It's not a story; it's an epic with four ideas hiding inside it.

**Step 2: Split it into vertical slices.** Using the patterns from section 7 (workflow, simple first, defer variations):

| # | Story (card) | Slice type | Rough size |
|---|---|---|---|
| 1 | As a weekly shopper, I want to add my last order to my cart in one tap, so that my weekly shop takes seconds, not minutes. | Simplest useful version | 3 days |
| 2 | …I want to see which items from my last order are out of stock, so that I'm not surprised at checkout. | Error path | 2 days |
| 3 | …I want to pick a replacement for an out-of-stock item, so that I still get everything I need. | Variation | 4 days |
| 4 | …I want to choose from my last 5 orders, not only the latest, so that I can repeat my "month-start" big shop. | Variation | 2 days |
| 5 | …I want a reminder on the day I usually order, so that I don't forget. | New behaviour | 3 days |

Story 1 can ship in the **first sprint**. "Smart suggestions" is parked: it's a different bet with its own discovery.

**Step 3: Acceptance criteria for story 1.** Rules first:

- A "Reorder last basket" button shows on the home screen for users with at least one delivered order.
- Tapping it adds all items from the most recent *delivered* order to the cart, at **today's** prices.
- If the cart already has items, the user is asked: "Add to your current cart or replace it?"
- Items now out of stock are not added; a message says how many were skipped (detail in story 2).
- The cart opens within 2 seconds on a 2 GB RAM Android phone on a 4G connection.
- Event `reorder_tapped` fires, with properties `items_in_order` and `items_added`.

Then scenarios for the risky bits:

```text
Scenario: Prices have changed since the last order
  Given my last delivered order had 1 kg atta at ₹62
  And atta now costs ₹65
  When I tap "Reorder last basket"
  Then atta is added to my cart at ₹65
  And the cart shows "Prices updated since your last order"

Scenario: Last order was cancelled
  Given my most recent order was cancelled
  And the order before it was delivered
  When I tap "Reorder last basket"
  Then the items from the delivered order are added
```

**Step 4: The conversation changes the story.** In the example mapping session, the tester asks: "What about loose items sold by weight, like 750 g tomatoes?" Nobody knows. That becomes a question card. The engineer points out that the store a user ordered from may now be closed. That's a new rule. You agree: if the original store is closed, story 1 shows "Your usual store is closed right now" and doesn't reorder. Handling a different store becomes a later story.

Six rules, nine examples, two questions. The questions are answered within a day, and the story is ready.

**Step 5: Compare with last quarter.** Your team ran the previous quarter with one-line tickets and no agreed criteria. You pull the numbers from your tracker:

| Measure | Last quarter (no AC) | This quarter (AC + example mapping) |
|---|---|---|
| Stories reopened after QA | 38% | 14% |
| Bugs found by users in the first 2 weeks after release | 22 | 9 |
| Average story cycle time (start to done) | 7.5 days | 4 days |
| Share of sprint spent on rework | about 20% | about 10% |

*These are illustrative numbers for a realistic team; your own tracker will give yours. The point is which numbers to compare.*

**Step 6: What is it worth?** Two sources of value:

1. **Shipping the first slice sooner.** Story 1 ships after about 2 weeks instead of 6. Suppose an A/B test later shows reorder lifts orders per active user by 2%. With 4,00,000 monthly ordering users placing about 3 orders a month, that's 12,00,000 orders. 2% of that is **24,000 extra orders a month**. At a contribution margin (profit after delivery and other direct costs) of about ₹40 per order, that's about **₹9.6 lakh a month**. Shipping 4 weeks earlier is worth roughly **₹9 lakh**, plus 4 weeks of earlier learning.
2. **Less rework.** Rework fell from about 20% to about 10% of a 6-engineer team's time: 0.6 of an engineer, every month. At a fully loaded cost of about ₹2 lakh per engineer per month, that's around **₹1.2 lakh a month**, or over **₹14 lakh a year**, of engineering time freed for new work.

Neither number needs to be precise. What matters is the shape: **small, well-specified stories ship value sooner and waste less effort.**

## Going deeper: nuances and trade-offs

### 1. How much detail is "enough"? It depends on distance

The three Cs assume the conversation is easy: the PM, engineers and testers sit near each other and share context. The further apart people are, the more the *card* has to carry.

| Situation | How much to write |
|---|---|
| Small team, same room, long history together | Title, why, 3–5 AC. Talk for the rest. |
| Remote team across time zones | Full AC, scenarios for tricky rules, links to design, recorded walkthrough |
| Outsourced vendor or fixed-price contract (common with Indian IT services) | AC become part of the contract. Write them carefully; get explicit sign-off. |
| Regulated work (banking, insurance, health) | AC plus a link to the rule or circular each one comes from, for audit |
| AI coding agents building the story | Very explicit AC and examples; the agent can't ask in the corridor ([A7.1](01-prds-and-specs.md) on spec-driven development) |

A useful test: *could someone who missed the conversation build the right thing from the card and its AC?* For a remote or outsourced team, the answer must be yes.

### 2. Acceptance criteria vs Definition of Done vs test cases

These three are often mixed up:

| | Applies to | Written by | Example |
|---|---|---|---|
| **Acceptance criteria** | One story | PM, sharpened with the team | "Reorder adds items at today's prices." |
| **Definition of Done** | Every story | The whole team | "Code reviewed, automated tests pass, analytics events verified, works with TalkBack, released behind a flag." |
| **Test cases** | One story, in detail | QA / engineers | "Step 1: log in as user with 3 orders… Step 7: check price ₹65." |

The Scrum Guide makes the Definition of Done a formal commitment of the team: a description of the quality an increment must meet ([Scrum Guide 2020](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf)). Keep repeated quality rules (accessibility, tracking, security review) in the DoD instead of copying them into every story. Your AC then stay short and specific.

Non-functional requirements (speed, security, reliability) sit in between. If one applies everywhere ("every screen loads in under 3 seconds on 4G"), put it in the DoD. If it's special to this story ("search returns in under 300 ms"), put it in the AC.

### 3. Writing Given / When / Then well

Scenarios are easy to write badly. Four rules help:

- **Describe behaviour, not clicks.** "When I reorder my last basket" beats "When I tap the green button at the top-right and scroll down". Clicks change with every redesign; behaviour doesn't.
- **One behaviour per scenario.** If you have three "When"s, you have three scenarios.
- **Use real, specific examples.** "Given atta costs ₹65" is clearer than "Given the price has changed". Concrete numbers expose disagreements early.
- **Don't turn scenarios into scripts.** Ten setup lines usually mean the scenario is testing too much at once.

Given / When / Then adds overhead. For simple stories, a rules list is faster and just as clear. Use scenarios where misunderstanding would be expensive.

### 4. "As a developer…": technical work and enablers

Not all work is a user feature. Upgrading a database, paying down tech debt, or adding logging are all real and necessary. Teams often force them into the template: "As a developer, I want to upgrade the database, so that it's upgraded." That helps nobody.

Better options:

- **Tie it to a user or business outcome where you can.** "Search results load in under 1 second for 99% of users" explains *why* the database work matters, and makes it easier to prioritise.
- **Call it what it is.** Many teams use an "enabler" or "tech task" type for work with no direct user value, with its own clear done criteria ("migration complete, zero data loss, rollback tested").
- **Make room by policy, not by persuasion.** Many teams protect a share of each sprint (often 15–25%) for this kind of work, so it doesn't have to "win" against features every time. See [A7.4](04-working-with-engineers-estimates-and-tech-debt.md).

### 5. Stories for AI features: criteria become thresholds

For normal software, an acceptance criterion is pass or fail on one example. AI features are **probabilistic**: the same input can give different outputs, and some will be wrong ([B0.1](../../part-b/00-foundations/01-what-makes-ai-products-different.md)). So "the summary is accurate" can't be tested on one example.

Instead, AI acceptance criteria usually look like this:

| Traditional AC | AI-feature AC |
|---|---|
| "Shows the order total" | "On our 200-case test set, the summary states the correct order total in at least 98% of cases" |
| "Error message on failure" | "When confidence is low, the bot hands off to a human instead of guessing, in at least 95% of the 50 'unclear' test cases" |
| "Response in 2 seconds" | "p90 time to first token under 1.5 seconds" |
| — | "Zero cases in the safety test set where the bot gives medical dosing advice" |

In other words, the acceptance test for an AI story is an **eval**: a test set, a grader and a threshold ([B3.1](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md)). As a PM, your job is to agree the test set and the threshold *before* the work starts, exactly as you would with ordinary AC.

### 6. B2B, platform and API stories

Stories work beyond consumer apps, but the "user" changes:

- **B2B products** have several roles in one account: an admin who sets things up, an approver, an everyday user. Name the role precisely ("As a finance approver at a 200-person company…"). Permissions become a big part of the AC.
- **Platform and API products** have developers as users. A good story might be: "As a developer integrating our payments API, I want a clear error code when a UPI handle is invalid, so that I can show my user a helpful message." AC then include response codes, documentation and backward compatibility.
- **Internal tools** have operations staff as users. Their AC often include speed for repeated actions ("an agent can approve 50 refunds in under 5 minutes").

### 7. Estimating stories: points, sizes and their limits

Teams usually estimate stories so they can plan how much to take on. Many use **story points**, a relative size (a 5 is "about two and a half times a 2"). Ron Jeffries, who says he may have invented story points, has written that he's now "a little sorry", because points are often misused to compare teams or push for "more" ([Jeffries, 2019](https://ronjeffries.com/articles/019-01ff/story-points/Index.html)). His alternative is to slice stories so small that they're all about the same size, then simply count them.

As a PM, the important things are:

- Estimates are for the team's planning, not a promise or a performance score.
- Big estimates are a signal to split, not to negotiate the number down.
- Never compare velocity (points per sprint) between teams. Points aren't a shared currency.

Estimation, forecasting and tech debt are covered in depth in [A7.4](04-working-with-engineers-estimates-and-tech-debt.md).

### 8. Using AI to draft stories (carefully)

Tools like Jira, Linear and general AI assistants can now turn a PRD or meeting notes into a draft list of stories and acceptance criteria in seconds. This is useful for a first pass. But early research suggests real limits. In a 2025 preprint, researchers found that stories generated by language models were comparable to human-written ones on coverage and style, but less diverse and creative, and they met acceptance-quality criteria less often ([Quattrocchi et al., 2025](https://arxiv.org/abs/2507.15157)).

A sensible way to use AI here:

- Let it draft the list and the obvious criteria.
- Then run the edge-case checklist (section 5) yourself; that's where AI drafts are thinnest.
- Hold the conversation with the team as usual. The value of a story was always in the shared understanding, not the text.
- Never paste customer data or unreleased plans into tools your company hasn't approved.

## Real-world examples (2023 onwards)

!!! example "New Zealand's leap-day fuel outage, February 2024: the date nobody wrote a criterion for"
    On 29 February 2024, self-service payment at around 1,200 fuel stations across New Zealand stopped working for about 14 hours. The payment software, from supplier Invenco, had a date problem tied to the leap day, introduced in a recent software upgrade. Brands with unmanned stations, such as Gull and BP, were affected; the faulty code was found and fixed that evening ([RNZ, 1 March 2024](https://www.rnz.co.nz/news/business/510557/finding-issue-behind-petrol-station-leap-day-glitch-took-some-head-scratching)).

    **PM lesson:** 29 February comes round only every four years, so it's exactly the kind of case that slips through when acceptance criteria cover only the happy path. A simple "Given today is 29 February…" scenario, prompted by the "dates and time" row of the edge-case checklist, is cheap. Missing it cost a whole country's self-service fuel for most of a day. Edge cases aren't rare when you have millions of users: they're guaranteed.

!!! example "NPCI's UPI API limits, August 2025: outside rules become acceptance criteria"
    From 1 August 2025, NPCI (the body that runs UPI) required every UPI app to follow new limits. These included at most 50 balance checks per app per day, at most 25 "list my accounts" requests per day, autopay debits only outside peak hours (10 am–1 pm and 5–9:30 pm), and the available balance shown after every successful transaction. NPCI said heavy non-financial traffic, such as repeated balance checks, was overloading the system. Apps had to comply by 31 July and submit system audits by 31 August, with penalties or API restrictions possible for those that didn't ([Business Standard, 29 July 2025](https://www.business-standard.com/finance/personal-finance/upi-apps-to-limit-balance-checks-autopay-from-aug-1-how-changes-help-you-125072900572_1.html)).

    **PM lesson:** for a payments PM, each of these rules turns directly into acceptance criteria: "Given the user has checked their balance 50 times today, when they try again, then…". What does the user see? Is the 51st attempt blocked with a helpful message, or does the app quietly stop the background checks it was doing without being asked? Rules from regulators and networks belong in the "rules from outside" row of your checklist, with a link to the circular, so that auditors and future team members can see where each criterion came from.

## Common mistakes

!!! warning "Watch out for"
    - **Writing stories that are really epics.** If it can't be finished in half a sprint, split it vertically.
    - **Skipping the "so that".** Without the *why*, engineers can't make good trade-offs, and you can't check the story is worth doing.
    - **"As a user…" on every card.** Name a specific type of user, or you haven't decided who it's for.
    - **Acceptance criteria that only cover the happy path.** Errors, limits, dates, retries and permissions are where real bugs live.
    - **Vague criteria** like "fast", "easy", "user-friendly". Replace them with numbers or observable behaviour.
    - **Writing the solution into the story** ("add a dropdown with these 6 options"). Keep the need and checks; leave room to negotiate the how.
    - **Treating the ticket as the whole thing.** A perfect card with no conversation still produces the wrong feature.
    - **Changing acceptance criteria quietly mid-sprint.** If the criteria change, say so openly and re-plan; otherwise "done" means different things to different people.

## Common questions

**Who writes user stories: the PM or the team?**
Usually the PM drafts them, because the PM is closest to the user need. But the best stories are finished *together*: engineers and testers add criteria, split stories and spot risks. In Scrum, ordering the backlog is the Product Owner's accountability, which is often the PM ([A0.3](../00-the-pm-role/03-product-vs-project-vs-program-management-types-o.md)).

**How many acceptance criteria should a story have?**
Typically 3–8. Fewer than 3 often means you haven't thought about failure cases. More than 10 usually means the story is too big.

**Do I have to use "As a… I want… so that…"?**
No. It's a helpful default that forces you to name the user and the reason. Job stories ("When… I want to… so I can…") or a plain sentence with a clear *why* work too. What matters is the who, the need and the reason, plus testable criteria.

**Can acceptance criteria change during a sprint?**
They can, if you learn something important, but do it openly. Talk to the team, check whether the story still fits the sprint, and update the card. Small clarifications are normal; new scope usually means a new story.

**What's the difference between a user story and a requirement in a PRD?**
A PRD requirement states *what must be true* for the whole feature ([A7.1](01-prds-and-specs.md)). Stories break that into buildable pieces, each with its own checks. One PRD requirement often becomes several stories.

**Should bugs be written as stories?**
Usually not. A bug report needs steps to reproduce, expected vs actual behaviour, and severity. Turn it into a story only if "fixing" it really means building new behaviour.

## In the interview

!!! question "In the interview"
    **How it's tested:** stories and criteria come up in execution interviews, product owner interviews and take-home assignments. You may be asked to write stories for a feature, critique a badly written story, or explain how you'd work with engineers to define "done".

    **Sample question:** *"We're adding 'Split the bill' to a UPI payments app. Write the main user stories and acceptance criteria for the first release."*

    **Outline of a strong answer:**

    1. **Clarify the goal and users:** who pays first, who owes; is the goal more payments, or more new users invited?
    2. **Sketch the journey and pick a thin first slice:** create a split → friends get a request → they pay → payer sees who has paid. Leave out uneven splits and reminders for later.
    3. **Write 3–4 stories with who / what / why,** e.g. "As the person who paid for dinner, I want to split the amount equally among friends in my contacts, so that I get my money back without awkward reminders."
    4. **Give acceptance criteria, including edge cases:** amounts that don't divide evenly (₹1,000 ÷ 3), a friend not on UPI, a request that expires, a friend paying twice, payment limits.
    5. **Mention the Definition of Done and tracking:** events for split created and paid, accessibility, Hindi support.
    6. **Say how you'd confirm with the team:** a short example mapping session before the sprint.

    Interviewers listen for a clear user and *why*, vertical slicing, and edge cases that show real product judgement.

## Research happening now

!!! info "Research happening now"
    - **Can language models write good acceptance criteria? (Tampere University and University of Jyväskylä, July 2026).** Siddeeq and colleagues compared two ways of generating Given / When / Then scenarios with an AI model from 107 requirements across four requirements documents. Grouping requirements into epics first produced scenarios that four expert raters scored higher on correctness and completeness. But the simpler approach covered more *negative* (failure) cases: 81% against 67%. *Status: [preprint](https://arxiv.org/pdf/2607.01980), accepted at the SEET 2026 conference; small sample, one model, and the authors built one of the two systems.*
    - **AI-written user stories vs human ones (July 2025).** Giovanni Quattrocchi, Liliana Pasquale, Paola Spoletini and Luciano Baresi had ten language models play the role of customers in interviews and produce user stories. The stories matched human-written ones on coverage and style but were less diverse, and they met acceptance-quality criteria less often. The models were, however, reliable at *judging* story quality when given clear criteria. *Status: [preprint](https://arxiv.org/abs/2507.15157), not yet peer-reviewed.*

## Try it yourself (25 minutes)

Pick a feature in an app you use often, such as "schedule a recharge" in a mobile wallet, or "save a delivery address" in a food app.

1. Write it as one **epic** in a single sentence.
2. Split it into **4–5 vertical stories** using at least two splitting patterns from section 7.
3. For the first story, write **5–7 acceptance criteria**: a rules list plus at least **two Given / When / Then scenarios** for the riskiest cases.
4. Run **INVEST** on that story and the **edge-case checklist** from section 5. Add anything you missed.

??? success "Check your answer"
    For "save a delivery address", a strong answer might include:

    - **Epic:** Users can save, choose and manage delivery addresses.
    - **Stories:** save the current location as an address → add a flat number and landmark → label it Home/Work/Other → choose a saved address at checkout → edit or delete an address.
    - **Story 1 AC (sample):** location is pre-filled from GPS with permission; if permission is refused, the user can search for an address; the pin can be moved; "Save" is disabled until a flat or house number is added; the address appears at checkout within the same session; event `address_saved` fires.
    - **Scenario:** *Given* the user refused location permission, *when* they tap "Add address", *then* they see a search box and a short note on why location helps.

    Self-check:

    - Does every story have a specific user and a *why*?
    - Could each story be shipped and used on its own?
    - Do your criteria cover at least one error, one limit and one permission or device case?
    - Could a tester say pass or fail on every criterion without asking you?

## How this connects

- [A6.2 User story mapping](../06-product-design-and-ux/02-user-story-mapping.md): where stories come from, and how to choose a thin first release slice.
- [A7.1 PRDs and specs](01-prds-and-specs.md): the problem, goals and requirements that stories break down into buildable pieces.
- [A7.3 Agile, Scrum and Kanban](03-agile-scrum-and-kanban.md): the delivery rhythms in which stories are planned, built and accepted.
- [A7.4 Working with engineers: estimates and tech debt](04-working-with-engineers-estimates-and-tech-debt.md): sizing stories, forecasting and making room for technical work.
- [B3.1 Evals](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md): how acceptance criteria become test sets and thresholds for AI features.

## Go deeper

- **Book:** [*User Stories Applied*](https://www.mountaingoatsoftware.com/books/user-stories-applied) by Mike Cohn (2004). The classic on writing, splitting and estimating stories.
- **Book:** [*User Story Mapping*](https://www.oreilly.com/library/view/user-story-mapping/9781491904893/) by Jeff Patton (2014). Why the conversation matters more than the card, and how to organise stories around a journey.
- **Article:** [Essential XP: Card, Conversation, Confirmation](https://ronjeffries.com/xprog/articles/expcardconversationconfirmation) by Ron Jeffries (2001). The short original on the three Cs.
- **Article:** [INVEST in Good Stories, and SMART Tasks](https://xp123.com/?p=67) by Bill Wake (2003). The source of the INVEST checklist, with a test for each letter.
- **Article:** [Why the three-part user story template works so well](https://www.mountaingoatsoftware.com/blog/why-the-three-part-user-story-template-works-so-well) by Mike Cohn. The origin of "As a… I want… so that…" and when to bend it.
- **Article:** [Given When Then](https://martinfowler.com/bliki/GivenWhenThen.html) by Martin Fowler (2013). A short explanation of the scenario format and where it comes from.
- **Article:** [Introducing Example Mapping](https://cucumber.io/blog/example-mapping-introduction) by Matt Wynne. A simple, 25-minute way to turn a story into rules, examples and questions.
- **Listen:** [The Humanizing Work Show: How to split a user story](https://the-humanizing-work-show.castos.com/episodes/175-how-to-split-a-user-story). An episode on splitting large stories into thin, valuable slices.

## Key takeaways

- A user story is a **card, a conversation and a confirmation**. The conversation is where shared understanding comes from; the card is just a reminder.
- Write **who, what and why**. The *why* is what lets engineers make good trade-offs.
- Use **INVEST** as a quality check; *Small* and *Testable* catch most problems.
- Acceptance criteria must be **testable and agreed before work starts**. Cover errors, limits, dates, retries, permissions, devices, language and outside rules, not just the happy path.
- **Split vertically** by user value, never by technical layer. A thin slice that works beats a thick one that's 80% done.
- Keep repeated quality rules in the **Definition of Done**; keep acceptance criteria specific to the story.
- For **AI features**, acceptance criteria become **eval thresholds** on a test set.

## Updates

*No updates yet.*
