---
id: A6.1
title: "Design thinking and the Double Diamond"
last_reviewed: 2026-12-02
---

# A6.1 Design thinking and the Double Diamond

## In one line

Design thinking is a habit of solving problems by first understanding people, then trying many cheap ideas; the Double Diamond is its simplest map: widen and narrow on the problem, then widen and narrow on the solution.

## Why this matters

Most product failures aren't bad engineering. They are good engineering aimed at the wrong problem, or at the right problem with the first idea anyone had. As a PM, you decide how much time the team spends understanding a problem before building, and how many ideas get a fair try. Design thinking gives you a shared language for those choices, and the Double Diamond gives you a picture you can draw on a whiteboard to show your team, your designer and your boss where you are and why you aren't building yet.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Design thinking** | A people-first way of solving problems: understand users, frame the problem, try many ideas, test cheap versions, learn, repeat. |
| **Double Diamond** | A picture of the design process from the UK's Design Council with four phases: Discover, Define, Develop, Deliver. |
| **Divergent thinking** | Opening up: collecting many facts or many ideas without judging them yet. |
| **Convergent thinking** | Narrowing down: choosing the most important problem or the best idea. |
| **Problem space** | Everything about the user's situation and struggle, before any solution is chosen. |
| **Solution space** | All the possible ways you could solve the problem you chose. |
| **Design brief** | A short, agreed description of the problem to solve, for whom, and how you'll know it's solved. The bridge between the two diamonds. |
| **"How might we" (HMW)** | A question that turns a problem into an invitation for ideas, e.g. "How might we help parents never miss a fee deadline?" |

## The idea, simply

!!! tip "Analogy: the tailor, not the readymade shop"
    Walk into a readymade shop and the salesperson shows you what's on the rack. Walk into a good tailor and something different happens. First the tailor asks questions: what's the occasion, how do you sit, where do you feel tight? They measure (that's **understanding the problem**). Then they agree with you on what you need: "a light kurta for a summer wedding, roomy at the shoulders" (that's **defining the problem**). Only then do they show you several fabrics and styles (that's **many ideas**). Finally they stitch a trial fitting, you try it on, they adjust, and then they finish it (that's **testing and delivering**).

    The readymade shop is fast. The tailor is more likely to fit. Design thinking is the tailor's habit applied to products, with one twist: a good product team tailors quickly and cheaply, so it doesn't take months.

Let's build the idea up step by step.

### 1. What design thinking actually is

Design thinking is not a department or a workshop with sticky notes. It is a set of habits for solving fuzzy problems, the kind where you don't yet know exactly what the problem is, let alone the answer.

