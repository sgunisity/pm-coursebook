---
id: A6.5
title: "Working with designers and design systems"
last_reviewed: 2026-12-04
---

# A6.5 Working with designers and design systems

## In one line

Bring designers problems, not pixels, give feedback against goals rather than taste, and treat the design system as a shared product that lets every team build good, consistent screens faster.

## Why this matters

Most of what users actually touch is shaped by a designer. How well you work with that designer decides whether your product feels clear and trustworthy or confusing and stitched together.

As a company grows, the same button, form and error message get redesigned by ten teams in ten slightly different ways. A design system fixes that, but only if PMs understand it, use it, and fund it like a real product. This chapter covers both halves: the day-to-day partnership with a designer, and the shared system that sits behind every screen.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Product designer** | The person who shapes how a product works and feels: flows, screens, interactions and often visuals and research. |
| **Design critique** | A structured session where people give feedback on a design against its goals, before decisions are final. |
| **Design QA** | Checking the built product against the agreed design before launch (spacing, states, behaviour). |
| **Handoff** | The moment designs move from design to engineering. Good teams make it a conversation, not a throw over the wall. |
| **Design system** | A shared set of design decisions, reusable components, guidelines and code that teams use to build consistent products. |
| **Design token** | A named design decision stored as data, such as `color.text.subtle` or `spacing.4`, that tools turn into code for every platform. |
| **Component** | A reusable building block of the interface, like a button, text field or card, with defined states and rules. |
| **Design debt** | The pile-up of inconsistent or outdated design (five button styles, three date pickers) that slows teams and confuses users. |

## The idea, simply

!!! tip "Analogy: the architect and the building code"
    Imagine you're building a house. You don't hand the architect a sketch of your living room and say "draw this neatly". You tell them how your family lives: grandparents who can't climb stairs, kids who need a study corner, guests every festival. A good architect turns that into a plan you'd never have drawn yourself.

    But the architect also doesn't invent new door sizes, new wiring or new pipe fittings for every house. They use standard parts and follow the building code. That makes the house cheaper, safer and quicker to build, and it means any electrician can fix it later.

    The product designer is your architect. The design system is the standard parts plus the building code.

Let's build the idea up step by step.

### 1. What a product designer actually does

"Designer" covers several kinds of work. In a small team one person may do all of them. In a large company they may be separate jobs.

| Kind of design work | What it covers | Question it answers |
|---|---|---|
| **Interaction (UX) design** | Flows, steps, what happens when you tap | "How does the user get the job done?" |
| **Visual (UI) design** | Layout, type, colour, icons | "Is it clear, readable and on-brand?" |
| **Content design (UX writing)** | Labels, error messages, empty states | "Do the words help the user act?" |
| **UX research** | Interviews, usability tests | "What do users need, and does this work for them?" |
| **Prototyping** | Clickable or coded models | "What will it feel like before we build it?" |

Marty Cagan's *[Inspired](https://svpg.com/books/product-is-hard-svpg-box-set)* puts the designer at the centre of the **product trio**: the PM, the designer and a tech lead who discover the product together ([A0.2](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md)). In Cagan's model of the four big risks, the designer is mainly responsible for **usability** (can users figure it out?), the PM for **value and viability** (will they want it, and does it work for the business?), and engineering for **feasibility** ([A0.1](../00-the-pm-role/01-what-a-pm-actually-does.md)). All three share the outcome.

**Why it matters:** if you treat a designer as the person who "makes it pretty" after you've decided everything, you waste the skill you most need. Many of the best solutions come from designers who saw the user struggle first-hand.

### 2. Bring problems, not solutions

The most common PM mistake with designers is arriving with a finished answer. "Add a blue banner at the top that says 'Pay now'" is a solution. It leaves the designer only the colour of the banner to decide.

| Solution handed over | Problem shared instead |
|---|---|
| "Add a 'Pay now' banner on the home screen." | "30% of users with a due bill don't pay until after the due date. We think they forget. How might we help them pay on time?" |
| "Make the sign-up form shorter." | "Half of new users drop off at the KYC step. Interviews say they don't have their PAN handy." |
| "Copy Zepto's category grid." | "Users can't find atta and dal quickly. Search is used by only 20% of them." |
| "Put the AI chat in the corner." | "Support tickets about refunds take 2 days. Most need the same three answers." |

