---
id: A6.2
title: "User story mapping"
last_reviewed: 2026-12-02
---

# A6.2 User story mapping

## In one line

A user story map lays out everything a user does with your product, left to right in the order they do it, so the team can see the whole journey and cut thin, end-to-end releases instead of building one piece at a time.

## Why this matters

Once you've chosen a problem and a solution ([A6.1](01-design-thinking-and-the-double-diamond.md)), you face the next hard question: what do we build *first*? A long, flat backlog makes that question almost impossible to answer well, because it hides how the pieces fit together. A story map makes the whole product visible on one wall, helps the team spot gaps before engineers do, and turns "what's in version 1?" from an argument into a visible, shared decision.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **User story** | A short description of something a user needs to do, written from their point of view, e.g. "As a treasurer, I want to send all flats their bill at once." |
| **Story map** | A two-dimensional layout of stories: the user's journey runs left to right; detail and priority run top to bottom. |
| **Backbone** | The row of big user activities across the top of the map, in the order users do them. Every release needs something under each one. |
| **Activity / step / detail** | Three levels of the map: a big goal ("raise bills"), the steps inside it ("create bill", "send bill"), and the detailed stories under each step. |
| **Release slice** | A horizontal line across the map. Everything above it goes into that release. |
| **Walking skeleton** | The thinnest version of the product that works end to end, from the first activity to the last. |
| **Flat backlog** | A single ranked list of stories, with no picture of how they connect. |
| **Epic** | A big story that is broken into smaller stories before building. |

## The idea, simply

!!! tip "Analogy: planning a wedding on one wall"
    Imagine planning a family wedding with a single list of 200 to-dos: "book caterer", "print cards", "choose mehendi artist", "arrange parking", "buy return gifts"… The list is complete, but it's useless for deciding what to do first. You can't see what belongs to which event, or what happens before what.

    Now put the events across a wall in order: **engagement → mehendi → sangeet → wedding → reception**. Under each event, stick its to-dos, most essential at the top. Suddenly you can see that the wedding has a caterer but no transport for guests, and that "fancy photo booth" is nice but not essential. If the budget shrinks, you draw a line: everything above it happens, everything below waits. Every event still happens, just more simply.

    That wall is a story map. The events are the **backbone**, the to-dos are the **stories**, and the line is a **release slice**.

Let's build the idea up step by step.

### 1. The problem with a flat backlog

Most teams keep their work in a single ranked list: the product backlog ([A5.3](../05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md)). Lists are good for deciding what to do *next*. They're bad at showing what the product *is*.

