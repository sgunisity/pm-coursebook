---
id: A12.2
title: "Product sense and design interviews (CIRCLES)"
last_reviewed: 2026-12-13
---

# A12.2 Product sense and design interviews (CIRCLES)

## In one line

A product sense interview checks whether you can take a vague prompt like "design X for Y", pick the right users and the right problem, come up with good ideas, choose one with clear reasons and say how you'd measure it, and CIRCLES is a checklist that keeps you from skipping any of those steps.

## Why this matters

The product sense (or product design) round is in almost every PM interview loop, from big tech to Indian startups, and it's the round where candidates most often fail. It's also a compressed version of the real job: understanding users, choosing problems, making trade-offs and explaining your thinking. Getting good at it makes you a better PM, not just a better interviewee.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Product sense** | The skill of reliably creating products that have the impact you intended on users. Built from empathy (seeing real needs) and creativity (finding good solutions). |
| **Product design question** | An interview prompt like "Design a product for…" or "How would you improve…?", testing your product sense out loud. |
| **CIRCLES** | Lewis C. Lin's seven-step checklist for design questions: Comprehend, Identify, Report, Cut, List, Evaluate, Summarise. |
| **Segment** | A group of users who share a situation and a need, e.g. "hostel students without a kitchen". |
| **Pain point** | A specific problem a user faces, e.g. "delivery fees add 40% to a ₹100 meal". |
| **Prioritisation criteria** | The stated rules you use to pick one segment, pain point or idea over the others. |
| **Trade-off** | What you give up by choosing one option, e.g. speed vs quality, reach vs depth. |
| **Success metric** | The number that tells you if the product is working, with guardrails to catch harm. |

## The idea, simply

!!! tip "Analogy: the tailor who measures first"
    Two tailors are asked to "make a kurta for a wedding".

    The first one starts cutting cloth immediately. It's a nice kurta. But the customer is the bride's grandfather, the wedding is in May in Jaipur, and he wanted something light he could sit in for hours. The kurta is heavy silk.

    The second tailor asks a few questions first: *whose wedding? which city? what month? will you sit or dance?* She measures. She shows three fabric options and says why she'd pick the cotton-silk. Then she cuts.

    Both tailors can stitch. Only one has *product sense*. A product sense interview is the interviewer watching which tailor you are.

### 1. What a product sense interview actually is

You get a short, open prompt and 35–45 minutes. There's no right answer. The interviewer wants to watch how you think. Common shapes:

| Question type | Example | What it's really testing |
|---|---|---|
| **Design a new product** | "Design a product to help elderly people manage their medicines." | Can you pick users and a problem from scratch? |
| **Improve an existing product** | "How would you improve Google Maps?" | Can you find real gaps in something familiar, not just add features? |
| **Design for a mission or company** | "Meta wants to help small businesses grow. What would you build?" | Can you connect user needs to a company's goals? |
| **Favourite product** | "What's your favourite product and how would you improve it?" | Do you notice *why* products work? |
| **Physical or odd prompt** | "Design an ATM for people who can't read." | Can you stay user-centred when the domain is unfamiliar? |

The prompt is deliberately vague. That isn't a trap. Clarifying it well is half the test.

### 2. What interviewers are scoring

