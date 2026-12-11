---
id: A11.4
title: "Handling conflict and saying no"
last_reviewed: 2026-12-12
---

# A11.4 Handling conflict and saying no

## In one line

Conflict is a normal part of product work. Handle it by fighting about the problem rather than the person, digging under positions to find what each side needs, and saying no in a way that protects both the product and the relationship.

## Why this matters

A PM sits exactly where different goals meet. Sales wants the deal, engineering wants stability, design wants quality, finance wants margin, and legal wants safety. All of them are right from where they stand. If you avoid conflict, the loudest person sets the roadmap. If you fight badly, you win the argument and lose the people you need next quarter. Handling disagreement well, and saying no without burning bridges, is one of the clearest differences between a junior PM and a senior one.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Task conflict** | Disagreement about the work itself: what to build, which data matters, which option is best. |
| **Process conflict** | Disagreement about how the work gets done: who decides, who does what, which deadline. |
| **Relationship conflict** | Personal friction: dislike, distrust, feeling disrespected. |
| **Conflict mode** | One of five ways of handling a disagreement: competing, collaborating, compromising, avoiding, accommodating. |
| **Position** | What someone says they want ("ship this by 31 January"). |
| **Interest** | Why they want it: the need, worry or goal underneath the position. |
| **BATNA** | Best alternative to a negotiated agreement: what you will do if you can't agree. |
| **Positive no** | William Ury's way of refusing: yes to your own priorities, a clear no, then yes to another way forward. |
| **Joint escalation** | Two people who can't agree go *together* to a shared manager with a neutral summary of the options. |
| **Disagree and commit** | Say your disagreement clearly, then fully back the decision once it is made. |

## The idea, simply

!!! tip "Analogy: one TV, two programmes"
    It's 7:30 pm in a joint family home. One TV. Your cousin wants the IPL match. Your grandmother wants her serial. Both say "I want the TV." Those are **positions**, and they can't both win.

    Now ask why. Your cousin wants to see the match *live*, because his friends are discussing it on WhatsApp. Your grandmother wants to *not miss the episode*, because she talks about it with her sister every morning. Those are **interests**. Once you see them, options appear: the match on a phone, the serial on the TV, or the serial recorded and watched at 9. Nobody "won", and the evening is calm.

    Most product conflicts look like this. Two positions that can't both win, sitting on top of interests that often can.

### 1. Conflict is built into the PM job

Most conflicts a PM faces are not personality clashes. They are **structural**: different teams are measured on different numbers, and those numbers pull in different directions.

| Team | What they're measured on | What they'll push for | Where it clashes with you |
|---|---|---|---|
| Sales | Deals closed this quarter | Custom features, firm dates | Roadmap focus, generic solutions |
| Engineering | Reliability, delivery speed | Time for tech debt, realistic estimates | Launch dates, scope |
| Design | Experience quality, consistency | More research, polish | Speed, "good enough" |
| Marketing | Launch reach, campaign dates | Fixed launch day, big reveal | Staged rollouts, slipping dates |
| Finance | Margin, cost | Fewer discounts, cheaper infra | Growth experiments, free tiers |
| Legal / compliance | Risk | Slower, safer, more consent | Friction-free flows |

**Why this helps:** once you see a clash as structural, you stop taking it personally. The sales head isn't "difficult". They're doing exactly what their scorecard rewards. Your job is to find the option that serves the company, not to defeat them. [A11.1](01-stakeholder-mapping-and-raci.md) shows how to map these people before the clash.

### 2. Three kinds of conflict, and why the type matters

Researchers who study teams usually split conflict into three types. A fourth, about status and rank, is sometimes added.

| Type | Sounds like | Example in product |
|---|---|---|
| **Task** | "I think option B is better because…" | PM and designer disagree on whether onboarding needs 3 steps or 5. |
| **Process** | "Who signed off on this?" "That's not your call." | Marketing announced a date before engineering estimated it. |
| **Relationship** | "She always undermines me." | Two leads stop replying to each other's messages. |
| **Status** | "Why is *he* presenting to the CEO?" | A new PM is put in charge of a senior PM's old area. |

For years, the popular idea was that task conflict is "good conflict" and relationship conflict is "bad". The evidence is less tidy. A well-known meta-analysis (a study combining many studies) by Carsten De Dreu and Laurie Weingart in 2003 found that, on average, **both** task and relationship conflict went with lower team performance and satisfaction ([paper](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Group_Performance/DeDreu_%26_Weingart_2003_Task_versus_Relationship_Conflict.pdf)). A newer, larger review finds task conflict only slightly negative and very variable across teams, and process conflict among the most harmful (see Research happening now).

**What this means for you:**

