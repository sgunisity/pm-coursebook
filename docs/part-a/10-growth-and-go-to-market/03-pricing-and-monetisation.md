---
id: A10.3
title: "Pricing and monetisation"
last_reviewed: 2026-12-09
---

# A10.3 Pricing and monetisation

## In one line

Price is set between what it costs you and what it's worth to the customer, and good monetisation means charging the right people, for the right unit of value, in a way they find fair.

## Why this matters

Pricing is the fastest lever on a company's profit, and one of the least practised. A better price usually adds no extra cost, so a small gain in price can add more profit than the same gain in users, with no extra servers or salespeople. As a PM you'll design free and paid tiers, decide what's in each, run price tests and explain price changes to users. Getting it wrong is costly in both directions. Too low and you leave money behind and can't fund the product. Too high, or unfair, and users leave and tell others.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Monetisation model** | *How* a product makes money: subscription, transaction fee, ads, usage, one-time purchase, or a mix. |
| **Willingness to pay (WTP)** | The most a customer would pay for something before walking away. |
| **Value-based pricing** | Setting the price from the value the customer gets, not from your cost. |
| **Value metric (pricing unit)** | The unit you charge per: per seat, per order, per GB, per minute, per invoice. |
| **Packaging** | Which features and limits go into which plan. |
| **Good–better–best** | Three tiers, each a clear step up, so customers pick the one that fits. |
| **Anchoring** | People judge a price against the first number they see. |
| **Price elasticity** | How much demand changes when the price changes. |
| **ARPU** | Average revenue per user: total revenue ÷ users, over a period. |
| **Take rate** | The share of each transaction a marketplace keeps as its fee. |

## The idea, simply

!!! tip "Analogy: the chai stall that sells three cup sizes"
    A chai stall near a college sells a small cup for ₹10, a regular for ₹15 and a large kulhad for ₹25. The tea costs the owner maybe ₹5 a cup. He didn't pick ₹15 because of his costs. He picked it because students happily pay it, and the shop across the road charges ₹15 too.

    The three sizes do quiet work. The student counting coins buys small. Most people buy regular. The group celebrating a result buys the kulhad. One product, three prices, and each customer chooses the price that matches what it's worth *to them*.

    That's most of pricing: know your cost floor, know the customer's value ceiling, look at the alternatives, and offer a few well-designed choices in between.

### 1. The price corridor: cost, competitors and value

There are three ways to set a price. Good PMs use all three, as boundaries.

| Approach | How it works | What it tells you | Danger if used alone |
|---|---|---|---|
| **Cost-plus** | Cost + a margin | The **floor**: below this you lose money on every sale | Ignores what customers would pay; leaves money behind |
| **Competitor-based** | Price near the alternatives | The **reference** customers will compare with | Copies a rival's mistakes; ignores your differences |
| **Value-based** | Price from the value the customer gets | The **ceiling**: above this, no one buys | Hard to measure; needs research |

The right price sits in the corridor between your cost floor and the customer's value ceiling. Where exactly depends on your goals (grow fast or earn margin), your alternatives and your positioning ([A3.3](../03-market-research/03-positioning.md)).

**Why value-based pricing works:** customers don't care what your product costs you. They care what it does for them compared with their next best option. If your invoicing app saves a shop owner 5 hours a month and his time is worth ₹200 an hour, the value is about ₹1,000 a month. Charging ₹300 a month feels like a bargain, even if it costs you ₹20 to serve.

### 2. Monetisation models: how the money flows

Before "how much", decide "for what" and "from whom".

| Model | How it works | Examples | Fits when… |
|---|---|---|---|
| **Subscription** | Fixed fee per month or year | Netflix, Spotify, most SaaS | Value is ongoing and predictable |
| **Transaction fee / take rate** | % or flat fee per transaction | Food delivery commissions, payment gateways | You sit in the middle of a payment |
| **Usage-based** | Pay per unit used | Cloud storage, AI APIs, SMS | Use varies a lot between customers |
| **Advertising** | Free to users; advertisers pay | YouTube, search, news apps | Huge audience, frequent use |
| **One-time purchase** | Pay once | Games, some desktop software | Value is delivered once |
| **Freemium + paid tiers** | Free base; pay for more | Canva, Zoom | Free users help growth ([A10.2](02-product-led-growth-and-growth-loops.md)) |
| **Hybrid** | A base fee plus usage, or subscription plus ads | Streaming plans with ads; SaaS with seats plus credits | Customers differ a lot in size or use |