Companies use their own rubrics, but they look for similar things. Razorpay, for example, has described its product round as checking whether you can break down a product problem and defend a solution, almost like a "mini-PRD" ([Razorpay](https://razorpay.com/unfiltered/how-we-hire-product-managers-and-what-to-expect-in-your-pm-interviews-at-razorpay/)). Across companies, the recurring signals are:

| Signal | Strong answer | Weak answer |
|---|---|---|
| **User empathy** | Names a specific user in a specific situation, with real motives | "Users want it to be easy and fast." |
| **Structured thinking** | Clear steps; the interviewer always knows where you are | Jumps between users, ideas and metrics |
| **Prioritisation** | States criteria, then picks, and says what's left out | Tries to serve everyone; picks without reasons |
| **Creativity** | At least one idea that's genuinely new, not just a copy of a competitor | Only obvious features ("add a chatbot") |
| **Judgement** | Weighs trade-offs and risks honestly | Every idea is "great" |
| **Communication** | Thinks aloud, checks in, summarises | Long silences, then a wall of words |

Jules Walter, who was the first PM on Slack's growth team and later a product leader at YouTube, defines product sense as "the skill of consistently being able to craft products" that have the intended impact on users, built from **empathy** and **creativity** ([Lenny's Newsletter, 2022](https://www.lennysnewsletter.com/p/product-sense)). Notice that both show up in the table above. The interview is a 40-minute sample of that skill.

### 3. CIRCLES, step by step

CIRCLES gives you seven steps so you don't forget any part of a good answer. Here's what each step means and what you'd actually say.

| Step | What you do | What it sounds like |
|---|---|---|
| **C – Comprehend the situation** | Clarify the goal, constraints and context | "Is this a new standalone app or part of an existing product? Is the goal growth, revenue or social good?" |
| **I – Identify the customer** | List user segments, then choose one | "I see three groups: X, Y and Z. I'll focus on Y because…" |
| **R – Report the customer's needs** | List the chosen user's needs or pain points, ideally as small stories | "Ravi, a first-year hostel student, wants dinner at 10 pm but the mess is closed…" |
| **C – Cut through prioritisation** | Pick the most important need, with criteria | "I'll prioritise by how often it happens and how painful it is. That points to…" |
| **L – List solutions** | Brainstorm 3–4 different ideas, including one bold one | "Three ideas: a value menu, a group cart, and a campus kitchen network." |
| **E – Evaluate trade-offs** | Compare ideas on impact, effort and risk | "The group cart is cheap to build but doesn't fix price. The value menu…" |
| **S – Summarise** | Recommend one, say why, and how you'd measure it | "I'd build X first, for Y, because Z. Success looks like…" |

```mermaid
flowchart LR
    C1["Comprehend<br/>goal + context"] --> I["Identify<br/>pick a segment"]
    I --> R["Report<br/>needs + pain points"]
    R --> C2["Cut<br/>pick one need"]
    C2 --> L["List<br/>3-4 solutions"]
    L --> E["Evaluate<br/>trade-offs"]
    E --> S["Summarise<br/>pick + metrics"]
    E -. "nothing works?<br/>go back" .-> C2
```
<p class="caption">The answer narrows twice: once on users and needs, once on solutions. The dotted line is the honest loop back when no idea fits the chosen need.</p>

**Where it comes from:** Lewis C. Lin set out CIRCLES in his PM interview book [*Decode and Conquer*](https://lewis-lin-website.pages.dev/about) (now in its fifth edition), and it's become the most widely taught design-question framework ([ProductPlan glossary](https://productplan.com/glossary/circles-method)).

**Why it works:** most weak answers fail in predictable ways. They skip clarifying (and solve the wrong problem), skip choosing a user (and design for "everyone"), or skip trade-offs (and sound naive). A checklist stops those skips under pressure, the same way a pilot's checklist does.

### 4. The decision that matters most: goal and segment

The first two steps decide whether the rest of your answer can be good. If you pick a vague goal or a vague user, every idea afterwards will be vague too.

**Set a goal before choosing users.** The same prompt leads to different answers depending on the goal.

| Prompt: "Design a food app for college students" | If the goal is… | You'd probably focus on… |
|---|---|---|
| Company growth | New users | Students who've never ordered online |
| Revenue | Orders and margin | Students who already order often |
| Social impact | Nutrition and affordability | Students skipping meals to save money |

If the interviewer says "you decide", pick one and say why in one sentence.

**Then segment by situation, not just demographics.** "Students aged 18–22" is too broad. "Hostel students without a kitchen" or "day scholars who eat at home" tells you something about the need. Good segmentation dimensions:

- **Situation:** where they are and what they're trying to do ("hostel, late night, studying").
- **Motivation:** what they care about most ("cheapest", "fastest", "healthiest").
- **Behaviour:** how often they already do it ("orders daily" vs "has never ordered").

**How to choose a segment:** use two or three stated criteria. A simple version is size × pain × fit (how big, how badly they need it, how well it suits the company). Say the criteria out loud *before* scoring, so it doesn't look like you picked your favourite and then justified it.

### 5. From pain points to ideas

**Report needs as stories, not adjectives.** "Users want convenience" tells nobody anything. "Meera finishes a lab at 9:30 pm, the mess closed at 9, and every delivery app shows a ₹40 fee on a ₹90 dosa" is something you can design for. This is the user sense skill from [A1.1](../01-understanding-users-user-sense/01-building-user-sense-and-empathy.md), done quickly.

**Use Jobs-to-be-Done thinking.** Ask what progress the user is trying to make ([A1.3](../01-understanding-users-user-sense/03-personas-and-jobs-to-be-done.md)). "Eat something filling without blowing my monthly budget" is a job. "Order food" isn't.

**Prioritise pain points on frequency × severity.** A pain that happens daily and hurts a lot beats one that's rare or mild. See the matrix in the Diagram section.

**Brainstorm with range.** Aim for three or four ideas that are *different in kind*, not three versions of the same feature:

| Idea type | Example for "affordable student food" |
|---|---|
| **Small fix** inside an existing product | A "student" filter showing meals under ₹100 with fees included |
| **New feature** | A group cart where friends split one order and one fee by UPI |
| **New product or business model** | A no-fee value app with batched delivery to campus drop points |
| **Bold or non-obvious idea** | Partnering with hostel messes to sell their late-night surplus |

The bold idea shows creativity. You don't have to choose it, but interviewers notice when every idea is obvious.

### 6. Evaluate and decide like a PM

Compare your ideas on a few stated dimensions. A small table on the whiteboard works well:

| Dimension | Question to ask |
|---|---|
| **Impact on the chosen pain** | How much does it reduce the pain for this segment? |
| **Effort / cost** | How hard is it to build and run? |
| **Risk** | What could go wrong: unit economics, trust, safety, regulation? |
| **Fit with the goal** | Does it move the goal you set in step 1? |

Then **commit**. A strong answer picks one idea (sometimes a small first version of a bigger one) and says what it *won't* do. This is the same skill as prioritisation in real work ([A5.2](../05-roadmaps-and-prioritisation/02-prioritisation-frameworks-rice-ice-moscow-kano.md)).

**Always end with metrics.** Name one success metric tied to the goal, one or two input metrics you can move, and one guardrail. For example: weekly ordering students (success), orders per student per week (input), restaurant margin per order (guardrail). See [A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md).

### 7. Managing time and the room

A product sense answer usually runs 30–40 minutes. A rough budget that keeps you from running out of time before the interesting part:

| Part | Minutes (40-minute slot) |
|---|---|
| Comprehend (clarifying questions) | 2–3 |
| Identify segments and choose one | 4–5 |
| Report needs and Cut to one | 7–8 |
| List solutions | 7–8 |
| Evaluate and choose | 5–6 |
| Summarise and metrics | 3–4 |
| Buffer for follow-up questions | 5 |

Three habits that help:

- **Think aloud, then pause.** Say what you're doing ("I'll list segments, then pick one"). Every few minutes, check in: "Does this direction make sense, or should I go deeper anywhere?"
- **Write the structure down.** On a whiteboard or shared doc, keep headings for each step. It helps the interviewer follow you, and helps you not lose your place.
- **Take hints.** If the interviewer asks "what about older users?", that's often a nudge. Acknowledge it and adjust, rather than defending your first choice.

### 8. Different question shapes need small adjustments

CIRCLES fits "design X" most naturally. For other shapes, adjust the opening:

| Question | Adjustment |
|---|---|
| **"Improve product X"** | Start with what X is for and who uses it today. Find where the current product falls short for one segment before listing ideas. |
| **"Your favourite product"** | Pick something you actually use and can explain deeply. Say *why* it works for a specific user, then improve it for a specific gap. Avoid choosing the interviewer's own product unless you know it very well. |
| **"Design for a company mission"** | Start from the mission and the company's strengths (data, distribution, brand), then find users where those strengths help. |
| **"Design for an unfamiliar user"** (e.g. blind users, farmers) | Spend more time on needs. Say what you'd want to learn from real users, and be explicit about your assumptions. |

## Frameworks

### CIRCLES (Lewis C. Lin)

**Who:** Lewis C. Lin, a PM interview coach and author, in [*Decode and Conquer*](https://lewis-lin-website.pages.dev/about) ([ProductPlan](https://productplan.com/glossary/circles-method)).

**Steps:** Comprehend the situation → Identify the customer → Report the customer's needs → Cut through prioritisation → List solutions → Evaluate trade-offs → Summarise your recommendation.

**When to use:** product design and "improve X" questions in interviews; also as a quick structure when a stakeholder drops a vague idea on you ("we should build something for SMEs").

**When not to use:** as a script you recite. Interviewers have heard "C stands for Comprehend" hundreds of times. Use the steps quietly as a checklist, and spend your time on the content. Also not for metrics, estimation or strategy questions, which have their own structures ([A12.3](03-metrics-estimation-and-execution-interviews.md)).

### Product sense as empathy + creativity (Jules Walter, 2022)

**Who:** Jules Walter, in [How to develop product sense](https://www.lennysnewsletter.com/p/product-sense) on Lenny's Newsletter.

**What it says:** product sense isn't a mysterious gift. It comes from **empathy** (finding meaningful user needs) and **creativity** (finding solutions that address them). Walter suggests four practices: watch people use products (ideally in research sessions a few times a month), deconstruct everyday products, learn from strong product thinkers in reviews, and stay curious about technology and your domain.

**Use it** to *build* the skill over months. CIRCLES helps you *show* it in 40 minutes. You need both.

## Diagram

![A 2x2 matrix with how often a pain happens on the horizontal axis and how bad it is on the vertical axis. Top right, labelled 'solve first': fees and minimum orders make cheap meals expensive, and nothing open late nearby. Top left: hygiene worries about unknown cheap outlets. Bottom right: group orders are awkward, and menus are hard to compare. Bottom left: packaging waste.](../../assets/A12.2/pain-point-matrix.svg)
<p class="caption">Plot the chosen segment's pain points on frequency and severity. Notice that the top-right pain, which is both common and painful, is the one to design for first; the others aren't wrong, just later.</p>

## Worked example

**Prompt:** *"Design a food-ordering product for college students in India."* You have 40 minutes. Here's a strong answer, step by step. Numbers marked *assumption* are illustrative, the kind you'd state out loud in an interview.

**Step 1 — Comprehend.** You ask three questions:

- "Am I a PM at an existing food delivery company, or a new startup?" → *Existing delivery company.*
- "What's the goal: growth, revenue, or something else?" → *Grow orders from a segment we under-serve, without losing money per order.*
- "Any constraints on platform or geography?" → *Start with one city.*

You restate: "So: an existing delivery company, wanting profitable growth from college students, starting in one city. I'll assume Pune." (Pune is a student-heavy city; the interviewer nods.)

**Step 2 — Identify the customer.** You list segments and score them on three criteria, stated first: **size**, **pain** (how badly current options fail them) and **fit** (how well our delivery network can serve them).

| Segment | Size (*assumption*, Pune) | Pain (1–5) | Fit (1–5) | Total |
|---|---|---|---|---|
| Hostel students without a kitchen | ~1.5 lakh | 5 | 4 | **High** |
| Students in PGs / shared flats | ~2 lakh | 4 | 4 | High |
| Day scholars living with family | ~1.5 lakh | 2 | 3 | Low |

"I'll pick **hostel students**. They're big enough, the mess closes early, and they're clustered in a few campuses, which makes delivery cheaper. PG students are a close second; many ideas will help them too."

**Step 3 — Report needs.** You tell two short stories and pull out pain points:

> *Ravi, a second-year engineering student, studies till midnight. The mess closes at 9:30 pm. He gets ₹6,000 a month for food and fun. A ₹100 biryani becomes ₹150 after delivery, platform and packaging fees, so he eats Maggi from the canteen.*

> *Ananya and three friends want to order together, but one person pays and chasing UPI splits is awkward, so they often don't bother.*

Pain points: (a) fees and minimum orders make cheap meals expensive; (b) nothing open late nearby; (c) ordering as a group is awkward; (d) worries about hygiene from unknown cheap outlets; (e) menus are hard to compare on price.

**Step 4 — Cut.** You plot them on frequency × severity (the Diagram above). "Fees on cheap meals" happens almost every order and decides whether Ravi orders at all. "Group ordering" is frequent but milder. You choose: **make a filling meal under about ₹100, delivered, actually cost about ₹100.**

**Step 5 — List solutions.**

| # | Idea | Type |
|---|---|---|
| 1 | "Under ₹100, fees included" filter in the main app | Small fix |
| 2 | Group cart with automatic UPI split | New feature |
| 3 | A no-fee value menu with **batched delivery** to campus drop points at fixed times (9 pm, 11 pm) | New product |
| 4 | Sell hostel messes' late-night surplus as low-cost meals | Bold idea |

**Step 6 — Evaluate.**

| Idea | Impact on the pain | Effort | Main risk | Fit with "profitable growth" |
|---|---|---|---|---|
| 1. Filter | Low: shows cheap items but fees still apply | Low | Little change in behaviour | Weak |
| 2. Group cart | Medium: splits one fee across 4 | Medium | Only helps groups | Medium |
| 3. Value menu + batched drops | **High:** removes fees by cutting delivery cost | Medium–high | Restaurant margins; stale food if batches are late | **Strong** if batching works |
| 4. Mess surplus | Medium | High (new supply, hygiene checks) | Food safety, inconsistent supply | Uncertain |

You show *why* idea 3 can be profitable, with simple numbers (*assumptions*):

| | Normal delivery | Batched campus drop |
|---|---|---|
| Rider cost per trip | ₹40 | ₹60 (longer stop) |
| Orders per trip | 1 | 10 |
| **Delivery cost per order** | **₹40** | **₹6** |

"Batching cuts delivery cost per order by about ₹34. That's what pays for removing fees. **I'd build idea 3**, and add the group cart (idea 2) later, since it helps PG students too."

**Step 7 — Summarise and measure.** "For hostel students in Pune, I'd launch a no-fee value menu with meals under ₹100, delivered in batches to campus drop points at two fixed times. It attacks the most frequent, most painful problem, and batching makes it affordable for us."

| Metric type | Metric | Target for a 3-month pilot (*assumption*) |
|---|---|---|
| Success | Weekly ordering students in pilot campuses | 20% of hostel students |
| Input | Orders per active student per week | 2 |
| Input | Share of batches delivered on time (±10 min) | 95% |
| Guardrail | Contribution margin per order | ≥ ₹5 |
| Guardrail | Cannibalisation: orders moving from the main app | < 15% of value-menu orders |

**What is it worth?** If 20% of 1.5 lakh hostel students order twice a week, that's 30,000 students × 2 = **60,000 orders a week**. At ₹5 contribution each, about ₹3 lakh a week, or roughly **₹1.5 crore a year** from one city's hostels, before PG students. More importantly, these are users who weren't ordering at all, and some will order full-price meals later. (All figures are illustrative.)

**What the interviewer hears:** a clear goal, a reasoned user choice, real stories, one problem, varied ideas, honest trade-offs, numbers that show the business can work, and a measurable plan.

## Going deeper: nuances and trade-offs

### 1. Frameworks are scaffolding, not a script

A common failure is "robotic CIRCLES": candidates announce each letter, list three segments because the template says so, and never show a real opinion. Use the steps as a checklist in your head. Spend your words on the *content*: sharp user stories, specific ideas, and clear reasons. If a step adds nothing for this question (for example, the segment is given), say so and move on.

### 2. Different companies, different flavours

| Setting | What tends to differ |
|---|---|
| **Big tech (Meta, Google)** | Highly structured; strong emphasis on user empathy, a clear goal, and metrics. Meta's standard loop includes a product sense round alongside analytical thinking and leadership rounds ([IGotAnOffer, updated March 2026](https://igotanoffer.com/en/advice/meta-product-sense-ai-interview)). |
| **Indian startups** | Often blend product sense with business and problem-solving. Razorpay describes separate product thinking, problem-solving and business acumen rounds ([Razorpay](https://razorpay.com/unfiltered/how-we-hire-product-managers-and-what-to-expect-in-your-pm-interviews-at-razorpay/)). Expect "how would *we* make money from this?" follow-ups. |
| **Take-home assignments** | You get a prompt and a few days. The bar for depth is higher; the bar for clarity is the same. Keep it short and lead with the recommendation ([A11.3](../11-stakeholder-management-and-com/03-writing-and-presenting-for-leaders.md)). |
| **Domain-specific roles** (fintech, health, B2B) | Expect questions in that domain, and expect regulation and trust to matter in your trade-offs. |

Ask your recruiter which rounds you'll have and what each one checks. It's a normal question.

### 3. What changes with seniority

| Level | What the interviewer expects on top of the basics |
|---|---|
| **APM / PM** | Clean structure, real empathy, sensible prioritisation |
| **Senior PM** | Sharper choices, business model awareness, second-order effects (e.g. cannibalisation, supply side) |
| **Group PM and above** | Strategy: why this company should win here, what sequence of bets, what to stop doing, how the org would deliver |

A senior candidate who gives a perfect APM-level answer can still fail, because the scope of thinking is too small (see [A12.1](01-the-pm-career-ladder-and-skills.md)).

### 4. Two-sided and B2B products

Many Indian products are marketplaces (food, rides, commerce). In a marketplace, your design affects both sides. The value menu in the worked example only works if restaurants accept lower prices for more volume, so a strong answer mentions the supply side's incentives.

In B2B, the user and the buyer are often different people. "Design a tool for warehouse staff" needs you to consider the operations head who pays, the IT team who approves it and the staff who use it. Name them and say whose pain you're solving first.

### 5. Designing with AI in the answer

If an AI-powered solution fits, it's fine to propose one. But interviewers now probe further: what happens when the AI is wrong, how users can check it, what it costs per use, and how you'd evaluate quality. "Add an AI assistant" with no answers to those questions sounds shallow. [B6.2](../../part-b/06-the-ai-pm-role/02-ai-pm-interviews.md) covers AI product sense rounds in depth.

### 6. Interviews in the AI era: building with AI, and proving it's you

Two shifts are running at once.

- **Some rounds now let you use AI.** Meta has reportedly added a "Product Sense with AI" round for some roles, where candidates prototype with AI tools. Prep guides report that interviewers judge your judgement about the AI's output (what you add, what you catch), not how clever your prompts are ([IGotAnOffer](https://igotanoffer.com/en/advice/meta-product-sense-ai-interview)). Details are still emerging and vary by team, so confirm with your recruiter.
- **Other companies are adding in-person rounds** because of AI-assisted cheating in video interviews (see Real-world examples).

The common thread: the interview is trying to see *your* thinking. Practise explaining your reasoning out loud, because that's what both formats test.

### 7. Ethics, safety and accessibility are part of product sense

A strong design answer notices who could be hurt. A cheap-food product raises hygiene questions. A loan product raises over-borrowing risks. A product for elderly users needs larger text and simple flows ([A6.4](../06-product-design-and-ux/04-usability-heuristics-and-accessibility.md)). You don't need a long ethics section. One sentence on the main risk and how you'd reduce it shows maturity.

### 8. How to practise (and how not to)

| Practice that works | Practice that doesn't |
|---|---|
| Timed mock interviews out loud, with a partner who gives feedback | Reading sample answers and nodding |
| Deconstructing apps you use: who is this for, what job, what trade-off did they make? (Walter's "deconstruct everyday products") | Memorising one "perfect" answer per company |
| Writing a one-page answer after each mock, then improving it | Doing 50 questions shallowly |
| Talking to real users of a product category before interviewing in it | Guessing user needs from your own habits |

Ten deep mocks with feedback usually beat fifty solo run-throughs.

## Real-world examples (2023 onwards)

!!! example "Swiggy Toing, 2025–2026: a real answer to 'design food delivery for students'"
    In the second half of 2025, Swiggy launched **Toing**, a separate app for affordable meals, starting in Pune ([Inc42, September 2025](https://inc42.com/buzz/swiggy-toing-app-launch-affordable-meal-delivery/)). By February 2026, when it launched in Delhi NCR, Swiggy described Toing as aimed at Gen Z, college students and value-conscious customers including first-time jobbers, with dishes under ₹99, **no packaging charges or platform fees**, and live in 11 cities with over 1 million downloads ([Swiggy press release, February 2026](https://www.swiggy.com/corporate/?p=16832)). The launch came while fees on the main app were rising: Swiggy's platform fee went to ₹15 per order in September 2025 ([Business Today](https://www.businesstoday.in/latest/corporate/story/swiggy-increases-platform-fee-to-rs15-per-order-marking-3rd-rise-in-3-weeks-492357-2025-09-03)).

    **PM lesson:** this is CIRCLES in the wild. A clear segment (price-sensitive young users), a sharp pain point (fees that make cheap meals expensive), and a trade-off made visible: a *separate app* protects the main app's pricing but has to win users from scratch. In an interview, naming that kind of trade-off is what separates a good answer from a list of features.

!!! example "Google and Meta, 2025–2026: interviews adapt to AI"
    In June 2025, Google CEO Sundar Pichai said Google would "introduce at least one round of in-person interviews" to make sure "the fundamentals are there". Axios reported in August 2025 that Google, Cisco and McKinsey had brought back some face-to-face interviews because AI makes cheating in video interviews easier; one recruiting firm saw client requests for in-person interviews rise from 5% to 30% in a year ([Axios](https://www.axios.com/2025/08/12/in-person-job-interview-artificial-intelligence)). Meanwhile, Meta has reportedly added a product sense round where candidates *use* AI to prototype, judged on the insight they add over the AI's output ([IGotAnOffer](https://igotanoffer.com/en/advice/meta-product-sense-ai-interview)).

    **PM lesson:** formats change, but the thing being tested doesn't: can *you* reason about users and trade-offs? Memorised answers fail in person, and prompting skill alone fails in AI rounds. Practise thinking out loud.

## Common mistakes

!!! warning "Watch out for"
    - **Jumping to solutions** in the first two minutes, before clarifying the goal or choosing a user.
    - **Designing for everyone.** "Students" or "all users" is not a segment.
    - **Choosing without criteria.** If you don't say *why* you picked a segment or idea, it looks like a guess.
    - **Generic pain points** ("they want it easy and fast") instead of specific stories.
    - **Three versions of the same idea.** Range matters: small fix, new feature, new product, one bold idea.
    - **Reciting the framework** out loud letter by letter instead of using it as a quiet checklist.
    - **No metrics, or only vanity metrics** like downloads. End with a success metric, inputs and a guardrail.
    - **Ignoring the interviewer's hints** and defending your first direction when they're steering you elsewhere.

## Common questions

**Is CIRCLES the only framework I need?**
No. It's the best known for design questions, but it's one checklist among many. What matters is covering goal, user, need, solutions, trade-offs and metrics in a sensible order. Metrics and estimation questions need different structures ([A12.3](03-metrics-estimation-and-execution-interviews.md)).

**How many segments, pain points and ideas should I list?**
Usually three of each is enough to show range, then choose one. More than five starts eating your time.

**What if I don't know the product or domain well?**
Say so briefly, state your assumptions, and lean on user empathy. Interviewers care more about your reasoning than your domain facts. Ask a clarifying question if a key fact matters.

**Should I draw wireframes?**
A quick sketch of the key screen can help, especially for design-heavy roles. Keep it rough and spend no more than a few minutes on it ([A6.3](../06-product-design-and-ux/03-wireframes-and-prototypes.md)).

**Can I change my mind mid-answer?**
Yes, if you say why. "Looking at these trade-offs, I'd actually go back and focus on PG students" shows judgement. Silent switching looks confused.

**How is product sense different from product strategy questions?**
Product sense focuses on users and a specific product. Strategy questions ("Should Swiggy enter pharmacy delivery?") focus on markets, competition and the business. Many answers need a bit of both.

## In the interview

!!! question "In the interview"
    **How it's tested:** a 35–45 minute product sense or product design round, often one of the decisive rounds in the loop. Prompts include "design X for Y", "improve X", "your favourite product" and "build something for this mission". Follow-ups probe your choices: "Why that segment?", "What would you cut if you had half the team?", "How would you know it failed?"

    **Sample question:** *"Design a product to help elderly people in India manage their medicines."*

    **Outline of a strong answer:**

    1. **Clarify:** for whom (the elderly person, or a caregiver child living in another city?), goal (adherence, safety, independence), and context (smartphone access, language).
    2. **Segment and choose:** e.g. elderly people living alone with 3+ daily medicines, whose children live elsewhere. Say why: high risk, high worry, clear decision-maker (the child often pays).
    3. **Needs as stories:** forgetting doses, confusing similar pills, running out of refills, the child not knowing.
    4. **Cut:** missed or doubled doses (frequent, dangerous).
    5. **Ideas:** voice-call reminders in the local language; a pill organiser that alerts the child if a slot isn't opened; refill auto-ordering from a local pharmacy; a weekly pharmacist check-in call.
    6. **Evaluate:** cost, ease for low-tech users, privacy, what happens when it fails (e.g. alert escalation).
    7. **Recommend and measure:** e.g. voice reminders plus caregiver alerts. Success: share of doses confirmed on time; guardrails: alert fatigue, false alarms, opt-out rate.

    Interviewers listen for a specific user, a real pain, varied ideas, honest trade-offs (including safety), and clear metrics.

## Research happening now

!!! info "Research happening now"
    - **Employers add human interviews as AI floods applications (Greenhouse, November 2026).** Greenhouse's *2026 Future of Hiring Employer Report*, a survey of nearly 1,350 recruiters and hiring managers in the US, UK, Ireland, Germany and Australia, found that 86% had changed their hiring process because of fake or AI-generated applications, and 57% had added an extra human interview. At the same time, 52% already use AI interviews ([HR Dive](https://www.hrdive.com/news/job-candidates-ai-usage-is-obscuring-their-viability-report-finds/875232/)). Industry survey, not peer-reviewed. Expect more live, reasoning-heavy rounds.
    - **Product sense rounds that include AI tools (Meta, reported 2026).** Prep guides report that Meta's Central Products loop includes a "Product Sense with AI" round where candidates prototype with AI ([IGotAnOffer, updated March 2026](https://igotanoffer.com/en/advice/meta-product-sense-ai-interview)). This is reported by an interview-prep company, not published by Meta, and practices are still settling.

## Try it yourself (30 minutes)

Set a timer for 30 minutes and answer out loud (record yourself on your phone):

*"How would you improve the experience of booking a doctor's appointment for families in a Tier-2 Indian city?"*

1. Write your goal and two clarifying questions.
2. List three segments, state criteria, pick one.
3. Write two short user stories and list four pain points.
4. Place the pain points on a frequency × severity grid and pick one.
5. List four solutions of different types, including one bold one.
6. Compare them in a small table and choose.
7. Write one success metric, two inputs and one guardrail.

??? success "Check your answer"
    Listen back to your recording and check:

    - **Did you clarify before solving?** Goal and context in the first 2–3 minutes.
    - **Is your segment specific?** E.g. "working parents booking for an elderly parent", not "families".
    - **Did you say your criteria before choosing?** Both for the segment and for the pain point.
    - **Are your stories concrete?** Names, times, places, money.
    - **Do your ideas differ in kind?** Not four variations of a booking button.
    - **Did you weigh trade-offs honestly?** At least one downside of your chosen idea.
    - **Is there a guardrail metric?** E.g. no-show rate for doctors, or wrong-doctor bookings.
    - **Did you finish on time?** If you ran out before metrics, shorten segmentation next time.

## How this connects

- [A1.1 Building user sense and empathy](../01-understanding-users-user-sense/01-building-user-sense-and-empathy.md): the empathy half of product sense, built over months.
- [A1.3 Personas and Jobs-to-be-Done](../01-understanding-users-user-sense/03-personas-and-jobs-to-be-done.md): segmenting by situation and job, which sharpens the Identify and Report steps.
- [A6.1 Design thinking and the Double Diamond](../06-product-design-and-ux/01-design-thinking-and-the-double-diamond.md): the same diverge-then-converge pattern CIRCLES follows.
- [A12.3 Metrics, estimation and execution interviews](03-metrics-estimation-and-execution-interviews.md): the analytical rounds that usually sit next to product sense.
- [B6.2 AI PM interviews](../../part-b/06-the-ai-pm-role/02-ai-pm-interviews.md): AI product sense rounds, eval thresholds and AI-specific follow-ups.

## Go deeper

- **Book:** [*Decode and Conquer*](https://lewis-lin-website.pages.dev/about) by Lewis C. Lin. The origin of CIRCLES, with many worked design answers.
- **Book:** [*Cracking the PM Interview*](https://www.crackingthepmcareer.com/authors) by Gayle Laakmann McDowell and Jackie Bavaro. Broad guide to PM interviews, including product design questions, from a former Google hiring-committee member and Asana's first PM.
- **Article:** [How to develop product sense](https://www.lennysnewsletter.com/p/product-sense), Jules Walter on Lenny's Newsletter. The clearest explanation of product sense as empathy plus creativity, with practices to build it.
- **Article:** [Product sense: definition](https://nngroup.com/articles/product-sense-definition), Nielsen Norman Group. A UX research view of what product sense means.
- **Article:** [How we hire product managers at Razorpay](https://razorpay.com/unfiltered/how-we-hire-product-managers-and-what-to-expect-in-your-pm-interviews-at-razorpay/). An Indian company's own description of its PM rounds.

## Key takeaways

- A product sense interview is a 40-minute sample of the real job: choose users, choose a problem, choose a solution, and explain why.
- CIRCLES (Comprehend, Identify, Report, Cut, List, Evaluate, Summarise) is a checklist that stops you skipping steps. Use it quietly, not as a script.
- The biggest lever is early: a clear goal and a specific segment chosen with stated criteria.
- Report needs as concrete stories; prioritise pain points on frequency × severity.
- List ideas that differ in kind, including one bold idea, then compare impact, effort, risk and goal fit.
- Commit to one recommendation, and end with a success metric, inputs and a guardrail.
- Formats are changing with AI, but every format tests the same thing: your reasoning, out loud.

## Updates

*No updates yet.*
