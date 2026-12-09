---
id: A11.1
title: "Stakeholder mapping and RACI"
last_reviewed: 2026-12-10
---

# A11.1 Stakeholder mapping and RACI

## In one line

Before you change anything that touches other people, list everyone who can affect it or is affected by it, decide how much attention each one needs, and write down who does the work, who owns the outcome, who gets a say and who just needs to know.

## Why this matters

PMs rarely have authority over the people they need: engineers, designers, legal, sales, support, partners. Most launches that go wrong don't fail on the code. They fail because someone important was surprised, a decision had two owners (or none), or a group nobody thought about pushed back in public. Stakeholder mapping and RACI are the cheapest insurance you can buy against those failures: an hour of thinking that saves weeks of rework.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Stakeholder** | Anyone who can affect your work or is affected by it, inside or outside the company. |
| **Stakeholder map** | A picture or table of your stakeholders, showing how much each can influence the work and how much they care. |
| **Power-interest grid** | A 2×2 that sorts stakeholders by power (can they change or block this?) and interest (how much does it affect them?). |
| **Salience** | How much a stakeholder's claim deserves attention right now, based on their power, legitimacy and urgency. |
| **RACI** | A table saying, for each task or decision, who is **R**esponsible (does it), **A**ccountable (owns the outcome), **C**onsulted (gives input before) and **I**nformed (told after). |
| **DACI** | A decision-making version: **D**river, **A**pprover, **C**ontributors, **I**nformed. |
| **RAPID** | Bain's decision-role tool: **R**ecommend, **A**gree, **P**erform, **I**nput, **D**ecide. |
| **Sponsor** | A senior person who backs the project and settles disputes it can't settle itself. |

## The idea, simply

