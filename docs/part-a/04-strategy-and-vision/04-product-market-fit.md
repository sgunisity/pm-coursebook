---
id: A4.4
title: "Product-market fit"
last_reviewed: 2026-11-29
---

# A4.4 Product-market fit

## In one line

Product-market fit is when a clear group of customers needs your product so much that they keep using it, pay for it and tell others, without you pushing them every step of the way.

## Why this matters

Almost every big product decision depends on one question: *do we have fit yet?* Before fit, your job is to learn fast, focus on a narrow segment and change the product. After fit, your job shifts to scaling: channels, pricing, hiring, efficiency. Mixing these up is expensive. Scaling before fit burns money on users who leave. Tinkering after fit leaves growth on the table. This chapter shows you how to tell where you are, how to measure it, and how to move towards it on purpose.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Product-market fit (PMF)** | A good market with a product that satisfies it, shown by users who stay, pay and recommend it. |
| **Segment** | A specific group of customers who share a need and a context (e.g. "wholesale traders filing GST monthly"). |
| **Retention curve** | A chart of what % of users who started in one period are still active over time (see [A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md)). |
| **Flattening** | When a retention curve stops falling and levels off. The clearest single sign of fit. |
| **Sean Ellis test (40% test)** | A survey asking users how they'd feel if they could no longer use the product; 40%+ "very disappointed" is the common benchmark. |
| **Net revenue retention (NRR)** | Revenue this year from last year's customers, divided by their revenue last year. Over 100% means existing customers spend more over time. |
| **Pull vs push** | Pull: customers come and stay on their own. Push: you need heavy discounts, sales effort or ads to keep them. |
| **PMF collapse** | When a product that had fit loses it, usually because a new technology resets what customers expect. |

## The idea, simply

!!! tip "Analogy: the chai stall with a queue"
    Two chai stalls open on the same street. The first gives away free biscuits, puts up big banners and calls out to everyone walking past. People stop, drink once and mostly don't come back. The second stall makes cutting chai exactly the way the office crowd likes it, at exactly 4:30 pm. Within a month there's a queue. Regulars bring their colleagues. Nobody needs a banner.

    The first stall has *push*: it works hard to get each cup sold. The second has *pull*: customers come back on their own. That pull is product-market fit. Notice it isn't "everyone on the street loves it". It's "one specific group can't do without it".

Let's build the idea up.

### 1. What product-market fit actually is