Many Indian consumer apps combine models. A food delivery app may take a commission from restaurants, charge customers a delivery and platform fee, sell a membership, and earn from ads on its home screen. Each stream has a different payer and a different risk.

### 3. The value metric: what you charge per

The **value metric** is the unit your price grows with. It's often the most important pricing decision, because it decides who pays more as they get more value.

| Product | Weak value metric | Stronger value metric | Why stronger |
|---|---|---|---|
| Invoicing app | Per user login | Per invoice sent (above a free limit) | Grows with the shop's business |
| Email marketing tool | Flat fee | Per 1,000 contacts | Big senders get more value and pay more |
| Video meetings | Per feature | Per host | The host is the one getting the value |
| AI writing tool | Per seat, unlimited | Seat plus monthly credits | Heavy users cost more to serve and pay more |

A good value metric has four traits:

1. **It tracks value:** customers who get more value use more of it.
2. **It's easy to understand and predict:** the customer can guess next month's bill.
3. **It grows with the customer:** revenue expands as they succeed, without a new sale.
4. **It covers your cost:** especially for AI features, where each use costs you money ([B5.1](../../part-b/05-strategy-and-business/01-ai-pricing-and-unit-economics.md)).

### 4. Packaging: good–better–best

Most products sell a few **tiers**. The classic shape is three: a basic plan, a middle plan most people should choose, and a premium plan.

| | Good (Basic) | Better (Plus) | Best (Pro) |
|---|---|---|---|
| Who it's for | Price-sensitive, light users | The typical customer | Power users, teams |
| What's in it | Core job only | Core job + time savers | Everything + admin, priority support |
| Its job in the line-up | Lowers the entry barrier | Where most revenue comes from | Captures high WTP; makes "Better" look reasonable |

**Fences** are what separate the tiers: usage limits, features, support level, number of seats, or ads vs no ads. A good fence is something heavy users truly value and light users truly don't need.

**How to recognise good packaging:** each tier has a clear "who it's for" in one line, most paying customers choose the tier you designed for them, and customers rarely ask "which plan do I need?".

### 5. Pricing psychology: how people actually judge a price

People don't judge prices like calculators. A few well-studied effects matter in product work:

| Effect | What it means | In practice | Use it honestly by… |
|---|---|---|---|
| **Anchoring** | The first number seen shapes what feels expensive | Showing the Pro plan first makes Plus feel cheaper | Anchoring on real value ("saves 5 hours a month") |
| **Decoy effect** | A clearly worse option makes a nearby option look better | A print-only plan priced like print + web | Making sure every option is genuinely sensible for someone |
| **Charm pricing** | ₹199 feels much less than ₹200 | Common in Indian consumer apps | Not hiding the real total with add-ons |
| **Framing** | "₹5 a day" feels smaller than "₹1,800 a year" | Annual plans shown as a monthly figure | Showing the full amount charged, clearly |
| **Loss aversion** | Losing something hurts more than gaining it pleases | Reverse trials: users don't want to lose premium | Easy downgrade and cancel |