!!! tip "Analogy: planning a family wedding"
    Think about an Indian wedding. Dozens of people have opinions. Some **decide** things (the couple, maybe the parents paying for it). Some must be **asked first** (grandmother on the rituals, the caterer on what's possible for 400 guests). Some just need to be **told** (the neighbours, about the band and the parking). And someone has to **actually do** each job: book the hall, send the cards, manage the mehendi.

    Weddings go wrong in familiar ways. Two aunts both think they're in charge of the menu. Nobody tells the neighbours, who complain to the society. The groom's uncle, who had a strong view on the venue, finds out from the WhatsApp group and is upset for months.

    A good wedding planner keeps two lists in their head: **who matters and how** (the map), and **who does what** (the RACI). Product work is the same, with fewer sweets.

Let's build both tools step by step.

### 1. Who counts as a stakeholder

A stakeholder is anyone who can affect your work or is affected by it. That's broader than "people in my meetings". A helpful way to find them is to look in four directions:

| Direction | Who | Example for a new checkout feature |
|---|---|---|
| **Up** | Leaders who set goals, fund or approve | CPO, CFO, business head |
| **Across** | Peer teams whose work or metrics change | Payments, design, data, marketing, customer support |
| **Down / inside** | The people doing the work | Your engineers, designer, analyst |
| **Outside** | Customers, partners, regulators, communities | Users, sellers, banks, delivery partners, consumer protection authorities |

Teams usually remember "up" and "inside". They forget "across" and "outside". Yet those are often the groups who cause the late surprises: the support team that wasn't trained, the partner whose system breaks, the community that objects. Nielsen Norman Group suggests including anyone who is interested in the project *or* whose work you need to complete it ([NN/g](https://www.nngroup.com/articles/stakeholder-analysis/)).

Ask three questions for each candidate: *Does this change their work? Their numbers? Their customers?* If yes to any, they're a stakeholder.

### 2. The power-interest grid

Once you have a list, you can't give everyone the same attention. The **power-interest grid** helps you decide. It's usually credited to Aubrey Mendelow, whose 1991 paper "Stakeholder Mapping" was presented at the International Conference on Information Systems ([NN/g](https://www.nngroup.com/articles/stakeholder-analysis/)).

You place each stakeholder on two axes:

- **Power:** can they change, slow down or block this work? (Budget, sign-off, veto, public voice, regulation.)
- **Interest:** how much does this work affect them or matter to them?

That gives four groups, each with its own approach ([NN/g](https://www.nngroup.com/articles/stakeholder-analysis/)):

| Quadrant | Who | What you do |
|---|---|---|
| **Manage closely** (high power, high interest) | People who can make or break it and care a lot | Involve early, meet often, co-create decisions, no surprises |
| **Keep satisfied** (high power, low interest) | Powerful but busy; could get involved if it touches them | Short, regular updates; consult on their specific concerns |
| **Keep informed** (low power, high interest) | Affected, but can't block | Share plans and progress; invite to demos and research; listen |
| **Monitor** (low power, low interest) | Peripheral | Light check-ins; watch for changes |

The grid's big value is that it stops two common errors: spending all your time with the loudest people, and ignoring a quiet, powerful person until they veto you at the end.

### 3. Add attitude: where they are vs where you need them

Power and interest don't tell you whether someone supports you. NN/g suggests also noting each stakeholder's **attitude** (champion, supporter, neutral, critic) and comparing their *current* attitude with the *desired* one ([NN/g](https://www.nngroup.com/articles/stakeholder-analysis/)). The gap tells you where to spend effort.

| Stakeholder | Current attitude | Needed attitude | Gap? |
|---|---|---|---|
| Head of Finance | Supporter | Champion (needs to defend it to the CEO) | Small |
| Legal | Neutral | Supporter (must sign off) | Medium |
| Head of Customer Support | Critic (fears more tickets) | Neutral or supporter | **Large: start here** |

Not everyone needs to love your project. A neutral person who won't block is often enough. Start with powerful critics, because one of them can stop you.

### 4. Salience: whose claim matters most right now

The grid can miss something important: people with little formal power whose concerns are still **legitimate** and **urgent**. A 1997 paper by Ronald Mitchell, Bradley Agle and Donna Wood proposed judging stakeholders on three attributes ([bibliographic record](https://marineinfo.org/doc/publication/314248)):

- **Power:** can they impose their will?
- **Legitimacy:** is their claim proper and appropriate (do they have a fair right to a say)?
- **Urgency:** does their claim need attention now?

The more of these a stakeholder has, the more **salient** they are. This matters for product work because users, gig workers and local communities often have low formal power but high legitimacy, and urgency can appear overnight, for example on social media. When it does, their *power* suddenly jumps too, and an unmapped group becomes your biggest problem. The Zomato and Reddit cases later in this chapter show exactly this.

| Group | Power | Legitimacy | Urgency | What it means |
|---|---|---|---|---|
| Regulator issuing new rules | High | High | High | Top priority; comply and engage early |
| Delivery partners affected by a policy | Low → high if public | High | Can become high | Consult before launch, not after the backlash |
| A senior exec with a pet idea | High | Medium | Low | Keep satisfied; don't let it hijack scope |

### 5. RACI: who does what, and who owns it

The map says *who matters*. The RACI says *who does what*. A **responsibility assignment matrix** lists tasks or decisions as rows and people or teams as columns. In each cell you write one letter ([PMI, Jul 2026](https://www.pmi.org/blog/stakeholder-management-raci)):

- **R – Responsible:** does the work. There can be several.
- **A – Accountable:** the single person who owns the outcome and answers for it.
- **C – Consulted:** gives input *before* the work is done or the decision is made (two-way).
- **I – Informed:** told *after* a decision or about progress (one-way).

The golden rule is **exactly one A per row**. PMI puts it plainly: two Accountable names create disputes, and none leads to dropped work ([PMI](https://www.pmi.org/blog/stakeholder-management-raci)).

A small example:

| Task | PM | Designer | Eng lead | Legal | Support head |
|---|---|---|---|---|---|
| Define problem and success metric | **A/R** | C | C | | I |
| Design the new flow | A | **R** | C | C | I |
| Build and test | I | C | **A/R** | | |
| Approve terms and copy | C | C | | **A/R** | |
| Train support agents | C | | | | **A/R** |

Reading tips:

- Scan each **row**: is there exactly one A? If two, decide. If none, the task will be dropped.
- Scan each **column**: does one person have too many Rs and As? They're a bottleneck. Too many Cs? They'll slow everything down.
- A row with no R means no one is doing it.

### 6. When the work is a decision: DACI and RAPID

RACI works best for *tasks*. For *decisions*, especially contested ones, two tools are clearer.

**DACI** (popularised by Atlassian's Team Playbook) has four roles ([Atlassian](https://www.atlassian.com/team-playbook/plays/daci)):

- **Driver:** runs the process, gathers information, makes sure a decision happens by the agreed date. Often the PM.
- **Approver:** makes the final call. Atlassian stresses this is *one* person.
- **Contributors:** experts with "a voice but no vote".
- **Informed:** told the outcome.

**RAPID**, from Bain's Paul Rogers and Marcia Blenko (Harvard Business Review, January 2006), separates five roles ([Bain](https://www.bain.com/insights/who-has-the-d)):

- **Recommend:** proposes the option. **Agree:** must sign off, and should be limited to a few people such as legal. **Input:** supplies facts. **Perform:** carries it out. **Decide:** one person who commits the organisation.

Bain notes that a veto from an "Agree" role should come with an alternative or go up to the decider; otherwise vetoes become a hiding place.

| Tool | Best for | Watch out for |
|---|---|---|
| **RACI** | Projects and launches with many tasks | Turning every row into a committee (too many Cs) |
| **DACI** | Single product decisions ("Should we build X or Y?") | A Driver who quietly becomes the Approver |
| **RAPID** | Big, cross-functional or cross-region decisions with sign-offs | Too many "Agree" roles, which become vetoes |

### 7. From map to plan: how you engage each group

A map is useless unless it changes what you do. Turn it into a simple **engagement plan**: for each stakeholder, what they care about, what you need from them, how and how often you'll talk, and who owns that relationship.

| Stakeholder | Cares about | Need from them | Channel and rhythm |
|---|---|---|---|
| CFO | Revenue, margin, risk | Approval of fee level | 15-minute review at each milestone |
| Legal | Compliance, wording | Sign-off on display and terms | Early draft review, then final check |
| Support head | Ticket volume, agent scripts | Trained team by launch | Joint planning session; launch-day war room |
| Sellers | Cancellations, payouts | Awareness, no surprises | Seller-app banner and email 2 weeks before |

Ask each key stakeholder *how* they like to be updated. Some want a one-line Slack message; some want a document before a meeting. Matching their style is a cheap way to build trust (more in [A11.3](03-writing-and-presenting-for-leaders.md)).

### 8. Where these tools come from

Stakeholder thinking comes from management and strategy research in the 1980s and 1990s, including Mendelow's mapping work and the salience model. RACI-style responsibility matrices grew out of project management practice and are standard in bodies of knowledge like PMI's; their exact origin is unclear. DACI spread through software companies via Atlassian's playbook, and RAPID came from Bain's work on decision effectiveness in the 2000s. Product managers adopted all of them because PMs live at the junction of many teams and own outcomes without owning people.

## Framework: Map → Assign → Engage

Here's a lightweight routine that combines the tools. It fits on one page and takes about an hour for a medium project.

1. **List** everyone who can affect or is affected by the work. Look up, across, inside and outside. Aim for completeness over neatness.
2. **Place** each on the power-interest grid. Mark attitude now and attitude needed. Flag anyone with high legitimacy or urgency even if their formal power is low.
3. **Assign** a RACI for the 6–10 most important tasks and decisions. Check: exactly one A per row; at least one R; few Cs.
4. **Pick a decision tool** for the big contested calls (DACI or RAPID) and write down who the Approver or Decider is.
5. **Engage**: write a short plan per key stakeholder (what they care about, what you need, channel, rhythm).
6. **Share** the RACI with everyone on it. Disagreements surface now, while they're cheap.
7. **Revisit** after big events: a reorg, a new leader, a launch, a public complaint. Power and interest shift, especially after leadership changes ([NN/g](https://www.nngroup.com/articles/stakeholder-analysis/)).

**When to use it:** anything cross-team, anything that changes customer money or policy, anything with external partners, and anything you suspect is political.

**When not to:** small changes inside one team, where it becomes ceremony. A two-line "who decides, who needs to know" note in the ticket is enough. Also don't treat a RACI as a substitute for relationships. It clarifies roles; it doesn't create trust.

## Diagram

![A power-interest grid with four quadrants: keep satisfied, manage closely, monitor and keep informed, with example stakeholders such as CFO, legal and payments engineering in manage closely](../../assets/A11.1/power-interest-grid.svg)
<p class="caption">Notice how few people sit in "Manage closely": that's where most of your time goes. Also notice "Delivery partners" in low power, high interest; salience can move them up fast.</p>

```mermaid
flowchart LR
    L[List stakeholders] --> P[Place on grid + attitude]
    P --> R[Assign RACI, one A per row]
    R --> D[Name the decider for big calls]
    D --> E[Engagement plan]
    E --> S[Share and resolve disputes early]
    S --> V[Revisit after reorgs, launches, backlash]
    V --> P
```
<p class="caption">The routine is a loop, not a one-off; the map goes stale as soon as people or priorities change.</p>

## Worked example

**Scenario.** You're a PM at *KharidKart* (a made-up Indian e-commerce app). About 2,00,000 orders a day, 40% of them cash on delivery (COD). COD orders cost more to handle (cash collection, more returns), so leadership wants a **₹15 COD handling fee**, launching in four weeks. You're the PM. You have no authority over finance, legal, support or sellers.

**Step 1: List stakeholders (20 minutes).** Looking up, across, inside and outside:

- **Up:** CEO, CFO, business head.
- **Across:** Legal, brand/PR, customer support (CX), seller operations, data platform, marketing.
- **Inside:** payments engineering, checkout designer, analyst.
- **Outside:** customers, sellers, delivery partners (who collect cash), and, indirectly, the consumer protection regulator.

**Step 2: Score and place them (20 minutes).** Score power and interest from 1 to 5, and note attitude:

| Stakeholder | Power | Interest | Quadrant | Attitude now → needed | Main concern |
|---|---|---|---|---|---|
| CFO | 5 | 5 | Manage closely | Champion → champion | Revenue, margin |
| Legal | 5 | 4 | Manage closely | Neutral → supporter | Fee shown up front; no hidden charges |
| Payments eng lead | 4 | 4 | Manage closely | Supporter → supporter | Timeline, edge cases (partial refunds) |
| CEO | 5 | 2 | Keep satisfied | Supporter → supporter | Brand risk, customer reaction |
| Brand / PR | 4 | 2 | Keep satisfied | Neutral → neutral | Social media backlash |
| CX head | 2 | 5 | Keep informed | **Critic → neutral** | Ticket spike, angry callers |
| Sellers | 2 | 4 | Keep informed | Neutral → neutral | Fewer orders, more cancellations |
| Delivery partners | 1 | 4 | Keep informed (salience flag) | Unknown → neutral | Disputes with customers at the door |
| Data platform | 2 | 1 | Monitor | Neutral | New event tracking |

Two flags jump out. Legal must move from neutral to supporter, and CX is a critic with high interest. Delivery partners have low power but high legitimacy: they're the ones facing customers at the doorstep.

**Step 3: RACI the key work (20 minutes).**

| Task / decision | PM | CFO | Legal | Design | Payments eng | CX head | Seller ops | CEO |
|---|---|---|---|---|---|---|---|---|
| Set the fee amount | C | **A** | C | | | C | C | I |
| How the fee is shown (product page, cart, checkout) | **A** | I | C | R | C | C | | |
| Legal review of display and terms | C | | **A/R** | C | | | | |
| Build fee logic and refunds | C | | | | **A/R** | | | |
| CX scripts and agent training | C | | C | | | **A/R** | | |
| Seller and delivery-partner comms | C | | C | | | | **A/R** | |
| Go / no-go for launch | R | C | C | | C | C | | **A** |
| Post-launch monitoring and rollback call | **A/R** | I | I | | C | C | I | I |

Check the rows: every row has exactly one A. Check the columns: the PM is Accountable for three rows and Consulted on most others, which is normal. Legal is Consulted on five rows; you agree with Legal to batch those into two reviews, so they don't become a bottleneck.

**Step 4: Engage (ongoing).** You spend most of your time where the gaps are:

- **Legal:** show three fee-display options early. Legal points out that adding a fee only at the last checkout step looks like *drip pricing*, which India's dark-pattern guidelines target; consumer authorities have acted against apps for adding fees at checkout ([Bar & Bench](https://www.barandbench.com/law-firms/view-point/from-nudge-to-notice-what-indias-dark-pattern-orders-mean-for-digital-business)). You choose to show "₹15 COD fee, or pay online free" on the product page and in the cart.
- **CX head:** a joint session. You learn agents need a waiver rule for first-time users and failed online payments. You add both. The CX head moves from critic to neutral.
- **Delivery partners:** seller ops sends an in-app explainer so partners aren't arguing about the fee at the door.

**Step 5: What is it worth?** Assume 80,000 COD orders a day. Suppose 20% of COD customers switch to paying online, and each switch saves about ₹20 in handling.

| Item | Daily value |
|---|---|
| Fee revenue: 64,000 COD orders × ₹15 | ₹9.6 lakh |
| Savings: 16,000 orders switched × ₹20 | ₹3.2 lakh |
| **Total** | **₹12.8 lakh / day (≈ ₹3.8 crore / month)** |

Now the cost of skipping the map. If Legal had found the drip-pricing problem in the final week, or CX had escalated a ticket spike after launch, a three-week delay or rollback would cost about 21 × ₹12.8 lakh ≈ **₹2.7 crore**, before any reputational damage. The mapping, RACI and extra meetings took you about 12 hours over four weeks. That's the trade.

**Step 6: After launch.** Two weeks in, COD tickets are up 8%, under the 15% limit agreed with CX. The go/no-go doc and RACI are linked in the PRD (see [A7.1](../07-execution-and-delivery/01-prds-and-specs.md)), so when the CEO asks "who decided the waiver rule?", the answer takes ten seconds.

## Going deeper: nuances and trade-offs

### 1. Maps go stale quickly

A stakeholder map is a snapshot. A reorg, a new CFO, a bad quarter or a viral complaint can reshuffle the grid overnight. NN/g recommends updating maps regularly, especially after leadership changes ([NN/g](https://www.nngroup.com/articles/stakeholder-analysis/)). A practical habit: re-check the map at each project milestone and whenever someone new joins a key meeting.

### 2. The "too many Cs" problem

Every "Consulted" is a two-way conversation, and conversations take time. A RACI with eight Cs per row turns every task into a committee. Signs you've overdone it: decisions wait for "one more review", and people attend meetings to protect territory rather than to contribute.

| Symptom | Fix |
|---|---|
| Everyone is C "just in case" | Downgrade to I unless their input could change the outcome |
| Same people consulted on every row | Batch their input into one or two scheduled reviews |
| Cs behaving like vetoes | Make the A explicit and agree that C means "heard", not "approved" |

### 3. Two As: the matrix organisation trap

In matrix organisations, where people report to both a function and a business line, two leaders often both claim to be Accountable, or both avoid it. PMI notes the sponsor often has to settle this ([PMI](https://www.pmi.org/blog/stakeholder-management-raci)). Don't let the RACI hide the fight by writing "A/A". Escalate early, with a proposal: "I suggest Finance is A for the fee amount and Product is A for how it's shown. Can you confirm?" Escalating with a proposal is not a failure; leaving it ambiguous is.

### 4. Outside stakeholders don't attend your meetings

Users, partners, gig workers, regulators and communities are rarely in the room, so they're easy to forget. Yet they're often the ones with high legitimacy whose urgency can spike in public. Ways to bring them in:

- **Users:** research sessions, beta groups, support ticket reviews.
- **Partners and sellers:** advisory councils, early previews, partner managers as their voice.
- **Gig workers:** ops teams and field visits; pilots in one city first.
- **Regulators:** legal and policy teams, public consultations, industry bodies.

When an outside group objects in public, the question isn't "how do we spin this?" but "what legitimate concern did we miss?"

### 5. Stage and culture change the picture

In a 30-person startup, the founder is often the Approver for everything, and the map is mostly informal. That's fine, until the company grows and the founder becomes a bottleneck. In large Indian and global enterprises, there are more formal sign-offs (finance, legal, compliance, security), and hierarchy can make junior people hesitant to push back. In those settings, a written RACI helps a junior PM ask senior people for decisions without seeming rude: "The RACI says you're the Approver, so I'll need your call by Friday."

| Setting | What tends to go wrong | Adjust |
|---|---|---|
| Early startup | Founder decides everything; others feel unheard | Use DACI for big calls so Contributors are heard |
| Scale-up | New functions appear; roles unclear | Write RACIs for every cross-team launch |
| Large enterprise | Too many Agree / Consulted roles | Limit vetoes; batch reviews; name one decider |
| Remote or async teams | Decisions lost in chats | Keep a decision log next to the RACI |

### 6. Mapping is not manipulation

Some people worry that "managing stakeholders" sounds manipulative. It isn't, if you use it to *understand* and *include*, not to sideline. The power-interest grid is about where to spend your limited time. It doesn't mean low-power groups don't matter; the salience lens reminds you that legitimacy matters independently of power. A good test: would you be comfortable if each stakeholder saw where you placed them and why?

### 7. AI agents on the RACI

Teams increasingly use AI agents to draft updates, summarise feedback or flag risks. Where do they go on the RACI? PMI's guidance (July 2026) is that agents can be **Responsible** for bounded tasks, but a human should be **Accountable** on every row, and escalation belongs to the human who owns the process ([PMI](https://www.pmi.org/blog/stakeholder-management-raci)). It also warns against approving agent drafts without spot-checks, and against giving agents looser access than people. For PMs building AI features, the same logic applies to the product: someone on your team must own what the agent does (see [B2.3](../../part-b/02-discovery-and-design/03-designing-for-trust-failure-and-human-in-the-loo.md)).

### 8. RACI doesn't replace relationships

A RACI tells people what their role is. It doesn't make them want to play it. Trust built over coffee, shared wins and keeping your promises is what makes a Consulted person give real input instead of a rubber stamp. Use the tools to make roles clear; use relationships to make the work go well (more in [A11.2](02-influence-without-authority.md)).

## Real-world examples (2023 onwards)

!!! example "Zomato's 'Pure Veg Fleet' uniform (March 2024)"
    **What happened.** On 19 March 2024, Zomato announced a Pure Veg Mode and a Pure Veg Fleet: a separate set of delivery partners carrying only vegetarian orders, in green uniforms instead of the usual red. Within a day there was a strong online backlash, including worries that housing societies (RWAs) might bar riders in red uniforms, assuming they carried non-vegetarian food. On 20 March, CEO Deepinder Goyal announced that all riders would keep wearing red, saying "our riders' physical safety is of paramount importance to us". The vegetarian fleet itself continued, shown in the app rather than on the uniform ([Inc42](https://inc42.com/buzz/pure-veg-fleet-row-zomato-reverses-decision-to-segregate-fleet-with-green-uniform)).

    **The PM lesson.** The decision served one customer group well but underweighted two others: delivery partners (low formal power, high legitimacy) and housing societies (outside stakeholders who control access to buildings). Public reaction made their urgency, and power, jump overnight. A salience check before launch ("who could be harmed by this, even if they can't block it?") might have kept the useful part (veg-only routing) and dropped the visible uniform before it went out. The quick reversal also shows good practice: listen, keep what's valuable, change what caused harm.

!!! example "Reddit's API pricing and the moderator blackout (June 2023)"
    **What happened.** Reddit announced it would start charging for heavy use of its data API. The developer of Apollo, a popular third-party Reddit app, said the new pricing would cost about $20 million a year and that he would shut the app down by late June ([CNBC, Jun 2023](https://www.cnbc.com/amp/2023/06/12/reddit-blackout-api-charges-prompt-community-outrage-shutdowns.html)). In protest, thousands of volunteer-run communities went private: more than 6,000 by one count, nearly 9,000 according to organisers. Reddit said it needed to be a self-sustaining business and that AI companies scraping its data for training should pay ([NPR, Jun 2023](https://www.npr.org/2023/06/12/1181376050/reddit-communities-go-dark-protest-new-api-developer-fees)).

    **The PM lesson.** Developers and volunteer moderators looked like "low power" on an org chart, but moderators run the communities that *are* the product. Their ability to switch those communities off gave them real power. Mapping them correctly doesn't mean giving them a veto. Reddit's CEO said the company was not negotiating on the charges ([PBS NewsHour, Jun 2023](https://www.pbs.org/newshour/economy/despite-widespread-user-protest-reddit-ceo-says-company-is-not-negotiating-on-3rd-party-app-charges)). But an honest map would have shown the likely cost of a short timeline, and made options such as longer transition periods a deliberate choice made in advance rather than a debate held during a blackout.

## Common mistakes

!!! warning "Common mistakes"
    - **Only mapping people inside the building.** Partners, gig workers, communities and regulators often cause the late surprises.
    - **Two As (or zero) on a row.** The work either stalls in a turf war or falls through the cracks.
    - **Consulting everyone.** Too many Cs turns each task into a committee; most people only need to be Informed.
    - **Confusing Consulted with Approver.** Being asked for input isn't a veto. Say so explicitly.
    - **Making the map once and filing it.** Reorgs, new leaders and public events reshuffle it.
    - **Using the map to sideline people.** Low power doesn't mean low legitimacy.
    - **A RACI nobody has seen.** If it lives only in your notebook, it can't resolve disputes. Share it and get agreement.
    - **Treating the tool as the relationship.** Clear roles help; trust is still earned in conversations.

## Common questions

**Who should be Accountable: the PM or the engineering lead?**
It depends on the row. The PM is usually Accountable for *what* and *why* (problem, success metric, scope trade-offs). The engineering lead is usually Accountable for *how* (technical design, quality, delivery). Write it per row rather than arguing in general.

**Can one person be both A and R?**
Yes, and it's common for smaller tasks: the person who owns the outcome also does the work. Just make sure there's only one A.

**How often should I update the stakeholder map?**
At each milestone, after any reorg or leadership change, and whenever a new person starts showing up with strong opinions. For a long project, a quick monthly glance is enough.

**What if my manager's manager overrides the RACI?**
Senior leaders can change decisions. When it happens, update the RACI openly and tell the affected people. If it keeps happening, raise it as a pattern with your manager: unclear decision rights slow everyone down.

**RACI, DACI or RAPID: which should I use?**
RACI for a project's tasks; DACI for a single product decision; RAPID for large decisions that need formal sign-offs across functions or regions. Many teams use RACI for the launch plan and DACI for the two or three big calls inside it.

**Isn't this all too much process for a startup?**
The full version can be. The minimum is two lines in every important doc: "Decision owner:" and "Must be told before launch:". That covers most failures.

## In the interview

!!! question "In the interview"
    Stakeholder questions show up in behavioural rounds ("Tell me about a time you aligned teams that disagreed"), execution rounds ("You're launching X across five teams; how do you run it?") and leadership rounds for senior roles. Interviewers look for structure, empathy and clear decision ownership.

    **Sample question:** "You're launching a feature that needs work from payments, legal, support and marketing, and none of them report to you. How do you make sure it launches on time?"

    **Outline of a strong answer:**

    1. **Map stakeholders** up, across, inside and outside; name who has power and who is most affected. Mention an outside group (users, partners).
    2. **Find the gaps:** who is a critic, who is overloaded, who has a veto.
    3. **Write a RACI** for the key tasks with exactly one Accountable per row, and name the decider for the big calls (DACI or RAPID).
    4. **Engage by need:** close collaboration with the high-power, high-interest group; regular light updates for others; early involvement of support and legal.
    5. **Set a rhythm:** weekly status, a go/no-go meeting with clear criteria, a launch-day channel.
    6. **Handle conflict:** escalate disagreements early, with a proposal, to the right decider.
    7. **Close with a real example** from your experience, including what you'd do differently.

    Strong candidates show they think about people's incentives ("support fears ticket volume"), not just the chart.

## Research happening now

!!! info "Research happening now"
    - **Politics and late engineering involvement (Atlassian, State of Product 2026, published September 2025).** A survey of over 1,000 product professionals in the US and Europe found 49% said internal politics held their teams back, and 80% of teams don't involve engineers in ideation, problem definition or roadmap creation, so issues surface after decisions are made ([Mind the Product summary](https://www.mindtheproduct.com/inside-atlassians-state-of-product-2026-key-takeaways/)). *Status: vendor survey, not peer-reviewed; useful as a signal of how common stakeholder friction is.*
    - **Putting AI agents on the RACI (PMI, July 2026).** The Project Management Institute published guidance on combining stakeholder analysis with RACI as AI agents take on project tasks, recommending agents be Responsible only for bounded work while a human stays Accountable on every row ([PMI](https://www.pmi.org/blog/stakeholder-management-raci)). *Status: emerging practice guidance; norms still forming.*

## Try it yourself (25 minutes)

Pick a real change at work or college that touches several groups (a new attendance app, a fee change, a new on-call rota, a feature you're shipping).

1. List at least 8 stakeholders, looking up, across, inside and outside.
2. Score each on power and interest (1–5) and note current vs needed attitude.
3. Mark any with low power but high legitimacy.
4. Write a RACI for 5 key tasks or decisions.
5. Write one line on how you'll engage the stakeholder with the biggest attitude gap.

??? success "Check your answer"
    Check your work against this list:

    - [ ] You have at least one stakeholder from **outside** the organisation (users, partners, community, regulator).
    - [ ] Each RACI row has **exactly one A** and at least one R.
    - [ ] No single person is A on almost everything (unless it's genuinely a one-person project).
    - [ ] You've kept Cs to people whose input could change the outcome.
    - [ ] You flagged at least one **low-power, high-legitimacy** group and planned how to hear them.
    - [ ] Your engagement line names a **specific concern** of that stakeholder (e.g. "support fears ticket spikes"), not just "keep them updated".

    Example for a college moving attendance to a phone app: stakeholders include the principal (A for the go-ahead), faculty (R for marking attendance), IT (A/R for the app), students (high interest, low power, high legitimacy), parents (informed), and the university affiliating body (keep satisfied, rules on attendance records). The biggest gap is often senior faculty who prefer paper; a short trial in one department, with their input on the design, is a good engagement step.

## How this connects

- [A11.2 Influence without authority](02-influence-without-authority.md): the map tells you who to influence; this chapter's sibling tells you how.
- [A11.3 Writing and presenting for leaders](03-writing-and-presenting-for-leaders.md): how to communicate with the "keep satisfied" group without wasting their time.
- [A11.4 Handling conflict and saying no](04-handling-conflict-and-saying-no.md): what to do when stakeholders on your map disagree.
- [A7.5 Launches and release management](../07-execution-and-delivery/05-launches-and-release-management.md): launch tiers and go/no-go meetings rely on clear roles.
- [A0.2 Product teams: the trio, empowered vs feature teams](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md): who sits inside the team versus who you work across.

## Go deeper

- **Article:** [NN/g: Stakeholder Analysis for UX Projects](https://www.nngroup.com/articles/stakeholder-analysis/) by Maria Rosala. A clear, practical guide to the power-interest grid, attitude and engagement plans.
- **Playbook:** [Atlassian Team Playbook: DACI](https://www.atlassian.com/team-playbook/plays/daci). A free, step-by-step play with a template for running decisions.
- **Article:** [Bain: Who has the D?](https://www.bain.com/insights/who-has-the-d) by Paul Rogers and Marcia Blenko. The original explanation of RAPID and why unclear decision roles slow companies down.
- **Article:** [PMI: Stakeholder management and RACI](https://www.pmi.org/blog/stakeholder-management-raci). How stakeholder analysis and RACI fit together, including AI agents.
- **Paper:** Mitchell, Agle and Wood (1997), "Toward a theory of stakeholder identification and salience", *Academy of Management Review* ([record](https://marineinfo.org/doc/publication/314248)). The source of the power-legitimacy-urgency lens.
- **Book:** [*Empowered*](https://www.oreilly.com/library/view/empowered/9781119691297/) by Marty Cagan and Chris Jones. How strong product teams work with stakeholders as partners rather than as order-givers.

## Key takeaways

- A stakeholder is anyone who can **affect** your work or is **affected** by it. Look up, across, inside and **outside**.
- Use the **power-interest grid** to decide where your time goes, and add **attitude** to find the gaps that matter.
- Remember **salience**: low-power groups with legitimate, urgent concerns can become your biggest problem overnight.
- A **RACI** says who does the work, who owns the outcome, who is asked and who is told. **Exactly one A per row.**
- Use **DACI** or **RAPID** for contested decisions, and name one decider.
- Turn the map into an **engagement plan**, share the RACI, and **revisit** it after reorgs, launches and backlash.
- Tools clarify roles; **relationships** make the work go well.

## Updates

*No updates yet.*