The phrase was popularised by investor Marc Andreessen in a June 2007 essay, "The only thing that matters" ([archived copy, Stanford course page](https://web.stanford.edu/class/ee204/ProductMarketFit.html)). His definition: product-market fit means "being in a good market with a product that can satisfy that market."

Two parts matter here:

- **A good market:** enough people with a real, painful need, who can be reached and will pay.
- **A product that satisfies it:** it solves that need well enough that people choose it over the alternatives, including doing nothing.

Andreessen also argued that, of team, product and market, **the market matters most**. A great market "pulls" a product out of a startup, while a poor market defeats even a great team. You don't have to agree fully, but it's a useful corrective. Many PMs obsess over features when the real problem is that they picked a segment that doesn't care enough.

### 2. What fit feels like (and what its absence feels like)

Andreessen described both states vividly. Without fit, customers aren't quite getting value, word of mouth doesn't spread, usage grows slowly, sales cycles drag and deals don't close. With fit, customers buy as fast as you can serve them and you hire as fast as you can.

Here's how that shows up in a product team's week:

| Signal | Before fit | After fit |
|---|---|---|
| New users | Mostly from paid ads and discounts | Growing share from referrals and search |
| Retention | Cohorts keep falling towards zero | Cohorts flatten at a steady level |
| Sales (B2B) | Long cycles, many "maybe later"s | Customers pull you into more teams |
| Feedback | Polite praise, little usage | Complaints when it breaks; requests for more |
| Team mood | "If we just add one more feature…" | "We can't keep up with demand" |

The key word is **pull**. If removing your discounts, ads or sales calls would make usage collapse, you may have bought growth rather than earned fit.

### 3. Fit is about a segment, not "the market"

The most common mistake is to ask "do we have PMF?" about the whole user base. Fit almost always starts in one segment: a group who share the same job, the same context and the same urgency.

| Too broad | A segment you can fit |
|---|---|
| "Small businesses" | "Wholesale traders in Gujarat who file GST every month" |
| "Students" | "Class 12 students preparing for JEE who study after 9 pm" |
| "Online shoppers" | "First-time online shoppers in Tier 3 towns buying low-priced fashion" |
| "Developers" | "Backend engineers at startups who deploy several times a day" |

A product with 20% very-disappointed users overall can easily have 50% in one segment and 5% in another. The overall number hides both the fit and the opportunity. This is why positioning ([A3.3](../03-market-research/03-positioning.md)) and personas and jobs-to-be-done ([A1.3](../01-understanding-users-user-sense/03-personas-and-jobs-to-be-done.md)) matter so much here.

### 4. Measuring fit, signal 1: the retention curve

The strongest single signal is behaviour: **do users keep coming back?** Take each monthly cohort of new users and plot what % are still active in month 1, 2, 3 and so on (see [A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md)).

- **No fit:** the curve keeps sliding towards zero. Every cohort eventually leaves.
- **Fit:** the curve drops at first (people who were just trying it leave), then **flattens**. A stable share of each cohort stays for good.
- **Strong fit:** later cohorts flatten higher than earlier ones, and some curves even turn back up as lapsed users return.

Why it works: retention can't easily be faked. Ads and discounts can buy a sign-up, but rarely months of continued use.

Two practical points:

- **Pick the right "active" action and window.** A tax app is used yearly; a messaging app, daily. Measure retention at the product's natural frequency (see [A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)).
- **Look at where it flattens, not just whether.** A curve that flattens at 3% may not be a business. What counts as good depends heavily on the category; compare with benchmarks for similar products.

### 5. Measuring fit, signal 2: the Sean Ellis survey

Behaviour tells you *whether* people stay. A survey helps you understand *who* stays and *why*. The best-known PMF survey comes from growth expert Sean Ellis. It asks:

> "How would you feel if you could no longer use [product]?"
> Very disappointed / Somewhat disappointed / Not disappointed

Ellis benchmarked close to a hundred startups and found that those where fewer than 40% of users answered "very disappointed" tended to struggle to grow. Those above 40% usually had real traction. That's how Rahul Vohra, founder of the email app Superhuman, describes it in his well-known [First Round Review essay (November 2018)](https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit).

Good practice:

- **Ask only real users:** people who have actually used the core product recently, not everyone who ever signed up.
- **Add three open questions:** what type of person would benefit most, what's the main benefit, and how could we improve it for you? These turn a score into a plan.
- **Slice the results by segment.** The overall number matters less than the segment where it's highest.
- **Treat 40% as a guide, not a law.** It's a benchmark from one person's experience, not a statistical rule.

### 6. Measuring fit, signal 3: money and efficiency

Retention and love aren't enough if each customer costs more to win than they ever pay. Mature definitions of fit add **efficiency**: can you acquire and serve customers profitably and repeatably?

| Business type | Money signals of fit |
|---|---|
| B2B SaaS | Net revenue retention above 100%, short sales cycles, low churn, healthy gross margin |
| Consumer subscription | Paid conversion, renewal rate, payback period on acquisition cost |
| Marketplace | Repeat rate on both sides; take rate holding without heavy subsidies |
| Transactional consumer | Order frequency, contribution margin per order turning positive |

First Round Capital's "[Levels of PMF](https://pmf.firstround.com/levels)" framework combines all three ideas. It judges fit along three dimensions, **satisfaction, demand and efficiency**, and says fit is "not a binary state". Companies climb through levels, and can slip back down.

### 7. Where fit comes from: the four things you can change

When you don't have fit, what do you change? First Round's framework names four levers, which it calls its version of the 4Ps: **persona, problem, promise and product** ([Levels of PMF](https://pmf.firstround.com/levels)).

| Lever | The question | Example change |
|---|---|---|
| **Persona** | Who exactly is this for? | From "all small businesses" to "wholesale traders" |
| **Problem** | Which painful problem do we solve? | From "bookkeeping" to "filing GST returns on time" |
| **Promise** | What do we promise them? | From "simple accounting" to "file your GST in 10 minutes" |
| **Product** | What do we build to keep the promise? | Auto-filled GST return from invoices already in the app |

Most teams only pull the last lever, product. The other three are often cheaper and more powerful. Changing who you serve can lift your PMF score more than six months of features.

### 8. Fit isn't permanent

Fit is a match between a product and what a market expects. If expectations change, the match can break. A new technology, a new competitor model or a change in regulation can reset what "good enough" means. In January 2025, Reforge's Brian Balfour and Fareed Mosavat, with guest Casey Winters, called this **"product-market fit collapse"**, arguing that AI raises customer expectations so fast that even companies with strong fit can be "sideswiped" ([Unsolicited Feedback podcast](https://www.reforge.com/podcast/unsolicited-feedback/product-market-fit-collapse)). This chapter's Chegg case shows what that looks like.

```mermaid
flowchart LR
    A["Pick a segment<br/>and problem"] --> B["Build a promise<br/>and product"]
    B --> C["Measure: retention,<br/>survey, money"]
    C --> D{"Fit in this<br/>segment?"}
    D -- "No" --> E["Change persona,<br/>problem, promise<br/>or product"]
    E --> B
    D -- "Yes" --> F["Scale: channels,<br/>pricing, team"]
    F --> G["Keep re-checking:<br/>expectations move"]
    G --> C
```
<p class="caption">Finding fit is a loop, not a one-time event. Even after you scale, you keep measuring, because the market's expectations keep moving.</p>

## Framework: Superhuman's product-market fit engine

**Who created it:** Rahul Vohra, founder and CEO of Superhuman, described it in [First Round Review in November 2018](https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit). It builds on Sean Ellis's 40% survey. Vohra reports that Superhuman started at 22% "very disappointed" in summer 2017, rose to 33% just by narrowing to the right segment, and reached 58% within three quarters of focused product work.

**The four steps:**

1. **Segment to find your supporters.** Run the Ellis survey. Look only at the "very disappointed" group. Who are they? Describe this high-expectation customer in detail. Then recalculate the score for users who match that description only.
2. **Analyse feedback.** Ask the "very disappointed" users what they love most: this is your core benefit. Ask the "somewhat disappointed" users what's holding them back. Ignore the "not disappointed" group: they're not your market for now. Among the somewhat disappointed, focus on those for whom your core benefit matters most.
3. **Build the roadmap.** Spend **half** of it doubling down on what users already love, and **half** on fixing what holds the on-the-fence users back.
4. **Repeat, and make the PMF score your key metric.** Re-run the survey regularly and watch it climb.

**When to use it:**

- You have at least a few dozen active users who've experienced the core product.
- Growth is flat or bought, and you suspect weak fit.
- The team disagrees about who the product is for.

**When not to:**

- **Before you have real users.** Survey a waiting list and you'll measure hope, not fit. Use problem interviews and prototypes instead ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)).
- **As your only signal.** A survey says what people feel. Always check it against retention and revenue.
- **For products used rarely or by a buyer who isn't the user** (much enterprise software). Here, renewal and expansion data often tell you more than a user survey.

**A second lens: First Round's Levels of PMF.** First Round Capital's [Levels of PMF](https://pmf.firstround.com/levels) describes four levels: **Nascent, Developing, Strong and Extreme**. Each is judged on satisfaction, demand and efficiency. At Level 1, for example, the job is to find a problem worth solving for three to five customers. It's written mainly for B2B founders, but the idea that fit comes in stages applies to any product.

## Diagram

![Three illustrative retention curves: one sliding to zero (no fit), one flattening around a third (fit), and one curving back up (strong fit)](../../assets/A4.4/retention-curves-pmf.svg)
<p class="caption">Watch where each cohort's curve flattens. A curve that keeps sliding means no fit, however many people sign up.</p>

## Worked example

You're the PM at "BillSathi" (a made-up example), a ₹399-a-month invoicing app for small businesses in India. It has 1,200 active users and gets about 1,000 new sign-ups a month from ads at ₹600 each. Growth has stalled. Your CEO asks: "Do we have product-market fit?"

**Step 1: Run the Ellis survey.** You send it to active users who've created at least a few invoices. 400 reply.

| Answer | Responses | Share |
|---|---|---|
| Very disappointed | 104 | 26% |
| Somewhat disappointed | 176 | 44% |
| Not disappointed | 120 | 30% |

26% is well under 40%. On the headline number, there's no fit yet.

**Step 2: Segment.** You split the responses by customer type.

| Segment | Responses | Very disappointed | Score |
|---|---|---|---|
| Wholesale traders filing GST monthly | 140 | 64 | **46%** |
| Retail shops | 180 | 30 | 17% |
| Freelancers | 80 | 10 | 13% |
| **All** | **400** | **104** | **26%** |

Now the picture changes. Wholesale traders are above 40%. The product has fit *for them*, hidden under an average dragged down by everyone else.

**Step 3: Check behaviour.** You plot 6-month retention for the last six monthly cohorts, by segment.

| Segment | Still active at month 6 | Curve shape |
|---|---|---|
| Wholesale traders | 41% | Flattens from month 3 |
| Retail shops | 9% | Still falling |
| Freelancers | 6% | Still falling |

The survey and the behaviour agree. Traders stay; others drift away.

**Step 4: Learn why.** The "very disappointed" traders' main benefit, in their own words: *"GST return is ready from my invoices, no re-typing for my CA."* Somewhat disappointed traders say what holds them back: *"I still keep old records in Tally; importing is painful."*

**Step 5: What is it worth?** Assume, from your cohort data, that in their first 12 months the average trader stays 7 paid months, a retail shop 2.5 and a freelancer 2. Compare first-year revenue from one month's 1,000 sign-ups, today versus after refocusing ads and messaging on traders.

| Segment | Revenue per sign-up (yr 1) | Today's mix | Today's revenue | Refocused mix | Refocused revenue |
|---|---|---|---|---|---|
| Traders | 7 × ₹399 = ₹2,793 | 20% (200) | ₹5,58,600 | 70% (700) | ₹19,55,100 |
| Retail shops | 2.5 × ₹399 = ₹998 | 55% (550) | ₹5,48,900 | 20% (200) | ₹1,99,600 |
| Freelancers | 2 × ₹399 = ₹798 | 25% (250) | ₹1,99,500 | 10% (100) | ₹79,800 |
| **Total** | | | **₹13,07,000** | | **₹22,34,500** |

Same ad spend (₹6 lakh a month), about **71% more first-year revenue per monthly cohort**: roughly ₹9.3 lakh more each month, or about ₹1.1 crore across a year of cohorts. Each trader brings in ₹2,793 against a ₹600 acquisition cost, about 4.7 times. A retail shop brings ₹998, about 1.7 times. This assumes you can actually find traders at the same ₹600 cost; test that with a small campaign first.

**Step 6: Apply the four levers.**

- **Persona:** wholesale traders who file GST monthly.
- **Problem:** getting GST returns filed on time without re-typing.
- **Promise:** "Your GST return, ready from your invoices."
- **Product roadmap, split half and half:**
    - *Double down on what they love:* one-tap export to their CA, return reminders before due dates.
    - *Fix what holds the on-the-fence group back:* a Tally import tool.

**Step 7: Set the target and re-check.** Goal: trader PMF score from 46% to 55% in two quarters, with trader month-3 retention held at 45% or higher. Guardrail: monthly churn among existing retail customers, so you notice if de-prioritising them causes a sudden exodus you hadn't planned for.

**Step 8: Answer the CEO.** "Not yet across the board, but yes for wholesale traders. We should focus there, re-survey in a quarter, and only then scale ad spend."

## Going deeper: nuances and trade-offs

### 1. Fit is a spectrum, and you can slide back

Thinking of PMF as a switch ("we've got it!") leads to two errors: celebrating too early and scaling too fast. First Round's framework explicitly treats fit as levels you climb and can fall back down ([Levels of PMF](https://pmf.firstround.com/levels)). In practice, experienced PMs talk about fit *per segment*, *per use case* and *at a level*: "strong fit with wholesale traders on GST filing; weak fit with retail shops".

### 2. B2C vs B2B: different signals

- **Consumer products** have many users, so retention curves and survey scores are statistically meaningful. Frequency matters a lot: a weekly-use product should show weekly habits.
- **B2B products** may have 20 customers, not 20,000. Curves are noisy. Look instead at renewals, expansion to new teams, net revenue retention, how fast deals close, and whether customers would introduce you to peers. The buyer and the user may be different people, so check both: the buyer renews, but users decide whether it spreads.

### 3. Marketplaces need fit on both sides

A marketplace has to fit buyers *and* sellers (or riders and drivers, students and tutors). Often one side is harder. Many marketplaces find fit first in one city or one category, where both sides are dense enough for matches to happen fast. Measure repeat rate on both sides separately. Meesho's zero-commission model for sellers (this chapter's case) suggests how a pricing choice on one side can help unlock fit on the other.

### 4. Subsidised fit isn't fit

India's consumer internet has many examples of growth that looked like fit but was paid for with discounts, cashback and free delivery. When the subsidy stopped, usage fell. The test: **would users keep coming if you removed the incentive?** Ways to check:

- Compare retention of users acquired with and without discounts.
- Run a holdout where a small group sees no discount for a month.
- Track contribution margin per order alongside growth.

Discounts aren't wrong. They can speed up the learning or the network effect. But they make the PMF signal noisy, so measure around them.

### 5. Survey pitfalls

The Ellis survey is useful but easy to misuse:

- **Who you ask changes the answer.** Surveying only your happiest power users inflates the score; surveying everyone who ever signed up deflates it. State who you surveyed.
- **Small samples bounce around.** With 30 responses, one or two answers swing the score by several points. Treat small-sample scores as rough.
- **Feelings aren't behaviour.** People can say "very disappointed" and still churn. Always pair the survey with retention.
- **Don't ask leading questions first.** Put the PMF question before any questions that remind users how great a feature is.

### 6. PMF collapse: when AI resets expectations

Brian Balfour's [Four Fits framework, refreshed in September 2025](https://blog.brianbalfour.com/p/the-four-fits-a-growth-framework), argues that growth needs four fits working together: **product-market, product-channel, channel-model and model-market**. He uses Chegg as the example of PMF collapse, noting the company's value fell from $1.2 billion in January 2024 to $150 million by October 2024.

The lesson for PMs isn't "AI will kill everything". It's that fit has to be re-checked when the alternatives change. Ask regularly: *what would a new user compare us with today?* If the answer has shifted from "our competitor" to "a free AI assistant", your fit is being re-tested, whether or not your own metrics have moved yet.

### 7. AI products: tourists and the glass slipper

AI products often get a burst of curious sign-ups who leave within a few months. a16z's Santiago Rodriguez and Alex Immerman call them "AI tourists" and suggest measuring retention from month 3 rather than month 0, since curves usually begin to flatten around then ([Retention Is All You Need, September 2025](https://a16z.com/ai-retention-benchmarks/)). For AI products, the "fit" question becomes: do users who get past the tourist phase build a habit? See [B3.2](../../part-b/03-quality/02-ai-product-metrics-and-production-monitoring.md) for how to monitor that, and this chapter's research box for newer findings.

### 8. After fit: the other fits

Fit with the market isn't the end. To grow, you also need a channel that reaches your segment cheaply, a business model that works through that channel, and a market big enough for your model. Balfour's point is that these four fits depend on each other: change your segment, and your channel and pricing may need to change too ([Four Fits](https://blog.brianbalfour.com/p/the-four-fits-a-growth-framework)). Growth loops and go-to-market are covered in [A10.1](../10-growth-and-go-to-market/01-go-to-market-strategy.md) and [A10.2](../10-growth-and-go-to-market/02-product-led-growth-and-growth-loops.md).

## Real-world examples (2023 onwards)

!!! example "Chegg, May 2023 onwards: strong fit, collapsing fast"
    Chegg, the US homework-help subscription service, had a long-established business with students. On 1 May 2023, its CEO Dan Rosensweig told investors that student interest in ChatGPT had spiked from March. "We now believe it's having an impact on our new customer growth rate," he said. Chegg cut its revenue guidance, and its shares were down about 48% in trading the next day ([CNBC, 2 May 2023](https://www.cnbc.com/2023/05/02/chegg-drops-more-than-40percent-after-saying-chatgpt-is-killing-its-business.html)). Chegg announced an AI product of its own, CheggMate, built with OpenAI. Brian Balfour later used Chegg as his main example of PMF collapse, noting its value had fallen from $1.2 billion in January 2024 to $150 million by October 2024 ([Four Fits, 2025](https://blog.brianbalfour.com/p/the-four-fits-a-growth-framework)).

    **PM lesson:** Chegg's product didn't get worse. The alternative got dramatically better and free. Fit is relative to what customers can get elsewhere, so watch what new users compare you with, not just your own retention. Notice also that the first warning sign was in *new* customer growth, a leading indicator, before existing subscribers left.

!!! example "Meesho, January 2024: fit with a segment others under-served"
    In January 2024, [TechCrunch reported](https://techcrunch.com/2024/01/24/meesho-gmv-tops-5b-app-grows-faster-than-flipkart-amazon-india), citing an AllianceBernstein analysis, that Meesho had reached a gross merchandise value run-rate of over $5 billion. Its app users grew 32% year on year in December 2023, faster than Flipkart (21%) and Amazon (13%). Over half of its sales came from Tier 2 and smaller cities. Repeat customers stood at 85%, and the article said zero seller commissions seemed to be driving rapid adoption.

    **PM lesson:** Meesho didn't try to out-Amazon Amazon for metro shoppers. It found fit with a specific segment (value-seeking shoppers in smaller towns) and made one side of its marketplace (sellers) easier to win with a zero-commission model. High repeat rates, not just user growth, are what make this look like fit rather than bought growth. Treat the figures as an analyst's estimates, as reported.

## Common mistakes

!!! warning "Watch out for"
    - **Asking "do we have fit?" about everyone.** Fit lives in a segment. Average scores hide it.
    - **Scaling before the retention curve flattens.** You pay to fill a leaky bucket.
    - **Treating sign-ups or downloads as fit.** They measure curiosity, not need.
    - **Mistaking subsidised growth for fit.** Check what happens without the discount.
    - **Using only the survey.** Pair what people say with what they do (retention) and pay (revenue).
    - **Only changing the product.** Persona, problem and promise are often cheaper levers.
    - **Declaring fit once and never re-checking.** New technology or competitors can reset expectations.
    - **Listening equally to all feedback.** Users who wouldn't miss you shouldn't steer the roadmap.

## Common questions

**How many users do I need before measuring PMF?**
Enough to see a pattern. Survey scores with under about 40 responses swing a lot, and retention curves need several monthly cohorts. Before that, rely on interviews and watching a handful of users closely.

**Is 40% "very disappointed" a hard rule?**
No. It's a benchmark from Sean Ellis's experience with startups, not a scientific threshold. Use it as a guide, and look at the trend and the best segment's score.

**Can a B2B product with only 10 customers have fit?**
Yes, at an early level. Look for customers who use it every week, renew, expand to other teams, and refer peers. First Round's framework starts with three to five customers at Level 1.

**What's the difference between PMF and product-led growth?**
PMF is whether a segment needs your product. Product-led growth is one way of distributing it, letting the product itself drive sign-ups and upgrades ([A10.2](../10-growth-and-go-to-market/02-product-led-growth-and-growth-loops.md)). You need fit first; PLG on a product without fit just spreads churn faster.

**Does a big company's new feature need PMF?**
Yes, in a smaller form. A new feature inside a successful app still needs a segment that keeps using it. Existing traffic can hide weak fit, because people try anything shown on a busy home screen.

**Who owns PMF in a company?**
Early on, the founders and the whole team. In a larger company, the PM of a new product or feature owns finding fit for it, with design, engineering and research as partners ([A0.2](../00-the-pm-role/02-product-teams-the-trio-empowered-vs-feature-team.md)).

## In the interview

!!! question "In the interview"
    **How it's tested:** "How would you know if [product] has product-market fit?", "Our sign-ups are growing but revenue isn't. What's going on?", or as part of a strategy question: "Should we scale this product or keep iterating?"

    **Sample question:** *"You're the PM for a new quick-recipe video feature in a grocery app. Leadership wants to know if it has product-market fit. How would you find out?"*

    **Outline of a strong answer:**

    1. **Define the segment and job:** e.g. working parents planning weeknight dinners who want a recipe that turns into a cart.
    2. **Behaviour first:** weekly retention of users who watched at least one recipe, by monthly cohort. Does it flatten? And do recipe watchers add items to cart more often than similar non-watchers?
    3. **Survey second:** the Ellis question to recent active users, sliced by segment, with the three open questions.
    4. **Money third:** incremental grocery orders and basket value from recipe users, against the cost of producing videos.
    5. **Watch for false signals:** placement on the home screen inflating views; discounts tied to recipes.
    6. **Decision rule:** if one segment shows a flattening curve and 40%+ very disappointed, focus there and iterate; if no segment does, change the persona, problem or promise before adding features.

    Interviewers listen for: a specific segment, behaviour before opinion, at least one money signal, and a clear decision at the end.

## Research happening now

!!! info "Research happening now"
    - **The "glass slipper" effect in AI retention (a16z, December 2025).** Malika Aubakirova of a16z [analysed OpenRouter usage data](https://a16z.com/the-cinderella-glass-slipper-effect-retention-rules-in-the-ai-era/) and found that some AI models' earliest user cohorts retained unusually well: they had found a tight fit between a hard, high-value need and what the model did. Later cohorts, arriving once the model was no longer the newest, churned faster. For example, she reports roughly 40% of Claude 4 Sonnet's May 2025 cohort still active by month 4. *Status: industry analysis of usage data, not peer-reviewed; the author notes it doesn't hold for every product.*
    - **AI-native products retain worse than other software, so far (ChartMogul, December 2025).** Kyle Poyar's [analysis of about 3,500 software companies](https://chartmogul.com/reports/saas-retention-the-ai-churn-wave/) found median gross revenue retention for AI-native companies of 40%, versus higher figures for B2B SaaS. AI-native products priced above $250 a month retained far better (70% GRR) than those under $50 (23%). *Status: industry report; the author calls the data "directional rather than statistically bulletproof" because some groups are small.*

## Try it yourself (25 minutes)

Pick a product you use, or one you work on. Write down:

1. The **one segment** you think it fits best, described as specifically as the examples in section 3.
2. What its **retention curve** would need to look like to show fit, and at what natural frequency (daily, weekly, monthly).
3. The **Ellis question** plus three open questions you'd send, and who exactly you'd send them to.
4. One **money signal** that would show the fit is efficient.
5. One thing that could cause **PMF collapse** for this product in the next two years.

??? success "Check your answer"
    For a food delivery app's "office lunch" feature, a good answer might look like this:

    1. **Segment:** office workers in Bengaluru tech parks who order lunch 3+ times a week.
    2. **Retention:** weekly cohort curve that flattens by week 4, measured on lunch orders (Monday–Friday, 11 am–3 pm).
    3. **Survey:** "How would you feel if you could no longer use office lunch?" plus: who benefits most, main benefit, how to improve it. Sent to users with at least two office-lunch orders in the last two weeks.
    4. **Money:** contribution margin per lunch order positive without a discount code.
    5. **Collapse risk:** company cafeterias offering subsidised ordering, or a return to remote work cutting the segment.

    Check that your segment is narrow enough that you could find 20 of these people this week, and that your retention measure matches how often the product is naturally used.

## How this connects

- [A8.5 Funnels, cohorts and retention curves](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md): how to build and read the retention curves that show fit.
- [A3.3 Positioning](../03-market-research/03-positioning.md): choosing the segment and promise, two of the four levers.
- [A8.4 Lean Analytics: One Metric That Matters and stages](../08-product-metrics/04-lean-analytics-one-metric-that-matters-and-stage.md): which metric to focus on before and after fit.
- [A2.3 Assumption testing, prototypes and MVPs](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md): how to learn before you have enough users to measure fit.
- [B5.2 AI-native strategy and moats](../../part-b/05-strategy-and-business/02-ai-native-strategy-and-moats.md): why fit can collapse when models change, and how to defend it.

## Go deeper

- **Essay:** [Marc Andreessen, "The only thing that matters" (2007)](https://web.stanford.edu/class/ee204/ProductMarketFit.html). The original essay that popularised PMF and its "market matters most" argument.
- **Article:** [Rahul Vohra, How Superhuman built an engine to find product-market fit](https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit) (First Round Review, 2018). The step-by-step engine, with real scores.
- **Framework:** [First Round: Levels of PMF](https://pmf.firstround.com/levels). Four levels, three dimensions and the 4Ps; best for B2B.
- **Article:** [First Round Review: How to measure product-market fit](https://review.firstround.com/how-to-measure-product-market-fit/) (2024). A practical round-up of founders' measurement methods.
- **Article:** [Brian Balfour, The Four Fits](https://blog.brianbalfour.com/p/the-four-fits-a-growth-framework) (2025). Why product, channel, model and market must fit together, refreshed for AI.
- **Podcast:** [Reforge Unsolicited Feedback: Product-market fit collapse](https://www.reforge.com/podcast/unsolicited-feedback/product-market-fit-collapse) (January 2025). How AI can undo fit even for strong products.
- **Article:** [a16z: Retention Is All You Need](https://a16z.com/ai-retention-benchmarks/) (2025). How to read retention, and fit, for AI products.

## Key takeaways

- PMF is **a good market plus a product that satisfies it**, shown by pull: users stay, pay and recommend.
- Fit lives in a **specific segment**. Slice every signal by segment before judging.
- The strongest signal is a **retention curve that flattens**. Add the **Ellis survey** for who and why, and **money signals** for efficiency.
- You can change four levers: **persona, problem, promise and product**. The first three are often cheapest.
- Use Superhuman's engine: segment, learn what fans love, spend **half the roadmap** on that and half on what holds others back, then re-measure.
- **Subsidised growth isn't fit.** Check what happens without the incentive.
- **Fit can collapse** when alternatives change. Keep re-checking, especially as AI resets expectations.

## Updates

*No updates yet.*