- **Debate about the work is useful only when it stays about the work.** Task conflict easily slides into relationship conflict ("you never listen to data").
- **Process conflict is the sneaky one.** Many "product disagreements" are really fights about who decides. Fix the decision rights (a RACI or DACI from [A11.1](01-stakeholder-mapping-and-raci.md)) and the argument often vanishes.
- **Name the type early.** Saying "I think we actually agree on the goal; we disagree on who decides the launch date" can lower the temperature in one sentence.

### 3. The five ways people handle conflict

In 1974, Kenneth Thomas and Ralph Kilmann published the **Thomas-Kilmann Conflict Mode Instrument (TKI)**. It describes conflict behaviour on two dimensions ([history and validity](https://shop.themyersbriggs.com/Products/tki/tki_info.aspx)):

- **Assertiveness:** how much you try to meet *your own* concerns
- **Cooperativeness:** how much you try to meet the *other person's* concerns

Those two dimensions give five modes. None is always right. Each fits some situations.

| Mode | Assertive? | Cooperative? | Use it when… | Overused, it looks like… |
|---|---|---|---|---|
| **Competing** | High | Low | A safety, legal or ethical line is at stake; a fast call is needed in a crisis. | Bulldozing; people stop telling you things. |
| **Collaborating** | High | High | The issue matters to both sides and there's time to find a better option together. | Endless meetings on small things. |
| **Compromising** | Medium | Medium | Both sides have equal power and a fair split is good enough; you need a quick, temporary fix. | "Split the difference" on things that shouldn't be split, like half a feature. |
| **Avoiding** | Low | Low | The issue is trivial, emotions are too hot right now, or someone else is better placed to handle it. | Problems pile up and explode later. |
| **Accommodating** | Low | High | You're wrong, the issue matters far more to them, or you want to build goodwill. | You become the PM who always says yes. |

**How to recognise your default:** think of your last three disagreements at work. Did you go quiet (avoiding), give in (accommodating), push hard (competing), or meet halfway (compromising)? Most people have one or two habits. Senior PMs pick the mode on purpose.

A simple picking rule:

| | Relationship matters less | Relationship matters a lot |
|---|---|---|
| **Outcome matters a lot** | Competing (rare for PMs, who need people later) | Collaborating |
| **Outcome matters less** | Avoiding | Accommodating |

Compromising sits in the middle, as a fallback when collaboration would take too long.

### 4. Get from positions to interests

The heart of resolving a conflict is the idea from *Getting to Yes* (Roger Fisher and William Ury, 1981; [publisher](https://www.penguinrandomhouse.com/books/324551/getting-to-yes-by-roger-fisher/9780143118756/)): **focus on interests, not positions** ([Harvard Program on Negotiation](https://www.pon.harvard.edu/daily/negotiation-skills-daily/principled-negotiation-focus-interests-create-value/)). [A11.2](02-influence-without-authority.md) uses it for influence. Here we use it to unlock deadlocks.

Ask questions that reveal the interest:

- "What would this get you?"
- "What happens if we *don't* do it?"
- "What would you need to see to feel OK about another option?"

| Position | Interest underneath | Options that might serve it |
|---|---|---|
| "Build this custom report for Client X by month-end." | Close a ₹60 lakh deal this quarter; client's finance team needs data in their accounting tool. | A generic export in their format; a partner integration; a signed date for a native connector. |
| "No launch until we fix all P1 bugs." (Engineering) | Avoid a night of firefighting and a reliability hit. | Launch to 5% first, with a kill switch and an on-call plan. |
| "We must launch on Diwali." (Marketing) | Use the festival campaign budget and media slots already bought. | Launch a smaller, ready slice on Diwali; full version later. |
| "Add a mandatory consent screen." (Legal) | Be able to prove valid consent if a regulator asks. | A clear, short consent step designed with design, plus logging. |

Two more ideas from the same book help when interests really do clash:

- **Use objective criteria.** Agree on the yardstick before arguing about the answer: customer data, revenue at risk, a legal requirement, the company strategy.
- **Know your BATNA.** If you can't agree, what will each side do? A clear fallback stops you from agreeing to something worse than no deal.

### 5. Keep it about the problem, not the person

When stakes are high and emotions run strong, smart people say silly things. *Crucial Conversations* (Kerry Patterson, Joseph Grenny, Ron McMillan, Al Switzler; third edition 2021, [publisher](https://cruciallearning.com/press/crucial-learning-releases-third-edition-of-acclaimed-bestselling-book-crucial-conversations/)) gives a useful model of what goes wrong. You **see or hear** something, you **tell yourself a story** about why it happened, the story makes you **feel** something, and then you **act**.

```mermaid
flowchart LR
    A["See / hear<br/>(the facts)"] --> B["Tell a story<br/>(your guess at why)"]
    B --> C["Feel<br/>(angry, hurt)"]
    C --> D["Act<br/>(snap, go silent)"]
```
<p class="caption">Conflict usually escalates at the second box. Separating the facts from your story about them is the single most useful habit.</p>

The fix is to slow down at the story. Compare:

| Story-first (escalates) | Facts-first (de-escalates) |
|---|---|
| "You went behind my back to the CEO." | "I saw the CEO had a deck on our roadmap that I hadn't seen. I may be missing context. What happened?" |
| "Engineering is sandbagging the estimate." | "The estimate went from 3 weeks to 8. Can you walk me through what changed?" |
| "Sales keeps promising things we don't have." | "Two contracts this month mention features not on the roadmap. How are those promises getting made?" |

Three habits from experienced PMs:

1. **Start with what you both want.** "We both want this client to renew."
2. **State facts, then your story as a tentative guess,** then ask for theirs.
3. **Check whether it's safe to talk.** If the other person is defensive, step back and restate respect and shared purpose before the content.

Kim Scott's *Radical Candor* gives a similar test for hard feedback: **care personally and challenge directly** at the same time ([radicalcandor.com](https://www.radicalcandor.com/)). Challenge without care feels like aggression. Care without challenge leaves problems unsaid.

### 6. Saying no with a "positive no"

Saying no is a daily PM task. Every yes to one request is a hidden no to everything else that team could have built. [A5.3](../05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md) covers the *backlog* side: the kinds of no (not now, not this way, not us, no). This chapter covers the *human* side: how to say it to a person.

William Ury's *The Power of a Positive No* (2007; [publisher](https://www.penguinrandomhouse.com/books/182089/the-power-of-a-positive-no-by-william-ury/9780553384260)) describes three common bad responses to a request you don't want to accept:

- **Accommodate:** say yes when you mean no, and quietly resent it.
- **Attack:** say no badly, damaging the relationship.
- **Avoid:** say nothing, delay, hope it goes away.

His alternative has three parts, often written **Yes! No. Yes?**

```mermaid
flowchart LR
    Y1["Yes!<br/>to what you're protecting<br/>(your priority, users)"] --> N["No.<br/>clear and calm,<br/>to this request"]
    N --> Y2["Yes?<br/>an offer: another way,<br/>a later date, a condition"]
```
<p class="caption">The first yes explains why you're saying no. The final yes keeps the relationship and the conversation going.</p>

| Weak no | Positive no |
|---|---|
| "Let me see what I can do." (Means no, sounds like yes.) | "Our team has committed this quarter to the GST e-invoicing update that 1,800 customers depend on. So I can't take on the custom report by month-end. What I can do is ship a standard export in your client's format in two weeks. Would that work for them?" |
| "No, that's not on the roadmap." | "Protecting checkout speed is our big goal this quarter. Adding a third pop-up would hurt it, so I'm not going to add it. Could we test the offer on the order-tracking page instead, and look at results in two weeks?" |
| (No reply for a week.) | "I want to give you a straight answer: not this quarter. If the pilot with three clients shows demand, I'll bring it to April planning, and I'll tell you either way by 15 March." |

Notice that each positive no is **specific**, gives a **reason tied to something the asker also values**, and ends with an **offer or a condition**. It is not softer. It is clearer.

### 7. Escalate together, then commit

Sometimes two reasonable people can't agree, and it isn't the PM's call alone. Escalation is not failure. *Bad* escalation is failure: going to your boss alone to "win".

**Joint escalation** works like this:

1. Agree with the other person that you're stuck.
2. Write a short, neutral summary together: the decision, the options, each side's reasons, and what each option costs.
3. Go to the shared manager *together*, and ask for a decision by a date.
4. Both accept the outcome.

The last step is what Jeff Bezos called **disagree and commit** in his [2016 letter to shareholders](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders): say clearly that you disagree, then back the decision fully. It works only if you really do commit: no "I told you so", no slow-walking the work.

### 8. Repair after the conflict

Even a well-handled conflict leaves marks. Small repairs keep relationships healthy:

- **Close the loop in writing:** "Thanks for the debate yesterday. Here's what we agreed and why."
- **Credit the other side's point** if it shaped the final decision.
- **Follow up on the result:** "The 5% rollout found two bugs you predicted. Good call."
- **Have a one-to-one chai** with anyone who seemed hurt, a few days later, once things have cooled.

People remember how you disagreed with them far longer than what you disagreed about.

## Frameworks

### Thomas-Kilmann Conflict Mode Instrument (1974)

**Who:** Kenneth W. Thomas and Ralph H. Kilmann ([history and validity](https://shop.themyersbriggs.com/Products/tki/tki_info.aspx); [sample chapter from Kilmann Diagnostics](https://kilmanndiagnostics.com/wp-content/uploads/2023/06/TKI-Book-Sample-Chapter.pdf)).

**What it is:** a model (and a paid self-assessment) that places conflict behaviour on two dimensions, assertiveness and cooperativeness, giving five modes.

**Use it** to notice your default habit and pick a mode on purpose. **Don't use it** as a personality label ("I'm just a competer"). Everyone can use all five; the skill is matching the mode to the situation.

### Principled negotiation (1981) and the Positive No (2007)

**Who:** Roger Fisher and William Ury at the Harvard Negotiation Project ([Getting to Yes](https://www.penguinrandomhouse.com/books/324551/getting-to-yes-by-roger-fisher/9780143118756/)); Ury alone for [The Power of a Positive No](https://www.penguinrandomhouse.com/books/182089/the-power-of-a-positive-no-by-william-ury/9780553384260).

**Core ideas:** separate the people from the problem; focus on interests, not positions; invent options for mutual gain; use objective criteria; know your BATNA. When you must refuse: Yes! No. Yes?

### Putting them together: the Conflict-to-Clarity routine

This is a practical routine built from those ideas, not an official framework from one author.

```mermaid
flowchart TD
    A["1. Pause<br/>cool down, get facts"] --> B["2. Name the type<br/>task / process / relationship"]
    B --> C["3. Pick a mode<br/>stakes × relationship"]
    C --> D["4. Find interests<br/>'what would this get you?'"]
    D --> E["5. Build options<br/>agree on criteria"]
    E --> F{"Agree?"}
    F -- yes --> G["7. Record & repair"]
    F -- "no, and it's my call" --> H["6a. Positive no<br/>Yes! No. Yes?"]
    F -- "no, not my call" --> I["6b. Joint escalation<br/>then disagree & commit"]
    H --> G
    I --> G
```
<p class="caption">Most conflicts resolve at step 4 or 5. The positive no and joint escalation are for the ones that don't.</p>

**Step 1: Pause.** Don't reply to a heated message in the heat. Gather the facts: what was asked, by whom, by when, and what it would cost.

**Step 2: Name the type.** Is this about the work, about who decides, or about the relationship? Fix process conflicts with decision rights. Handle relationship conflict one-to-one, not in a group meeting.

**Step 3: Pick a mode.** Use the stakes × relationship grid. Say no to "competing" by habit; you'll need these people next month.

**Step 4: Find interests,** theirs and yours. Write them down.

**Step 5: Build options and agree on criteria.** Aim for at least three options. Agree on what "best" means (revenue at risk, users affected, strategic fit) before scoring them.

**Step 6a: If it's your call and the answer is no, give a positive no.** **Step 6b: If it's not your call,** escalate jointly and then commit.

**Step 7: Record and repair.** Write down the decision and its reasons. Follow up on the result. Thank the other person.

**When to use:** any disagreement where the outcome or the relationship matters: roadmap requests, launch dates, scope, design calls, resourcing.

**When not to:** a genuine safety, legal or ethics issue (you compete, and escalate fast); trivial disagreements (let it go); or a real crisis where someone must decide in minutes (decide, then explain afterwards).

## Diagram

![A 2x2 grid with cooperativeness on the horizontal axis and assertiveness on the vertical axis, showing competing top-left, collaborating top-right, compromising in the middle, avoiding bottom-left and accommodating bottom-right](../../assets/A11.4/conflict-modes.svg)
<p class="caption">Each mode fits some situations. Collaborating (highlighted) costs the most time, so save it for disagreements where both the outcome and the relationship really matter.</p>

## Worked example

You're the PM for an invoicing app for Indian small and mid-size businesses. Rohit, the enterprise sales head, messages you on a Friday evening:

> "Need a custom SAP export for Kaveri Distributors (a made-up client) by 31 Jan. ₹60 lakh a year deal. This is non-negotiable."

**Step 1: Pause and get the facts.** You don't reply that night. On Monday you gather numbers.

| Fact | Value |
|---|---|
| Deal size | ₹60 lakh annual recurring revenue (ARR) |
| Time to deadline | 4 weeks |
| Team capacity | 6 engineers × 4 weeks = 24 engineer-weeks |
| Already committed | GST e-invoicing update 16, bugs and on-call 4, buffer 4 |
| Custom SAP export (engineering estimate) | 10 engineer-weeks, plus about 6 engineer-weeks a year to maintain |
| Customers relying on the e-invoicing update | 1,800, averaging ₹40,000 ARR each (₹7.2 crore in total) |
| Existing customers who've asked for "some export to accounting software" | about 120 |

**Step 2: Name the type.** Mostly **task** conflict (what to build), with a bit of **process** conflict: Rohit has already told the client "yes" before asking you.

**Step 3: Pick a mode.** The outcome matters, and you work with Rohit every week. **Collaborating.**

**Step 4: Find interests.** You call Rohit and ask, "What would the SAP export get Kaveri?" Then you ask Rohit if you can join his next call with Kaveri's finance lead.

- **Rohit's interest:** close the deal this quarter. His target closes on 31 March.
- **Kaveri's interest:** their finance team puts every invoice into SAP at month-end. Today they type them in by hand, which takes two people three days.
- **Your interest:** ship the e-invoicing update on time for 1,800 customers, and avoid one-off code that only one client uses.

The client needs *data in SAP each month*, not necessarily a custom live connection.

**Step 5: Build options and agree on criteria.** You and Rohit agree to judge options on expected first-year value: chance of winning × deal value, minus revenue put at risk elsewhere, minus maintenance. You assume one engineer-week costs about ₹1 lakh. Your estimate is that if the e-invoicing update slips by two weeks, about 1.5% of those 1,800 customers might churn (leave): about 27 customers.

| Option | Engineering cost now | Chance of winning deal | Expected deal value | Revenue at risk elsewhere | Yearly upkeep | **Expected first-year value** |
|---|---|---|---|---|---|---|
| **A.** Custom SAP export, as asked | 10 eng-weeks (e-invoicing slips 2 weeks) | 85% | ₹51.0 lakh | −₹10.8 lakh (27 × ₹40,000) | −₹6 lakh | **₹34.2 lakh** |
| **B.** Plain no | 0 | 35% | ₹21.0 lakh | 0 | 0 | **₹21.0 lakh** |
| **C.** Standard export in SAP's import format, monthly file | 4 eng-weeks (from buffer, no slip) | 70% | ₹42.0 lakh | 0 | −₹1 lakh | **₹41.0 lakh** |
| **D.** Option C + a written condition: native connector reviewed for Q2 if 5 more paying clients ask | 4 eng-weeks | 75% | ₹45.0 lakh | 0 | −₹1 lakh | **₹44.0 lakh** |

The win chances are judgement calls. You and Rohit agree on them together, using how similar deals went before. That shared estimate matters more than the precise number.

**What is it worth?** Option D is worth about ₹10 lakh more in expected first-year value than doing exactly what was asked, and about ₹23 lakh more than a flat no. It also gives the ~120 customers who asked for exports something useful, which this table doesn't count.

**Step 6a: The positive no (to Rohit and then to Kaveri).**

> **Yes!** "Rohit, I want this deal too, and I've also got 1,800 customers depending on the e-invoicing update this month."
>
> **No.** "So I can't build a custom SAP connector by 31 Jan without putting those customers at risk."
>
> **Yes?** "Here's what I can do: in two weeks we ship a standard export in SAP's import format. Kaveri's team uploads one file at month-end instead of typing for three days. And we'll write into the proposal that a native connector is reviewed for Q2 if five more clients ask. Can we pitch that together on Thursday?"

**Step 6b: If Rohit had still disagreed.** You'd write a half-page note with both options and the table, and go *together* to the VP who owns both sales and product, asking for a decision by Wednesday. Whoever wins, both commit.

**Step 7: Record and repair.** Rohit agrees, and Kaveri signs in late January. You post the decision and table in the deal channel, credit Rohit's idea of joining the client call, and add "promises in proposals go through product first" to the sales–product working agreement. That fixes the process conflict for next time.

## Going deeper: nuances and trade-offs

### 1. When debate helps and when it hurts

The research above suggests task conflict is not automatically good. It helps most when:

- **People trust each other,** so a challenge to an idea isn't heard as a challenge to the person.
- **It happens early,** while options are open. Debating the problem in discovery is healthy. Re-opening a decision two days before launch is usually not.
- **It's about evidence,** not status. "What does the data say?" beats "I've been here longer."

Experienced PMs **invite** disagreement early ("What's the strongest argument against this?") and **close** it clearly ("We've heard the concerns; we're going with B; here's why").

### 2. Hierarchy, culture and the indirect no

In many workplaces, including many in India, people avoid a direct no to someone senior. You'll hear "Let me see", "I'll try", "Dekhte hain" ("we'll see"), or a long silence. These often mean no.

- **When receiving:** don't treat "I'll try" as a commitment. Ask a gentle, specific follow-up: "What would make this hard for your team?" or "Should I plan as if it might not happen?"
- **When giving:** a direct no can feel rude in some settings. Soften the *tone* but not the *content*. "I'd love to help, and I'm worried we can't do it well this month" is still clear.
- **With global teams,** directness norms differ. When in doubt, write the decision down, so nobody is left guessing.

### 3. Saying no upward: your manager or founder

Saying no to your boss feels risky. The trick is to turn a no into a **trade-off question** that leaves the decision with them:

> "I can do the partner dashboard this sprint. To do it, I'd pause the checkout fix, which we expect to recover about 2% of failed payments. Which would you rather have first?"

This works because you're not refusing; you're making the cost visible. Founders often don't know what a new request displaces. If they still choose the new request, it's their call. Disagree and commit.

### 4. Saying no to customers and sales in B2B

In B2B (business-to-business) products, a single large customer can pull the roadmap off course. Habits that help:

- **Never let roadmap promises go into contracts** without product sign-off. If a date must be written down, add a condition ("if X, then reviewed by Q2").
- **Look for the pattern.** One customer asking is an anecdote. Ten asking is a theme. Keep a simple tally of requests by customer and revenue ([A5.3](../05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md)).
- **Offer the workaround honestly.** A CSV export, a partner tool or a manual service can buy time while you learn whether the need is real.
- **Be prepared to lose a deal.** Some custom requests cost more than the deal is worth. A clear, kind no is better than a yes you'll regret.

### 5. Pick your battles

You have limited goodwill. Spend it where it matters.

| Situation | Usually… |
|---|---|
| Easy to reverse, low impact (button colour, wording of an internal email) | Accommodate or avoid. |
| Matters a lot to them, little to you | Accommodate, and say so: "Your call; I'm happy to go with it." That builds credit. |
| Hard to reverse, high impact (pricing, data model, a public promise) | Collaborate, and escalate if needed. |
| Safety, legal, ethics, user harm | Compete if you must. Hold the line and escalate fast. |

A PM who fights every battle is tuned out. A PM who fights none isn't trusted with the big ones.

### 6. Conflict in chat and remote teams

Disagreements escalate faster in Slack or WhatsApp threads. There's no tone of voice, others pile in, and people write longer and sharper replies.

- **Two-message rule:** if a disagreement has gone back and forth twice in chat, move it to a call.
- **After the call, write it down:** one short message in the original thread with the decision and next step.
- **Watch time zones and hours:** a blunt message at 11 pm lands worse than the same words at 11 am.
- **Don't argue in front of a large audience.** Take it to a smaller group or a one-to-one, then report back.

### 7. Conflict inside the product trio

The trio (PM, design lead, tech lead; see [A0.2](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md)) disagrees most often about **scope versus quality versus time**. Two habits reduce it:

- **Agree on decision rules up front.** For example: the tech lead has the final say on how something is built; design on how it looks and works; the PM on what problem to solve and when. Disagreements still happen, but everyone knows who breaks the tie.
- **Argue with prototypes and data, not opinions.** A 10-minute test with five users ends many design debates. A spike (a short technical investigation) ends many estimate debates ([A7.4](../07-execution-and-delivery/04-working-with-engineers-estimates-and-tech-debt.md)).

### 8. Using AI in hard conversations

AI assistants can help you prepare: draft a positive no, list the other side's likely interests, or role-play a tough stakeholder so you can practise. Use them with care:

- **Don't paste confidential details** (deal values, people's names, performance issues) into tools your company hasn't approved.
- **Edit the draft into your own voice.** A message that sounds machine-written can feel cold in a conflict, exactly when warmth matters.
- **Don't let AI decide who's right.** It only knows what you told it, which is your side of the story.

## Real-world examples (2023 onwards)

!!! example "Unity, September 2023 to September 2024: when a company doesn't hear 'no'"
    In September 2023, Unity, whose engine powers many mobile and indie games, announced a new "Runtime Fee" charged per game install once a game passed revenue and install thresholds. Developers reacted with fury. Many objected that it applied to games already released, some said it could bankrupt small studios, and some said they'd move to other engines. On 22 September 2023, Unity [apologised and changed the plan](https://www.axios.com/2023/09/22/unity-apologizes-runtime-fees): no retroactive fees, a higher free-tier limit ($200,000 instead of $100,000), and a choice of a 2.5% revenue share instead. A year later, on 12 September 2024, new CEO Matt Bromberg [cancelled the Runtime Fee entirely](https://unity.com/blog/news/open-letter-on-runtime-fee). He said this followed months of talking with customers and partners, and moved to seat-based price rises instead (for example, Unity Pro up 8%).

    **PM lesson:** this was a conflict between a company's revenue interest and its users' interests (predictable costs, fairness for games already shipped). Announcing a position and defending it made the conflict bigger. The eventual fix came from listening for interests: developers accepted that prices sometimes rise, but not unpredictable, retroactive charges. Hear the "no" from users *before* you launch, not after.

!!! example "Zomato, Swiggy and India's restaurant association, January 2025: conflict with partners"
    In January 2025, the National Restaurant Association of India (NRAI), which says it represents lakhs of restaurants, publicly objected to Zomato's and Swiggy's new quick-food apps, Bistro and Snacc. NRAI argued that the platforms were selling their own food in competition with the restaurants that list on them, and raised concerns about how platform data might be used ([YourStory](https://yourstory.com/2025/01/nrai-food-delivery-zomato-swiggy-qsr-restaurants); [Business Today](https://www.businesstoday.in/technology/news/story/nrai-accuses-swiggy-zomato-of-abuse-of-power-over-private-label-food-apps-460277-2025-01-10)). Blinkit CEO Albinder Dhindsa responded publicly that Bistro would not use restaurant data from Zomato's food delivery business, that it was built by a separate team, and that Zomato would not market it, even though this added cost ([YourStory](https://yourstory.com/2025/01/blinkit-ceo-bistro-restaurant-data-zomato-albinder-dhindsa-nrai)).

    **PM lesson:** a marketplace PM always has two customer groups whose interests partly clash. Dhindsa's reply addressed the restaurants' underlying worry (unfair use of their data) with specific, checkable commitments, rather than arguing about whether the new app should exist. Whether that settles the conflict is still developing; the point is the *shape* of the response: name the interest, offer a concrete safeguard.

## Common mistakes

!!! warning "Watch out for"
    - **Avoiding conflict until it explodes.** Small disagreements left alone become big ones, usually at the worst time.
    - **Arguing positions.** "We need X" versus "We can't do X" goes nowhere. Ask what each side is trying to achieve.
    - **The fake yes.** "Let me see what I can do" when you mean no. It feels kind now and damages trust later.
    - **The no with no reason and no offer.** A bare "not on the roadmap" makes people go around you.
    - **Escalating alone.** Going to your boss to win, without the other person, turns a task conflict into a relationship conflict.
    - **Fighting in public.** Long, sharp threads in a big channel make everyone defensive.
    - **Re-arguing after the decision.** Disagree, then commit. Slow-walking a decision you lost is worse than losing it.
    - **Splitting the difference on things that can't be split.** Half a checkout redesign helps nobody. Choose, or sequence.

## Common questions

**Isn't avoiding conflict sometimes the mature thing to do?**
Yes, for trivial issues or when emotions are too hot to talk well. Avoiding should be a choice with a plan ("let's pick this up tomorrow"), not a habit.

**How do I say no to someone much more senior?**
Turn it into a trade-off: "I can do this; here's what it would displace. Which matters more?" The decision stays with them, and the cost is visible.

**What if the other person is just being unreasonable?**
Assume first that their scorecard explains it. If you've genuinely tried interests and options and they still won't engage, escalate jointly with a neutral summary. Don't make it personal.

**How do I disagree in a meeting without seeming difficult?**
Agree on the goal first ("We all want this to renew"), then ask a question rather than state a verdict: "What would we lose if we launched to 5% first?" Questions invite thinking; verdicts invite defence.

**Should I always try for a win-win?**
Try first, because there often is one. But some conflicts are real trade-offs: one team gets the engineers, the other doesn't. Then the job is a fair, transparent decision, not a fake win-win.

**What if I said yes and now realise I shouldn't have?**
Go back quickly and honestly: "I said yes on Friday without checking capacity. That was my mistake. Here's what I can actually do." An early correction costs far less trust than a missed promise.

## In the interview

!!! question "In the interview"
    **How it's tested:** almost every PM interview loop has a behavioural question on conflict: "Tell me about a time you disagreed with an engineer / designer / your manager", or "Tell me about a time you had to say no to a stakeholder." Some loops add a scenario: "Sales wants a custom feature for a big client. What do you do?" (See [A12.4](../12-career-and-interviews/04-behavioural-interviews-and-building-a-pm-portfol.md) for the STAR format.)

    **Sample question:** *"Tell me about a time you had a strong disagreement with a stakeholder. How did you resolve it?"*

    **Outline of a strong answer:**

    1. **Situation (short):** who, what was at stake, with a number (deal size, users affected, deadline).
    2. **The disagreement:** both positions, stated fairly. Show you understood *their* side.
    3. **What you did:** how you found interests (a question you asked, a call you joined), the options you built, and the criteria you agreed on.
    4. **The decision:** what was chosen, and how. If it went to escalation, show it was joint.
    5. **Result:** a number, plus the state of the relationship afterwards.
    6. **What you learned:** one specific habit you now use.

    Interviewers listen for: empathy for the other side, data over opinion, a clear decision, no blaming, and a relationship that survived. A story where you simply "won" scores lower than one where the outcome was better than either starting position.

## Research happening now

!!! info "Research happening now"
    - **Is task conflict really "good"? (Yuan, Yin and Sun, manuscript).** An updated meta-analysis of 268 samples from 251 papers, with studies searched up to January 2023, finds every type of team conflict linked to lower team performance on average. Task conflict is only slightly negative and varies hugely between teams. Relationship, process and status conflict are more clearly harmful ([manuscript, LSE Research Online](https://researchonline.lse.ac.uk/id/eprint/129181/1/The_paradox_of_team_conflict_revisited.pdf)). *Status: manuscript in the LSE repository; check for the final published version before relying on exact figures.*
    - **Warmth wins in AI negotiation (MIT, 2025–2026).** In a February 2025 competition, people from more than 40 countries designed AI negotiating agents that ran over 180,000 negotiations against each other. Warm, empathetic agents generally got better results than ruthless ones, which more often ended in deadlock. But warmth alone wasn't enough; the best agents also argued firmly for their own side ([MIT Sloan summary, June 2026](https://mitsloan.mit.edu/ideas-made-to-matter/surprising-power-warmth-ai-negotiations); [paper on arXiv](https://arxiv.org/abs/2503.06416)). *Status: published in PNAS according to MIT Sloan; results are about AI agents, so carry them over to people with care.*

## Try it yourself (20 minutes)

Think of one request you've said yes to recently but wish you'd refused, or one you're facing now. Then:

1. Write the requester's **position** in one line.
2. List two possible **interests** underneath it, and one of yours.
3. Sketch **three options**, including at least one that isn't "do it" or "don't".
4. Write a **positive no** (Yes! No. Yes?) in under 80 words.
5. Decide which **conflict mode** you're using, and why.

??? success "Check your answer"
    A strong answer:

    - **Interests** are needs or worries ("close the deal this quarter", "avoid a night of firefighting"), not features.
    - **Options** include a creative middle path (a smaller version, a workaround, a later date with a condition).
    - **The first Yes** names something the asker also values, not just your own workload.
    - **The No** is clear. Read it aloud: could anyone hear it as "maybe"? If so, rewrite it.
    - **The final Yes** is specific: a date, a condition, or an alternative they can accept or refuse.
    - **The mode** fits the stakes: collaborating for big, shared issues; accommodating or avoiding for small ones.

## How this connects

- [A11.1 Stakeholder mapping and RACI](01-stakeholder-mapping-and-raci.md): knowing who cares and who decides prevents many process conflicts.
- [A11.2 Influence without authority](02-influence-without-authority.md): the trust and currencies you build before a conflict decide how it goes.
- [A11.3 Writing and presenting for leaders](03-writing-and-presenting-for-leaders.md): how to write the neutral summary for a joint escalation.
- [A5.3 Managing the backlog and saying no](../05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md): the kinds of no, and keeping a backlog that makes saying no easier.
- [A7.4 Working with engineers: estimates and tech debt](../07-execution-and-delivery/04-working-with-engineers-estimates-and-tech-debt.md): where many PM–engineering conflicts start, and how to defuse them.

## Go deeper

- **Book:** [*Getting to Yes*](https://www.penguinrandomhouse.com/books/324551/getting-to-yes-by-roger-fisher/9780143118756/) by Roger Fisher, William Ury and Bruce Patton. The classic on interests, options, criteria and BATNA.
- **Book:** [*The Power of a Positive No*](https://www.penguinrandomhouse.com/books/182089/the-power-of-a-positive-no-by-william-ury/9780553384260) by William Ury. The Yes! No. Yes? method in full, with many workplace examples.
- **Book:** [*Crucial Conversations*](https://cruciallearning.com/press/crucial-learning-releases-third-edition-of-acclaimed-bestselling-book-crucial-conversations/) (3rd edition) by Patterson, Grenny, McMillan and Switzler. Tools for high-stakes, emotional conversations.
- **Book and site:** [*Radical Candor*](https://www.radicalcandor.com/) by Kim Scott. How to challenge directly while caring personally.
- **Article:** [Principled negotiation: focus on interests](https://www.pon.harvard.edu/daily/negotiation-skills-daily/principled-negotiation-focus-interests-create-value/), Harvard Program on Negotiation. A short, free primer.
- **Background:** [History and validity of the TKI](https://shop.themyersbriggs.com/Products/tki/tki_info.aspx), The Myers-Briggs Company. Where the five modes come from and how the assessment is built.
- **Paper:** [De Dreu and Weingart (2003)](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Group_Performance/DeDreu_%26_Weingart_2003_Task_versus_Relationship_Conflict.pdf). The meta-analysis that challenged "task conflict is good".

## Key takeaways

- Most PM conflicts are **structural**: teams are measured on different numbers. Don't take them personally.
- Know the **type**: task, process or relationship. Many "product" fights are really about who decides.
- Pick a **conflict mode** on purpose. Collaborate when both the outcome and the relationship matter; let small things go.
- Get from **positions to interests**, build several options, and agree on criteria before scoring them.
- Separate **facts from your story** about them. Start with what you both want.
- Say no with a **positive no**: Yes! (to what you protect) No. (clear) Yes? (an offer or condition).
- If you can't agree, **escalate jointly**, then **disagree and commit**, and repair the relationship afterwards.

## Updates

*No updates yet.*