Jeff Patton, an agile product coach, described this problem in his 2008 article "The New User Story Backlog is a Map" ([Jeff Patton](https://www.jpattonassociates.com/the-new-backlog/)). In his words, a flat list loses the context of how the system works. In practice, that causes four problems:

| Flat-backlog problem | What it looks like in a team |
|---|---|
| **No big picture** | New engineers ask "what does this product actually do, end to end?" and nobody can show them |
| **Hidden gaps** | You notice at launch that users can pay, but can't download a receipt |
| **Hard to explain** | Stakeholders can't see why item 14 matters more than item 15 |
| **Painful to prioritise at size** | With 100+ stories, ranking them one by one becomes guesswork |

Patton's answer, later expanded in his book [*User Story Mapping*](https://www.oreilly.com/library/view/user-story-mapping/9781491904893/) (O'Reilly, 2014), was to arrange stories in two dimensions instead of one.

### 2. The anatomy of a story map

A story map has two directions, and each means something:

- **Left to right = the order of use.** The user's journey, told as a story: first this, then that.
- **Top to bottom = detail and priority.** The most essential things sit high; nice-to-haves sit low.

And it has three levels, which NN/g calls activities, steps and details ([NN/g: User Story Mapping](https://www.nngroup.com/articles/user-story-mapping/)):

| Level | What it is | Example (society maintenance app) | Becomes in the backlog |
|---|---|---|---|
| **Activity** (the backbone) | A big thing the user is trying to get done | "Raise bills" | A theme or large epic |
| **Step** (user task) | One step inside the activity, in order | "Create this month's bill", "Send bills to flats" | An epic |
| **Detail** (story) | A specific piece of functionality, stacked by priority | "Fixed amount per flat", "Amount by square feet", "Add late fee" | A user story ([A7.2](../07-execution-and-delivery/02-user-stories-and-acceptance-criteria.md)) |

Patton points out that you don't prioritise the backbone itself. Every activity in it is needed for the product to make sense; what you prioritise is the stories *under* each activity.

```mermaid
flowchart LR
    U["User + goal:<br/>treasurer collects<br/>maintenance on time"] --> A1["Set up<br/>society"]
    A1 --> A2["Raise<br/>bills"]
    A2 --> A3["Residents<br/>pay"]
    A3 --> A4["Reconcile"]
    A4 --> A5["Chase<br/>dues"]
    A5 --> A6["Report to<br/>committee"]
```
<p class="caption">The backbone reads like a sentence about the user's goal. If you can't tell it as a story, the map isn't ready yet.</p>

### 3. Telling the story, left to right

The most useful thing you do with a story map is *walk it*. Stand at the left end and narrate the user's experience: "Priya, the society treasurer, signs up. Then she adds the 120 flats. And then…" At each step, ask:

- **"And then what?"** This finds missing steps.
- **"What could go wrong here?"** This finds failure paths: payment fails, a resident disputes the amount, a flat changes hands.
- **"Who else is involved?"** This finds other users: residents, committee members, the bank.
- **"What does the user need to *see* here?"** This finds information gaps: receipts, status, history.

Patton describes walking the map with users as a way to explain the system and spot gaps. It works because people are good at noticing when a *story* doesn't make sense, and bad at noticing when a *list* is missing an item.

A good habit is to map the **happy path** first (everything goes right), then walk it again for **failures and edge cases**, adding them as stories lower down under the relevant step.

### 4. Slicing: thin and wide, not thick and narrow

Here's the key idea that makes story maps powerful. Once the map is built, you draw **horizontal lines** across it. Everything above the first line is release 1.

The magic is the direction of the cut. Compare two ways to plan the same product:

| Slicing approach | What release 1 contains | What happens |
|---|---|---|
| **Vertical / component by component** ("finish billing first, then payments, then reports") | A perfect billing module; nothing else | Nobody can use it end to end; you learn nothing from real users for months |
| **Horizontal / thin and wide** (a little under every activity) | Simple billing, a basic pay link, simple matching, a manual reminder, a paid/unpaid list | One real society can run a full month on it; you learn from week 4 |

The first thin slice that works end to end is the **walking skeleton**: in Patton's description, the smallest end-to-end system that works. Each later slice adds flesh: more options, better handling of edge cases, polish.

**Why it works:**

- **You learn earlier.** Real usage starts within weeks, not months.
- **You never ship half a product.** Every release lets a user complete the whole journey.
- **You cut scope without cutting value.** When time is short, you move stories down, not activities out.
- **Risk shows up early.** The hardest integration (say, matching UPI payments to flats) is in slice 1, not discovered at the end.

### 5. Ways to make a slice thinner

The art of story mapping is finding the thinnest version of each step that still lets the user finish the journey. Here are common techniques:

| Technique | Full version | Thin-slice version |
|---|---|---|
| **Simpler rules** | Bills by square feet, with tenant/owner splits | One fixed amount per flat |
| **Do it by hand behind the scenes** | Automatic reminders on a schedule | The treasurer taps "remind unpaid" once |
| **One segment first** | All housing societies | Societies with 50–200 flats in one city |
| **One channel or platform** | Android, iOS, web | Web for the treasurer; a pay link for residents |
| **Happy path only (with a safety net)** | Handles every payment method | UPI only; cash recorded by hand later |
| **Fewer choices** | Custom report builder | One fixed paid/unpaid list |
| **Borrow instead of build** | In-app messaging | Share the link in the society's existing WhatsApp group |

Gojko Adzic calls the "do it by hand" idea putting the walking skeleton **on crutches**: manual workarounds hold up the parts you haven't built yet, so the whole journey still works ([Gojko Adzic](https://gojko.net/2014/06/09/forget-the-walking-skeleton-put-it-on-crutches/)).

### 6. From map to backlog, roadmap and stories

The map doesn't replace your backlog; it feeds it.

| Map element | Where it goes |
|---|---|
| Activities | Roadmap themes ([A5.1](../05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md)) |
| Steps | Epics |
| Details in slice 1 | The top of the backlog, written as user stories with acceptance criteria ([A7.2](../07-execution-and-delivery/02-user-stories-and-acceptance-criteria.md)) |
| Release slices | Releases or milestones, each with its own outcome to measure |
| Stories below the last slice | "Later" or parked ideas, reviewed occasionally |

Keep the map as the *big picture* and the backlog as the *to-do list*. When a new request arrives, place it on the map first: which activity and step does it belong to? That alone often shows whether it's important or a distraction.

### 7. How a story map differs from maps you've already met

| Tool | Point of view | Main question | Chapter |
|---|---|---|---|
| **Journey map** | The user's experience, including feelings and channels outside your product | "What is this experience like for the user today?" | [A1.4](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md) |
| **Opportunity solution tree** | The team's options for reaching an outcome | "Which problems and solutions should we explore?" | [A2.1](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md) |
| **Story map** | What the product must let the user do, in order | "What do we build, and in what slices?" | This chapter |

NN/g puts the difference neatly: a journey map shows the journey from the user's perspective; a story map shows it from the product's perspective and is used to plan features. A common sequence is journey map (understand) → opportunity tree (choose) → story map (plan the build).

**How to recognise a good story map:** you can narrate the backbone as one sentence; every activity has at least one story in slice 1; each slice has a named outcome; and engineers, designers and the PM all point at the same wall when they disagree.

## Framework: running a story-mapping session

**Who created it:** Jeff Patton, who introduced the idea in his 2008 article ["The New User Story Backlog is a Map"](https://www.jpattonassociates.com/the-new-backlog/) and explained it fully in [*User Story Mapping: Discover the Whole Story, Build the Right Product*](https://www.oreilly.com/library/view/user-story-mapping/9781491904893/) (O'Reilly, 2014). The steps below are a practical way to run a session, combining Patton's ideas with guidance from [NN/g](https://www.nngroup.com/articles/user-story-mapping/) and [Mountain Goat Software](https://www.mountaingoatsoftware.com/agile/user-stories/story-mapping).

**Who's in the room:** the product trio (PM, designer, tech lead), plus QA and anyone who knows the users well (support, operations, sales). Five to eight people. No single role should dominate. Allow 2–4 hours for a new product, under an hour for a single feature.

**Step 1: Frame it (15 minutes).** Write at the top of the wall: who the main user is, what goal they have, and what outcome the team wants. Example: "Society treasurers collect monthly maintenance on time, with less chasing. Outcome: 80% of flats pay within 15 days of the bill."

**Step 2: Map the backbone (30 minutes).** Everyone silently writes the big things the user does, one per sticky note, then the group arranges them left to right and removes duplicates. Aim for 4–10 activities. Read it aloud as a story; fix it until it sounds right.

**Step 3: Add the steps and details (60 minutes).** Under each activity, add the steps in order. Under each step, add details (stories), with the most essential at the top. Write from the user's point of view: "send bill to all flats", not "build bulk SMS service".

**Step 4: Walk it and fill gaps (20 minutes).** Narrate the journey. Ask "and then what?", "what if it fails?", "who else is involved?". Add the missing stories. Mark questions and risky assumptions with a different colour.

**Step 5: Slice (30 minutes).** Draw the first line to create the walking skeleton: the thinnest slice that lets one real user complete the whole journey. Give each slice a **name and an outcome**: what you want to learn or achieve with it. Then draw one or two more slices.

**Step 6: Size it roughly (15 minutes).** Ask engineers for rough sizes per slice (in weeks, not hours). If slice 1 is too big, move stories down; don't remove activities.

**Step 7: Keep it alive.** Photograph or move it into a digital whiteboard. Update it after every release and when you learn something new. A map that isn't updated becomes wallpaper within a month.

**When to use:** a new product or major feature; a team that has lost the big picture in a long backlog; planning an MVP or a first release; onboarding new team members; negotiating scope against a fixed date.

**When not to:** small, self-contained changes (a single screen or bug fix), where a simple ranked list is enough; or very early discovery, when you don't yet know which problem to solve. Map once you have a chosen solution direction ([A6.1](01-design-thinking-and-the-double-diamond.md)).

## Diagram

![A story map for a society maintenance app: six activities across the top (set up society, raise bills, residents pay, reconcile, chase dues, report), with story cards below each and two dashed release lines](../../assets/A6.2/story-map.svg)
<p class="caption">Release 1 has one simple story under every activity. That's what makes it a walking skeleton: thin, but complete from left to right.</p>

## Worked example

You're the PM at a startup building a maintenance-collection app for housing societies in Pune. Today, treasurers (volunteer residents) collect monthly maintenance by sharing bank details in WhatsApp groups, then match payments to flats in a spreadsheet. Your team is 5 people: you, a designer and 3 engineers.

**Step 1: Frame it.** User: the society treasurer. Goal: collect maintenance on time with less chasing. Outcome for the pilot: **80% of flats pay within 15 days of the bill** (today, your interviews suggest 50–60%).

**Step 2: The backbone.** Set up society → Raise bills → Residents pay → Reconcile → Chase dues → Report to committee.

**Step 3: Details.** The team writes 34 stories across the six activities. A sample:

| Activity | Stories (most essential first) |
|---|---|
| Set up society | Add flats from a spreadsheet · add residents' phone numbers · mark tenant vs owner · add committee members |
| Raise bills | One fixed amount per flat · amount by square feet · one-off charges (e.g. painting fund) · late-fee rules |
| Residents pay | UPI pay link per flat · receipt on WhatsApp · card payments · auto-pay |
| Reconcile | Auto-match UPI payments to flats · record cash and cheque by hand · upload bank statement |
| Chase dues | "Remind unpaid" button · automatic reminders · escalate to committee |
| Report | Paid/unpaid list · monthly PDF for the committee · expense tracking |

**Step 4: Walk it.** Narrating the journey surfaces two gaps nobody had written down: "What if a resident pays from their spouse's UPI ID?" (the payment won't match the flat) and "What if the bill amount is wrong after sending?" (the treasurer needs to correct and re-send). Both go on the map.

**Step 5–6: Slice and size.** Engineers size the whole map at about **26 team-weeks**. That would mean six months before any society used the product. Instead you slice:

| Slice | Name and outcome | Stories | Rough size |
|---|---|---|---|
| **1. Walking skeleton** | "One society runs a full month on it." Learn whether residents pay through the link and whether matching works | 6 (one per activity, see diagram), plus "edit and re-send a bill" | **4 weeks** |
| **2. Make it trustworthy** | "Treasurers stop using their spreadsheet." | 8 (receipts, cash/cheque, auto reminders, committee PDF…) | 6 weeks |
| **3. Scale to bigger societies** | "Societies with 300+ flats can use it without help." | 9 (square-feet billing, tenant/owner, bank statement upload…) | 8 weeks |
| **Later** | Ideas we'll revisit with evidence | 10 (auto-pay, expense tracking, card payments…) | 8 weeks |

To keep slice 1 at 4 weeks, you put it **on crutches**: residents' phones aren't loaded into the app yet, so the treasurer shares the pay links in the society's existing WhatsApp group; and you match payments using a flat number the resident types in the UPI note, instead of building something cleverer.

**Step 7: Learn and re-plan.** You pilot slice 1 with 10 societies (about 1,500 flats). After one billing cycle:

| Pilot result | What you learned | Change to the map |
|---|---|---|
| 72% of flats paid within 15 days (up from ~55%) | The pay link works; reminders matter | Move "automatic reminders" to the top of slice 2 |
| 18% of payments couldn't be auto-matched (no flat number in the note, or paid from a relative's UPI ID) | Matching is the riskiest step | Add "treasurer matches unknown payment in two taps" to slice 2; drop "bank statement upload" to Later |
| Treasurers never opened the monthly PDF; they screenshotted the paid/unpaid list for the committee group | The PDF isn't needed yet | Move "monthly PDF" to Later |

**What is it worth?**

- **Time to first learning:** week 4 instead of week 26, so you learned about the matching problem about **22 weeks earlier**.
- **Work avoided:** the pilot moved 3 stories (about 3 team-weeks) out of the next two slices and added 1 (about 1 team-week). Net, about **2 team-weeks saved** in the next quarter. If your team costs roughly ₹5 lakh a week (salaries and overheads for 5 people; use your own number), that's about **₹10 lakh** not spent on things users didn't need, and much more if the "Later" list stays parked.
- **Risk avoided:** had you built billing perfectly first and payments last, the 18% matching problem would have appeared after launch to hundreds of societies, not 10.

## Going deeper: nuances and trade-offs

### 1. Walking skeleton, MVP and "minimum lovable": not the same thing

These terms get mixed up. A practical way to separate them:

| Term | Main question | Is it for real users? |
|---|---|---|
| **Walking skeleton** | Does the whole journey work end to end, technically and for a user? | Sometimes only internal, often a small pilot |
| **MVP** (minimum viable product) | What's the least we can build to test our riskiest assumption with real behaviour? ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)) | Yes, always |
| **Minimum lovable / marketable release** | What's the smallest version good enough for customers to choose it over their current way? | Yes, a real launch |

On a story map, these are often three different slices. The risk is calling a skeleton an MVP and launching something too bare to get a fair test. If users abandon it because it's frustrating, you've learned nothing about the idea. Make sure the slice you show to real users solves *their* problem, even if crudely.

### 2. Slicing for learning vs slicing for delivery

There are two good reasons to draw a slice, and they lead to different slices:

- **Learning slices** answer your riskiest question first. In the worked example, "can we match payments to flats?" was the risk, so matching was in slice 1, even in a crude form.
- **Delivery slices** get value to users steadily and safely: each release usable, each a little better.

Early in a product's life, slice for learning. Once the core is proven, slice for delivery. A common mistake is the reverse: polishing the parts you're already sure of while the risky part waits.

### 3. Two-sided products need more than one backbone

The treasurer and the residents have different journeys. Marketplaces (buyers and sellers), B2B products (admins and end users) and fintech (customers and merchants) all have this shape.

Options:

- **One map, two rows of backbone,** one per user type, lined up where they interact (the bill is sent → the resident receives it).
- **Separate maps** linked at the hand-offs.

Either way, slice 1 must work for *both* sides. A seller app with no buyer journey is not a walking skeleton.

In India, also watch for **assisted users**: a shopkeeper helping a customer, a child setting up a parent's account, an agent filling a form. They're a third "user" whose steps belong on the map.

### 4. Mapping an existing product

Story maps aren't only for new products. For an existing product, Patton suggests prioritising the features first, then making a small map for each one ([Jeff Patton](https://www.jpattonassociates.com/the-new-backlog/)).

Two useful variations:

- **Map the current journey ("as-is")** of an existing product to find gaps and pain points, then map the improved one ("to-be") underneath.
- **Map a single feature** within the context of the surrounding journey, so you don't build a great feature that breaks the steps around it. (The Sonos case in [A6.1](01-design-thinking-and-the-double-diamond.md) shows the cost of forgetting what users already rely on.)

### 5. Things that aren't stories: quality, compliance and "must not break"

Some needs don't belong to one step: speed, security, accessibility, data protection, audit trails. Teams handle them in three ways:

- **Constraints written at the top of the map** ("works on a ₹8,000 Android phone on 4G", "every payment has an audit log").
- **Stories under the relevant step** ("resident can download receipt as PDF for tax").
- **Acceptance criteria** attached to stories in slice 1 ([A7.2](../07-execution-and-delivery/02-user-stories-and-acceptance-criteria.md)).

In regulated areas (payments, lending, health, children's data), compliance needs are part of slice 1, not "later". A thin slice that breaks a rule isn't thin; it's a liability. India's data protection rules are covered in [B4.3](../../part-b/04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md).

### 6. Using the map to negotiate dates and scope

When a stakeholder says "we need this by the Diwali sale", a story map changes the conversation. Instead of yes or no, you can say: "Here's what fits above the line by that date. Which stories matter most to you?"

This works because the map makes trade-offs visible. Moving a card below the line is a concrete, shared decision rather than an abstract argument. It pairs well with Cagan's idea of high-integrity commitments for true deadlines ([A5.1](../05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md)): commit to the slice, keep the rest flexible.

### 7. Keeping maps alive (and not over-building them)

Common failure: a team spends a whole day building a beautiful 200-card map, photographs it, and never looks at it again.

Habits that keep maps useful:

- **Right-size it.** Map at the level of detail you need for the next 1–2 slices. Leave later areas as rough cards.
- **Re-walk it after every release** and update it with what you learned, as in the worked example.
- **Link it to the backlog,** so stories in the current slice are the same items engineers are working on.
- **Use it for onboarding.** If new team members can explain the product by walking the map, it's doing its job.

Many tools support digital story maps: Miro, FigJam, Jira add-ons and others. The tool matters far less than the habit of updating it.

### 8. AI can draft a map, but not decide the slices

AI tools can now turn interview notes, reviews or a PRD into a first draft of a backbone and a list of stories in seconds. That's useful for starting a session. A 2026 study found that human reviewers rated AI-generated user stories about as good as experts' stories, but the AI stories scored lower on independence and uniqueness (see Research happening now).

The judgement remains yours: which user goal matters, what the riskiest assumption is, and where to draw the first line. Use AI to save typing, then walk the map with your team and real users. For using AI in your own PM work, see [B6.1](../../part-b/06-the-ai-pm-role/01-ai-pm-careers-teams-and-using-ai-in-your-own-pm.md).

## Real-world examples (2023 onwards)

!!! example "Rapido Ownly, August 2025 – July 2026: a thin slice in three neighbourhoods first"
    In August 2025, ride-hailing company Rapido quietly began beta testing **Ownly**, a food delivery service, in just three Bengaluru areas: BTM Layout, HSR Layout and Koramangala. The slice was deliberately narrow: a separate Android app, zero commission for restaurants (a fixed fee per order instead), no restaurants far from customers (to cut fuel costs and delivery times) and curated menus ([TechCrunch, Aug 2025](https://techcrunch.com/2025/08/13/indias-rapido-begins-testing-food-delivery-to-take-on-swiggy-zomato)). By July 2026, Ownly was built into the main Rapido app with close to 20,000 restaurants listed, using Rapido's existing rider network for deliveries ([Business Today, Jul 2026](https://www.businesstoday.in/amp/latest/trends/story/no-platform-fees-20000-restaurants-rapidos-ownly-food-delivery-goes-live-within-the-main-app-545689-2026-07-28)).

    **PM lesson:** the first release covered the whole journey (find food → order → deliver → pay the restaurant) but cut each step thin: a few neighbourhoods, nearby restaurants only, a limited menu. That's a walking skeleton slice by geography and choice, not by feature. Notice also what they *borrowed* instead of built: an existing rider fleet. Bigger steps, like moving into the main app, came later. Whether Ownly succeeds long term is still open; the lesson is in the slicing.

!!! example "Threads (Meta), July 2023 onwards: shipping the core loop, leaving out the obvious"
    Threads launched in July 2023 with posting, replies and following, built on people's Instagram accounts. It launched without direct messages: Instagram head Adam Mosseri said the goal was to "not build yet another inbox". It also wasn't available in the EU until December 2023. Over the following months, Meta added features such as custom feeds, a choice of default feed and a web version, and by November 2024 Threads had more than 275 million monthly active users ([TechCrunch](https://techcrunch.com/2023/07/17/what-is-instagrams-threads-app-all-your-questions-answered/)).

    **PM lesson:** the first slice included only what was needed for the core journey: post, read, reply, follow. It borrowed the hardest part (a social graph) from Instagram instead of building it. But as chapter [A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md) shows, daily use fell sharply after launch. A thin slice gets you to learning fast; what you then do with the learning, slice after slice, decides the outcome.

## Common mistakes

!!! warning "Watch out for"
    - **Slicing by component instead of by journey.** "Release 1 = all of billing" means nobody can use anything end to end.
    - **Writing system tasks instead of user activities.** "Set up database" isn't a story-map activity; "raise bills" is.
    - **A first slice that's too thin to be fair.** If users can't actually solve their problem, the test says nothing about the idea.
    - **Mapping only the happy path.** Failed payments, wrong bills and disputes are where trust is won or lost.
    - **Forgetting the second user.** Two-sided and B2B products need every side's journey to work in slice 1.
    - **Slices without outcomes.** Each slice needs a named goal: what you want to learn or achieve.
    - **Building the map alone.** A PM-made map in a spreadsheet loses most of the value, which is shared understanding.
    - **Never updating it.** A stale map misleads the team more than no map at all.

## Common questions

**What's the difference between a story map and a backlog?**
The backlog is a ranked to-do list. The story map is the picture that shows how those to-dos fit together and which belong in each release. You need both; the map feeds the backlog.

**How big should a story map be?**
Big enough to show the whole journey; detailed enough only for the next one or two slices. For a new product, 4–10 activities and 30–80 stories is typical. For one feature, a dozen stories may be plenty.

**Do I have to write stories in "As a… I want… so that…" format on the map?**
No. On the map, short verb phrases ("send bill", "remind unpaid") are easier to read. Write full stories with acceptance criteria when they move into the backlog ([A7.2](../07-execution-and-delivery/02-user-stories-and-acceptance-criteria.md)).

**Who owns the story map?**
Usually the PM keeps it up to date, but the whole team builds and uses it. If engineers and designers don't feel it's theirs, they won't use it.

**Can story mapping work with Scrum or Kanban?**
Yes. Slices become release goals; stories in the current slice feed sprint planning or the Kanban board ([A7.3](../07-execution-and-delivery/03-agile-scrum-and-kanban.md)).

**What if a stakeholder insists everything is "must have" for release 1?**
Walk the map with them as a story. Ask, for each card, "could a user still complete the journey without this?" Most people quickly accept that some items can move down, especially when they can see the date the smaller slice makes possible.

## In the interview

!!! question "In the interview"
    **How it's tested:** almost never by name. It appears as **"What would you build first?"** or **"Define the MVP"** at the end of product design questions, and in execution questions about tight deadlines. Interviewers want to see that your first version covers the whole user journey, thinly, and that you can explain what you'd learn from it.

    **Sample question:** *"You're launching a carpooling feature for office commuters in Bengaluru. You have 8 weeks. What's in version 1?"*

    **Outline of a strong answer:**

    1. **Frame the user and goal:** e.g. employees of large tech parks who drive alone; goal: share rides to cut cost and stress. Name the outcome for v1 (e.g. % of posted rides that get at least one rider).
    2. **Lay out the backbone out loud:** sign up and verify → post or find a ride → match → ride → pay and rate. Mention both sides: drivers and riders.
    3. **Slice thin across all steps:** verification via company email only; one tech park; fixed routes and times; matching by route and time window; cost-sharing at a fixed per-km rate; simple rating.
    4. **Say what you'd leave out and why:** live tracking, dynamic pricing, multiple stops, in-app chat (use phone masking instead).
    5. **Name the risks the slice tests:** will enough drivers post rides (supply)? Do women riders feel safe (add company-verified profiles and an SOS in v1, because safety is not optional)?
    6. **Plan slice 2 from what you learn.**

    The strong signal: a v1 that works end to end for both sides, with safety in, and fancy features out.

## Research happening now

!!! info "Research happening now"
    - **Can AI turn app reviews into user stories? (REFSQ 2026 workshop paper, March 2026).** Researchers at the Islamic University of Technology, Bangladesh, asked three language models to turn 1,000 health-app reviews into user stories and compared them with 183 stories written by two agile experts ([arXiv](https://arxiv.org/html/2603.28163v1)). Human reviewers rated the best AI stories comparable to or slightly better than the experts', but the AI stories scored lower on automated checks of *independence* and *uniqueness*, the qualities that make stories easy to split into slices. *Status: workshop paper with small samples and older models; promising, not settled.*

## Try it yourself (30 minutes)

Pick a product you know: a clinic's appointment-booking app, a cake shop's online ordering, or a feature at your own company.

1. Write the **user and goal** in one line.
2. Write the **backbone**: 4–8 activities, in order. Read it aloud as a story.
3. Add **3–5 stories under each activity**, most essential at the top. Include at least two failure cases.
4. Draw the **walking skeleton** line: the thinnest slice that lets one real user complete the journey.
5. Name **slice 1's outcome**: what you want to learn.
6. List **one "crutch"**: a manual workaround that lets you leave something unbuilt.

??? success "Check your answer"
    For a clinic appointment-booking app, a good answer might look like this:

    - **User and goal:** a working parent books a paediatrician visit without calling during office hours.
    - **Backbone:** find doctor → choose slot → confirm and pay → get reminded → visit → follow up.
    - **Stories (sample):** choose slot: see today's and tomorrow's slots · pick a slot · *slot taken while paying (failure)* · reschedule. Confirm and pay: pay ₹200 booking fee by UPI · *payment failed, slot held for 10 minutes (failure)* · pay at clinic.
    - **Walking skeleton:** one clinic; see next-48-hour slots; book; pay booking fee by UPI; WhatsApp reminder; receptionist sees the list; no follow-up yet.
    - **Slice 1 outcome:** "30% of bookings at the pilot clinic come through the app within 4 weeks, with fewer than 5% no-shows."
    - **Crutch:** the receptionist updates the doctor's available slots by hand each morning, instead of syncing with the clinic's system.

    Self-check: does slice 1 have at least one card under **every** activity? Did you write user activities, not system tasks? Would a real parent actually be able to book a visit with only slice 1?

## How this connects

- [A6.1 Design thinking and the Double Diamond](01-design-thinking-and-the-double-diamond.md): story mapping sits at the end of the second diamond, turning a chosen solution into releases.
- [A5.3 Managing the backlog and saying no](../05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md): the map feeds the backlog and makes "not now" visible.
- [A7.2 User stories and acceptance criteria](../07-execution-and-delivery/02-user-stories-and-acceptance-criteria.md): how stories in slice 1 are written up for engineers.
- [A2.3 Assumption testing, prototypes and MVPs](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md): how to choose what the first slice should test.
- [A1.4 Journey maps and empathy maps](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md): the user's-eye view that often comes before a story map.

## Go deeper

- **Book:** [*User Story Mapping*](https://www.oreilly.com/library/view/user-story-mapping/9781491904893/) by Jeff Patton (O'Reilly, 2014). The original, full guide, with many examples of slicing.
- **Article:** [Jeff Patton, "The New User Story Backlog is a Map" (2008)](https://www.jpattonassociates.com/the-new-backlog/). The short article where the idea started; a 10-minute read.
- **Article:** [NN/g: User Story Mapping](https://www.nngroup.com/articles/user-story-mapping/). A clear guide to activities, steps, details and release lines, with a comparison to journey maps.
- **Article:** [Mountain Goat Software: Story mapping](https://www.mountaingoatsoftware.com/agile/user-stories/story-mapping). Mike Cohn's practical take on building maps with teams.
- **Guide:** [Atlassian: What is user story mapping?](https://www.atlassian.com/agile/product-management/story-mapping). A step-by-step guide focused on agile teams.
- **Article:** [Gojko Adzic: Forget the walking skeleton, put it on crutches](https://gojko.net/2014/06/09/forget-the-walking-skeleton-put-it-on-crutches/). How manual workarounds make first slices even thinner.
- **Example:** [GitLab handbook: User story mapping](https://handbook.gitlab.com/handbook/product/ux/experience-research/user-story-mapping/). How one company documents its story-mapping practice publicly.

## Key takeaways

- A story map shows the **user's journey left to right** and **priority top to bottom**, so the whole product is visible at once.
- The **backbone** is the row of user activities; you don't prioritise it, you prioritise the stories under it.
- Slice **thin and wide**, not thick and narrow: every release should let a user complete the whole journey.
- The first slice is the **walking skeleton**; put it **on crutches** with manual workarounds to ship sooner.
- Give every slice a **named outcome**, and slice for **learning** first, delivery later.
- **Walk the map out loud** to find gaps, failure paths and forgotten users.
- Keep the map **alive**: update it after every release with what you learned.

## Updates

*No updates yet.*
