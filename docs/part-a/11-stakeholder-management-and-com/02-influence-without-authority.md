---
id: A11.2
title: "Influence without authority"
last_reviewed: 2026-12-11
---

# A11.2 Influence without authority

## In one line

Influence without authority means getting people who don't report to you to *choose* to help. You do it by understanding what they care about, offering something they value in return, and being someone they trust.

## Why this matters

Almost nobody a PM depends on reports to the PM. Engineers report to engineering managers. Designers report to design leads. Legal, finance, sales and the platform team down the corridor all have their own bosses and their own goals. Yet the PM is held responsible for the outcome ([A0.1](../00-the-pm-role/01-what-a-pm-actually-does.md)).

So your real job is to get busy, smart people to say "yes, let's do this" when they could easily say "not this quarter". The [stakeholder map from A11.1](01-stakeholder-mapping-and-raci.md) tells you *who* matters. This chapter is about *how* you move them.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Authority** | Power that comes from your job title: you can tell someone what to do because they report to you. |
| **Influence** | Changing what someone thinks or does without being able to order them. |
| **Bases of power** | The different sources of influence, such as expertise, being liked, controlling rewards, or the formal role. |
| **Currency** | Anything the other person values that you can offer: help, information, credit, a smoother life, a bigger mission. |
| **Reciprocity** | People's strong instinct to return a favour they've received. |
| **Trust equation** | A formula for how much people trust you: credibility, reliability and closeness, divided by how self-focused you seem. |
| **Pre-wiring** | Talking to each key person *before* the big meeting, so there are no surprises in the room. |
| **Disagree and commit** | Voicing your disagreement clearly, then fully backing the decision once it's made. |
| **BATNA** | Best alternative to a negotiated agreement: what you'll do if this person says no. |
| **Escalation** | Taking a disagreement to a shared manager to decide. A tool, not a failure, when done well. |

## The idea, simply

!!! tip "Analogy: the cousin who runs the family wedding"
    Every big Indian wedding has one cousin who somehow makes it all work. She isn't the bride's parent. She can't fire the caterer, order the tent-wala around, or tell the elders what to do. Yet the food arrives on time, the band shows up, and the aunties stop fighting about the seating.

    How? She knows what each person wants. The caterer wants a clear headcount and his payment on time. The tent-wala wants to know exactly where the power points are. The elders want to feel consulted. She gives each of them that. She keeps her promises, so people believe her next time. And when two uncles disagree, she talks to each separately before dinner, not in front of everyone.

    That cousin is doing influence without authority. A PM does the same thing, with engineers, designers, finance and legal instead of caterers.

Let's build the idea up, one piece at a time.

### 1. Where power really comes from