A good problem brief has five things:

1. **Who** the user is and what situation they're in
2. **What** goes wrong for them today, with evidence (data, quotes, recordings)
3. **Why it matters** to the business, with a number
4. **Constraints** (deadline, tech limits, legal rules, brand)
5. **How we'll know it worked** (the metric and a guardrail)

This links straight to the problem statement in [A2.2](../02-problem-discovery/02-framing-the-problem-problem-statements.md). The brief is the problem statement, plus the constraints.

### 3. Involve designers early and keep them close

Design is not a phase between "PM writes spec" and "engineers build". The strongest teams involve the designer from the first conversation about a problem:

- **In discovery:** the designer joins user interviews and usability tests. Seeing a user struggle teaches more than any summary.
- **In framing:** the designer helps choose which problem to solve, not only how.
- **In delivery:** the designer stays available to engineers, answers questions and checks the build.

A simple test: **could your designer explain, without you in the room, why this feature matters and to whom?** If not, they joined too late.

This is the "diverge then converge" rhythm of the Double Diamond ([A6.1](01-design-thinking-and-the-double-diamond.md)). Designers are most valuable in the divergent parts, when many options are still open.

### 4. How to give design feedback that helps

Bad design feedback sounds like "I don't like the green" or "Can you make it pop?" It's about taste, so the designer can't act on it, and it turns reviews into arguments about opinions.

Good feedback ties back to the goal and the user. Use this order:

1. **Restate the goal.** "The goal is that a first-time user pays their bill in under a minute."
2. **Describe what you see happening.** "I'm not sure where to tap after picking the biller. My eye goes to the offers carousel first."
3. **Explain why it matters.** "If users get distracted here, we lose them before payment."
4. **Ask, don't prescribe.** "What would happen if the offers moved below the pay button?" rather than "Move the offers down."

| Unhelpful feedback | Helpful version |
|---|---|
| "I don't like this colour." | "The 'Cancel' and 'Confirm' buttons look equally strong. Will users know which one completes the payment?" |
| "Make it pop." | "The main action is below the fold on a small phone. Can we test it on a 5.5-inch screen?" |
| "Copy what CRED does." | "CRED makes bill status very visible. Is there a reason ours is hidden in a menu?" |
| "Users won't get this." | "In last week's test, 3 of 5 users missed this icon. Can we try a text label?" |

Separate **critique** (early, open, to improve the design) from **approval** (late, a decision). Mixing the two makes designers defensive and slows everything. And when you and the designer disagree, settle it with evidence: a quick usability test with five users ([A6.4](04-usability-heuristics-and-accessibility.md)) beats a long debate.

### 5. Handoff and design QA: closing the gap between design and build

A design that looks great in Figma can come out looking quite different in the app. Common gaps:

- **Missing states.** Nobody designed the loading, empty, error or "no internet" screen, so engineers invented one ([A6.3](03-wireframes-and-prototypes.md)).
- **Real content.** The design used "Rahul Shah"; real users have names like "Venkata Lakshmi Narasimha Rao" that break the layout.
- **Small screens and big fonts.** Designs made on a large laptop screen don't fit a budget Android phone with the font size turned up.
- **Spacing and colour drift.** Engineers guess values, so each screen ends up slightly different.

How good teams close the gap:

1. **Walk through the design together** before engineering starts. Engineers ask questions; the designer explains the behaviour and the edge cases.
2. **Use the design tool's developer view.** Tools like Figma's Dev Mode let engineers inspect exact spacing, tokens and components rather than guess.
3. **Run design QA before launch.** The designer checks the build on real devices and logs issues by severity, just like bugs.
4. **Link everything from the PRD** ([A7.1](../07-execution-and-delivery/01-prds-and-specs.md)) so there's one place to find the current design.

A design system makes most of these gaps smaller, because engineers reuse a component that already has every state built in. That's the second half of this chapter.

### 6. What a design system is (and isn't)