Behavioural economist Dan Ariely made the decoy effect famous in his book *Predictably Irrational* (2008) with an experiment on MIT students choosing a magazine subscription ([summary by Sketchplanations](https://www.sketchplanations.com/the-decoy-price)). Offered web-only at $59 and web-plus-print at $125, 32% chose web-plus-print. When a print-only option was added at the *same* $125, nobody chose it, but 84% now chose web-plus-print. The useless option made the bundle look like a bargain.

The line between psychology and manipulation is fairness. Showing a lower price that grows at checkout (**drip pricing**) is listed as a dark pattern in India's 2023 consumer guidelines ([A1.4](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md)).

### 6. Measuring willingness to pay

You can't ask "what would you pay?" and trust the answer. People say low numbers to get a deal, or high numbers to be polite. Use methods that are harder to fool, and prefer behaviour over opinion ([A1.2](../01-understanding-users-user-sense/02-user-research-methods-and-interviews.md)).

| Method | How it works | Strength | Weakness |
|---|---|---|---|
| **Van Westendorp price sensitivity meter** | Four questions: too cheap, a bargain, getting expensive, too expensive | Fast; gives an acceptable range | Stated, not real, behaviour |
| **Gabor–Granger** | "Would you buy at ₹X?" at different prices | Gives a rough demand curve | People over-state "yes" |
| **Conjoint analysis** | Users choose between bundles of features and prices | Shows how much each feature is worth | Needs a specialist and a big sample |
| **Interviews about past spend** | "What do you pay today for this job? What did you try?" | Grounded in real money | Small samples |
| **Price tests (A/B or market tests)** | Real users see different prices | Real behaviour | Fairness and trust risks; needs care ([A9.1](../09-experimentation/01-a-b-testing-basics.md)) |
| **Fake door or pre-orders** | Show a price; count clicks or deposits | Cheap; real intent | Can annoy users if overused ([A2.3](../02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)) |

Dutch economist Peter van Westendorp introduced the price sensitivity meter in 1976 ([background](https://en.wikipedia.org/wiki/Van_Westendorp%27s_Price_Sensitivity_Meter)). You plot how many people find each price "too cheap" or "too expensive", and the crossing points give a range of acceptable prices. It tells you a *range*, not the best price. It doesn't predict how many people will buy.

### 7. Price changes: raising, cutting and grandfathering

Prices aren't set once. Costs rise, the product improves, and you learn more about value. Three things make price changes go well:

- **Lead with value.** Announce what's improved, then the new price. Never raise prices on a product that's getting worse.
- **Decide on grandfathering.** Do existing customers keep the old price for a while? Grandfathering builds trust but delays revenue and creates many legacy plans.
- **Give notice and an exit.** Tell people before the charge changes, and make downgrading or cancelling easy.

Cutting prices is harder to undo than it looks. Customers anchor on the new low price, and raising it back later feels like a loss.

### 8. Where these ideas come from

Value-based pricing comes from decades of economics and marketing research. For product teams, the most influential modern book is [*Monetizing Innovation*](https://oreilly.com/library/view/monetizing-innovation/9781119240860) (2016) by Madhavan Ramanujam and Georg Tacke of the consulting firm Simon-Kucher. Its core idea, explained in their subtitle, is to "design the product around the price". Talk about willingness to pay *before* you build, then decide features and packaging from what customers value, instead of building first and pricing at the end.

## Frameworks

### Framework 1: Design the product around the price

**Source:** Madhavan Ramanujam and Georg Tacke, [*Monetizing Innovation*](https://oreilly.com/library/view/monetizing-innovation/9781119240860) (Wiley, 2016). The steps below are this book's summary of their approach, in our own words.

**Steps:**

1. **Have the willingness-to-pay conversation early,** during discovery, not after launch. Ask about current spend, alternatives and what would make it worth more.
2. **Segment by value and WTP,** not just demographics. "Job seekers with an interview next week" and "students practising slowly" value the same app differently.
3. **Package for each segment.** Decide what each tier includes, and which features are *leaders* (why people buy), *fillers* (nice extras) and *killers* (features that put people off paying).
4. **Choose the monetisation model and value metric** (sections 2 and 3).
5. **Set prices inside the corridor** using WTP research, cost floor and alternatives.
6. **Test with real behaviour** before rolling out widely.
7. **Communicate value,** then price, and plan how you'll change prices later.

**When to use:** new products, new paid tiers, AI features with real costs, and annual pricing reviews.

**When not to:** very early products still searching for any value ([A4.4](../04-strategy-and-vision/04-product-market-fit.md)). There, charging *something* simple to learn whether people pay at all is more useful than a perfect tier design.

### Framework 2: Van Westendorp price sensitivity meter

**Source:** introduced by Dutch economist Peter van Westendorp in 1976 ([background](https://en.wikipedia.org/wiki/Van_Westendorp%27s_Price_Sensitivity_Meter)).

**Steps:**

1. **Describe the product clearly** to people in your target segment (ideally people who've used it).
2. **Ask four questions:** at what price would it be *so cheap you'd doubt its quality*? *A bargain*? *Getting expensive, but you'd still consider it*? *Too expensive to consider*?
3. **Plot the answers** as four cumulative curves (the share of people at each price).
4. **Read the crossings:** the range between the "too cheap / getting expensive" crossing and the "too expensive / bargain" crossing is the acceptable range.
5. **Narrow it with real behaviour,** such as a price test or pre-orders.

**When to use:** early, to find a sensible range for a new product or tier; to compare segments.

**When not to:** as the final answer. It measures stated opinions, gives no demand curve and doesn't account for competitors on the page.

## Diagram

![A horizontal corridor with cost floor on the left, competitor reference in the middle and customer value ceiling on the right, with three tiers placed inside](../../assets/A10.3/price-corridor.svg)
<p class="caption">Your price lives between the cost floor and the value ceiling. Notice that each tier sits at a different point in the corridor, because each serves a segment with a different value ceiling.</p>

## Worked example

You're the PM for **BolBuddy**, an app where users practise spoken English with an AI voice tutor, mostly to prepare for job interviews. It has 200,000 monthly active users. Today there's one paid plan: **₹99 a month, unlimited practice**. About 3.5% of monthly active users pay. Finance has flagged that heavy users cost more to serve than they pay.

**Step 1: Understand the value.** In 20 interviews, users who got jobs said the app helped them feel confident in interviews. Many had looked at local spoken-English classes, which they said cost ₹2,000–₹4,000 a month. Value is high, especially for people with an interview coming up.

**Step 2: Find the cost floor.** Each minute of AI voice practice costs about ₹0.50 in model and speech costs. Payment and app-store fees take about 15% of the price.

| User type | Practice minutes / month | AI cost / month |
|---|---|---|
| Light | 20 | ₹10 |
| Typical | 60 | ₹30 |
| Heavy (top 10%) | 300 | ₹150 |

A heavy user on the ₹99 unlimited plan pays ₹84 after fees and costs ₹150. You lose ₹66 on each of them every month.

**Step 3: Measure WTP.** A Van Westendorp survey of 600 active free users gives:

| Crossing point | Price |
|---|---|
| Lower end of acceptable range | ₹99 |
| Optimal price point | ₹149 |
| Indifference point | ₹179 |
| Upper end of acceptable range | ₹249 |

So ₹99 sits at the very bottom of what users find acceptable.

**Step 4: Choose the value metric.** Minutes of AI speaking practice per month. It tracks value (more practice, more confidence) and cost (more minutes, more compute).

**Step 5: Package good–better–best.**

| | Free | Plus | Pro |
|---|---|---|---|
| Who it's for | Trying it out | Steady practice | Interview next week |
| AI practice | 15 min / month | 120 min / month | 400 min / month |
| Extras | Basic feedback | Detailed pronunciation feedback | Mock interviews by role, progress report |
| Price | ₹0 | **₹149 or ₹199 (to test)** | ₹349 |
| Annual option | — | ₹1,199 a year (about ₹100 a month) | ₹2,799 a year |

Pro anchors the page and serves the high-WTP "interview next week" segment. Plus is the target tier.

**Step 6: Test the Plus price.** New users are randomly shown ₹149 or ₹199 for 4 weeks ([A9.1](../09-experimentation/01-a-b-testing-basics.md)). Results per 100,000 monthly active users:

| | Plus at ₹149 | Plus at ₹199 |
|---|---|---|
| Paid conversion | 3.0% (3,000 users) | 2.4% (2,400 users) |
| Month-1 revenue | ₹4.47 lakh | ₹4.78 lakh |
| Contribution per user per month (price × 0.85 − ₹20 AI cost) | ₹106.65 | ₹149.15 |
| Month-1 contribution | ₹3.20 lakh | ₹3.58 lakh |
| Monthly churn (cancellations) | 30% | 36% |
| Lifetime contribution per subscriber (contribution ÷ churn) | ₹356 | ₹414 |
| **Lifetime contribution per 100,000 users** | **₹10.7 lakh** | **₹9.9 lakh** |

₹199 wins on the first month's revenue. But more people cancel at ₹199, so ₹149 wins on lifetime value, and it also gives you 600 more paying users who refer friends. The difference is small (about 7%), so look at the confidence interval before deciding ([A9.2](../09-experimentation/02-statistics-in-plain-english.md)). You choose **₹149**, and plan to push annual plans to reduce churn.

**Step 7: What is it worth?** Compare with today's ₹99 unlimited plan, where the typical user costs ₹30:

| | Today (₹99 unlimited) | New (Plus ₹149) |
|---|---|---|
| Paying users per 100,000 MAU | 3,500 | 3,000 |
| Contribution per user per month | ₹54 | ₹107 |
| Monthly churn | 30% | 30% |
| Lifetime contribution per 100,000 MAU | ~₹6.3 lakh | ~₹10.7 lakh |

That's about **70% more lifetime contribution** from the same users, before counting Pro. Across 200,000 users, it's roughly ₹8.8 lakh more per monthly cohort. Heavy users now move to Pro or stay within limits, so no tier loses money.

**Step 8: Guardrails and fairness.**

- **Free-user activation and referrals:** the free tier shrank from unlimited trial to 15 minutes; check that new users still reach their first "aha".
- **Refund requests and 1-star reviews mentioning price.**
- **Existing ₹99 subscribers:** grandfather them for 6 months with a clear notice, then offer Plus at an introductory price.
- **Test fairness:** when the test ends, move everyone who paid ₹199 to ₹149 and refund or credit the difference.

## Going deeper: nuances and trade-offs

### 1. Elasticity: why the "highest revenue" price isn't always highest

Revenue is price × number of buyers. When demand is **elastic**, a small price rise loses many buyers, so revenue falls. When it's **inelastic**, people keep buying, so revenue rises. Elasticity is low when the product is essential, has few alternatives or is costly to switch away from. It's high for nice-to-haves with many substitutes. The worked example shows a subtler point: the first month's elasticity can differ from long-run elasticity, because price also changes who stays.

### 2. B2B pricing: list price is only the start

In B2B, the price on the website is often the beginning of a negotiation. Key habits:

- **Discount discipline:** set rules for who can approve what discount, or sales teams will give away margin to close deals.
- **Annual contracts:** customers pay upfront for a discount, which helps cash flow and reduces churn.
- **Expansion revenue:** a good value metric lets accounts pay more as they grow, without a new sale. "Not enough expansion revenue" was the most-cited pricing problem in a 2026 survey of over 230 B2B software and AI companies ([Growth Unhinged, May 2026](https://www.growthunhinged.com/p/the-state-of-b2b-monetization-in-2026)).
- **Procurement:** large buyers want predictable bills; pure usage pricing can scare them, so offer commitments or caps.

### 3. Marketplaces: who pays, and how much

A marketplace has two sides, and it must decide who pays. Food delivery apps charge restaurants a commission and customers delivery and platform fees. Ride-hailing apps traditionally took a commission from drivers, while some Indian apps have moved to driver subscriptions instead ([A3.2](../03-market-research/02-competitive-analysis.md)). The usual rule is to charge the side that gets more value and is less likely to leave, and to subsidise the side that's harder to attract. Push the take rate too high and the supply side leaves, or takes customers off the platform.

### 4. Pricing in India

- **Small price points and short durations.** Like shampoo sachets, many Indian apps sell daily, weekly or quarterly plans so the upfront amount stays small. JioHotstar's 2025 entry plan was priced per three months ([case below](#real-world-examples-2023-onwards)).
- **Recurring payments.** UPI AutoPay mandates make subscriptions easier than they were with cards alone. Still, many users prefer to pay manually each time, so annual plans and reminders matter.
- **Regional pricing.** Global companies increasingly design India-specific plans, such as ChatGPT Go, which launched first in India (case below). Indian SaaS companies selling abroad do the opposite: they price in dollars for global customers.
- **Ad-supported tiers.** A low price with ads, or free with ads, reaches users who won't pay at all.
- **Tax and display.** Show the price the customer will actually pay, including GST, from the first screen. Hidden extras are drip pricing.

### 5. AI products: when every use costs money

Traditional software costs almost nothing per extra use, so unlimited plans were safe. AI features cost money every time they run, and a few heavy users can cost more than they pay, as in the worked example. That's why AI products often use usage limits, credits, "fair use" caps or hybrid plans. In a May 2026 survey, 37% of B2B software and AI companies used hybrid pricing, up from 25% a year earlier, and 29% used AI credits ([Growth Unhinged](https://www.growthunhinged.com/p/the-state-of-b2b-monetization-in-2026)). Part B covers this in depth ([B5.1](../../part-b/05-strategy-and-business/01-ai-pricing-and-unit-economics.md)).

### 6. Discounts and promotions train your customers

Frequent discounts teach users to wait for the next sale. First-order coupons can attract people who leave once the coupon is used. Before running a promotion, decide what you want to learn or achieve, and measure the **90-day retention of discounted cohorts** against full-price ones. A good discount buys a habit, not just a transaction.

### 7. Free is a price too

Free has a cost (serving free users) and a benefit (growth, data, network effects, future upgrades). A free plan or long free promotion is a pricing decision with a payback, not a gift. Ask: what does each free user cost per month, what share will ever pay, and what do free users bring through loops ([A10.2](02-product-led-growth-and-growth-loops.md))? Giving a paid plan away free for a long period also resets the anchor. Users may see the "real" price as zero.

### 8. Fairness and dynamic pricing

**Dynamic pricing** changes prices with demand (surge pricing at peak hours). **Personalised pricing** shows different people different prices. Both can be efficient, and both can feel unfair if users can't understand them. Good practice:

- clear rules ("prices rise when demand is high") rather than hidden ones
- never price on sensitive traits
- caps in emergencies
- the same rules for everyone in a test, and an honest fix when tests end

Regulators in India and elsewhere watch hidden charges closely, and users talk. The trust you lose with an unfair price costs more than the margin you gain.

## Real-world examples (2023 onwards)

!!! example "JioHotstar, February 2025: from free IPL to a ₹149 entry plan"
    JioCinema streamed IPL matches free after winning the digital rights from 2023. When JioCinema and Disney+ Hotstar merged into **JioHotstar** on 14 February 2025, the new app launched with paid plans starting at **₹149 for three months**, and reports said fans could watch only a few minutes of an IPL match for free ([Free Press Journal, Feb 2025](https://www.freepressjournal.in/sports/ipl-2025-streaming-no-longer-free-on-jiohotstar-after-jiocinema-disney-hotstar-merger-subscription-plans-revealed); [Business Today](https://www.businesstoday.in/technology/news/story/jiohotstar-officially-launched-see-plans-and-other-details-464616-2025-02-14)). By June 2025, news reports said JioHotstar had reached about 300 million subscriptions, up from about 50 million in February, with the IPL as a major driver ([Angel One summary of reports, June 2025](https://www.angelone.in/news/market-updates/jiohotstar-inches-closer-to-netflix-as-subscriber-count-reaches-300-million)).

    **PM lesson:** moving from free to paid is easiest when the content is "must-have" (live cricket), and the price is a small, short-duration amount. ₹149 for three months works out to under ₹2 a day. Note what we don't know: the subscription numbers come from news reports, not audited filings, and they don't show how many people paid ₹149 directly.

!!! example "ChatGPT Go, August–November 2025: an India-first price tier, then free"
    On 18 August 2025, OpenAI launched **ChatGPT Go** in India at **₹399 a month**, between the free plan and ChatGPT Plus at ₹1,999. Go offered about 10 times the free plan's message, image and file-upload limits, and could be paid through UPI. OpenAI's head of ChatGPT said affordability had been "a key ask from users" ([TechCrunch, Aug 2025](https://techcrunch.com/2025/08/18/openai-launches-a-sub-5-chatgpt-plan-in-india)). Ten weeks later, OpenAI announced that users in India who signed up during a promotion starting 4 November 2025 would get ChatGPT Go **free for a year**. Rivals had made similar moves: Perplexity offered free Pro through Airtel, and Google offered a free year of AI Pro to students in India ([TechCrunch, Oct 2025](https://techcrunch.com/2025/10/27/openai-offers-free-chatgpt-go-for-one-year-to-all-users-in-india)).

    **PM lesson:** this shows three pricing tools at once: a **middle tier** fenced by usage limits, **local pricing and payment** (rupees and UPI), and **free as a competitive weapon** in a market rivals were also subsidising. It also shows the anchoring risk from section 7 of "Going deeper": after a free year, users may see ₹399 as a price rise rather than a fair price. Whether users convert after the promotion is still unknown.

## Common mistakes

!!! warning "Watch out for"
    - **Pricing from cost alone.** You'll leave money on the table when value is high, and lose money when costs grow with use.
    - **Copying a competitor's price** without knowing their costs, segment or strategy.
    - **Asking "what would you pay?"** and trusting the answer. Use structured methods and real behaviour.
    - **Unlimited plans for products with real per-use costs,** especially AI. A few heavy users will cost more than they pay.
    - **Too many tiers or confusing fences.** If users can't pick a plan in 10 seconds, they often pick none.
    - **Judging a price test on first-month revenue alone.** Check churn and lifetime value.
    - **Hidden fees and hard-to-cancel subscriptions.** Short-term gain, long-term distrust, and in India, dark-pattern rules.
    - **Pricing at the end,** after the product is built, instead of during discovery.

## Common questions

**Should a new product start cheap and raise prices later?**
Often it's the other way round. Raising prices later is hard, because users anchor on the first price. It's usually easier to start at a fair value-based price and offer launch discounts with a clear end date.

**How often should we change prices?**
Review pricing and packaging at least once a year, and whenever costs or the product change a lot. In a 2026 survey, three in four B2B software companies said they'd changed pricing or packaging in the past year ([Growth Unhinged](https://www.growthunhinged.com/p/the-state-of-b2b-monetization-in-2026)).

**Is it ethical to A/B test prices?**
It can be, with care: test on new users rather than raising prices for existing ones, keep tests short, never use sensitive traits, and fix the difference for people who paid more when the test ends. Some teams test packaging or discounts instead of the headline price.

**Who owns pricing: product, marketing or finance?**
Usually it's shared. Product owns packaging and the value metric, finance owns margins and forecasts, and marketing or sales owns how it's communicated. Big pricing decisions usually need sign-off from leadership.

**Monthly or annual plans?**
Offer both. Annual plans cut churn and bring cash upfront; monthly plans lower the barrier. There's no standard size for the annual discount, so test two or three levels with your users and compare 12-month revenue, not just uptake.

## In the interview

!!! question "In the interview"
    **How it's tested:** "How would you price X?", "Should we launch a premium tier?", and metric questions such as "Revenue rose but paying users fell, what happened?"

    **Sample question:** *"How would you price a new premium plan for a food delivery app?"*

    **Outline of a strong answer:**

    1. **Clarify the goal:** more order frequency, more profit per order, or locking in loyal users against competitors?
    2. **Segment users:** frequent orderers who pay many delivery fees vs occasional users.
    3. **Find the value:** how much do frequent users spend on delivery fees per month? That's the value ceiling for a delivery-fee waiver.
    4. **Find the cost floor:** the fees you give up, plus the cost of extra orders.
    5. **Pick a value metric and package:** free delivery above a minimum order, extra discounts, priority support; maybe two tiers.
    6. **Set a price in the corridor** and test it: membership uptake, order frequency of members vs similar non-members, and profit per member.
    7. **Add guardrails:** restaurant margins, delivery times at peak, and member churn after the first month.

    Interviewers listen for value-based thinking, segments, a clear value metric and numbers checked against costs.

## Research happening now

!!! info "Research happening now"
    - **State of B2B monetisation, 2026 (Growth Unhinged, Kyle Poyar).** Published May 2026, from over 230 B2B software and AI companies surveyed in April and May 2026. Hybrid pricing was the most common model at 37%, up from 25% a year earlier; 29% used AI credits and a third planned to add them; and the median target gross margin for AI products was about 50% ([report summary](https://www.growthunhinged.com/p/the-state-of-b2b-monetization-in-2026)). *Status: industry survey, not peer-reviewed; the full report is paywalled.*
    - **Free AI plans in India.** Major AI companies are running long free promotions in India (ChatGPT Go, Perplexity with Airtel, Google AI Pro for students; see [TechCrunch, Oct 2025](https://techcrunch.com/2025/10/27/openai-offers-free-chatgpt-go-for-one-year-to-all-users-in-india)). *Status: ongoing; whether these convert to paid use after the promotions end is not yet public.*

## Try it yourself (30 minutes)

Pick a subscription app you or your friends use (music, OTT, a learning app or a SaaS tool).

1. Write its monetisation model(s) and value metric.
2. List its tiers in a good–better–best table: who each is for and what fences separate them.
3. Estimate the value ceiling for one segment: what would they do or pay without this app?
4. Suggest one change to its pricing or packaging, and how you'd test it.

??? success "Check your answer"
    For a music streaming app, a good answer might be:

    - **Model:** subscription plus an ad-supported free tier. **Value metric:** per account, with family and student variants.
    - **Tiers:** Free (ads, limited skips) for casual listeners; Individual for regular listeners; Family for households; Student at a lower price, fenced by student verification.
    - **Value ceiling:** for a daily commuter, the alternative is buying songs or tolerating ads; ad-free listening on 2 hours of commute a day is worth a lot more than the monthly fee.
    - **Change and test:** a cheaper short-duration plan for prepaid-style users, tested in one region against current plans, measuring conversion, 90-day retention and revenue per user.

    Check that your tiers serve different *segments*, that the fences are things heavy users value, and that your test measures retention, not just sign-ups.

## How this connects

- [A10.2 Product-led growth and growth loops](02-product-led-growth-and-growth-loops.md): the free door (freemium, trial, reverse trial) is a pricing decision.
- [A10.1 Go-to-market strategy](01-go-to-market-strategy.md): price shapes which GTM motion and channels you can afford.
- [B5.1 AI pricing and unit economics](../../part-b/05-strategy-and-business/01-ai-pricing-and-unit-economics.md): credits, margins and cost per task for AI products.
- [A9.1 A/B testing basics](../09-experimentation/01-a-b-testing-basics.md): how to run price and packaging tests safely.
- [A3.3 Positioning](../03-market-research/03-positioning.md): the alternatives you're compared against set the customer's reference price.

## Go deeper

- **Book:** [*Monetizing Innovation*](https://oreilly.com/library/view/monetizing-innovation/9781119240860) by Madhavan Ramanujam and Georg Tacke (2016). How to build willingness-to-pay research into product development.
- **Background:** [Van Westendorp's price sensitivity meter](https://en.wikipedia.org/wiki/Van_Westendorp%27s_Price_Sensitivity_Meter). How the four questions work and how to read the curves.
- **Explainer:** [The decoy price](https://www.sketchplanations.com/the-decoy-price) (Sketchplanations). A one-page illustration of Ariely's subscription experiment.
- **Report:** [The state of B2B monetization in 2026](https://www.growthunhinged.com/p/the-state-of-b2b-monetization-in-2026) by Kyle Poyar. Current data on hybrid, usage and AI pricing.
- **Report:** [ChartMogul SaaS conversion report](https://chartmogul.com/reports/saas-conversion-report/) (2026). How free plans and trials convert to paid.
- **News:** [OpenAI launches a sub-$5 ChatGPT plan in India](https://techcrunch.com/2025/08/18/openai-launches-a-sub-5-chatgpt-plan-in-india) (TechCrunch, 2025). A clear example of local pricing, payment and packaging.

## Key takeaways

- **Price lives in a corridor:** above your cost floor and below the customer's value ceiling, with competitors as the reference point.
- **Decide the model and value metric first:** what you charge for and who pays matters more than the exact number.
- **Package for segments:** good–better–best tiers with fences that heavy users value and light users don't need.
- **People judge prices relatively:** anchoring, decoys and framing are real. Use them honestly, never to hide the true price.
- **Measure WTP with structured methods and real behaviour,** and judge price tests on lifetime value, not first-month revenue.
- **Products with per-use costs, like AI, need limits, credits or hybrid plans** so no tier loses money.
- **Fairness is part of the price.** Clear totals, easy cancellation and honest tests protect the trust every business runs on.

## Updates

*No updates yet.*