In 1959, social psychologists John French and Bertram Raven described five **bases of power**: the different reasons one person can change what another does. Raven later added a sixth, information ([overview](https://en.wikipedia.org/wiki/French_and_Raven%27s_bases_of_power); [original paper, University of Michigan](https://cdn.isr.umich.edu/pubFiles/historicPublications/THEBASESOFSOCIALPOWER_1565_.PDF)).

| Base of power | What it means | Does a PM have it? |
|---|---|---|
| **Legitimate** | "My role gives me the right to decide." | Only a little. You may own the roadmap, but you can't assign work to engineers. |
| **Reward** | "I can give you something you want." | Some: credit, visibility, interesting problems. Not salary or promotion. |
| **Coercive** | "I can punish you." | No. And trying to fake it backfires fast. |
| **Expert** | "I know things you need." | Yes, if you earn it: deep knowledge of users, data, market and business. |
| **Referent** | "People like and respect me, so they want to help." | Yes, if you earn it: through how you treat people over time. |
| **Informational** | "I have facts or reasoning that change your mind." | Yes: research, numbers, prototypes, customer quotes. |

Look at the last three rows. They're the PM's real toolkit, and none of them comes with the job title. You build them, week by week. That's why two PMs with the same title can have wildly different influence.

### 2. Influence is an exchange

Allan Cohen and David Bradford, in their book *Influence Without Authority* (3rd edition, 2017), built their model on one simple idea: **influence works through exchange.** You get what you need by giving others what *they* value ([Wiley](https://www.wiley-vch.de/en/areas-interest/finance-economics-law/influence-without-authority-978-1-119-34771-2); [O'Reilly preview](https://www.oreilly.com/library/view/influence-without-authority/9780471463306/)).

They call the things people value **currencies**, and group them into five kinds. Here's what each can look like for a PM:

| Currency type | What the person might value | What a PM can honestly offer |
|---|---|---|
| **Inspiration** | Doing meaningful work, a bigger purpose | Show the real users they'll help; connect the work to the mission. |
| **Task** | Resources, help, information, getting their own goals done | Your analyst's time, a designer for their screen, data they need, taking a messy task off their plate. |
| **Position** | Recognition, visibility, being seen as important | Credit in the launch email, a slot to present at the all-hands, their name on the win. |
| **Relationship** | Being understood, included, supported | Consult them early, listen properly, back them when they're under pressure. |
| **Personal** | Learning, ownership, feeling good about their work | A chance to lead a new area, to learn a new technology, to try their own idea. |

The key insight: **what feels like a "favour" to you is often a fair trade once you find the right currency.** The platform engineer who won't build your feature "as a favour" might happily build it if it becomes the reference case that helps *their* team hit *its* goal.

### 3. Diagnose their world before you ask

Most failed influence attempts fail before the conversation starts. The PM walks in with *their* need, *their* deadline and *their* reasoning. The other person hears "more work for me".

Before you ask anything, answer these questions about the person:

- **What are they measured on?** Their OKRs, their manager's priorities, their bonus metric ([A4.3](../04-strategy-and-vision/03-okrs-and-goal-setting.md)).
- **What pressure are they under right now?** An outage, a reorg, a big launch, a tough boss.
- **What would "yes" cost them?** Time, risk, looking bad, saying no to someone else.
- **What do they worry about?** Often unspoken: being blamed, losing control, extra on-call work.
- **How do they like to decide?** With data, with a story, after talking to their team, only in writing?

| Stakeholder | What they're scored on | What your "yes" costs them | A currency that might work |
|---|---|---|---|
| Engineering manager of another team | Reliability, their own roadmap | Engineers pulled off planned work | Share the on-call burden; make it reusable for their roadmap |
| Finance controller | Accurate forecasts, no surprises | Risk of a new cost line | A clear cost model and a cap; early warning if it changes |
| Legal counsel | Zero regulatory incidents | Their name on a risky approval | Involve them early; build the safeguards they'd ask for |
| Sales head | Quarterly revenue | Deals that slip if the product changes | Early preview for top accounts; talking points for the team |
| Customer support lead | Tickets per agent, satisfaction | A spike in confused customers | Help-centre article, macros and a heads-up a week before launch |

Jules Walter, a product leader at Google, gives this advice in [Lenny's Newsletter (October 2024)](https://www.lennysnewsletter.com/p/a-pms-guide-to-influence). Use one-to-ones to learn how each stakeholder decides, and keep notes on the questions executives ask so you can anticipate them. Then frame proposals from the audience's point of view, not your own.

### 4. Trust is the multiplier

You can have a great argument and still lose if people don't trust you. David Maister, Charles Green and Robert Galford, in *The Trusted Advisor* (2000), wrote trust as a simple equation ([Trusted Advisor Associates](https://trustedadvisor.com/articles/the-trust-equation-a-primer)):

**Trust = (Credibility + Reliability + Intimacy) ÷ Self-orientation**

In PM terms:

| Part | What it means | How a PM builds it | How a PM destroys it |
|---|---|---|---|
| **Credibility** | "What you say is believable." | Know your users and numbers cold; say "I don't know" when you don't. | Bluffing; numbers that don't survive one question. |
| **Reliability** | "You do what you say." | Small promises, always kept; follow-up notes sent the same day. | "I'll send it Monday", sent Thursday. |
| **Intimacy** | "I feel safe sharing with you." | Keep confidences; listen to worries without judging. | Repeating private concerns in a big meeting. |
| **Self-orientation** (the divisor) | "Are you in this for you or for us?" | Credit others; admit when their idea beats yours. | Always steering to your own feature; taking credit. |

Notice that self-orientation *divides* everything else. A brilliant, reliable PM who is obviously only out for their own promotion gets little trust. This is why the most influential PMs often seem oddly relaxed about credit.

### 5. Pick the tactics that actually work

Researchers have studied which influence tactics get real *commitment* (people genuinely trying), rather than grudging compliance or open resistance. In a well-known field study, Gary Yukl and J. Bruce Tracey surveyed the bosses, peers and team members of 128 managers in five companies ([Journal of Applied Psychology, 1992](https://ecommons.cornell.edu/bitstream/handle/1813/71422/Tracey42_Consequences_of_influence.pdf?sequence=1)).

| Tactic | What it looks like | What the 1992 study found |
|---|---|---|
| **Rational persuasion** | Logic, facts, evidence | Effective with bosses, peers and team members |
| **Inspirational appeal** | Connecting to values and purpose | Effective in all directions |
| **Consultation** | Asking them to help shape the plan | Effective in all directions |
| **Exchange** | Offering something in return | Moderately effective with peers and team members; not with bosses |
| **Ingratiation** | Praise and flattery first | Moderately effective with peers and team members; not with bosses |
| **Pressure** | Demands, repeated reminders, threats | Least effective; linked to *less* commitment |
| **Legitimating** | "Policy says you must" | Least effective, especially with peers |
| **Coalition** | "Everyone else agrees, so you should too" | Not effective in any direction |

Two lessons for PMs:

- **Consultation is underused.** Asking "how would you solve this?" turns a stakeholder from a gatekeeper into a co-author. People defend plans they helped write.
- **Pressure tactics feel productive but cost you.** They may get a yes today and a quietly slow delivery next month.

### 6. Persuasion principles, used honestly

Psychologist Robert Cialdini's classic book *Influence* names principles that make people more likely to say yes: **reciprocity, commitment and consistency, social proof, authority, liking, scarcity**, and a seventh added in the 2021 revised edition, **unity** (a shared identity) ([Influence at Work](https://www.influenceatwork.com/6-principles-of-persuasion/); [the 2021 revised edition](https://www.influenceatwork.com/announcement/the-new-revision-of-influence/); [ASU on unity](https://blogs.wpcarey.asu.edu/20250422-gentle-science-persuasion-part-seven-unity)).

These principles are powerful, so they can be used well or badly:

| Principle | Honest PM use | Manipulative version to avoid |
|---|---|---|
| **Reciprocity** | Help other teams generously, before you need anything. | Doing a "favour" only to create a debt. |
| **Commitment** | Ask for a small, real first step (review a doc) before a big one. | Tricking people into a public stance they didn't mean. |
| **Social proof** | "Two other teams already use this service; here's how it went." | Inventing a consensus that doesn't exist. |
| **Authority** | Bring in a real expert, or cite real data. | Name-dropping a leader who hasn't actually agreed. |
| **Liking** | Be genuinely interested in people; find real common ground. | Fake friendliness that disappears after the yes. |
| **Scarcity** | Be honest about real deadlines (a regulatory date, a festival sale). | Manufacturing false urgency. |
| **Unity** | "We're both trying to make this city launch work." | "Us vs them" framing against another team. |

A good test: **would this still work if the other person knew exactly what you were doing and why?** If yes, it's influence. If it only works while hidden, it's manipulation.

### 7. The meeting before the meeting

Big decisions rarely get made *in* the big meeting. They get made in the conversations before it.

**Pre-wiring** means meeting each key stakeholder one-to-one before a group decision. You share the proposal, hear their concerns, adjust the plan, and learn where they stand. Japanese companies have a name for this patient consensus-building: *nemawashi*, from preparing a tree's roots before moving it.

Why it works:

- **No public surprises.** People who feel ambushed in front of their peers defend their position, even if they'd have agreed privately.
- **Concerns get fixed early.** "Legal worries about consent" becomes a slide on the consent flow, not a 20-minute debate.
- **You learn the real objection.** In a group, people give the polite reason. One-to-one, they give the real one.
- **The meeting becomes a confirmation.** You arrive knowing roughly how it will go.

A simple pre-wiring sequence for a cross-team proposal:

```mermaid
flowchart LR
    A["Draft the<br/>proposal"] --> B["1:1 with the<br/>likely supporter"]
    B --> C["1:1 with the<br/>likely sceptic"]
    C --> D["Update the plan<br/>with their input"]
    D --> E["Share pre-read<br/>48 hours ahead"]
    E --> F["Group meeting:<br/>confirm and decide"]
```
<p class="caption">Talk to supporters first to sharpen the case, then sceptics to find the real objection. The group meeting should confirm, not surprise.</p>

One caution: pre-wiring is for listening and adjusting, not for lobbying people into a private yes they'll deny later. If the sceptic raises a good point, change the plan.

### 8. Disagree and commit, and escalating well

Sometimes, after real effort, you still don't agree. Two healthy moves remain.

**Disagree and commit.** Amazon's leadership principle "Have Backbone; Disagree and Commit" asks people to "respectfully challenge decisions when they disagree", and once a decision is made, to "commit wholly" ([Amazon Leadership Principles](https://www.aboutamazon.com/about-us/leadership-principles)). For a PM, this goes both ways. You must say clearly when you disagree. When a decision goes against you, you back it fully, without "I told you so" or quiet foot-dragging. That's what makes people trust you next time.

**Escalate together, not around.** If you and a peer are stuck, go *jointly* to the person you both report into, with a short note:

1. What we're trying to achieve (the shared goal)
2. The two options and their trade-offs
3. Where we each land, and why
4. What we need decided, and by when

Escalating together keeps the relationship intact. Escalating *around* someone ("I went to your boss") damages trust for months. A good leader will thank you for a fast, clear joint escalation. They'd much rather decide in 10 minutes than discover a three-week stalemate.

</content>
</invoke>
## Framework: the Cohen–Bradford influence model

**Who created it:** Allan R. Cohen (Babson College) and David L. Bradford (Stanford Graduate School of Business), in *Influence Without Authority* ([Wiley, 3rd edition 2017](https://www.wiley-vch.de/en/areas-interest/finance-economics-law/influence-without-authority-978-1-119-34771-2)). The model rests on exchange and reciprocity: you get cooperation by giving people things they value. The book's chapters set out the steps below; the wording here is ours, adapted for PMs.

**Step 1: Assume everyone is a potential ally.** Treat the "difficult" stakeholder as someone with good reasons you don't yet understand. People who feel judged as blockers become blockers.

**Step 2: Clarify your goals and priorities.** What exactly do you need? What is essential, and what is nice to have? What can you give up? A vague ask ("support from the platform team") can't be traded. A precise one ("two engineers for three sprints to add a retry endpoint") can.

**Step 3: Diagnose their world.** What are they measured on, what pressures do they face, what would "yes" cost them? (Section 3 above.) If you don't know, ask them, or ask someone who works with them.

**Step 4: Identify the currencies.** List what they value and what you can offer. Look across all five currency types, not just "task" help.

**Step 5: Deal with the relationship.** Is there history, good or bad? If trust is low, fix that first (small, kept promises) before making a big ask.

**Step 6: Influence through give and take.** Make the exchange: propose, listen, adjust, agree. Then deliver your side first and fully.

```mermaid
flowchart TD
    A["1. Assume they're<br/>a potential ally"] --> B["2. Clarify what<br/>you need"]
    B --> C["3. Diagnose<br/>their world"]
    C --> D["4. Find the<br/>currencies"]
    D --> E["5. Mind the<br/>relationship"]
    E --> F["6. Give and take"]
    F -->|"deliver your side,<br/>build trust"| A
```
<p class="caption">The loop closes: every exchange you honour makes the next one easier. Influence compounds over months, not meetings.</p>

**When to use it:** any time you need sustained effort from someone outside your reporting line, such as another team's engineers, a shared platform, legal or finance sign-off, or a partner company.

**When not to:**

- **For a simple request between friendly teams.** "Can you review my doc by Friday?" doesn't need a currency analysis.
- **When the issue is structural, not personal.** If two teams have directly conflicting goals set by leadership, no exchange will fix it. Escalate the goal conflict instead (see Going deeper, section 7).
- **As a substitute for a decision-maker.** If a decision needs an owner, use a RACI or DACI ([A11.1](01-stakeholder-mapping-and-raci.md)), not endless trading.

## Diagram

![A 2x2 grid with trust on the vertical axis and alignment with their goals on the horizontal axis, showing four influence strategies](../../assets/A11.2/influence-2x2.svg)
<p class="caption">Your strategy depends on two things: how much they trust you and how well your ask fits their goals. Most PMs jump straight to arguing their case, which only works in the top-right box.</p>

## Worked example

You're the PM for train bookings at a travel app. Many users book **waitlisted tickets** (tickets that only confirm if others cancel). They anxiously check status again and again, and many contact support asking "is my ticket confirmed?".

Your idea: send **WhatsApp alerts** when a waitlisted ticket's status changes. The problem: messaging belongs to the **Notifications Platform team**. They don't report to you. Their PM, Ritu, has a full roadmap.

**Step 1: Size your own case.** (All numbers are illustrative.)

| Item | Value |
|---|---|
| Waitlisted tickets per month | 3,00,000 |
| % of those users who contact support about status | 22% → 66,000 contacts |
| Cost per support contact | ₹35 |
| Monthly support cost from status questions | ₹23.1 lakh |
| Waitlisted tickets that never confirm | 30% → 90,000 |
| % of those who rebook a bus or flight in the app today | 8% → 7,200 |

**Step 2: Make the ask precise.** Not "please support WhatsApp". Instead: "a status-change event type in your service, plus WhatsApp as a delivery channel, about 4 engineer-weeks by your estimate".

**Step 3: Diagnose Ritu's world.** You set up a coffee chat and listen. You learn:

- Her team's key result is **moving all product teams onto the new notification service**: from 40% of teams today to 80% by quarter end.
- Her engineers hate one-off custom work. It creates on-call pain later.
- Her director worries about message costs getting out of control.

**Step 4: Find the currencies.**

| What Ritu's team values | What you can offer |
|---|---|
| Adoption of the new service (task) | Train bookings migrates *all* its 11 notification types to the new service, not just this one. That's a big step towards her 80% goal. |
| No one-off work (task) | You design the status-change event as a *generic* feature that bus and flight teams can reuse. |
| Cost control (task, relationship) | A cost cap and a dashboard: alerts only on real status changes, at most 3 per ticket. |
| Recognition (position) | Ritu presents the launch results at the monthly product review. |
| Help (task) | Your team's designer does the message templates; your QA engineer tests end to end. |

**Step 5: Check the relationship.** Your team was late on a migration last year. Trust is medium. So you start with a small, reliable act. You finish two pending migrations within two weeks, before the big ask.

**Step 6: Pre-wire.** You meet Ritu first, then her engineering manager (the likely sceptic, worried about on-call). His concern is that WhatsApp delivery failures will page his team at night. You change the plan so that failed WhatsApp messages fall back to SMS automatically, with alerts going to *your* team's on-call for the first month.

**Step 7: What is it worth?** You estimate conservatively:

| Benefit | Assumption | Monthly value |
|---|---|---|
| Fewer status contacts to support | 40% fewer contacts: 26,400 × ₹35 | ₹9.2 lakh |
| More rebookings when tickets don't confirm | Rebook rate 8% → 12%: +3,600 bookings × ₹120 margin | ₹4.3 lakh |
| Message cost | ~6 lakh alerts at an assumed ₹0.15 each (check your provider's current pricing) | − ₹0.9 lakh |
| **Net value** | | **≈ ₹12.6 lakh per month (≈ ₹1.5 crore a year)** |

Against about 4 engineer-weeks from Ritu's team and 3 from yours, that's an easy case. But notice: the *numbers* convinced Ritu's director. The *currencies* (adoption, reusability, a cost cap, an on-call fallback) are what made Ritu's team *want* to do it.

**Step 8: Prepare your fallback (BATNA).** If they say no this quarter, you could send status updates by SMS from your own team's code. It's worse (no rich message, more cost per message), but it means you're not desperate. A PM with no fallback tends to push too hard.

**Step 9: Deliver your side first.** Your migrations land on time. Your designer ships templates in week one. After launch you send a short note to both directors crediting Ritu's team, with the support-contact drop in the first two weeks.

## Going deeper: nuances and trade-offs

### 1. Influence vs manipulation: where the line is

Every technique in this chapter can be misused. The difference lies in honesty and in whose interests are served.

| Influence | Manipulation |
|---|---|
| The other person would agree with how you got their yes, if they saw it. | It only works if they don't see it. |
| Facts are complete, including the downsides. | Inconvenient facts are left out. |
| They're better off, or at least not worse off. | They pay a cost they didn't knowingly accept. |
| You'd be fine if your manager read your messages. | You'd be embarrassed. |

This isn't only about ethics. Manipulation gets found out, and in a company you'll work with the same people for years. Your reputation *is* your influence.

### 2. Influencing upward: your manager and executives

Influencing leaders needs a slightly different approach:

- **Lead with their problem, not yours.** "This cuts support costs by ₹1.5 crore a year" beats "my team needs this".
- **Bring options, not just problems.** "Here are two ways; I recommend A because…"
- **Respect their time.** Answer first, details on request ([A11.3](03-writing-and-presenting-for-leaders.md)).
- **Know what's on their mind.** What did they talk about at the last all-hands? What did their boss ask them for this quarter?
- **Note: exchange and flattery don't work well upward.** The Yukl and Tracey study found rational persuasion, inspirational appeal and consultation worked with bosses, but exchange and ingratiation didn't. Leaders respond to the merits and the mission.

### 3. Hierarchy, culture and speaking up

In many Indian workplaces, people are taught to defer to seniors. Openly disagreeing with a senior leader in a big meeting can feel rude, both to you and to them. That has two effects on influence:

- **Pre-wiring matters even more.** Raise concerns privately, so the senior person can adjust without losing face in public.
- **Silence isn't agreement.** A junior engineer nodding along may have serious doubts. Ask directly and one-to-one: "What worries you about this plan?"

Respectful dissent often works best as a question: "Have we considered what happens if the bank API is down during Diwali?" It lets you raise a risk without directly contradicting anyone. In multinational teams, remember that norms differ. A direct "I disagree" that's normal in one office can sound aggressive in another.

### 4. Influence in remote and async teams

When teams are spread across cities and time zones, much influence happens in writing: docs, comments, Slack threads. That changes the game:

- **Your documents are your voice.** A clear, well-reasoned doc persuades people you've never met ([A11.3](03-writing-and-presenting-for-leaders.md)).
- **Relationships need deliberate effort.** Without corridor chats, schedule short one-to-ones with key partners even when you don't need anything.
- **Video for disagreement, text for decisions.** Tense threads escalate in text. Move to a call, then write the decision down.

### 5. Starting as a new PM: earning the right to influence

A new PM has almost no expert or referent power yet. A sensible first 90 days:

1. **Listen first.** Meet every key stakeholder; ask what's working, what's not, and what they wish product did differently.
2. **Learn the facts cold.** Users, metrics, the business model. Credibility starts here.
3. **Make and keep small promises.** "I'll get you that data by Wednesday", then do it.
4. **Solve one problem for someone else** before asking for anything.
5. **Only then make big asks.** By now you have currencies to trade and trust to spend.

### 6. Escalation done well (and too late)

Many PMs see escalation as failure, so they wait too long. A three-week standoff costs far more than a 15-minute decision from a leader.

| Healthy escalation | Unhealthy escalation |
|---|---|
| Joint: both parties go together | Going around the other person |
| Framed as "we need a decision" | Framed as "they're blocking me" |
| Options and trade-offs laid out fairly | Only your side presented |
| Done early, after a real attempt to agree | Done after weeks of tension, or never |
| Both commit to the outcome | The loser keeps fighting |

A good rule: if two honest attempts to agree have failed and the delay is costing real time, escalate jointly.

### 7. When influence can't fix it: the system is the problem

Sometimes no amount of skill will work, because the organisation has set two teams against each other. Surveys suggest this is common. In Atlassian's *State of Product 2026* report, 49% of respondents (managers and above) named competing incentives or internal politics as a barrier, and 43% cited a lack of leadership support for cross-team work ([Atlassian, 2025](https://dam-cdn.atl.orangelogic.com/AssetLink/iv3u81ou0u70gsy04ia61oci00d0h0je.pdf)).

Signs the problem is structural:

- The other team's OKRs directly conflict with yours.
- The same fight repeats every quarter with different people.
- Nobody can name who decides.

Then the fix isn't better persuasion. It's a shared goal set by a common leader, a clear decision-owner (DACI, [A11.1](01-stakeholder-mapping-and-raci.md)), or a change in how teams are measured ([A4.3](../04-strategy-and-vision/03-okrs-and-goal-setting.md)). Your influence job becomes raising the structural issue with the person who can change it.

### 8. AI makes evidence cheaper, so expectations rise

Informational power has always come from evidence. AI tools now let a PM build a clickable prototype in an afternoon ([A6.3](../06-product-design-and-ux/03-wireframes-and-prototypes.md)), analyse hundreds of support tickets in an hour, or model three pricing scenarios before lunch.

That cuts two ways:

- **Showing beats telling.** A working prototype that a sceptical engineer can click through is far more persuasive than a slide.
- **The bar rises.** When everyone can produce polished artefacts, a pretty demo alone no longer signals deep thinking. Stakeholders will ask, "Did you check this with real users? Is this number right?" Credibility still comes from accuracy and judgement, not volume.

</content>
</invoke>
## Real-world examples (2023 onwards)

!!! example "Ather Energy and LECCS, October–December 2023: winning rivals over to a shared charger"
    Electric two-wheeler makers in India each had their own charging plugs. That meant riders could only use their own brand's fast chargers. Ather had no authority over rival companies, yet it needed a common plug for fast charging to grow.

    In October 2023, the Bureau of Indian Standards approved **LECCS** (Light Electric Combined Charging System), India's first home-grown combined AC and DC charging connector standard for light EVs. Ather's co-founder Swapnil Jain said the company had spent about four years working out a common connector with other makers, and had **open-sourced its design** rather than keeping it proprietary ([Autocar Professional, October 2023](https://www.autocarpro.in/news/india-develops-indigenous-charging-standard-for-2-and-3-wheelers--117356)). In December 2023, Hero MotoCorp and Ather announced an **interoperable fast-charging network**: riders of either brand could use both VIDA and Ather Grid chargers, over 1,900 fast-charging points across 100 cities. Any maker adopting LECCS would get access to Ather Grid ([Autocar Professional, December 2023](https://www.autocarpro.in/news/hero-motocorp-ather-energy-partner-for-interoperable-fast-charging-network-in-india-118103)).

    **PM lesson:** Ather couldn't order rivals to use its plug. It influenced them by giving something away (an open design), aligning with a shared goal (less range anxiety grows the whole EV market), and working through a neutral body that gave the standard legitimacy. That's the currency model at industry scale: find what the other side values, and make saying yes cheap.

!!! example "The Model Context Protocol (MCP), November 2024–March 2025: a rival adopts your standard"
    In November 2024, Anthropic released the **Model Context Protocol**, an open standard for connecting AI assistants to tools and data ([Anthropic](https://www.anthropic.com/news/model-context-protocol); explained in [B1.3](../../part-b/01-building-blocks/03-agents-tool-use-and-mcp.md)). Anthropic had no authority over other AI labs or software companies. Yet on 26 March 2025, OpenAI, its direct competitor, announced MCP support across its products, starting with its Agents SDK. Sam Altman wrote that "people love MCP". Companies including Block, Apollo, Replit, Codeium and Sourcegraph had already adopted it ([TechCrunch, March 2025](https://techcrunch.com/2025/03/26/openai-adopts-rival-anthropics-standard-for-connecting-ai-models-to-data)).

    **PM lesson:** the protocol spread because it solved a real problem for others (every app writing custom connectors for every AI model), it was open and free to use, and early adopters created social proof. Influence without authority often looks like this: make the thing genuinely useful to the people you need, make it easy to say yes, and let early supporters persuade the rest.

## Common mistakes

!!! warning "Watch out for"
    - **Asking before understanding.** Walking in with your deadline before you know their goals and pressures.
    - **Arguing only your side.** Great logic about *your* metric doesn't move someone measured on a different one.
    - **Vague asks.** "We need platform support" can't be traded or planned. Be specific about what, how much and when.
    - **Ambushing people in meetings.** Raising a big change in a group without pre-wiring. People defend their position in public.
    - **Using pressure and "the CEO wants this".** It might get compliance this week, and resistance for the next year.
    - **Taking the credit.** Nothing kills future help faster. Give credit loudly and specifically.
    - **Breaking small promises.** Your reliability score drops with every missed follow-up.
    - **Escalating too late, or around people.** Weeks of stalemate, then a "they're blocking me" email to their boss.

## Common questions

**Isn't influence just "office politics"?**
Politics, in the bad sense, means pursuing your own interest at others' expense, often in secret. Influence, done well, is open: you look for an exchange that's good for both sides and for the users. The tools look similar. The intent and honesty are different.

**What if the other person simply has more power and says no?**
Ask what would change their answer ("What would you need to see to make this a priority?"). Offer a smaller first step. Check your fallback (BATNA). If it truly matters for the company, escalate jointly with a clear trade-off. Sometimes their no is right, and accepting it gracefully builds trust for next time.

**I'm an introvert. Can I still be influential?**
Yes. Much of influence is preparation, listening and clear writing, which many introverts do very well. One-to-one conversations, which suit introverts, matter more than speeches in big meetings.

**How do I influence engineers specifically?**
Share the *problem* and the evidence, not just the solution. Involve them early in shaping it. Respect their estimates and their concerns about quality and on-call load. Protect their time from churn. Engineers give their best effort to PMs who treat them as problem-solvers, not order-takers ([A0.2](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md)).

**How long does it take to build influence in a new company?**
Expect a few months before people come to you for your view. It's faster if you listen widely, learn the facts quickly, and help others early. It can be lost in a single week of broken promises.

## In the interview

!!! question "In the interview"
    **How it's tested:** almost every PM loop has a behavioural question on influence: "Tell me about a time you influenced without authority", "…convinced a sceptical stakeholder", or "…disagreed with an engineering lead". Amazon's interviews probe "Have Backbone; Disagree and Commit" directly.

    **Sample question:** *"Tell me about a time you needed another team's help but they had different priorities. What did you do?"*

    **Outline of a strong answer (STAR, with influence detail):**

    1. **Situation:** the goal, why you needed them, and why it was hard (their priorities, no reporting line).
    2. **Task:** what exactly you needed from them, in specific terms.
    3. **Action:**
        - How you learned what *they* cared about (one-to-ones, their OKRs).
        - What you offered in return (currencies), and how you adapted the plan to their concerns.
        - How you pre-wired the decision, and how you handled pushback.
        - If you escalated, how you did it jointly and fairly.
    4. **Result:** the measurable outcome, and how the relationship held up afterwards.
    5. **Reflection:** what you'd do differently.

    Interviewers listen for **empathy for the other side**, a **specific exchange** (not "I convinced them with data"), and **no villain**. Answers that paint the other team as the bad guy are a red flag.

## Research happening now

!!! info "Research happening now"
    - **Leadership escalations override frameworks (ProductPlan, 2026).** ProductPlan's [State of Product Management Report 2026](https://www.productplan.com/ebooks/the-state-of-product-management-report-2026), a survey of 250 product leaders, reports that over 60% of prioritisation frameworks are overridden by leadership escalations. The question it raises for PMs: is influence happening in the framework, or around it? *Status: vendor survey; the full method is in the report, not peer-reviewed.*
    - **Alignment and politics as barriers (Atlassian, State of Product 2026).** Atlassian's survey of 700 managers and above in the US, Germany and France (run by Wakefield Research) found 49% cite competing incentives or internal politics as a barrier, 43% cite a lack of leadership support for cross-team work, and 35% say more stakeholder management is needed than three years ago ([report PDF](https://dam-cdn.atl.orangelogic.com/AssetLink/iv3u81ou0u70gsy04ia61oci00d0h0je.pdf)). *Status: vendor survey, published in 2025; self-reported, not peer-reviewed.*

## Try it yourself (25 minutes)

Pick one real thing you need from someone who doesn't report to you (or, if you're not working as a PM yet, a group project or a college fest task).

1. Write your ask in one precise sentence: what, how much, by when.
2. Fill in their world: what they're measured on, current pressures, what "yes" costs them, what they worry about.
3. List at least **three currencies** you could honestly offer, from at least two of the five types.
4. Rate your trust with them (credibility, reliability, intimacy, self-orientation) from 1 to 5 each. Which is weakest?
5. Write your BATNA: what you'll do if they say no.
6. Plan one pre-wiring conversation: who first, and what question you'll ask.

??? success "Check your answer"
    A strong plan has:

    - **A specific ask**, not "support" or "help". For example: "a review of the payment flow by your security engineer, 2 hours, before 15 January".
    - **Their goals in their words**, ideally checked with them or someone close to them.
    - **Currencies that cost you something real**: your team's time, credit, data, a change to your plan. "I'll owe you one" is weak.
    - **An honest trust rating** and one action to fix the weakest part (for example, reliability: deliver a promised item early).
    - **A real fallback**, so you don't over-push.
    - **A pre-wiring question that invites concerns**, such as "What would worry you about this?", not one that seeks agreement ("You're OK with this, right?").

    If every currency you listed is "it's good for the company", go back to step 2. You haven't found what *they* value yet.

## How this connects

- [A11.1 Stakeholder mapping and RACI](01-stakeholder-mapping-and-raci.md): who to influence, and who decides; this chapter is how to move them.
- [A11.3 Writing and presenting for leaders](03-writing-and-presenting-for-leaders.md): influence in writing and in the room, especially upwards.
- [A11.4 Handling conflict and saying no](04-handling-conflict-and-saying-no.md): what to do when influence turns into disagreement.
- [A0.1 What a PM actually does](../00-the-pm-role/01-what-a-pm-actually-does.md): why the PM is responsible for outcomes without formal authority.
- [A5.3 Managing the backlog and saying no](../05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md): the other side of influence, when *you* are the one being asked.

## Go deeper

- **Book:** [*Influence Without Authority*](https://www.wiley-vch.de/en/areas-interest/finance-economics-law/influence-without-authority-978-1-119-34771-2) by Allan R. Cohen and David L. Bradford (3rd edition, 2017). The exchange-and-currencies model in full, with many workplace cases.
- **Book:** [*Influence*](https://www.influenceatwork.com/announcement/the-new-revision-of-influence/) by Robert Cialdini (revised edition, 2021). The research behind the seven persuasion principles, including unity.
- **Book:** [*Getting to Yes*](https://www.penguinrandomhouse.com/books/324551/getting-to-yes-by-roger-fisher/9780143118756/) by Roger Fisher, William Ury and Bruce Patton. Interests not positions, and the BATNA idea. See also the Harvard Program on Negotiation's [six guidelines](https://www.pon.harvard.edu/daily/negotiation-skills-daily/six-guidelines-for-getting-to-yes/).
- **Article:** [The Trust Equation: a primer](https://trustedadvisor.com/articles/the-trust-equation-a-primer), Trusted Advisor Associates. A short explanation of the four parts and how to use them.
- **Article:** [A PM's guide to influence](https://www.lennysnewsletter.com/p/a-pms-guide-to-influence) by Jules Walter, Lenny's Newsletter (October 2024). Practical tactics from Google, YouTube and Slack. Partly paywalled.
- **Research paper:** [Consequences of influence tactics used with subordinates, peers, and the boss](https://ecommons.cornell.edu/bitstream/handle/1813/71422/Tracey42_Consequences_of_influence.pdf?sequence=1), Yukl and Tracey (1992). The field study behind which tactics build commitment.
- **Background:** [French and Raven's bases of power](https://en.wikipedia.org/wiki/French_and_Raven%27s_bases_of_power). A short overview of the six bases.

## Key takeaways

- A PM's influence comes from **expertise, information and relationships**, not from the job title. You earn all three.
- **Influence is an exchange.** Find what the other person values (their currencies) and offer it honestly.
- **Diagnose their world before you ask:** what they're measured on, their pressures, and what "yes" costs them.
- **Trust multiplies everything:** be credible, keep small promises, keep confidences, and care visibly less about credit.
- **Rational persuasion, inspiration and consultation** build commitment; **pressure and "the boss says so"** destroy it.
- **Pre-wire big decisions** one-to-one, and when stuck, **escalate jointly** with fair options.
- If the same fight keeps recurring, the problem is **structural**: fix the goals or the decision rights, not your pitch.

## Updates

*No updates yet.*
</content>
</invoke>