Nielsen Norman Group (NN/g) calls it "an ideology supported by an accompanying process" ([NN/g, Sarah Gibbons](https://www.nngroup.com/articles/design-thinking/)). In plain words: a belief that the best solutions come from understanding people, plus a rough set of steps to act on that belief.

The habits, stated simply:

1. **Start with people, not technology.** Watch and listen before deciding.
2. **Question the brief.** The problem you were handed may not be the real one.
3. **Go wide before going narrow.** Generate many options; don't fall in love with the first.
4. **Make things to think.** Sketches and rough prototypes teach you faster than debates.
5. **Test with real users early,** when changes are still cheap.
6. **Loop.** Expect to go back a step when you learn something new.

IDEO, the design firm that popularised the term in business, frames the goal as finding what is **desirable** for people, **viable** for the business and **feasible** with technology ([IDEO Design Thinking](https://designthinking.ideo.com/?p=3)). Tim Brown, then IDEO's CEO, brought the idea to a wide business audience in his June 2008 *Harvard Business Review* article "Design Thinking" ([HBR](https://store.hbr.org/product/design-thinking/R0806E)).

**Why it works:** most teams fail by solving the wrong problem or by settling on the first idea. Both mistakes come from skipping steps that feel slow. Design thinking makes those steps explicit and gives them a name, so a team can't skip them without noticing.

### 2. The two mindsets: diverge, then converge

Every good decision process alternates between two modes:

- **Diverge (open up):** collect many facts, voices or ideas. No judging. Quantity matters.
- **Converge (narrow down):** sort, compare, choose. Judging is the whole point.

The trouble is that most meetings try to do both at once. Someone suggests an idea, someone else shoots it down, and the group ends up with the safest idea rather than the best. Separating the two modes in time ("for the next 20 minutes we only add, then we choose") is one of the simplest and most powerful things a PM can do.

| Mode | What it looks like | Typical methods | Sign you're doing it badly |
|---|---|---|---|
| **Diverge on the problem** | Talking to many users, reading tickets, watching usage | Interviews, field visits, support-ticket review, data dives | You only spoke to people who agree with you |
| **Converge on the problem** | Choosing which problem matters most | Affinity clustering, problem statements, sizing | The "problem" chosen is really a feature request |
| **Diverge on solutions** | Many ideas, including odd ones | Brainstorms, sketching, "crazy 8s", competitor teardown | Fewer than 5 genuinely different ideas |
| **Converge on solutions** | Picking what to build and test | Dot voting, prototype tests, assumption mapping | The boss's idea wins without a test |

### 3. The Double Diamond: four phases on one page

In 2003, Richard Eisermann, then Design Council's Director of Design and Innovation, asked his team a simple question: "How do we describe design process?" After reviewing projects and holding working sessions, the team drew one simple picture: two diamonds side by side. Design Council began sharing it in 2004 ([Design Council: history of the Double Diamond](https://www.designcouncil.org.uk/our-resources/the-double-diamond/history-of-the-double-diamond/)).

The first diamond is about the **problem**. The second is about the **solution**. Each diamond first widens (diverge), then narrows (converge).

| Phase | Diamond | Mode | Question it answers | Output |
|---|---|---|---|---|
| **Discover** | Problem | Diverge | What is really going on for users? | Research notes, data, observed pain points |
| **Define** | Problem | Converge | Which problem will we solve, for whom? | A design brief or problem statement |
| **Develop** | Solution | Diverge | What are all the ways we could solve it? | Many ideas, sketches, rough prototypes |
| **Deliver** | Solution | Converge | Which solution works, and how do we ship it? | A tested solution, launched and measured |

The narrow point in the middle is the most important spot on the picture. It is where the team agrees, in writing, on the problem. If you skip the first diamond, you start the second with a guess. If you skip the narrow point, the team diverges on solutions to different problems in different heads.

```mermaid
flowchart LR
    A["Messy challenge<br/>('fee collection is a pain')"] --> B["Discover<br/>talk, watch, read data"]
    B --> C["Define<br/>one problem statement"]
    C --> D["Develop<br/>many ideas, rough prototypes"]
    D --> E["Deliver<br/>test, pick, launch"]
    E --> F["Measure outcome"]
    F -. "learned something new" .-> B
```
<p class="caption">The diamonds are drawn left to right, but real teams loop back. The dotted arrow is normal, not a failure.</p>

### 4. The Stanford d.school version: five modes

Another popular version comes from Stanford's Hasso Plattner Institute of Design (the d.school). It describes five **modes** rather than phases: **Empathize, Define, Ideate, Prototype, Test** ([d.school Design Thinking Bootleg](https://dschool.stanford.edu/resources/design-thinking-bootleg)). NN/g's version adds a sixth, **Implement**, and calls it the most important phase and the one most often forgotten ([NN/g](https://www.nngroup.com/articles/design-thinking/)).

These are the same ideas cut differently:

| Double Diamond | d.school / NN/g modes | What a PM does here |
|---|---|---|
| Discover | Empathize | Join interviews, read tickets, pull usage data |
| Define | Define | Write and agree the problem statement and success measure |
| Develop | Ideate, Prototype | Run idea sessions; get rough prototypes made in days |
| Deliver | Test, Implement | Test with users, decide, plan the release, measure |

The word "modes" is a useful hint. You don't finish empathising and never return. You switch modes as you learn. NN/g says the phases are iterative and cyclical rather than strictly linear.

### 5. Why going wide first actually works

Going wide feels slow. Here is why it usually saves time.

- **The first framing is often wrong.** A request like "add EMI on fee payments" assumes the problem is affordability. Talk to parents and you may find the real problem is that they don't know the due date. EMI wouldn't fix that.
- **First ideas are usually obvious ideas.** Your competitors had them too. Better ideas tend to come after the obvious ones are written down and out of the way.
- **Options make choices honest.** When there is only one idea, the team debates "should we build this?" and the answer is usually yes. With three ideas, the team asks "which is best?", which is a much better question.
- **Cheap failure beats expensive failure.** A paper prototype that flops costs an afternoon. A shipped feature that flops costs a quarter.

| If you skip… | …you risk | Cheap insurance |
|---|---|---|
| Discover | Solving a problem users don't have | 5–8 user conversations and one data pull |
| Define | Team members solving different problems | One-paragraph problem statement, signed off |
| Develop | Shipping the first, obvious idea | At least 3 genuinely different concepts |
| Deliver (testing) | Shipping something people can't use | 5 usability sessions on a clickable prototype |

### 6. Prototypes are questions you can hold

A prototype isn't a small version of the product. It is a **question made physical**. Each prototype should test one or two specific doubts:

| Doubt | Cheapest prototype that answers it |
|---|---|
| "Will parents understand a part-payment option?" | A paper sketch of the payment screen, shown in 5 interviews |
| "Will people tap a WhatsApp reminder link?" | A real message sent manually to 50 parents |
| "Can a school accountant reconcile payments from this screen?" | A clickable Figma mock with sample data |
| "Will users trust auto-pay for school fees?" | A fake-door button that explains it's coming, counting taps |

How rough should it be? As rough as possible while still answering the question. Fidelity (how finished it looks) is covered in [A6.3](03-wireframes-and-prototypes.md), and test types such as fake doors and concierge tests in [A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md).

### 7. Where design thinking sits next to other methods you've met

You've already seen several methods in this book that overlap with design thinking. They aren't rivals. They are tools for different parts of the diamonds.

| Method | Which part of the diamonds it serves | Chapter |
|---|---|---|
| User interviews, journey maps | Discover | [A1.2](../01-understanding-users-user-sense/02-user-research-methods-and-interviews.md), [A1.4](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md) |
| Problem statements, How Might We | Define | [A2.2](../02-problem-discovery/02-framing-the-problem-problem-statements.md) |
| Opportunity solution trees | Define and Develop, kept going every week | [A2.1](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md) |
| Assumption tests, MVPs | Develop and Deliver | [A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md) |
| Story mapping | End of Develop, start of Deliver: slicing what to build first | [A6.2](02-user-story-mapping.md) |
| Design sprints | A compressed run through both diamonds in one week | See Going deeper |

**How to recognise design thinking in a team:** you will see people outside the design team in user sessions; problem statements written before solutions; more than one concept on the wall; prototypes tested before engineering starts; and launch reviews that ask "did it solve the problem?" rather than "did we ship on time?".

## Framework: the Double Diamond, run by a product team

**Who created it:** the Design and Innovation team at the UK's Design Council, first shared in 2004 ([history](https://www.designcouncil.org.uk/our-resources/the-double-diamond/history-of-the-double-diamond/)). Design Council now places it inside a wider **Framework for Innovation**, which adds four design principles ("put people first", "communicate visually and inclusively", "collaborate and co-create", "iterate, iterate, iterate"), a bank of methods, and guidance on leadership and engagement ([Framework for Innovation](https://www.designcouncil.org.uk/our-resources/framework-for-innovation)).

Here is how a PM can run it, with a rough time budget for a medium-sized problem (a feature or flow, not a whole new product).

**Step 1: Write down the brief you were given, and the decision it's for (30 minutes).** Note who asked, what they asked for and what they expect. Treat it as a hypothesis, not an order.

**Step 2: Discover (1–2 weeks).** Diverge on the problem.

- Talk to 6–10 users who match the target, plus anyone who serves them (support, sales, operations).
- Pull the numbers that show the size and shape of the problem.
- Read a sample of support tickets or reviews.
- Join at least half the sessions yourself; bring your designer and an engineer (the product trio, see [A0.2](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md)).

**Step 3: Define (2–3 days).** Converge on the problem.

- Cluster findings into themes and size each one.
- Choose one problem and write a problem statement: who, situation, struggle, cause, evidence and a success measure ([A2.2](../02-problem-discovery/02-framing-the-problem-problem-statements.md)).
- Turn it into 2–4 "How might we…" questions.
- Get the person who wrote the original brief to agree. This is the most important meeting in the whole process.

**Step 4: Develop (1–2 weeks).** Diverge on solutions.

- Generate many ideas (aim for 15+), then shape 3 genuinely different concepts.
- For each concept, list its riskiest assumptions and test them with the cheapest possible prototype.

**Step 5: Deliver (2–6 weeks, then ongoing).** Converge on the solution.

- Pick the concept that tested best and refine it with usability tests.
- Slice it into a first release ([A6.2](02-user-story-mapping.md)), ship to a small group, and measure against the success measure from Step 3.
- If the numbers say the problem wasn't solved, go back to Define or Discover, not just to "more features".

**When to use it:** new products, new user groups, problems nobody on the team fully understands, briefs that arrive as a solution ("add EMI", "add a chatbot"), and anything expensive to reverse.

**When not to:** small, well-understood fixes (a bug, a copy change, an obvious usability fix); urgent incidents; or decisions that are cheap to undo, where shipping and measuring *is* the fastest research. Also don't run it as a one-off "project" in a team that should be learning every week; there, use the continuous version (see Going deeper).

## Diagram

![Two diamonds side by side: Discover and Define form the problem diamond, Develop and Deliver the solution diamond, with the problem statement at the narrow point between them](../../assets/A6.1/double-diamond.svg)
<p class="caption">Notice the narrow waist in the middle: the whole team should agree one written problem statement before anyone starts generating solutions.</p>

## Worked example

You're the PM for a school-fee payments platform used by 400 private schools in tier-2 cities. Parents pay quarterly fees through it. Each term, the platform raises about 240,000 fee invoices.

Your business head sends a brief: **"Parents are paying late. Let's add an EMI option for fees."**

**Step 1: Note the brief as a hypothesis.** The brief assumes the problem is *affordability*. You write: "Hypothesis: parents pay late because they can't afford the full amount at once."

**Step 2: Discover.** Over 10 days you gather:

| Source | What you did | What you found |
|---|---|---|
| Payment data | Pulled last term's invoices | 34% paid after the due date; late fee averages ₹250 |
| Payment timing | Plotted payments by day of month | Big spikes on days 1–7 (salary week); many due dates fall on the 1st–5th |
| Parent interviews | 10 parents across 4 schools | 6 said they learned the due date from a paper circular or school diary; 5 said they simply forgot; 2 said money was tight that month |
| Accountant interviews | 4 school accountants | Each spends several hours a week phoning parents about dues |
| Support tickets | Read 200 of last term's tickets | The most common complaint was about receipts and payment status, not cost |

Affordability is real for some families, but it isn't the main story. Most late payers didn't *know* or didn't *remember* in time, and due dates often land before salary day.

**Step 3: Define.** Your problem statement:

> Parents at our partner schools pay fees late mainly because they hear about due dates late (on paper) and many due dates fall before salary day. 34% of invoices are paid late, costing families an average ₹250 each time and costing accountants hours of follow-up. **Success:** late payments fall from 34% to 20% within two terms, with no rise in payment failures.

How Might We questions:

1. HMW make sure every parent knows the due date a week ahead?
2. HMW align due dates with when families are paid?
3. HMW help the few families who genuinely can't pay all at once?

Your business head agrees: EMI becomes one idea under HMW 3, not the whole plan.

**Step 4: Develop.** The trio and two accountants generate 18 ideas and shape three concepts. Each gets the cheapest test that answers its biggest doubt:

| Concept | Riskiest assumption | Test | Result |
|---|---|---|---|
| **A. WhatsApp reminders** with a pay link 7, 3 and 1 day before the due date | Parents will act on a reminder | Ops team sends reminders by hand to 200 parents in 2 schools; 200 similar parents get nothing | Late rate 18% with reminders vs 33% without |
| **B. "Salary-week" due dates** (schools can set the due date to the 10th) | Schools will agree to move dates | Show the payment-timing chart to 4 accountants | 1 school agrees to pilot; 3 say their trustees must decide |
| **C. Pay in 3 parts** (EMI) | Many parents want it | A "Pay in 3 parts" button (fake door) shown to 2,000 parents, explaining it's coming soon | 2.5% tapped it |

**Step 5: Deliver.** You ship Concept A first (about 4 engineering weeks), offer Concept B as a school setting with the data chart in the sales deck, and park Concept C, keeping the list of parents who tapped it. You pilot in 20 schools for one term, then roll out.

**What is it worth?** Assume the full rollout gets close to the test result, and plan conservatively for a fall from 34% to 21% late (the test showed 18%, but tests usually beat rollouts):

| | Before | After (planned) |
|---|---|---|
| Invoices per term | 240,000 | 240,000 |
| Late rate | 34% | 21% |
| Late invoices | 81,600 | 50,400 |
| **Late payments avoided per term** | | **31,200** |
| Late fees families avoid (× ₹250) | | **≈ ₹78 lakh per term** |
| Message cost (3 reminders × 240,000; assume ₹0.15 each — check your provider's current rates) | | ≈ ₹1.1 lakh per term |

On top of that, accountants get back hours every week, which matters for the platform: schools that collect on time are more likely to renew their contract. And you avoided spending a quarter building EMI with a lending partner for the 2.5% who showed interest.

The lesson isn't "EMI was a bad idea". It's that the first diamond changed *which problem* you solved first, and the second diamond let you compare three solutions with real behaviour in under a month.

## Going deeper: nuances and trade-offs

### 1. The critique: "innovation theatre"

Design thinking has serious critics, and you should know their arguments.

In February 2023, *MIT Technology Review* ran a long retrospective by Rebecca Ackermann, "Design thinking was supposed to fix the world. Where did it go wrong?" ([MIT Technology Review](https://www.technologyreview.com/2023/02/09/1067821/design-thinking-retrospective-what-went-wrong/)). Its main points:

- **Ideas over implementation.** The method was strongest at the start of projects. Jake Knapp, who worked at Google, found that workshop brainstorms rarely turned into built products.
- **Recommendations that ignored reality.** In IDEO's 2013 work with San Francisco's school district, some cafeteria ideas ran into practical limits, such as vending machines that needed internet connections many sites lacked.
- **Box-ticking.** In companies, teams often went through the motions without making real changes.
- **Empathy without expertise.** Outsiders with a "beginner's mindset" sometimes moved through communities' problems like tourists.

Earlier, in 2017, Pentagram partner Natasha Jen gave a widely shared talk titled ["Design Thinking is Bullsh*t"](https://vimeo.com/228126880), which sparked a long debate in the design world. And in January 2026, NN/g warned against "design theater": following templates without getting results ([NN/g, State of UX 2026](https://www.nngroup.com/articles/state-of-ux-2026/)).

**What this means for you:** the critics mostly attack *rituals without results*: post-its, workshops and personas that change nothing. The defence is to judge design thinking by outcomes. Did the problem statement change what you built? Did the test change your decision? Did the launch move the success measure?

### 2. Implementation is where the value is

The Double Diamond draws Deliver as a quarter of the picture. In real product work, it's usually most of the effort. Building, launching, supporting and improving take far longer than discovery.

That's why the PM's role matters here. Designers can lead the diamonds; the PM makes sure the result connects to the roadmap, to engineering capacity, to the business model and to launch plans. A brilliant concept that no team has capacity to build is a slide, not a product. Bring an engineer into Discover and Develop, so feasibility shapes ideas early rather than killing them late.

### 3. How much diamond for which decision?

Not every decision deserves two weeks of discovery. Match the effort to the cost of being wrong.

| Decision | Cost of being wrong | Sensible amount of "diamond" |
|---|---|---|
| Button label, small copy change | Tiny; easy to undo | None. Ship it, or A/B test it |
| New step in an existing flow | Medium | A few days: 5 user sessions and a prototype test |
| New feature for current users | Medium–high | 2–4 weeks across both diamonds |
| New product, new user group, regulated flow (payments, health, lending) | High; hard to undo | 4–8 weeks, plus pilots before full launch |

Amazon's idea of "one-way doors" (hard to reverse) vs "two-way doors" (easy to reverse) is a handy way to talk about this with leaders; see [A2.1](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md).

### 4. The diamonds aren't a waterfall

Drawn on a slide, the Double Diamond looks like a sequence: research, then define, then ideate, then build. Run that way, it becomes a slow, phase-by-phase project, which is exactly what product teams try to avoid.

Experienced teams use it differently:

- **Many small diamonds.** A product team usually has several problems at different phases at once: one in Discover, one in Develop, one in Deliver.
- **Continuous discovery.** Instead of one big research phase, the trio talks to users every week, keeping the first diamond always open ([A2.1](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md)).
- **Loops are normal.** A failed prototype test often sends you back to Define, because it shows you misread the problem. That's the process working.

### 5. Design sprints: both diamonds in one week

A design sprint is a time-boxed version of the diamonds, developed at Google Ventures (GV) by Jake Knapp and colleagues ([GV: The Design Sprint](https://gv.com/sprint)). A small team spends five days going from a big question to a prototype tested with real users: mapping the problem, sketching solutions, deciding, building a realistic prototype, and testing it.

| Use a sprint when… | Avoid a sprint when… |
|---|---|
| A big, risky decision needs an answer fast | The problem isn't understood at all yet (do proper discovery first) |
| Key people can clear their calendars for a week | The answer depends on behaviour over weeks (retention, habits) |
| You need to align a group of senior stakeholders | The idea is small enough to just test in the product |

A sprint tells you whether people understand and want a concept. It can't tell you whether they'll keep using it, so follow it with a real-world test.

### 6. How it changes by company stage and context

- **Early-stage startups:** the founders often *are* the discovery. Keep the first diamond short and scrappy (calls, WhatsApp chats, shadowing a customer for a day), and let the market do much of the testing.
- **Large companies:** the hardest part is often the narrow waist, getting many stakeholders to agree one problem. Invite them to see user sessions; seeing a user struggle settles arguments faster than slides.
- **B2B:** the user (an accountant) and the buyer (a school owner or trustee) are different people with different problems. Discover both. In the worked example, Concept B depended on trustees, not users.
- **Regulated products (payments, lending, health):** Develop must include compliance and risk early, or your best concept will be blocked late.
- **India-specific realities:** many users are first-time digital users, prefer their own language, share phones, have patchy connectivity, or rely on someone else to help them (a child, a shopkeeper, an agent). Discover in context: visit homes, shops and branches, not just a video call, and recruit beyond metro English speakers.

### 7. Beyond users: systems, ethics and who gets left out

Classic design thinking centres the *user*. Some problems involve many groups and long chains of cause and effect: public services, climate, healthcare. For these, Design Council has published a separate **Systemic Design Framework**, developed alongside its work on net zero, for challenges where no single user or team owns the problem ([Design Council: Systemic Design Framework](https://www.designcouncil.org.uk/resources/systemic-design-framework/); [how it was developed](https://medium.com/design-council/developing-our-new-systemic-design-framework-e0f74fe118f7)).

Even in everyday product work, ask in Define: who else is affected by this solution? A reminder feature affects parents, but also accountants who get fewer calls, and families who can't pay and may feel pressured. Researcher Lilly Irani has argued that design thinking can reinforce hierarchies, with designers interpreting other people's lives for them (as summarised in the MIT Technology Review piece above). A practical defence is to involve the people affected in Develop (co-creation), not only to interview them in Discover.

### 8. AI is changing the cost of each phase

AI tools now let a PM or designer turn an idea into a clickable prototype in hours. That makes **Develop** far cheaper: you can try ten concepts where you used to try two. Figma's 2026 AI report found that 41% of respondents say AI meaningfully changes how teams work together, and that designers taking part in development doubled to 41% ([Figma 2026 AI report](https://www.figma.com/blog/2026-ai-report/)).

Two risks follow:

- **Skipping the first diamond.** When building is cheap, it's tempting to jump straight to solutions. But a cheap solution to the wrong problem is still wrong. Keep the narrow waist.
- **Synthetic users replacing real ones.** AI-simulated "users" can help you prepare questions, but they can't tell you what a real parent in Indore does on the 3rd of the month. Use them to prepare for Discover, never to replace it. For AI-specific design questions, see [B2.1](../../part-b/02-discovery-and-design/01-finding-ai-opportunities-and-when-not-to-use-ai.md).

## Real-world examples (2023 onwards)

!!! example "UPI Circle (NPCI), August 2024 onwards: designing for the person who isn't the account holder"
    In August 2024, RBI Governor Shaktikanta Das launched **UPI Circle** at the Global Fintech Fest. It lets a **primary user** (say, a parent) let up to five **secondary users** (a child, an elderly parent) make UPI payments from the primary user's account. The secondary user doesn't need their own UPI-linked bank account ([Business Today, Aug 2024](https://businesstoday.in/personal-finance/news/story/upi-circle-launched-for-designated-secondary-users-know-features-monthly-cap-guidelines-for-usage-rbi-shaktikanta-das-443493-2024-08-29)).

    It comes in two designs. In **partial delegation**, the secondary user starts a payment and the primary user approves each one with their UPI PIN. In **full delegation**, the secondary user can pay on their own within limits the primary user sets: up to ₹15,000 a month and ₹5,000 per transaction. In November 2025, NPCI's BHIM app launched full delegation; BHIM's CEO Lalitha Nataraj said she expected "both full and partial will find their own niche use cases", naming senior citizens, teenagers and business owners paying through staff ([Business Standard, Nov 2025](https://www.business-standard.com/finance/news/upi-circle-delegated-payments-bhim-new-users-lalitha-nataraj-125112500479_1.html)).

    **PM lesson:** the problem wasn't "make payments faster". It was a *situation*: many people in India pay with someone else's money, and the account holder wants both convenience and control. Framing the problem around that relationship led to two designs for two levels of trust, rather than one feature for everyone. Notice too the guardrails (limits, a cooling period before first use) built into the solution: in money products, Deliver includes risk design, not just screens.

!!! example "Sonos, May 2024 – January 2025: a redesign that skipped the second diamond's testing"
    In May 2024, Sonos released a rebuilt version of its app. The rollout removed features people relied on, including sleep timers, alarms and some accessibility options, and users reported connection problems and lag. CEO Patrick Spence publicly apologised in July 2024 and set out a timeline of fixes. About 100 employees were laid off in August 2024, and in January 2025 Spence stepped down, with board member Tom Conrad named interim CEO ([MacRumors, Jan 2025](https://www.macrumors.com/2025/01/13/sonos-ceo-steps-down-after-app-redesign)).

    **PM lesson:** a redesign is a solution to a problem, so it needs the same testing as any new feature. Removing features that existing users depend on is a high-cost, hard-to-reverse decision: exactly where the Deliver phase needs staged rollouts, real-user testing on old and new setups, and a clear list of "must not break" jobs. The cost of skipping that work was far larger than the cost of doing it.

## Common mistakes

!!! warning "Watch out for"
    - **Treating the brief as the problem.** "Add EMI" is a solution; Discover exists to check what's really behind it.
    - **Running "design thinking workshops" that change nothing.** If the output doesn't change the roadmap or a decision, it was theatre.
    - **Skipping the narrow waist.** Without one written, agreed problem statement, people generate solutions to different problems.
    - **Only one concept.** If there's only one idea on the wall, you're not choosing, you're justifying.
    - **Research only with easy-to-reach users.** Metro, English-speaking power users aren't your whole market.
    - **Prototypes that are too polished.** Users are polite about finished-looking work and honest about sketches. Make it as rough as the question allows.
    - **Leaving engineers out until Deliver.** Feasibility surprises arrive late and expensive.
    - **Calling the job done at launch.** Deliver ends when the success measure moves, not when the code ships.

## Common questions

**Is design thinking only for designers?**
No. It's a team habit. Designers usually lead the methods, but PMs, engineers, researchers and even support staff should take part, especially in Discover. The PM's special job is to keep the work tied to an outcome and to the business.

**Double Diamond vs the d.school's five steps: which should I use?**
They describe the same ideas. The Double Diamond is easier to draw for stakeholders and makes the "agree the problem" moment obvious. The five modes are handier for planning workshop activities. Use whichever your team already knows.

**How is this different from Agile or Lean Startup?**
They fit together. Design thinking helps you find the right problem and solution. Agile helps you build it in small pieces ([A7.3](../07-execution-and-delivery/03-agile-scrum-and-kanban.md)). Lean Startup helps you test business assumptions with real behaviour ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)). Many teams use all three.

**How long should the first diamond take?**
Long enough to change your mind if you're wrong. For a typical feature, 1–2 weeks of interviews and data is plenty. If you're still discovering after a month with no decision, you're probably avoiding a choice.

**What if my boss just wants the feature built?**
Don't fight the request; test it. Show quick data and a few user quotes, then propose comparing their idea with two others in a cheap test. Leaders rarely object to "let's make sure your idea works before we spend a quarter on it".

**Does design thinking work for B2B or internal tools?**
Yes, and it's often *more* valuable there, because users and buyers differ and the cost of a wrong build is high. You'll talk to fewer people, so go deeper with each.

## In the interview

!!! question "In the interview"
    **How it's tested:** rarely by name. It shows up inside **product design questions** ("Design a…", "Improve…"). Interviewers check whether you understand the user and define the problem *before* jumping to features, whether you generate several options, and whether you choose with clear criteria. See [A12.2](../12-career-and-interviews/02-product-sense-and-design-interviews-circles.md) for the full structure.

    **Sample question:** *"Design a product to help elderly people in India make digital payments safely."*

    **Outline of a strong answer:**

    1. **Clarify the goal and scope:** independence for the elderly user? Peace of mind for their family? Fewer fraud losses? Pick one and say why.
    2. **Discover, out loud:** segments (lives alone vs with family; smartphone vs feature phone; urban vs small town), their situations and fears (fraud, mistakes, small text, English-only screens).
    3. **Define:** choose one segment and one problem, e.g. "elderly people living alone avoid UPI because one wrong tap feels irreversible". State a success measure.
    4. **Develop:** offer three different concepts (e.g. family-approved payments, a simplified voice-first payment mode, a "trusted payees only" setting), and compare them on impact, effort and risk.
    5. **Deliver:** pick one, describe the first version, what you'd test first and with whom, and the guardrails (limits, fraud checks).
    6. **Measure:** the success metric and a counter metric (e.g. fraud complaints per 10,000 payments).

    Interviewers listen for the narrow waist: a crisp problem statement before solutions, and at least two real alternatives before you choose.

## Research happening now

!!! info "Research happening now"
    - **AI is blurring roles across the diamonds (Figma, 2026).** Figma's [2026 AI report](https://www.figma.com/blog/2026-ai-report/) draws on 8,403 survey responses and 639 interviews with designers, developers and PMs across ten markets, including India for the first time. It found 41% say AI meaningfully changes how teams work together (up from 7% two years earlier), designers taking part in development doubled to 41%, and developers doing design work rose from 44% to 60%. *Status: vendor survey, not peer-reviewed.*
    - **From design theatre to judgement (NN/g, January 2026).** NN/g's [State of UX 2026](https://www.nngroup.com/articles/state-of-ux-2026/) argues that interfaces are now cheap to produce, so the value of design shifts to understanding problems, building trust and exercising judgement, and it warns against "design theater". *Status: expert opinion from a leading UX research firm, not a study.*

## Try it yourself (25 minutes)

Pick one of these briefs (or one from your own work):

- "Add a chatbot to our bank app."
- "Add dark mode."
- "Add a loyalty points programme to our pharmacy app."

Then write:

1. **The hidden hypothesis** inside the brief (what problem does it assume?).
2. **Discover plan:** 3 questions you'd ask users and 1 number you'd pull.
3. **A problem statement** with who, situation, struggle, cause and a success measure (make up plausible evidence).
4. **Three HMW questions.**
5. **Three different concepts**, including the original brief as one of them.
6. **The cheapest test** for the riskiest assumption of each concept.

??? success "Check your answer"
    Using "Add a chatbot to our bank app" as an example:

    - **Hidden hypothesis:** customers can't get answers quickly, and they'd rather type than call or search.
    - **Discover:** "Tell me about the last time you needed help from the bank." "What did you try first?" "What happened?" Number: top 10 reasons for calls and branch visits last month.
    - **Problem statement:** "Salaried customers who spot an unknown debit can't find out what it is without calling, which takes 15+ minutes; 22% of calls are 'what is this charge?'. Success: halve those calls in a quarter without lowering satisfaction."
    - **HMW:** HMW explain every debit at the moment it appears? HMW let customers dispute a charge in two taps? HMW make the call faster when it's needed?
    - **Concepts:** (a) the chatbot; (b) plain-language descriptions and merchant logos on every transaction; (c) a "What's this charge?" button next to each debit.
    - **Tests:** (a) a Wizard-of-Oz chat staffed by agents for 100 users; (b) rewrite descriptions for one charge type and compare call rates; (c) a fake-door button counting taps.

    Self-check: did your problem statement avoid naming a solution? Are your three concepts *genuinely* different, not three versions of the same idea? Does each test produce behaviour, not opinions?

## How this connects

- [A2.2 Framing the problem](../02-problem-discovery/02-framing-the-problem-problem-statements.md): how to write the problem statement at the narrow waist.
- [A2.1 Continuous discovery and opportunity solution trees](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md): the weekly, never-ending version of the first diamond.
- [A2.3 Assumption testing, prototypes and MVPs](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md): the test types you use in Develop.
- [A1.4 Journey maps and empathy maps](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md): ways to make sense of what you learn in Discover.
- [A6.2 User story mapping](02-user-story-mapping.md): how to slice the chosen solution into releases.
- [A6.3 Wireframes and prototypes](03-wireframes-and-prototypes.md): choosing the right fidelity for each test.

## Go deeper

- **Article:** [Tim Brown, "Design Thinking", *Harvard Business Review*, June 2008](https://store.hbr.org/product/design-thinking/R0806E). The article that brought design thinking into business conversations.
- **Guide:** [Design Council: the Double Diamond and Framework for Innovation](https://www.designcouncil.org.uk/our-resources/framework-for-innovation). The official source, with principles and a methods bank.
- **Article:** [NN/g: Design Thinking 101](https://www.nngroup.com/articles/design-thinking/). A clear, practical overview of the phases and why they loop.
- **Toolkit:** [Stanford d.school: Design Thinking Bootleg](https://dschool.stanford.edu/resources/design-thinking-bootleg). Free cards of methods for each mode.
- **Method:** [GV: The Design Sprint](https://gv.com/sprint). How to run both diamonds in five days.
- **Critique:** [MIT Technology Review: "Design thinking was supposed to fix the world. Where did it go wrong?"](https://www.technologyreview.com/2023/02/09/1067821/design-thinking-retrospective-what-went-wrong/). The strongest recent case against shallow design thinking; read it to avoid its traps.
- **Watch:** [Natasha Jen: "Design Thinking is Bullsh*t" (99U, 2017)](https://vimeo.com/228126880). The talk that started a big debate in the design world.

## Key takeaways

- Design thinking means **understanding people first, then trying many cheap ideas**, and judging it by outcomes, not workshops.
- The Double Diamond has four phases: **Discover and Define** (the problem), **Develop and Deliver** (the solution). Each diamond **widens, then narrows**.
- The **narrow waist**, one written and agreed problem statement, is the most important moment. Don't skip it.
- Treat every brief as a **hypothesis**. The request ("add EMI") often hides a different problem.
- Generate **at least three genuinely different concepts**, and test each one's riskiest assumption cheaply.
- Scale the effort to the **cost of being wrong**, and run the diamonds **continuously**, not as a waterfall.
- AI makes building prototypes cheap, which makes **choosing the right problem** even more valuable.

## Updates

*No updates yet.*
