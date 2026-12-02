---
id: A6.3
title: "Wireframes and prototypes"
last_reviewed: 2026-12-03
---

# A6.3 Wireframes and prototypes

## In one line

A wireframe shows *what goes where* on a screen, and a prototype lets someone *try* an idea; both exist to answer a specific question as cheaply as possible before you spend weeks of engineering on it.

## Why this matters

Code is the most expensive way to find out you were wrong. A screen sketched in ten minutes can surface the same confusion that would otherwise appear after a six-week build and a failed launch.

As a PM you will rarely draw the final screens; that's your designer's craft. But you will constantly decide *what needs prototyping, at what level of detail, and what result would change the plan*. You'll also sketch rough wireframes yourself to explain an idea, review your designer's prototypes, sit in on prototype tests, and, increasingly, build quick prototypes with AI tools. Doing this well is one of the clearest differences between a PM who ships guesses and one who ships evidence.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Wireframe** | A simple, usually grey-box drawing of a screen showing layout, content and actions, without colours or final styling. |
| **Mockup** | A static picture of a screen that looks like the real thing (colours, fonts, images), but you can't click it. |
| **Prototype** | Anything someone can *try* to experience an idea: from paper screens a person swaps by hand to working code. |
| **Fidelity** | How close a prototype is to the final product. It has separate dimensions: visuals, interactivity, content and data. |
| **Paper prototype** | Hand-drawn screens on paper; a person plays "the computer" and swaps screens as the user taps. |
| **Clickable prototype** | Linked screens in a design tool (like Figma) where taps move you between screens, but nothing real happens behind them. |
| **Code prototype** | A working app or page built quickly (now often with AI tools) to feel real, but not built to production standards. |
| **Annotation** | A short numbered note on a wireframe explaining behaviour the picture can't show: rules, states, errors, data sources. |
| **States** | The different versions of a screen: empty, loading, error, partial, full. Real users see all of them. |

## The idea, simply

!!! tip "Analogy: the tailor's trial fitting"
    When you order a sherwani or a blouse from a good tailor, they don't cut your expensive silk on day one. First they take measurements and sketch the design with you (a **wireframe**: what goes where). Then, for anything that must fit perfectly, they stitch a rough version in cheap cotton, or tack it together loosely, and ask you to **try it on** (a **prototype**). You raise your arms, sit down, walk. The tailor marks the fixes with chalk.

    Notice three things. The trial piece answers *one question*: does it fit? Nobody judges the colour of the cheap cotton. It's **built to be thrown away**. And it costs a fraction of the final garment, which is the whole point. Finding the problem in cotton is cheap; finding it in silk is a disaster.

Product work follows the same logic. Let's build it up.

### 1. Wireframe, mockup, prototype: three different jobs

People use these words loosely, which causes muddled reviews. Each answers a different question:

| Artefact | Answers | Looks like | Typical maker | Time |
|---|---|---|---|---|
| **Sketch** | "What are the possible approaches?" | Pen on paper, many options | Anyone, including the PM | Minutes |
| **Wireframe** | "What goes on this screen, in what order, and what can the user do?" | Grey boxes, real labels, no styling | Designer or PM | Hours |
| **Mockup** | "What will it look like?" | Final colours, fonts, images; static | Designer | Hours to days |
| **Prototype** | "What happens when someone tries it?" | Anything from paper to code; it *responds* | Designer, PM, engineer | Hours to days |

The key distinction is that **a wireframe is something you look at; a prototype is something you try.** A wireframe helps a team agree on structure. Only a prototype shows you how a real person behaves when they hit your design with a real goal.

Bill Buxton, a pioneer of interaction design, separates **sketching** from **prototyping** in his book [*Sketching User Experiences*](https://shop.elsevier.com/books/sketching-user-experiences-getting-the-design-right-and-the-right-design/buxton/978-0-12-374037-3) (2007). Its subtitle captures the split: *getting the right design* (sketch many cheap options and compare them) versus *getting the design right* (prototype the chosen one and refine it). Teams that jump straight to one polished prototype often perfect the wrong idea.

### 2. Fidelity is not one dial but four

"Low-fi or high-fi?" is the most common prototyping question. It's the wrong framing, because fidelity has several separate dimensions. Nielsen Norman Group (NN/g) describes three: **visuals, interactivity and content** ([Kara Pernice, NN/g, 2016](https://www.nngroup.com/articles/ux-prototype-hi-lo-fidelity/)). For product work, add a fourth: **data** (is it fake or the user's real information?).

| Dimension | Low | High | Raise it when you need to learn… |
|---|---|---|---|
| **Visuals** | Boxes and labels | Final look | Whether people notice, read and trust things (legibility, hierarchy, brand feel) |
| **Interactivity** | A person swaps paper screens | Taps work instantly; gestures and animations feel real | Whether a flow, gesture or timing works (swipes, drag, auto-advance) |
| **Content** | "Lorem ipsum" and placeholder images | Real words, real prices, real product names | Whether people understand the words and make the right choice |
| **Data** | The same made-up user for everyone | The tester's own orders, contacts or bank | Whether people care, trust it or recognise their own situation |