People use "design system", "style guide" and "component library" as if they mean the same thing. They don't. The Nielsen Norman Group's [Design Systems 101](https://www.nngroup.com/articles/design-systems-101/) separates them clearly. In simple terms:

| Thing | What it contains | Analogy |
|---|---|---|
| **Style guide** | Brand colours, fonts, tone of voice, logo rules | The paint colours and fonts allowed in the house |
| **Component library** | Reusable UI pieces (buttons, inputs, cards) in design files and code | A box of standard doors, windows and switches |
| **Pattern library** | Recipes for common tasks (a sign-up flow, a filter panel, an error page) | Standard room layouts: a kitchen, a bathroom |
| **Design system** | All of the above, plus the principles, documentation, code and the team that keeps it alive | The building code, the parts catalogue and the people who maintain both |

A design system is not just a Figma file. If the components exist only in design and not in code, engineers will rebuild them by hand and the two will drift apart. The value comes when the same component is used in design *and* shipped from a shared code library.

### 7. How a design system is built: tokens, components, patterns

Most design systems are built in layers, from tiny decisions up to whole screens.

```mermaid
flowchart TD
    T["Design tokens<br/>colour, spacing, type, radius"] --> C["Components<br/>button, input, card"]
    C --> P["Patterns<br/>login, checkout, filters"]
    P --> S["Product screens<br/>built by each team"]
    G["Guidelines and docs<br/>when to use what"] -.-> C
    G -.-> P
```
<p class="caption">Each layer is built from the one above it. Change a token once and every component and screen that uses it updates.</p>

**Design tokens** are the smallest layer. A token is a design decision stored as a name and a value, such as `color.action.primary = #4F46E5` or `spacing.4 = 16px`. Designers and engineers use the name, not the raw value. When the brand colour changes, you change one token and every button in every app updates.

In October 2025, the W3C Design Tokens Community Group published the [first stable version of its Design Tokens specification](https://w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/). It's a shared file format, so one token file can generate code for iOS, Android, web and Flutter. It supports themes such as light and dark mode without duplicating files. The announcement lists tools including Figma, Penpot, Sketch, Framer, zeroheight and Supernova as supporting or implementing it.

**Components** are built from tokens. A good component comes with all its **states** (default, pressed, disabled, loading, error), its **variants** (primary, secondary, small, large) and its **accessibility** built in.

**Atomic design** is a popular way to think about these layers. Brad Frost introduced it in 2013 and wrote it up in his free online book [*Atomic Design*](https://atomicdesign.bradfrost.com/chapter-2/). It borrows from chemistry:

| Level | Meaning | Example |
|---|---|---|
| **Atoms** | The smallest pieces | A label, an input box, a button |
| **Molecules** | Atoms combined to do one job | A search field: label + input + button |
| **Organisms** | Larger sections | A header with logo, search and menu |
| **Templates** | A page layout with placeholders | A product listing page skeleton |
| **Pages** | Templates filled with real content | The actual "Atta and flour" listing page |

You don't need to use these words at work. The useful idea is that screens are assembled from smaller, reusable parts, and you should design and test those parts once, well.

### 8. Why design systems work

A design system pays off in four ways:

1. **Speed.** Teams assemble screens from tested parts instead of designing and coding every button from scratch.
2. **Consistency.** Users learn a pattern once and recognise it everywhere. This is Nielsen's heuristic of consistency and standards ([A6.4](04-usability-heuristics-and-accessibility.md)).
3. **Quality and accessibility at scale.** Fix the contrast of one button component and you've fixed it in 400 screens.
4. **Focus.** Designers spend less time on the same date picker and more time on hard user problems.

Razorpay's design system, **Blade**, is a useful Indian example. According to a [Figma customer story](https://www.figma.com/blog/how-razorpay-sharpened-developer-workflows/), Blade serves desktop and mobile web, iOS and Android with the same component API on every platform. Razorpay has about 70 designers and 100 front-end developers, with 3 designers and 5 engineers dedicated to the system. The team set targets for Blade to cover 70% of design in new features and 50% in existing surfaces, and 80% of surveyed designers and developers said they felt more productive with it. Blade's code is [open source on GitHub](https://www.github.com/razorpay/blade).

### 9. Using the system as a PM: follow, extend or break

Every new feature raises the same question: can we build this with what the system already has? There are three answers.

| Situation | What to do | Example |
|---|---|---|
| **The system covers it** | Use the existing components as they are. Don't ask for a "slightly different" version. | A new settings page built from standard list rows and toggles |
| **The system nearly covers it** | Extend: ask the system team for a new variant, or contribute one back. | A button that needs a loading spinner and a countdown for OTP resend |
| **The system genuinely can't** | Build a one-off ("snowflake") on purpose, document why, and review it later. | A live cricket score widget with a unique animation |

The rule of thumb: **deviate only when the user problem needs it, not because someone prefers a different look.** Every one-off component is something your team now has to maintain, make accessible and keep in sync forever.

As a PM, you also make the trade-off visible. "We can ship in 2 weeks with standard components, or 4 weeks with a custom design. The custom version may lift conversion, but we'd want a test to prove it." That's a product decision, so it's your job to frame it.

## Framework: The design partnership loop and system decision check

There's no single inventor for how PMs and designers should work together. The ideas below come from the product trio model in Cagan's *[Inspired](https://svpg.com/books/product-is-hard-svpg-box-set)*, Brad Frost's [*Atomic Design*](https://atomicdesign.bradfrost.com/chapter-2/) for building systems, and Nathan Curtis's EightShapes essay on [team models for scaling a design system](https://eightshapes.com/articles/team-models-for-scaling-a-design-system) for running them.

**Step 1: Share the problem brief.** Who, what goes wrong, why it matters, constraints and the success metric. Bring evidence, not a sketch.

**Step 2: Explore together.** The designer leads divergent exploration (several directions, not one). The PM and tech lead react early, while change is cheap.

**Step 3: Critique against the goal.** Use goal → observation → why it matters → question. Keep critique separate from approval.

**Step 4: Run the system check.** For each new screen, ask: follow, extend or break? Note any new component or variant and whether it should go back into the system.

**Step 5: Test with users.** A quick usability test settles most disagreements.

**Step 6: Hand off as a conversation.** Walk engineers through the flow, every state and edge case. Link the design from the PRD.

**Step 7: Design QA and learn.** Check the build on real devices before launch. After launch, look at the metric together and decide what to change.

**When to use:** for any feature that changes what users see or do.

**When not to:** a tiny copy fix or bug doesn't need the full loop. And very early start-ups (one designer, one product, still searching for fit) shouldn't build a formal design system yet. Use an existing open-source kit and a short style guide, and revisit when you have several teams.

## Diagram

![A layered diagram of a design system: tokens at the base, then components, patterns and product screens, with governance and adoption alongside](../../assets/A6.5/design-system-layers.svg)
<p class="caption">Notice that the system is more than the parts: documentation, a contribution path and adoption tracking are what keep teams using it.</p>

## Worked example

You're a senior PM at a mid-sized Indian lending and payments app. There are **8 product squads**, about 24 designers and 60 front-end engineers. Leadership asks: "Should we fund a proper design system team, and what would it be worth?"

**Step 1: Audit what exists today.** The design lead and you sample 120 screens across the app.

| Element | Different versions found |
|---|---|
| Primary buttons | 14 |
| Text inputs | 9 |
| Date pickers | 4 |
| Error message styles | 11 |
| Greys used for text | 17 |

Users see a different "Pay" button on almost every screen. A heuristic review ([A6.4](04-usability-heuristics-and-accessibility.md)) also finds 23 places where text contrast fails accessibility guidelines.

**Step 2: Estimate the time spent rebuilding the same things.** You ask squads to log one month of work. These numbers are illustrative but realistic for a team this size.

| | Per month |
|---|---|
| New or changed screens shipped (all squads) | 80 |
| Average design + front-end effort per screen today | 5 person-days |
| Share of that effort spent on common parts (buttons, forms, lists, states) | about 40% |
| **Effort on common parts** | **80 × 5 × 0.4 = 160 person-days** |

**Step 3: Estimate the saving.** If a mature system cuts the common-parts effort in half, you save about **80 person-days a month**. That's roughly 4 people's full-time work, freed for real product problems.

**Step 4: Estimate the cost.** A small central team of 2 designers and 3 engineers, plus 1 PM at half time. That's about 5.5 people.

**Step 5: What is it worth?** On time alone, the team costs about 5.5 people and saves about 4. That isn't enough by itself. So you add the other benefits:

- **Accessibility fixes at the source.** Fixing the 23 contrast issues in tokens and components fixes them on every screen at once, and keeps new screens compliant ([A6.4](04-usability-heuristics-and-accessibility.md) covers the legal pressure in India and the EU).
- **Fewer UI bugs.** Squads report about 30 visual or state bugs a month (missing error states, broken layouts on small phones). Shared, tested components remove many of them.
- **Faster new products.** The company plans a new credit-card product next year. With a system, that team starts with 70% of its screens already solved.
- **Growth.** If squads grow from 8 to 12, savings grow with them, while the system team stays the same size.

Now the case is stronger: the system pays for itself as the company grows, and improves quality and accessibility on the way. You also make the honest point: **savings only arrive if squads actually adopt it.**

**Step 6: Set adoption targets and counter metrics.**

| Metric | Target in 12 months |
|---|---|
| Share of new screens built from system components (coverage) | 70% |
| Share of existing high-traffic screens migrated | 50% |
| Number of primary button styles in production | 14 → 2 |
| Contrast failures on top 50 screens | 23 → 0 |
| **Counter metric:** squad satisfaction with the system (survey) | stays above 7/10 |
| **Counter metric:** conversion on migrated screens | no drop beyond normal range |

The counter metrics matter. A system that slows squads down, or a migration that breaks a key funnel, would win the coverage number and lose the business.

**Step 7: Start small.** Begin with tokens (colours, type, spacing) and the 10 most-used components. Migrate the highest-traffic flow first (payments), measure, then expand.

## Going deeper: nuances and trade-offs

### 1. Who owns the design system: team models

Nathan Curtis described three common [team models for scaling a design system](https://eightshapes.com/articles/team-models-for-scaling-a-design-system):

| Model | How it works | Works well when | Risk |
|---|---|---|---|
| **Solitary** | One product team builds a library for itself and shares it | Very early; one main product | Other teams' needs are ignored |
| **Centralised** | A dedicated team builds and maintains the system for everyone | Many teams; you want consistency and capacity | The team becomes a bottleneck or loses touch with real product problems |
| **Federated** | Designers from product teams make system decisions together | Strong, senior designers across teams | Nobody has time to do the system work |

Curtis's own conclusion is that complex organisations usually need a mix: federated decision-making *with* a central group whose job includes documenting and maintaining the system. He later wrote about [the fallacy of federated design systems](https://nathanacurtis.substack.com/p/the-fallacy-of-federated-design-systems-23b9a9a05542), warning that "everyone contributes" rarely works without dedicated people. Razorpay's setup (a small dedicated team serving about 70 designers) is close to this hybrid.

### 2. A design system is a product, so it needs a PM mindset

The best design system teams treat other squads as their **customers**. That means:

- **Discovery:** talk to designers and engineers about what slows them down.
- **A roadmap:** which components and patterns come next, and why.
- **Adoption metrics:** coverage of components in new screens, number of one-off components, time to build a standard screen, user satisfaction surveys. Razorpay, for example, built a plugin that shows designers how far a file deviates from Blade, and tracks satisfaction with an annual survey.
- **Support:** office hours, a Slack channel, release notes and migration guides.

Some companies hire a dedicated PM for the design system. Even if yours doesn't, as a product PM you're one of its customers, so give feedback like one.

### 3. Consistency vs innovation

A strict system can make every screen look the same, even when a moment deserves something special. A loose one leads back to 14 button styles.

Experienced teams handle this in three ways:

- **Consistent where users learn patterns:** forms, navigation, buttons, errors, payments. Surprises here cost money.
- **Expressive where emotion matters:** a celebration after a first payment, a festival campaign, an onboarding moment.
- **Experiments feed the system:** if a one-off design wins an A/B test, it becomes a candidate for the system rather than staying a snowflake.

### 4. Changing a design system is risky: the Liquid Glass lesson

Because a system changes many screens at once, a bad change also spreads everywhere at once. Apple's 2025 redesign is a vivid example (see the real-world cases below). Good practice:

- Test system changes with real users, including people who use accessibility settings, before rolling out widely.
- Release behind settings or in phases where you can.
- Version the system, so teams can upgrade on a schedule rather than being broken overnight.
- Keep a clear way for users to get readable, high-contrast versions.

### 5. Multiple brands, themes and super-apps

Indian super-apps often host very different experiences in one app: payments, shopping, travel, insurance. Each may want its own look. Tokens make this manageable. You keep one set of components and swap **theme tokens** (brand colours, corner radius, illustration style) per product. The W3C token format explicitly supports themes such as brand variants and light/dark modes without duplicating files.

The PM trade-off: more themes mean more combinations to test. Limit themes to cases where a different brand genuinely helps users.

### 6. Designing for India: languages, devices and networks

A design system built for a big iPhone screen in English can fail many Indian users. Build these into tokens and components from the start:

- **Text length and scripts.** A Tamil or Malayalam label can be much longer than the English one, and Indic scripts need more line height. Test every component with real translations.
- **Large fonts.** Many users raise the system font size. Components must wrap or grow, not cut text off.
- **Low-end Android phones.** Heavy animations and blur effects can lag. Keep motion tokens simple and allow "reduced motion".
- **Slow networks.** Every component that loads data needs a clear loading and offline state.

### 7. AI tools make the design system more important, not less

AI coding and design tools can now generate whole screens. Without your design system as context, they produce generic UI that doesn't match your product. With it, they can assemble screens from your real components.

- In 2025, Figma released a beta [MCP server](https://www.figma.com/blog/design-systems-ai-mcp/) that gives AI coding agents access to a file's components, styles and variables, and uses Code Connect to map design components to real code. (MCP is explained in [B1.3](../../part-b/01-building-blocks/03-agents-tool-use-and-mcp.md).)
- Razorpay built a [Blade MCP server](https://unpkg.com/@razorpay/blade-mcp@1.26.0/README.md) so AI agents in tools like Cursor and VS Code can fetch Blade component docs and generate code that uses Blade.

The PM lesson: good documentation now has two readers, people and AI agents. A system with clear names, examples and rules ("use the destructive button only for irreversible actions") produces much better AI-generated screens. But AI-generated UI still needs design review. Speed of generation doesn't replace judgement.

### 8. Where the PM–designer relationship goes wrong

Even with a great system, the partnership can break down. Common patterns and fixes:

| Pattern | What it looks like | Fix |
|---|---|---|
| **PM as art director** | PM sends pixel-level instructions | Share the problem and constraints; ask for options |
| **Designer as order-taker** | Designer only joins after the spec is written | Bring the designer into discovery and interviews |
| **Endless polish** | Design keeps changing; nothing ships | Agree an "appetite" (time budget) and a definition of done |
| **Design ignored in build** | Shipped screens differ from designs | Walkthroughs, Dev Mode, and design QA as a launch gate |
| **Silent disagreement** | Designer disagrees but stops arguing | Ask directly; settle with a user test, not seniority |

Healthy teams decide openly who has the final say on what. A simple default: the designer decides on usability and visual details, the PM decides on scope and priority, the tech lead on how to build it, and all three argue openly before deciding.

## Real-world examples (2023 onwards)

!!! example "Apple, September–November 2025: a system-wide redesign meets readability complaints"
    Apple introduced **Liquid Glass**, a translucent new design language across its operating systems, and shipped it to iPhones with iOS 26 in September 2025. Within days, [MacRumors reported](https://www.macrumors.com/2025/09/17/ios-26-liquid-glass-critiques/) users complaining about readability, poor contrast in notifications, distracting effects and slower animations on older phones. There was no way to switch the look off; turning on the existing Reduce Transparency and Increase Contrast settings helped most.

    In iOS 26.1 (early November 2025), Apple added a new setting under Display & Brightness to choose between **Clear** and a more opaque, higher-contrast **Tinted** style ([MacRumors](https://www.macrumors.com/how-to/ios-26-1-reduce-liquid-glass-effects/)).

    **PM lesson:** a design system change reaches every screen at once, so its mistakes do too. Test system changes for readability and accessibility with a wide range of users, and give people control when a visual style can't suit everyone. Note what Apple did right as well: it responded within weeks with a setting, rather than defending the original choice.

!!! example "Razorpay, 2025: a design system that AI agents can use"
    Razorpay's **Blade** design system serves web, iOS and Android, with a small dedicated team, adoption targets and a plugin that shows designers how far their files deviate from the system ([Figma customer story](https://www.figma.com/blog/how-razorpay-sharpened-developer-workflows/)). In a talk at React Summit US 2025 ([GitNation, Nov 2025](https://gitnation.com/contents/design-to-code-using-a-custom-design-system-with-ai)), a Razorpay engineer described how generic AI tools produced off-brand UI, and how the team built a **Blade MCP server** that gives AI coding agents Blade's component docs and a Figma-to-code tool. The talk reports more than 65 reusable components and names measuring generation accuracy with evals as an open challenge.

    **PM lesson:** a well-documented design system is now the context that lets AI produce on-brand, accessible screens. Investing in clear docs and component rules pays off twice: for people and for agents. And notice the honesty about limits: accuracy still has to be measured, not assumed ([B3.1](../../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md)).

## Common mistakes

!!! warning "Watch out for"
    - **Handing designers a solution** instead of a problem, then wondering why the design feels flat.
    - **Bringing the designer in after the spec is done,** so they miss the user context that would have changed the idea.
    - **Feedback based on taste** ("make it pop") instead of the goal and user behaviour.
    - **Mixing critique and approval** in the same meeting, which makes designers defensive.
    - **Skipping design QA,** so the shipped product drifts from the design, especially on small phones and large fonts.
    - **Treating the design system as a Figma file only,** with no shared code. Design and build drift apart.
    - **Asking for "slightly different" components** for every feature, which quietly rebuilds design debt.
    - **Building a big design system too early,** before the product has found fit or more than one team uses it.

## Common questions

**Who owns the design: the PM or the designer?**
The designer owns the design work and usability decisions. The PM owns the problem, priority and scope. Both own the outcome. If you're overruling your designer on visual details often, something is wrong with the brief or the trust.

**I can't draw. How do I contribute to design?**
You contribute the problem, the evidence, the constraints and the success metric. Sketching helps a little, but your real job is making sure the team solves the right problem and can measure it.

**Do small start-ups need a design system?**
Not a formal one. Start with a short style guide (colours, type, spacing) and an existing open-source component kit. Build your own system when several teams are shipping and you see inconsistency and rework.

**What's the difference between design tokens and a style guide?**
A style guide describes decisions for people to read ("our primary colour is indigo"). Tokens store the same decisions as data that tools turn into code, so a change in one place updates every platform.

**How do I measure if a design system is working?**
Track adoption (share of new screens using system components), consistency (number of one-off components), speed (time to build a standard screen), quality (UI bugs, accessibility failures) and satisfaction of the teams using it. Add a guardrail: key funnels shouldn't get worse after migration.

## In the interview

!!! question "In the interview"
    **How it's tested:** behavioural questions ("Tell me about a time you disagreed with a designer"), product sense questions where you're expected to involve design, and sometimes "How would you improve our design system?" for platform or design-system PM roles.

    **Sample question:** *"Tell me about a time you disagreed with a designer. What happened?"*

    **Outline of a strong answer (STAR):**

    1. **Situation:** the feature, the goal and the metric. "We were redesigning UPI onboarding; activation was 42%."
    2. **Task:** your role and the disagreement. "The designer wanted a 3-screen tutorial; I worried it would add drop-off."
    3. **Action:** show that you focused on the user, not on winning. You restated the shared goal, asked about the designer's reasoning (users were confused by permissions), and agreed to test both versions with five users each, then an A/B test.
    4. **Result:** with numbers. "The test showed users needed permission context but not a tutorial. We shipped a one-screen explainer; activation rose to 47%."
    5. **Reflection:** what you'd do differently. "I'd involve the designer in the onboarding interviews from day one."

    Interviewers listen for respect for design expertise, evidence over opinion, and a clear shared goal. Avoid stories where you "won" by seniority.

## Research happening now

!!! info "Research happening now"
    - **AI and design systems survey (zeroheight, 2026).** zeroheight's [State of AI in Design Systems](https://zeroheight.com/resources/state-of-ai-in-design-systems/) surveyed 123 respondents, mostly design leaders at mid-to-large tech companies. 82% of teams use AI in some form and 48% already run an MCP server, but only 17% rate their documentation as "very AI-ready", and 59% report UI being built outside the design system. Teams were most satisfied with AI for writing documentation and least satisfied with AI design generation. *Status: vendor survey with a small, self-selected sample; methodology not published on the page.*
    - **Design tokens become a standard (W3C community group, October 2025).** The [Design Tokens specification 2025.10](https://w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/) is the first stable version of a shared format for design decisions, with theming and modern colour spaces. *Status: a W3C Community Group report, not a formal W3C standard; tool support still being implemented.*

## Try it yourself (25 minutes)

Pick one app you use often (a food app, a bank app, a UPI app). Take screenshots of five different screens.

1. Count how many different **primary button** styles you see.
2. Note any **inconsistencies** in text colour, spacing, icons or error messages.
3. Find one screen where the system was **clearly broken on purpose** (a special moment). Was it worth it?
4. Write a three-line **problem brief** for a designer about one inconsistency that would actually hurt users (not just look untidy).

??? success "Check your answer"
    A strong answer:

    - **Separates cosmetic from harmful** inconsistency. Two shades of grey may not matter. Two different "Pay" buttons in one checkout flow might make users hesitate.
    - **Writes a problem, not a fix.** For example: "On the bill-payment flow, the confirm button looks different on the review screen than on every other screen. In 3 of our last 5 usability tests, users paused there. We want users to complete payment without hesitation."
    - **Names a metric:** drop-off at that step, or time to complete payment.
    - **Judges the special moment fairly:** a celebration screen after a first payment is a good place to break the system. A one-off button style inside a form isn't.

    If your brief told the designer what colour to use, rewrite it as a problem.

## How this connects

- [A0.2 Product teams: the trio](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md): the designer is one third of the product trio.
- [A6.3 Wireframes and prototypes](03-wireframes-and-prototypes.md): the artefacts you'll review with designers, including every screen state.
- [A6.4 Usability heuristics and accessibility](04-usability-heuristics-and-accessibility.md): a shared language for design feedback, and the accessibility a design system should bake in.
- [A7.1 PRDs and specs](../07-execution-and-delivery/01-prds-and-specs.md): where the problem brief, design links and design decisions are recorded.
- [B2.2 AI UX patterns](../../part-b/02-discovery-and-design/02-ai-ux-patterns-chat-copilot-agent-ambient.md): new patterns (chat, copilot, agent) that design systems now need to cover.

## Go deeper

- **Book:** [*Atomic Design*](https://atomicdesign.bradfrost.com/chapter-2/) by Brad Frost. Free online; the classic explanation of building interfaces from atoms to pages.
- **Article:** [NN/g: Design Systems 101](https://www.nngroup.com/articles/design-systems-101/). A clear explanation of style guides, component libraries and pattern libraries.
- **Article:** [Nathan Curtis: Team models for scaling a design system](https://eightshapes.com/articles/team-models-for-scaling-a-design-system). The solitary, centralised and federated models.
- **Article:** [Nathan Curtis: The fallacy of federated design systems](https://nathanacurtis.substack.com/p/the-fallacy-of-federated-design-systems-23b9a9a05542). Why "everyone contributes" needs dedicated people.
- **Standard:** [Design Tokens specification 2025.10](https://www.designtokens.org/tr/2025.10/). The shared format for tokens; skim the overview to understand what your design-system team is adopting.
- **Case study:** [Figma: How Razorpay sharpened developer workflows](https://www.figma.com/blog/how-razorpay-sharpened-developer-workflows/). An Indian design system with real team sizes and adoption targets.
- **Article:** [Figma: Design systems and AI, why MCP servers are the unlock](https://www.figma.com/blog/design-systems-ai-mcp/). How design-system context feeds AI code generation (written by a tool vendor).
- **Book:** [*Inspired*](https://svpg.com/books/product-is-hard-svpg-box-set) by Marty Cagan. The product trio and the role of product design in discovery.

## Key takeaways

- Treat your designer as a **partner in discovery**, not a finisher of your solution. Bring problems, evidence and constraints.
- Give feedback in the order **goal → observation → why it matters → question.** Settle disagreements with users, not seniority.
- Close the design–build gap with **walkthroughs, every screen state, and design QA** before launch.
- A **design system** is tokens, components, patterns, guidelines, shared code and the people who maintain it, not just a Figma file.
- **Design tokens** store design decisions as data, so one change updates every platform and theme.
- For each feature, decide to **follow, extend or break** the system, and break it only when the user problem needs it.
- Run the design system **like a product**: customers, roadmap, adoption metrics and guardrails. Now that AI tools build screens, its documentation serves people and agents alike.

## Updates

*No updates yet.*