You can, and often should, mix them. A grey-box wireframe with **real copy and real prices** (low visual, high content) is often the best way to test whether a pricing page makes sense. A pretty, clickable prototype full of lorem ipsum tests almost nothing about comprehension.

**Why this matters:** each dimension costs time. Raise only the dimension your question needs. Everything else stays rough on purpose.

### 3. What do prototypes prototype? Role, look and feel, implementation

In 1997, Stephanie Houde and Charles Hill of Apple published a short, influential paper called ["What do Prototypes Prototype?"](https://creativetech.mat.ucsb.edu/readings/Prototypes_prototype.pdf). Their point: instead of asking "how finished is this prototype?", ask "**which question about the product does it answer?**" They named three kinds of question:

| Question type | Plain meaning | Example prototype |
|---|---|---|
| **Role** | What job does this do in the user's life? Is it useful? | A storyboard or a paper flow showing a parent setting a screen-time limit for a child |
| **Look and feel** | What is it like to see, hear and use? | A clickable Figma flow with final visuals to check that a payment confirmation feels trustworthy |
| **Implementation** | Can it actually be built and perform well? | An engineer's rough script that runs real prescriptions through an OCR (text-reading) model |

A prototype that tries to answer all three at once becomes expensive and slow. The best prototypes are sharply aimed at one. Their paper also adds **integration** prototypes, which combine all three near the end to check that the pieces work together.

Marty Cagan's *Inspired* ([book page](https://svpg.com/books/product-is-hard-svpg-box-set)) gives a practical PM version of the same idea, with four prototype types:

- **Feasibility prototypes**: engineers test whether something can be built and run fast enough (often for new tech, such as AI).
- **User prototypes**: simulations, from low to high fidelity, for testing usability and value with users.
- **Live-data prototypes**: a limited working version that collects real usage data from a small slice of traffic.
- **Hybrid prototypes**: mixes, like a Wizard of Oz test, where a human secretly does the work behind a realistic front end (see [A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)).

### 4. The fidelity ladder: each rung costs more and answers different things

```mermaid
flowchart LR
    S["Sketch<br/>minutes"] --> W["Wireframe<br/>hours"]
    W --> P["Paper or<br/>clickable flow<br/>1-2 days"]
    P --> H["High-fi<br/>prototype<br/>days"]
    H --> C["Code or<br/>live-data<br/>prototype<br/>1-2 weeks"]
    C --> B["Beta /<br/>real launch<br/>weeks+"]
```
<p class="caption">Each rung costs more and feels more real. Climb only as high as your current question needs, and step back down when a test fails.</p>

A useful rule: **the cost of a prototype should match the cost of being wrong.** If a mistake would cost one sprint, a paper test is plenty. If it would cost a regulatory incident or a large marketing launch, invest in high fidelity and real data before you commit.

There's also a human reason to keep early work rough. NN/g notes that testers give more honest negative feedback on clearly unfinished designs, and designers are less attached to rough work, so they change it more willingly ([NN/g](https://www.nngroup.com/articles/ux-prototype-hi-lo-fidelity/)). A polished prototype quietly says "this is decided". A sketch says "help me".

### 5. A good wireframe is about content and behaviour, not boxes

Many beginner wireframes are just rectangles with "Image" and "Text" written inside. They show nothing that matters. A useful wireframe answers four questions:

1. **What is the one job of this screen?** Write it at the top. If you can't, the screen is doing too much.
2. **What content does the user need to decide, in what order?** Use *real* labels and sample data, not lorem ipsum. NN/g recommends thinking about content before or alongside layout, because layout should serve content ([NN/g: layout vs content](https://www.nngroup.com/articles/layout-vs-content/)).
3. **What can the user do here?** Every button, link and gesture, with the primary action made obvious.
4. **What happens in other states?** Empty, loading, error, partial data, first-time vs returning user.

Then **annotate**. Annotations are numbered notes for things a picture can't show: "Price comes from the pharmacy catalogue API, refreshed hourly", "Button disabled until a prescription is attached", "If the upload fails, keep the photo and show Retry". Good annotations turn a wireframe into a lightweight spec that engineers can question early ([NN/g on prototype specifications](https://www.nngroup.com/articles/prototype-specifications/)).

| Weak wireframe | Strong wireframe |
|---|---|
| Boxes labelled "Banner", "Text", "CTA" | Real headline, real product names and prices |
| Only the "happy path" screen | Empty, loading, error and success states too |
| No notes | Numbered annotations for rules, data sources and edge cases |
| Desktop only | Drawn at mobile width first if most users are on phones |
| Ten actions of equal weight | One primary action, clearly dominant |

### 6. Testing a prototype: tasks, not opinions

A prototype is only as useful as the test you run with it. The biggest mistake is showing it and asking "Do you like it?". People are polite, and liking a screen says little about using it.

Instead, give people a **realistic task** and watch:

- **Good task:** "Your father's BP tablets run out next week. Use this app to make sure they arrive on time every month."
- **Bad task:** "Click the 'Set up refill' button." (It tells them where to go, so you learn nothing about whether they'd find it.)

Then watch for **hesitation, wrong taps, backtracking and words they misread**. Ask them to think aloud. Afterwards, ask what they *expected* to happen at each step. Jakob Nielsen's widely cited rule of thumb is that about five users per round find most of the big problems, so you learn more from several small rounds with fixes in between than from one large test ([NN/g: why you only need to test with 5 users](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/)). The full interviewing craft is covered in [A1.2](../01-understanding-users-user-sense/02-user-research-methods-and-interviews.md).

A paper prototype test needs one extra role: the **"computer"**, a teammate who swaps paper screens when the user taps. NN/g has a practical guide and cutout kit for this ([paper prototyping](https://www.nngroup.com/articles/paper-prototyping/); [cutout kit](https://www.nngroup.com/articles/paper-prototyping-cutout-kit/)). It feels silly the first time. It works.

### 7. AI prototyping: the bottom rungs got cheaper, the judgement didn't

Since 2024, tools such as v0, Bolt, Lovable, Replit and general chatbots can turn a written prompt, a sketch or a design file into a working code prototype in minutes. In May 2025 Figma launched [Figma Make](https://figma.com/blog/introducing-figma-make/), a prompt-to-app tool built into Figma that turns designs into interactive prototypes; at launch it ran on Anthropic's Claude 3.7 Sonnet. Colin Matthews' [guide to AI prototyping for PMs on Lenny's Newsletter](https://www.lennysnewsletter.com/p/a-guide-to-ai-prototyping-for-product) (January 2025) suggests matching the tool to the job: chatbots for simple one-page ideas, cloud tools for multi-screen flows, coding assistants when the prototype must become real code.

This changes the economics. A code prototype with realistic interactions used to take an engineer a week; now a PM can often produce one in an afternoon. That means you can test **interaction-heavy ideas earlier**, and bring a working demo instead of a slide to a stakeholder meeting.

But NN/g's October 2025 study ["Good from Afar, But Far from Good"](https://www.nngroup.com/articles/ai-prototyping/) tested eight such tools and found clear limits:

- **Vague prompts produce generic designs.** Tools fill gaps with their own assumptions, often defaulting to similar minimalist styles.
- **Patterns get misapplied.** A broad "profile page" prompt was sometimes read as a social-media profile, missing the real purpose.
- **The details are weak.** Even good outputs had poor visual hierarchy, low contrast and inconsistent spacing.
- **Expertise still matters.** The best results came from detailed prompts plus design artefacts, which means much of the design thinking had to happen *before* the AI was involved.

**The PM takeaway:** AI makes prototypes cheap to *produce*, not cheap to *get right*. The question you're answering, the task you test with, and your judgement of what you saw are still on you. And because an AI prototype *looks* finished, it carries the "this is decided" risk from section 4 in full.

## Framework: The question-first prototype plan

The pieces come from several sources: Houde and Hill's "what does this prototype prototype?" (1997, [paper](https://creativetech.mat.ucsb.edu/readings/Prototypes_prototype.pdf)), NN/g's fidelity dimensions ([2016](https://www.nngroup.com/articles/ux-prototype-hi-lo-fidelity/)), Buxton's sketch-then-prototype split ([book](https://shop.elsevier.com/books/sketching-user-experiences-getting-the-design-right-and-the-right-design/buxton/978-0-12-374037-3)), and Cagan's prototype types in *Inspired* ([book](https://svpg.com/books/product-is-hard-svpg-box-set)). This book combines them into six steps you can run for any feature.

**Step 1: Write the question.** One sentence, ending in a question mark. "Will busy parents understand that 'auto-refill' doesn't mean automatic payment?" If you can't write it, you aren't ready to prototype; you're ready to do discovery ([A2.1](../02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md)).

**Step 2: Name the question type.** Role (is it useful?), look and feel (is it usable and trustworthy?), or implementation (can we build it well?). This tells you who builds it: designer and PM for the first two, an engineer for the third.

**Step 3: Choose the lowest fidelity that can answer it, per dimension.** Decide visuals, interactivity, content and data separately. Default everything to low, then raise only what the question needs.

**Step 4: Set the pass line before you test.** For example: "At least 4 of 5 people complete the task without help, and none thinks they'll be charged automatically." Deciding this first stops you from reading what you hoped into the results (see [A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)).

**Step 5: Test with realistic tasks, about five people per round.** Fix, then run another round. Two or three small rounds beat one big one.

**Step 6: Decide and record.** Pass: move up the ladder or into build. Fail: change the design, or step back down. Write one line per round in the feature's PRD ([A7.1](../07-execution-and-delivery/01-prds-and-specs.md)) so the evidence survives.

```mermaid
flowchart TD
    Q["1. Write the question"] --> T["2. Role, look & feel,<br/>or implementation?"]
    T --> F["3. Pick fidelity<br/>per dimension"]
    F --> L["4. Set pass line"]
    L --> R["5. Test ~5 users<br/>with real tasks"]
    R --> D{"6. Passed?"}
    D -- "No" --> F
    D -- "Yes" --> N["Next question<br/>or build"]
```
<p class="caption">The loop starts from a question, not a tool. A failed round sends you back to adjust the design or the fidelity, not straight into code.</p>

**When to use:** any time a mistake would cost more than the prototype: new flows, changed navigation, anything involving money, trust or consent, new interaction patterns, and AI features whose output varies.

**When not to:** small, easily reversible changes (a label tweak, a new filter on an existing list) where shipping behind a feature flag and watching the data is cheaper and more honest than a prototype. Also skip it when the question is about *demand* ("will anyone want this?"). A fake door, landing page or concierge test answers that better ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)). Prototypes are best at "can and will people use it this way?".

## Diagram

![An annotated mobile wireframe of a generic medicine refill set-up screen, with five numbered notes explaining rules, states and data sources](../../assets/A6.3/annotated-wireframe.svg)
<p class="caption">Notice that the most useful parts are the numbered notes: what the screen does when data is missing, when upload fails, and what the button commits the user to.</p>

## Worked example

You're the PM at an online pharmacy app in India. Many customers order the same monthly medicines for elderly parents, often from another city. Support data shows that 30% of chronic-medicine customers miss at least one monthly reorder, and many then buy from a local chemist instead. The team's idea: **"Refill reminders": upload the prescription once, choose a monthly date, and get a one-tap reorder prompt.** Engineering estimates 6 weeks for two engineers.

*All numbers below are illustrative, for practice.*

**Step 1: List the questions.** The team writes four, and names each one's type.

| # | Question | Type |
|---|---|---|
| Q1 | Do customers understand the difference between a reminder and an automatic order and charge? | Role / look and feel |
| Q2 | Can they upload a prescription and confirm the right medicines without help? | Look and feel |
| Q3 | Can our text-reading model read real handwritten prescriptions well enough? | Implementation |
| Q4 | Will customers trust a one-tap reorder that shows an estimated price? | Look and feel + data |

**Step 2: Match each question to the cheapest prototype.**

| # | Prototype | Visuals | Interactivity | Content | Data | Who / time |
|---|---|---|---|---|---|---|
| Q1 | Paper screens, 3 wording options | Low | Low (human swaps) | **High** (real copy) | Low | PM + designer, 1 day |
| Q2 | Clickable Figma flow | Medium | **High** | High | Low | Designer, 2 days |
| Q3 | Script run on 200 real, consented, anonymised prescriptions | None | None | None | **High** | 1 engineer, 3 days |
| Q4 | Clickable flow with tester's own past orders loaded | High | High | High | **High** | Designer + engineer, 2 days |

**Step 3: Set pass lines.** Q1: at least 4 of 5 correctly explain whether they'll be charged automatically. Q2: at least 4 of 5 finish set-up unaided in under 3 minutes. Q3: at least 85% of prescriptions have every medicine name read correctly, or the flow must include a pharmacist check. Q4: at least 4 of 5 say they'd tap reorder at the shown price.

**Step 4: Run and read the rounds.**

| Round | Result | Decision |
|---|---|---|
| Q1, round 1 | "Auto-refill" wording: 2 of 5 thought money would be taken automatically | Fail. Rename to "Refill reminder"; add "We'll never order without your tap" |
| Q1, round 2 | 5 of 5 correct | Pass |
| Q2, round 1 | 2 of 5 finished; 3 got stuck matching brand vs generic names | Fail. Show the medicine as written on the prescription, with the matched product beneath |
| Q2, round 2 | 4 of 5 finished, median 2 min 10 s | Pass |
| Q3 | 71% fully correct on handwritten prescriptions | Fail on automation. Add a pharmacist review step within 2 hours |
| Q4 | 4 of 5 would reorder; 1 wanted delivery date shown before price | Pass; move delivery date up |

**Step 5: What changed because of the prototypes.** Three real problems were found before any production code: a wording problem that would have scared people off (or, worse, caused complaints about surprise charges), a confusing matching screen, and a model that wasn't accurate enough to run without a human. The third finding changed the *design and the operations plan*, not just a screen: a pharmacist review queue now exists.

**Step 6: What is it worth?**

| Item | Without prototypes | With prototypes |
|---|---|---|
| Prototyping cost | ₹0 | About 2 weeks of PM, designer and engineer time ≈ ₹3 lakh |
| Chance of a major rework after launch | High: 3 serious issues found | Low: issues fixed before build |
| Rework if issues found after launch | ≈ 3 engineer-weeks per issue × 3 ≈ 9 engineer-weeks ≈ ₹13.5 lakh (at ₹1.5 lakh per engineer-week) | Small fixes only |
| Set-up completion (of 20,000 customers shown the screen per month) | 45% (estimate from round-1 failure rates) | 65% (estimate from round-2) |
| Extra customers set up per month | n/a | 20% × 20,000 = 4,000 |
| Extra monthly contribution | n/a | 4,000 × ₹1,500 average order × 10% margin ≈ ₹6 lakh per month |

Even if the completion estimates are off by half, the prototypes pay for themselves within the first month. More importantly, they prevented a trust problem (surprise charges) and a safety problem (misread medicines) that no amount of later A/B testing would have fixed cheaply. Note what the prototypes did **not** prove: that customers will keep using reminders for six months. Only the live product and retention data can answer that ([A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md)).

## Going deeper: nuances and trade-offs

### 1. Throwaway vs evolutionary prototypes

A **throwaway** prototype is built to learn and then discarded. An **evolutionary** one is meant to grow into the real product. Both are valid, but mixing them up is dangerous.

| | Throwaway | Evolutionary |
|---|---|---|
| Goal | Learn fast | Learn *and* keep the code |
| Quality bar | "Good enough to fool a tester for 20 minutes" | Security, performance, accessibility, tests |
| Risk | Wasted if you forget the learning | Shortcuts become permanent technical debt |

AI code prototypes blur this line. Because they *run*, stakeholders ask, "Why can't we just ship it?". Usually the answer is that it has no error handling, no security review, no accessibility work, fake data and unknown performance under load. Say upfront which kind you're building, and label throwaway prototypes clearly ("Prototype: not for production").

### 2. Prototypes that persuade vs prototypes that learn

Prototypes are powerful for **alignment**: a clickable demo gets a leadership decision faster than a ten-page document. Cagan calls this one of their main uses, and a visiontype ([A4.1](../04-strategy-and-vision/01-vision-and-mission.md)) is the extreme case.

The trap is that a persuasion prototype shows only the happy path with perfect data. It wins the meeting and hides the hard parts. Keep two mental labels: "**demo**" (to align people on direction) and "**test**" (to find problems). Never use a demo's warm reception as evidence that users can use it.

### 3. Prototyping AI features is different

With normal software, a prototype can show *the* output. With AI, the output varies, and is sometimes wrong. A prototype that shows only perfect AI answers tests a product that will never exist.

- **Use real model outputs**, including bad ones. Run 20–50 real inputs through the model and put a realistic mix (say, 8 good, 2 mediocre) into the prototype.
- **Prototype the failure path**: what the user sees when the AI is unsure or wrong, and how they correct it ([B2.3](../../part-b/02-discovery-and-design/03-designing-for-trust-failure-and-human-in-the-loo.md)).
- **Wizard of Oz** is ideal before the model exists: a human writes the "AI" responses live, so you learn what users ask for and expect. NN/g notes this method is especially useful for testing AI systems before they're built ([NN/g](https://www.nngroup.com/articles/wizard-of-oz/)).
- **Latency matters.** If the real feature takes 8 seconds, a prototype that responds instantly will overstate how much people like it. Add a realistic delay.

### 4. Design for India's real conditions, not the designer's laptop

Prototypes are usually reviewed on a fast laptop with a big screen and good Wi-Fi. Many of your users have something else:

- **Small, low-cost Android phones.** Test at 360-pixel width and on a real budget device, not just a simulator.
- **Language and text length.** Hindi, Tamil or Bengali labels are often longer than the English ones, and some scripts need more line height. Prototype with real translated copy; a layout that fits "Pay" may break with the translated word.
- **Patchy networks.** Include loading and failure states in the prototype, and test what happens when a step times out.
- **Shared and assisted use.** A parent may use the app with a child's help, or a shopkeeper may operate it for a customer. Recruit test participants to match.

### 5. B2B, regulated and complex products

In B2B products, the user and the buyer are often different people. Prototype the **user's daily task** for usability, but also show a **buyer** (manager, finance, IT) the parts they care about, such as permissions, reports and audit logs. For regulated flows (lending, insurance, health), prototype the **mandatory disclosures and consent screens** with real legal copy early. They are frequently what confuses users, and legal teams review them faster when they can see them in context.

For complex enterprise tools with large data tables, use **real-scale data** in at least one round. A table that looks clean with 5 rows is a different product with 5,000.

### 6. Live-data prototypes, betas and feature flags

The top rung of the ladder is real software, used by real people, in a controlled way. Feature flags (switches that turn a feature on for some users) let you release to 1% of users, an internal group or an opt-in beta. This answers questions no simulation can: real usage over time, real performance, real edge cases.

Two cautions. First, be honest: tell beta users it's a beta, and give them an easy way back to the old version, which is also good usability ([A6.4](04-usability-heuristics-and-accessibility.md), "user control and freedom"). Second, a beta of opt-in enthusiasts isn't representative; they're your most motivated users. Treat their feedback as a floor for problems, not a forecast of adoption.

### 7. When to stop prototyping

Prototyping has diminishing returns. Signals that you've done enough:

- The **pass lines are met** for the questions that matter most.
- New rounds surface only **small, cosmetic issues**.
- The **remaining questions can only be answered with live data** (long-term retention, real demand at scale).
- **Building and flagging** the feature is now cheaper than another prototype round.

Signals that you're stalling: polishing visuals for the fourth time, re-testing questions that already passed, or prototyping to avoid a hard decision. As a rule, if two rounds haven't changed what you'll build, stop and build.

### 8. A prototype is not a spec

Engineers need more than a clickable flow. A prototype rarely shows validation rules, error messages, edge states, analytics events, permissions or what happens offline. Pair it with annotations and a short written spec ([A7.1](../07-execution-and-delivery/01-prds-and-specs.md)). Also check that the prototype doesn't promise things engineering hasn't confirmed: a smooth animation or instant search that is hard to build becomes an argument later. Include an engineer in prototype reviews; they'll spot the "that's actually three months of work" moments early.

## Real-world examples (2023 onwards)

!!! example "Figma, July 2024 and May 2025: an AI design tool that copied, then a prompt-to-prototype tool"
    In June 2024 Figma launched an AI feature called Make Design that generated app screens from a text prompt. On 1 July 2024, Andy Allen, founder of NotBoring Software, showed that asking it for a weather app repeatedly produced designs closely resembling Apple's Weather app. Figma disabled the feature on 2 July. CEO Dylan Field said the tool hadn't been trained on Figma customer content, traced the problem to the underlying design systems it drew from and low variety in output, and said it was his fault for not insisting on a better QA process ([TechCrunch](https://techcrunch.com/2024/07/02/figma-disables-its-ai-design-feature-that-appeared-to-be-ripping-off-apples-weather-app/)). In May 2025, Figma launched [Figma Make](https://figma.com/blog/introducing-figma-make/), which turns existing designs and prompts into interactive prototypes.

    **PM lesson:** AI-generated screens inherit whatever patterns sit behind them. A generated prototype can look finished while being generic, misapplied, or too close to someone else's work. NN/g's later study found the same pattern of generic defaults ([NN/g, 2025](https://www.nngroup.com/articles/ai-prototyping/)). Treat AI output as a fast first sketch, review it as critically as any other design, and run your own quality checks before it reaches users or stakeholders.

!!! example "Zerodha Kite, February–March 2026: a public beta as the top rung of the ladder"
    On 6 February 2026, Zerodha put **Terminal Mode** for its Kite trading platform live as a beta, with a public forum thread for feedback ([Zerodha Z-Connect](https://zerodha.com/z-connect/updates/kite-terminal-mode-is-now-live-on-beta)). It let traders rearrange and resize panels such as market watch, charts and order book, save layouts, and use tools like margin calculators without leaving Kite ([Business Today, Feb 2026](https://www.businesstoday.in/markets/stocks/story/zerodha-new-terminal-mode-on-kite-trading-platform-change-user-experience-515238-2026-02-09)). Early public reactions mixed praise with complaints and feature requests. On 18 March 2026, Zerodha announced Terminal Mode more widely, with five presets ("Trade", "Scalper", "Invest", "Simple", "General") and shareable workspaces. In the comments, staff told users how to switch back to the default layout ([Zerodha Z-Connect](https://zerodha.com/z-connect/business-updates/introducing-kite-terminal-mode)).

    **PM lesson:** for a power-user tool where real usage over time matters, a public opt-in beta with a visible feedback channel is the highest-fidelity prototype there is. Note the design choices that lower risk: it was labelled beta, it came with presets so new users didn't face a blank canvas, and there was a way back to the familiar layout. (The public pages don't say which specific changes came from beta feedback, so don't assume that.)

## Common mistakes

!!! warning "Watch out for"
    - **Prototyping without a question.** You'll get opinions, not decisions. Write the question and the pass line first.
    - **Going high-fidelity too early.** Polish makes testers polite and teams attached. Start rough unless your question needs polish.
    - **Lorem ipsum in a comprehension test.** If the words matter (prices, consent, errors), use the real words.
    - **Only the happy path.** Real users meet empty, error and loading states. Prototype the two or three most likely failures.
    - **Asking "Do you like it?"** Give realistic tasks and watch behaviour instead.
    - **Testing only with colleagues.** They know the product and the jargon. Recruit people who match your real users.
    - **Shipping the prototype.** A throwaway prototype (especially an AI-built one) isn't production code. Rebuild properly or harden it on purpose.
    - **Treating a demo's applause as validation.** A stakeholder demo aligns people; it doesn't prove usability or demand.

## Common questions

**Should a PM make wireframes, or leave it to the designer?**
Both happen. PMs often sketch rough wireframes to explain an idea or explore options, especially early or when there's no designer. Once a designer is involved, let them own the design. Your job shifts to the question, the constraints and the evidence. Hand over a problem, not a finished layout ([A6.5](05-working-with-designers-and-design-systems.md)).

**Which tool should I use?**
The one your team already uses, usually Figma for wireframes and clickable flows. Pen and paper are still the fastest for early sketches. AI tools are good for quick code prototypes. The tool matters far less than the question.

**How many screens should a prototype have?**
Only those needed for the task you're testing, plus the likely failure states. A focused five-screen flow beats a fifty-screen "full app" prototype that takes two weeks to build and update.

**Is a prototype the same as an MVP?**
No. A prototype simulates the product to learn about usability and value; it usually isn't real. An MVP (minimum viable product) is a real, if minimal, product that real customers use, often paying ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)).

**How do I prototype something that depends on real data, like recommendations?**
Load real data for each tester before the session (with their consent), or use a Wizard of Oz approach where a teammate picks "recommendations" live. Generic sample data hides whether people find results relevant.

**Do prototypes slow teams down?**
A day of prototyping that prevents a three-week rework speeds you up. Prototypes slow teams down only when they become a ritual: prototyping things that are cheap to change after launch, or re-testing questions that are already answered.

## In the interview

!!! question "In the interview"
    **How it's tested:** prototyping shows up inside product design questions ("design X for Y"), where interviewers expect you to say how you'd validate your solution before building it, and in execution questions about reducing risk. Some companies also ask for a wireframe, or a quick AI-built prototype, as a take-home ([B6.2](../../part-b/06-the-ai-pm-role/02-ai-pm-interviews.md)).

    **Sample question:** *"You've designed a feature that lets families share one grocery cart. How would you test it before engineering starts?"*

    **Outline of a strong answer:**

    1. **Name the riskiest questions:** do people understand who pays and who can add items (role), can two people edit without confusion (look and feel), can the cart sync in real time across phones (implementation)?
    2. **Match a prototype to each:** paper screens with real wording for the "who pays" question, a clickable two-phone flow for co-editing, and a quick engineering spike for real-time sync.
    3. **Set pass lines:** for example, 4 of 5 pairs complete a shared order without help, and nobody is surprised about who's charged.
    4. **Describe the test:** recruit real family pairs, give a realistic task ("Plan this weekend's groceries together"), watch, think aloud, fix, repeat.
    5. **Say what the prototype can't tell you:** whether families keep using it for months. That needs a flagged beta and retention data.

    Interviewers listen for: a question before the prototype, fidelity matched to the question, a pass line, real tasks, and humility about what prototypes can't prove.

## Research happening now

!!! info "Research happening now"
    - **How good are AI prototyping tools in real design work? (NN/g, October 2025).** Huei-Hsin Wang and Megan Brown tested eight tools (including Figma Make, v0, Lovable, Bolt, Replit and Stitch) on a real redesign with three levels of prompt detail. Detailed prompts and attached design files gave much better results. Even then, outputs had weak visual hierarchy, contrast problems and generic styling ([NN/g](https://www.nngroup.com/articles/ai-prototyping/)). *Status: practitioner study using expert heuristic review, not a controlled experiment; tools change monthly.*
    - **AI-assisted building and accessibility (WebAIM, 2026).** WebAIM's 2026 analysis of the top one million home pages found detected accessibility errors rising for the first time in years. The report links this partly to growing page complexity, heavier framework use and AI-assisted "vibe coding" ([WebAIM Million](https://webaim.org/projects/million/)). If your prototypes become production code, they need accessibility checks ([A6.4](04-usability-heuristics-and-accessibility.md)). *Status: large automated scan; it shows a correlation and a suggested cause, not proof that AI tools are responsible.*
    - **Evolving the wireframe for AI products.** NN/g has proposed "promptframes", wireframes that also specify the prompts behind AI-generated content ([NN/g: Promptframes](https://www.nngroup.com/articles/promptframes/)). *Status: proposed practice; no settled standard yet.*

## Try it yourself (25 minutes)

Pick a flow in an app you use that annoys you: for example, adding a family member to a health insurance policy, or splitting a bill in a payments app.

1. Write **one question** you'd want a prototype to answer, and label it role, look and feel, or implementation.
2. Decide the fidelity for each dimension: visuals, interactivity, content, data. Justify each in one line.
3. Sketch a **wireframe** of the key screen on paper, with real labels, one primary action, and **three numbered annotations** (one must be an error or empty state).
4. Write **one realistic task** you'd give a tester, and a **pass line**.

??? success "Check your answer"
    For "splitting a bill", a good answer might be:

    - **Question:** "Do people understand who has already paid and who still owes, at a glance?" (Look and feel.)
    - **Fidelity:** visuals low (layout and status matter, not colours); interactivity low (paper is enough to test reading status); content **high** (real names and amounts, because comprehension depends on them); data medium (a realistic group of 4 with uneven amounts).
    - **Annotations:** (1) "Paid" status updates when a UPI payment is confirmed, not when someone taps "I paid"; (2) empty state when nobody has paid: show "Nobody has paid yet. Send a reminder?"; (3) if a payment fails, keep the person in "owes" and show "Payment failed, retry".
    - **Task:** "You paid ₹3,200 for dinner for four. Find out who still owes you, and remind them."
    - **Pass line:** 4 of 5 people correctly name who owes, and how much, within 30 seconds.

    Self-check: did your question end with a question mark? Did you raise only the dimensions it needed? Does your task avoid naming the button?

## How this connects

- [A2.3 Assumption testing, prototypes and MVPs](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md): which assumptions to test and the full menu of tests; this chapter goes deeper on building and using the prototypes themselves.
- [A6.1 Design thinking and the Double Diamond](01-design-thinking-and-the-double-diamond.md): prototypes are the main tool of the "Develop" phase.
- [A6.2 User story mapping](02-user-story-mapping.md): the map shows which steps of the journey your prototype must cover.
- [A6.4 Usability heuristics and accessibility](04-usability-heuristics-and-accessibility.md): how to review a wireframe or prototype before you put it in front of users.
- [A7.1 PRDs and specs](../07-execution-and-delivery/01-prds-and-specs.md): where prototype links, annotations and test results go for engineering.
- [B2.3 Designing for trust, failure and human-in-the-loop](../../part-b/02-discovery-and-design/03-designing-for-trust-failure-and-human-in-the-loo.md): what to prototype for AI features that will sometimes be wrong.

## Go deeper

- **Paper:** [Houde and Hill, "What do Prototypes Prototype?" (1997)](https://creativetech.mat.ucsb.edu/readings/Prototypes_prototype.pdf). Short and still the clearest way to think about what a prototype is for.
- **Book:** [*Sketching User Experiences*](https://shop.elsevier.com/books/sketching-user-experiences-getting-the-design-right-and-the-right-design/buxton/978-0-12-374037-3) by Bill Buxton. Why you should sketch many options before prototyping one.
- **Book:** [*Inspired*](https://svpg.com/books/product-is-hard-svpg-box-set) by Marty Cagan. The chapters on prototype types and testing value are essential for PMs.
- **Article:** [NN/g: UX Prototypes, Low Fidelity vs High Fidelity](https://www.nngroup.com/articles/ux-prototype-hi-lo-fidelity/). The dimensions of fidelity and the pros and cons of each.
- **Article:** [NN/g: Paper Prototyping](https://www.nngroup.com/articles/paper-prototyping/), plus the [cutout kit](https://www.nngroup.com/articles/paper-prototyping-cutout-kit/). How to run your first paper test.
- **Article:** [NN/g: The Wizard of Oz Method in UX](https://www.nngroup.com/articles/wizard-of-oz/). Faking the "smart" part to test it before building it.
- **Guide:** [Colin Matthews on Lenny's Newsletter: A guide to AI prototyping for product managers](https://www.lennysnewsletter.com/p/a-guide-to-ai-prototyping-for-product). Which AI tool suits which kind of prototype (partly paywalled).
- **Study:** [NN/g: AI Prototyping in Real Design Contexts](https://www.nngroup.com/articles/ai-prototyping/). An honest look at what AI prototyping tools can and can't do yet.

## Key takeaways

- **Wireframes are for looking; prototypes are for trying.** Both exist to answer a question cheaply before code.
- **Start with the question.** Name its type (role, look and feel, or implementation), then build only what answers it.
- **Fidelity has four dimensions:** visuals, interactivity, content and data. Raise only the ones your question needs; keep the rest rough on purpose.
- **Good wireframes use real content, show every state and carry numbered annotations.**
- **Test with realistic tasks and about five people per round**, with a pass line set beforehand. Several small rounds beat one big one.
- **AI made prototypes cheap to produce, not cheap to get right.** Judge AI output critically, and never ship a throwaway prototype by accident.
- **Know the limits:** prototypes test usability and comprehension well, but long-term use and real demand need live data.

## Updates

*No updates yet.*
