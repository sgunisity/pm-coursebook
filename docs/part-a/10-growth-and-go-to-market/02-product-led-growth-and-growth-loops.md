---
id: A10.2
title: "Product-led growth and growth loops"
last_reviewed: 2026-12-09
---

# A10.2 Product-led growth and growth loops

## In one line

Product-led growth means the product itself does most of the work of winning, converting and expanding customers, and a growth loop is the engine inside it: each new user's actions bring in, or bring back, the next user.

## Why this matters

Most products don't fail because they're bad. They fail because each new customer costs more to win than they're worth. Product-led growth and loops are how good products grow without spending their way there. As a PM you'll be asked: "How does this feature help us grow?" This chapter gives you a precise answer instead of "it'll go viral".

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Product-led growth (PLG)** | A go-to-market approach where users find, try, buy and spread the product mostly by using it, with little or no sales help. |
| **Self-serve** | A customer can sign up, start and pay without talking to anyone. |
| **Freemium** | A free-forever plan with limits, plus paid plans above it. |
| **Free trial** | Full or premium access for a set time (often 7–30 days), after which you pay or lose access. |
| **Reverse trial** | Every new user starts on a premium trial, then drops to the free plan if they don't pay. |
| **Growth loop** | A closed cycle where what users do creates the input for the next round of users. |
| **Viral coefficient (K)** | How many new active users each active user brings in, on average, per loop cycle. |
| **Cycle time** | How long one trip round the loop takes. |
| **PQL (product-qualified lead)** | A user or account whose behaviour in the product shows they're ready to buy or upgrade. |
| **Time to value** | How long it takes a new user to get their first real benefit. |

## The idea, simply

!!! tip "Analogy: the pani puri stall vs the wedding caterer"
    A wedding caterer grows through **sales**. Someone books a tasting, negotiates a menu and signs a contract. Every new customer needs a meeting.

    A good pani puri stall grows through the **product**. You try one plate for ₹40 without asking anyone. If it's great, you come back. Your friends see the crowd, ask where you ate, and come too. The stall never "sells". The product does the selling, and each happy customer brings the next one.

    Product-led growth is building the pani puri stall version of your software. A growth loop is the "friends see the crowd and come too" part, designed on purpose.

### 1. What product-led growth actually is

In a **sales-led** company, a salesperson is the main path to a customer. Marketing creates leads, sales runs demos, and the customer signs a contract before using the product properly.

In a **product-led** company, the product is the main path. Users find it, try it for free, get value, pay for it and invite others, mostly without speaking to anyone. Sales still exists in many PLG companies, but it joins later, for bigger accounts.

The term "product-led growth" was coined at the venture firm OpenView by partner Blake Bartlett ([interview on Growth Unhinged](https://www.growthunhinged.com/p/inventing-product-led-growth), 2022). Wes Bush's book [*Product-Led Growth*](https://productled.com/book) (2019) turned it into a playbook for software teams.

| | Sales-led | Product-led |
|---|---|---|
| First contact | Demo, sales call | Sign-up page, app store, a shared link |
| Who decides first | Buyer (manager, IT, finance) | User (the person doing the work) |
| When value appears | After the contract | Before any payment |
| What a "lead" is | Someone who filled a form | Someone who used the product in a telling way (a PQL) |
| Main cost | Sales salaries, long cycles | Free users, engineering on onboarding |
| Classic examples | Enterprise ERP, core banking | Canva, Slack, Notion, Cursor |

**Why it works:** the cheapest way to convince someone is to let them experience the value. A demo shows value. A free plan *delivers* it. And because the user decides first, the product spreads bottom-up: one designer uses a tool, then her team does, then the company buys it.

**How to recognise it:** a public pricing page, a "Start free" button, no "Contact sales" wall before you can try, in-product upgrade prompts, and team invites built into the core workflow.

A10.1 introduced PLG as one of five go-to-market motions ([A10.1](01-go-to-market-strategy.md)). This chapter goes inside it.

### 2. The four conditions PLG needs

PLG isn't a choice you can make for any product. It works when four things are true:

| Condition | Question to ask | Fits PLG | Fights PLG |
|---|---|---|---|
| **Fast time to value** | Can a new user get a real result in minutes or a day? | Designing a poster in Canva | A core banking system needing 6 months of set-up |
| **The user can start alone** | Can one person use it without IT, data migration or approvals? | A note-taking app | Payroll software that needs every employee's data |
| **Low price to start** | Can someone pay on a card or UPI without a purchase order? | ₹500/month plans | ₹50 lakh annual licences |
| **Value grows with use or sharing** | Does using it more, or with others, make it better? | Shared docs, design files | A one-off compliance report |

If two or more of these fail, a pure PLG motion usually struggles. That's when companies choose **product-led sales**: free self-serve use at the bottom, with a sales team that follows the signals up to bigger deals ([A10.1](01-go-to-market-strategy.md)).

### 3. The free door: freemium, free trial or reverse trial

Every PLG product needs a free way in. There are three main designs, and the choice changes everything downstream.

| Model | How it works | Strength | Weakness | Good fit |
|---|---|---|---|---|
| **Freemium** | Free forever with limits; pay for more | Biggest top of funnel; free users can spread it | Many never pay; free users cost money to serve | Products with network or sharing effects (Canva, Zoom) |
| **Free trial** | Premium for N days, then pay or lose access | Higher conversion; clear deadline | Fewer sign-ups; lost users can't spread it | Products whose value is clear within days |
| **Free trial with card upfront** | Trial needs a card or UPI mandate; auto-charges unless cancelled | Highest conversion of sign-ups | Far fewer sign-ups; can feel like a trap | Products with strong intent traffic |
| **Reverse trial** | Everyone starts on premium; if they don't pay, they move to free | Users feel premium value, but don't vanish | More complex to build and explain | Products with a strong free plan *and* clear premium features |

Elena Verna, a growth leader who was working at Dropbox when she wrote it, describes the reverse trial as starting every sign-up on a trial, usually without a card, then moving non-payers to a freemium plan ([Elena's Growth Scoop, April 2024](https://www.elenaverna.com/p/reverse-trials-examples)). She lists Canva, Asana, Notion and Airtable as using versions of it.

**What the numbers say.** A January 2026 survey of 200 B2B software products by Kyle Poyar, ChartMogul and ProductLed found a median free-to-paid conversion of 8%. Trials that required a card converted about 30% of sign-ups, more than five times trials that didn't. But freemium drew twice as many sign-ups per website visitor, so the gap in *paying customers per 1,000 visitors* was much smaller than the gap in conversion rate ([ChartMogul conversion report, Feb 2026](https://chartmogul.com/reports/saas-conversion-report/)).

**The lesson:** never compare free models by conversion rate alone. Compare **paying customers per 1,000 visitors**, and then their retention.

### 4. From funnel to loop

You met the funnel in [A8.3](../08-product-metrics/03-aarrr-and-google-s-heart-framework.md) and [A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md): visitors → sign-ups → activated → paying. A funnel is one-directional. You pour people in at the top, and some drip out at the bottom. To grow, you pour more in, usually with money.

A **loop** bends the bottom of the funnel back to the top. What users do at the end of their journey becomes the input that brings in the next users.

In 2018, Brian Balfour, Casey Winters, Kevin Kwok and Andrew Chen published "Growth loops are the new funnels" on Reforge ([article](https://www.reforge.com/blog/growth-loops)). They argued that:

- funnels split teams by stage, so marketing can bring in low-quality users who hurt retention
- funnels don't compound, but loops reinvest their output into the next cycle
- loops tie product, channel and money together, so they're specific to a company and hard to copy
- the fastest-growing products usually run on one or two strong loops, not many weak ones

Their Pinterest example: a user saves a pin, Pinterest turns saved pins into pages that search engines find, searchers land on those pages and sign up, and they save more pins.

```mermaid
flowchart LR
    A["New user<br/>signs up"] --> B["Gets value<br/>(activates)"]
    B --> C["Creates or shares<br/>something"]
    C --> D["Others see it<br/>(search, link, invite)"]
    D --> A
```
<p class="caption">Every growth loop has this shape: the user's output becomes the next user's way in. Ask what each arrow depends on, and which arrow is weakest.</p>

### 5. The main types of growth loop

Loops differ in **who** does the work of bringing the next user, and **what** carries the message.

| Loop type | How it turns | Examples | What makes it strong |
|---|---|---|---|
| **Viral: invite** | Users invite others because the product works better together | Slack, Google Docs sharing, splitting a bill on a UPI app | Inviting is part of the job, not a favour |
| **Viral: exposure** | Using the product shows it to others | "Sent from my iPhone", a Canva design, a payment link | The output travels to people like the user |
| **Content: user-generated (UGC)** | Users create content that search or social spreads | Pinterest, Quora, Stack Overflow, Zomato reviews | Content answers questions people search for |
| **Content: company-generated (SEO)** | The company builds pages, often from product data, that bring searchers in | Stock pages on investing apps, job pages on job sites | Thousands of useful, unique pages |
| **Paid** | Revenue from users funds ads that bring more users | Most D2C brands, gaming apps | Payback period shorter than cash runway |
| **Sales** | Revenue funds salespeople who win more accounts | Enterprise SaaS | Deal size large enough to pay for a sales team |
| **Referral (incentivised)** | Users are paid or rewarded to bring others | ₹100 for both on a payments app, free months | Reward tied to the *new* user's value, not just sign-up |

Notice that "viral" doesn't mean a funny video. It means **using the product puts it in front of new people**. The best viral loops are invisible: the user is just doing their job.

### 6. Measuring a loop: K and cycle time

Two numbers describe how strong a loop is.

**The viral coefficient (K)** is the number of new *active* users that each active user brings in per cycle. You calculate it by multiplying the steps:

> K = invites (or exposures) per user × % who accept or click × % who activate

| Step | Example value |
|---|---|
| Exposures per active user per month | 20 people see a shared design |
| % who click through | 5% |
| % of clickers who sign up and activate | 20% |
| **K** | 20 × 0.05 × 0.20 = **0.2** |

**Cycle time** is how long one turn takes. A loop with K = 0.5 that turns every 2 days beats a loop with K = 0.8 that turns every 2 months.

**K above 1 is rare.** It means every user brings more than one more, so growth explodes without any other input. Very few products sustain it. **K below 1 is still valuable**: it *amplifies* every other channel. If K = 0.3, each 100 users you acquire through ads bring about 30 more, who bring 9 more, and so on. In total that's about 143 users, or 100 ÷ (1 − 0.3). Your effective cost per user falls by about 30%.

| K | 100 paid users become… | Effective discount on acquisition cost |
|---|---|---|
| 0.1 | ~111 | ~10% |
| 0.3 | ~143 | ~30% |
| 0.5 | 200 | 50% |
| 0.8 | 500 | 80% |

### 7. Activation is the hinge

Every loop passes through **activation**: the moment a new user gets real value ([A8.3](../08-product-metrics/03-aarrr-and-google-s-heart-framework.md)). A user who never activates never creates, shares or invites, so they never turn the loop.

That's why PLG teams obsess over **time to value**. Each extra minute, form field or set-up step before the first "aha" leaks users out of every loop at once. Practical moves:

| Slow version | Faster version |
|---|---|
| Blank canvas after sign-up | Templates or sample data on the first screen |
| Long sign-up form | Sign in with Google or phone OTP; ask the rest later |
| "Invite your team" before any value | Invite prompt after the first success ("Share this with your team?") |
| Tour of every feature | One guided task that ends in a real result |
| Email verification before use | Let them use it first; verify before sharing or paying |

### 8. Where PLG and loops come from, and how to spot them

PLG grew from three trends: cloud software anyone could sign up for, users (not IT) choosing their own tools, and cheaper ways to pay online. Loops come from older ideas in viral marketing and network effects. Andrew Chen's [*The Cold Start Problem*](https://a16z.com/books/the-cold-start-problem/) (2021) explains how products with network effects get their first users and then grow.

To spot a product's loop, ask three questions:

1. **Where do most new users come from?** (Check the "how did you hear about us" data and the sign-up source.)
2. **What did an existing user do that caused it?** (Shared a file, posted content, sent an invoice.)
3. **What would make them do more of that, naturally?**

If the honest answer to question 1 is "ads", the product has a paid loop. That's fine, but it's not product-led.

## Frameworks

### Framework 1: The PLG readiness check

**Source:** drawn from Wes Bush's [*Product-Led Growth*](https://productled.com/book) (2019) and OpenView's work on PLG ([Growth Unhinged interview](https://www.growthunhinged.com/p/inventing-product-led-growth)). The four conditions in section 2 are this book's summary, not a single author's checklist.

**Steps:**

1. **Score the four conditions** (fast time to value, user can start alone, low price to start, value grows with use) from 1 to 5.
2. **Pick the free door** (freemium, trial, card-upfront trial or reverse trial) using section 3.
3. **Define activation and time to value.** Write the one action that predicts retention, and how long it takes today.
4. **Define the PQL.** Which in-product behaviour shows a user or account is ready to pay or to talk to sales? (For example: "3+ teammates invited and 10+ documents created in 14 days".)
5. **Decide where humans help.** Support chat, onboarding calls for big accounts, or sales for teams above a size.

**When to use:** new products deciding how to go to market; sales-led products adding a self-serve tier.

**When not to:** high-trust, high-price, heavily regulated products (core banking, hospital systems), or products where one user can't get value alone. Forcing PLG there produces many free sign-ups and no revenue.

### Framework 2: Growth loop mapping

**Source:** Balfour, Winters, Kwok and Chen, "[Growth loops are the new funnels](https://www.reforge.com/blog/growth-loops)" (Reforge, 2018).

**Steps:**

1. **Name the input.** Who enters the loop? (A new sign-up, a returning user.)
2. **Name the action.** What does the user do that creates output? (Shares a design, sends an invoice, writes a review.)
3. **Name the output and channel.** What carries it to new people? (A link, a search result, a notification.)
4. **Name the re-entry.** How does someone seeing the output become a new input?
5. **Put a number on every arrow,** and multiply to get K. Measure cycle time.
6. **Find the weakest arrow.** That's your roadmap. Improving a 3% step to 6% doubles K.
7. **Add guardrails.** For every loop, ask how it could annoy, spam or mislead the people it reaches.

**When to use:** planning growth work, reviewing whether a feature has a growth role, writing a growth strategy.

**When not to:** before product-market fit ([A4.4](../04-strategy-and-vision/04-product-market-fit.md)). A loop amplifies whatever the product is. If users don't retain, a stronger loop just churns more people faster.

## Diagram

![A funnel on the left that ends in paying users, and a loop on the right where active users' outputs bring in new users](../../assets/A10.2/funnel-vs-loop.svg)
<p class="caption">A funnel needs a fresh push at the top every month. A loop feeds its own top: notice that the loop's strength depends on the weakest of its four arrows.</p>

## Worked example

You're the PM for **BillJaldi**, an invoicing app for small Indian businesses: it creates GST invoices and sends them on WhatsApp with a "pay by UPI" link. Your goal for the next two quarters: grow active sellers (businesses that send at least one invoice a month) without raising the ad budget.

**Step 1: Is PLG a fit?**

| Condition | Score (1–5) | Why |
|---|---|---|
| Fast time to value | 5 | First invoice in under 5 minutes |
| User can start alone | 5 | One shop owner, no IT |
| Low price to start | 4 | Free plan; paid plan ₹299/month |
| Value grows with use | 3 | Reports and reminders improve with history |

Strong fit. The free door is **freemium** (up to 20 invoices a month free), because every invoice a free user sends reaches new people.

**Step 2: Map the loop.** Every invoice goes to a buyer. Many buyers are businesses too. If they like the invoice, some create their own.

```mermaid
flowchart LR
    A["Seller activates<br/>(sends first invoice)"] --> B["Invoices reach<br/>buyers on WhatsApp"]
    B --> C["Buyer opens invoice<br/>and sees footer link"]
    C --> D["Buyer who is also<br/>a business signs up"]
    D --> A
```
<p class="caption">An exposure loop: the product's output (an invoice) is the message. The seller doesn't have to recommend anything.</p>

**Step 3: Put numbers on each arrow** (from last month's data, 10,000 active sellers).

| Step | Today | Running total |
|---|---|---|
| Unique buyers reached per seller per month | 20 | 200,000 buyers |
| % who open the invoice link | 60% | 120,000 |
| % of openers who issue invoices themselves | 30% | 36,000 |
| % who click "Make your own free invoice" | 8% | 2,880 |
| % who sign up | 40% | 1,152 |
| % who activate (send an invoice in 7 days) | 50% | **576 new active sellers** |

K = 576 ÷ 10,000 = **0.058 per month**. Each 100 sellers bring about 6 more a month. Paid ads bring 500 more a month, and 4% of sellers churn each month.

**Step 4: Find the weakest arrows and plan fixes.**

| Arrow | Idea | Expected change | Why it should work |
|---|---|---|---|
| Open rate | Add a one-tap "Pay ₹X by UPI" button in the WhatsApp message | 60% → 75% | Buyers open invoices they can pay instantly |
| CTA click | Personalise the footer: "Raju Traders made this in 2 minutes. Make yours free." | 8% → 12% | Social proof from someone they know |
| Sign-up | Pre-fill the new user's business name from their GSTIN; phone OTP only | 40% → 55% | Removes the slowest form fields |

Activation stays at 50% for now.

New K = 200,000 × 0.75 × 0.30 × 0.12 × 0.55 × 0.50 ÷ 10,000 = **0.149 per month**.

**Step 5: What is it worth?** Same ad budget and churn in both scenarios.

| | K = 0.058 (today) | K = 0.149 (after fixes) |
|---|---|---|
| Active sellers after 6 months | ~14,200 | ~22,500 |
| Active sellers after 12 months | ~18,900 | ~45,700 |
| Sellers brought in by the loop over 12 months | ~9,600 | ~40,600 |

At a paid cost of about ₹1,500 per activated seller, the extra 31,000 loop sellers are worth roughly **₹4.6 crore** of ad spend you didn't need. Even in month one, the gain is about 900 sellers, or ₹13.5 lakh.

**Be honest about the limits.** This simple model assumes buyers keep being new people. In reality buyers overlap and the loop saturates in a town after a while, so treat the 12-month number as an upper bound. Re-measure K monthly.

**Step 6: Guardrails.**

- **Buyer complaints and WhatsApp blocks per 1,000 invoices.** If the footer feels like an ad, buyers block sellers, and sellers leave.
- **UPI payment success rate.** A broken pay button damages the seller's reputation.
- **Seller opt-out of the footer.** Paid plans can remove it; track how many free sellers ask to.

**Step 7: The PQL and the paid plan.** Free sellers who hit 15+ invoices in a month (near the 20 limit) and have 2+ staff logins are PQLs. Show them an in-app upgrade offer, and have the support team call sellers with 5+ staff.

## Going deeper: nuances and trade-offs

### 1. PLG doesn't mean "no sales"

Most large PLG companies end up hybrid. Self-serve wins individuals and small teams, while a sales team handles large companies that need security reviews, invoices, contracts and custom terms. This is called **product-led sales**. The product creates the leads (PQLs), and salespeople help the biggest accounts expand. The trap is adding sales too early, before self-serve works, or too late, after big customers have churned waiting for a contract.

### 2. Free users cost real money, especially for AI products

A freemium plan for a notes app costs very little to serve. A freemium plan for an AI product can cost real money per question, because each answer uses paid compute ([B5.1](../../part-b/05-strategy-and-business/01-ai-pricing-and-unit-economics.md)). AI products often use tighter free limits, credits that reset each month, or a cheaper model on the free tier. When you design a free plan, write down the **cost per free active user per month** next to the conversion rate.

### 3. User vs buyer: the B2B gap

In B2B, the person who loves the product (the user) often isn't the person who pays (the buyer). PLG wins the user, but someone still has to convince finance, IT and legal. Strong PLG products add **buyer features** in paid tiers: admin controls, single sign-on (SSO, logging in with the company's account), audit logs and invoices with GST details. These rarely help users, but they unblock the purchase.

### 4. Loops decay, so plan the next one

Loops weaken over time. Email invites become spam, search engines change their rules, and app stores restrict referral rewards. Incentives get gamed. Fast-growing companies usually layer loops: a viral loop early, a content or SEO loop as content builds up, and a sales or paid loop once revenue can fund it. Review each loop's K every quarter, like any other metric ([A8.1](../08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md)).

### 5. Incentivised referrals can buy the wrong users

"Get ₹100 for each friend" works, but it attracts people who want the ₹100. A user can install three competing apps, collect each reward and stay with none of them. Your sign-up count rises while your active base doesn't. Guard against it:

- reward a *value action* by the new user (first real transaction), not the sign-up
- cap rewards per referrer
- compare the 90-day retention of referred users with organic users
- watch for fraud rings (many accounts on one device)

### 6. Network effects vs loops

A **network effect** means the product gets more valuable to each user as more people use it (a messaging app is useless if your friends aren't on it). A **loop** is how new users arrive. They often go together but aren't the same. A design tool's export watermark is a loop with no network effect. A marketplace has a network effect but may grow through a paid loop. Network effects also bring the **cold start problem**: the product is weak until enough people join, so early teams must seed one small network at a time (one college, one city, one team), as Andrew Chen describes in [*The Cold Start Problem*](https://a16z.com/books/the-cold-start-problem/).

### 7. PLG in India

India has several things that help PLG and a few that hurt it.

- **Helps:** UPI and UPI AutoPay make small payments easy; WhatsApp sharing is an exposure channel almost everyone uses; huge numbers of developers, freelancers and small businesses.
- **Hurts:** lower willingness to pay for software, especially among small businesses; many buyers want to talk to a person before paying; English-only onboarding leaves out most users.
- **What works:** vernacular (local-language) onboarding, WhatsApp-native flows, assisted onboarding by phone for small businesses at scale, and pricing in rupees with monthly or quarterly plans ([A10.3](03-pricing-and-monetisation.md)).

### 8. Dark patterns and trust

Some growth tactics cross a line: pre-ticked contact uploads, "your friend is waiting" messages the friend never sent, trials that are hard to cancel. India's consumer regulator listed practices such as **basket sneaking, subscription traps and disguised ads** as dark patterns in its 2023 guidelines ([A1.4](../01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md)). Beyond the law, trust is the fuel of every loop. A user who feels tricked never shares again.

## Real-world examples (2023 onwards)

!!! example "Cursor (Anysphere), 2024–2025: individual developers as the loop"
    Cursor is an AI code editor. TechCrunch reported its annual recurring revenue (ARR) at about $4 million in April 2024, and revenue of about $4 million a *month* by October 2024. Cursor had a free tier and a two-week trial, then paid plans at $20 or $40 a month ([TechCrunch, Dec 2024](https://techcrunch.com/2024/12/19/in-just-4-months-ai-coding-assistant-cursor-raised-another-100m-at-a-2-5b-valuation-led-by-thrive-sources-say/)). Citing Bloomberg, Entrepreneur reported that Cursor passed $100 million ARR in January 2025 "without spending a dime on marketing", crossed a million users in March 2025, and earned almost all its revenue from about 360,000 individual subscribers rather than enterprise deals ([Entrepreneur, April 2025](https://entrepreneur.com/business-news/26b-ai-startup-didnt-market-ai-gained-a-million-users/489789)).

    **PM lesson:** all four PLG conditions were present. Time to value was minutes, because the editor looked like the one developers already used. One developer could start alone. The price was a personal card payment. And developers talk to each other constantly. The product was the go-to-market. Note what the sources *don't* show: we don't know Cursor's free-to-paid conversion or retention, so treat "no marketing" as the company's framing, not a full explanation.

!!! example "Groww, 2025: an organic content and trust loop in Indian investing"
    In November 2025, investing app Groww listed on Indian stock exchanges. Outlook Business reported that, according to the company, Groww's **organic user acquisition has stayed above 80%** for the past few years, and that it cut its cost of growth by almost half between FY23 and FY25. The article describes a content loop that began with answers on Quora and blogs, and a **product-led SEO** loop: templated pages for thousands of stocks and funds that bring searchers into the product. By September 2025, Groww had 26.3% of new demat users, compared with 15.6% for Zerodha ([Outlook Business, Dec 2025](https://www.outlookbusiness.com/amp/story/magazine/how-groww-became-indias-most-profitable-new-age-company-to-go-public)).

    **PM lesson:** a loop doesn't have to be "viral". Groww's loop runs through search: product data becomes useful pages, pages bring in first-time investors, and their activity justifies more pages. In a trust-heavy category like money, simple design and plain-language content are part of the loop, because people only share and return to products they trust. The 80% figure is company-reported, so read it as a strong signal, not an audited number.

## Common mistakes

!!! warning "Watch out for"
    - **Calling any free plan "PLG".** If users can't get real value alone and fast, a free plan just creates unpaid sign-ups.
    - **Building loops before product-market fit.** A loop amplifies whatever you have, including churn.
    - **Comparing free models on conversion rate alone.** Compare paying customers per 1,000 visitors, and their retention.
    - **Counting sign-ups, not activated users, in K.** Invites that never activate don't turn the loop.
    - **Asking for invites before the user has seen value.** The "invite your team" screen on day one is mostly skipped.
    - **Rewarding referral sign-ups instead of value actions.** You'll pay for people who never stay.
    - **Ignoring the cost of free users,** especially in AI products where each free answer costs money.
    - **Forgetting the buyer.** Users love the product, but no one can buy it without SSO, GST invoices or an admin panel.

## Common questions

**Is product-led growth only for B2B software?**
No. The term came from B2B software, but consumer products have always grown through the product: games, social apps, payments. The ideas (fast time to value, self-serve, loops) apply everywhere. "PLG" as a go-to-market label is mostly used in B2B.

**What's a good free-to-paid conversion rate?**
It depends on the model. A 2026 survey found a median of 8% across B2B products, with card-required trials near 30% and freemium lower ([ChartMogul](https://chartmogul.com/reports/saas-conversion-report/)). Compare against your own model and price, not a single benchmark.

**Do we need K above 1 to grow?**
No. K above 1 is rare and usually short-lived. A K of 0.2–0.5 still cuts your effective acquisition cost by 20–50%, which is often the difference between a business that works and one that doesn't.

**Who owns the growth loop: the growth team or the core product team?**
Usually both. The growth team owns the loop's metrics and experiments. Core product teams own the features the loop runs through (sharing, templates, invites). Agree on K and its arrows as shared metrics, or teams will optimise their own step at the others' expense.

**When should a PLG company hire salespeople?**
When PQLs show accounts that are bigger than self-serve can serve well: many seats, security questions, requests for invoices or contracts. Start with one or two people helping PQLs expand, not a cold-calling team.

## In the interview

!!! question "In the interview"
    **How it's tested:** growth questions ("How would you grow X?"), metric questions ("Sign-ups are up but revenue is flat, why?") and strategy questions ("Should this product be product-led or sales-led?").

    **Sample question:** *"You're the PM for a free resume-builder app. How would you design a growth loop for it?"*

    **Outline of a strong answer:**

    1. **Clarify the goal and stage:** grow active users who download or share a resume, and check that retention is healthy first.
    2. **Map the user's output:** a finished resume that goes to recruiters, friends and job portals.
    3. **Propose a loop:** an exposure loop (a small "Made with…" link on shared resume pages) plus a content loop (public example resumes by job title that search engines find).
    4. **Put numbers on arrows:** shares per user, % of viewers who click, % who build a resume; multiply to get K and estimate cycle time.
    5. **Name the weakest arrow and two experiments** to fix it.
    6. **Add guardrails:** recruiters' perception of the watermark, privacy of public resumes, spam.
    7. **Say how you'd measure it:** K by cohort, and the 30-day retention of loop-acquired vs ad-acquired users.

    Interviewers listen for a closed loop (not a list of channels), numbers on each step, and awareness of the people the loop touches.

## Research happening now

!!! info "Research happening now"
    - **Freemium vs trial conversion, 2026 survey (ChartMogul, ProductLed, Kyle Poyar).** Published February 2026, from 200 B2B software products surveyed in January 2026. It found a median free-to-paid conversion of 8%, much higher conversion for card-required trials, and more sign-ups for freemium, so paying customers per visitor were closer than conversion rates suggest ([report](https://chartmogul.com/reports/saas-conversion-report/)). *Status: self-reported survey, not peer-reviewed; small sample.*
    - **Reverse trials spreading.** Growth practitioners such as Elena Verna are documenting how companies like Canva, Asana, Notion and Airtable combine trials and free plans ([April 2024 post, updated 2026](https://www.elenaverna.com/p/reverse-trials-examples)). *Status: practitioner observation; little public data on conversion uplift yet.*

## Try it yourself (25 minutes)

Pick a product you use that grew without heavy advertising (for example a UPI app, Canva, a note-taking app or a fantasy sports app).

1. Write its loop as four boxes: input → action → output and channel → re-entry.
2. Guess a number for each arrow, and multiply to estimate K.
3. Name the weakest arrow and suggest one change to strengthen it.
4. Name one guardrail metric for the people the loop reaches.

??? success "Check your answer"
    For a shared-design tool like Canva, a good answer might be:

    - **Input:** a new user signs up.
    - **Action:** designs a poster from a template and shares an editable link with a teammate.
    - **Output and channel:** the teammate opens the link and sees the editor.
    - **Re-entry:** to edit, the teammate signs up.
    - **Numbers:** 3 shares per active user per month × 50% opened × 30% sign up and activate = K of about 0.45.
    - **Weakest arrow:** sign-up after opening. Let the teammate make a small edit before signing up.
    - **Guardrail:** % of shared links reported as spam, or recipients who unsubscribe.

    Check that your loop is closed (the output really brings a *new* person in), that you multiplied, not added, and that your guardrail protects the person receiving the output.

## How this connects

- [A10.1 Go-to-market strategy](01-go-to-market-strategy.md): PLG is one of the five GTM motions; this chapter goes inside it.
- [A10.3 Pricing and monetisation](03-pricing-and-monetisation.md): the free door and paid tiers are pricing decisions.
- [A10.4 Retention and engagement](04-retention-and-engagement.md): loops only compound if users stay.
- [A8.3 AARRR and HEART](../08-product-metrics/03-aarrr-and-google-s-heart-framework.md): the funnel view that loops build on, and where activation is defined.
- [A4.4 Product-market fit](../04-strategy-and-vision/04-product-market-fit.md): check fit before amplifying with a loop.

## Go deeper

- **Book:** [*Product-Led Growth*](https://productled.com/book) by Wes Bush (2019). A practical playbook for choosing a free model and designing self-serve onboarding.
- **Book:** [*The Cold Start Problem*](https://a16z.com/books/the-cold-start-problem/) by Andrew Chen (2021). How network-effect products get started and keep growing.
- **Article:** [Growth loops are the new funnels](https://www.reforge.com/blog/growth-loops) (Reforge, 2018) by Brian Balfour, Casey Winters, Kevin Kwok and Andrew Chen. The original argument for loops over funnels.
- **Article:** [Inventing product-led growth](https://www.growthunhinged.com/p/inventing-product-led-growth) (Growth Unhinged, 2022). Kyle Poyar interviews Blake Bartlett on where the term came from (partly paywalled).
- **Article:** [Reverse trials examples](https://www.elenaverna.com/p/reverse-trials-examples) by Elena Verna (2024). Screens and set-ups from companies mixing trials and free plans.
- **Report:** [ChartMogul SaaS conversion report](https://chartmogul.com/reports/saas-conversion-report/) (2026). Benchmarks for freemium and trial conversion.
- **Article:** [What is a good free-to-paid conversion rate?](https://www.lennysnewsletter.com/p/what-is-good-free-to-paid-conversion) by Kyle Poyar and Lenny Rachitsky (2023). Earlier benchmarks to compare with (partly paywalled).

## Key takeaways

- **PLG makes the product the main path** to finding, trying, buying and spreading. It needs fast time to value, a user who can start alone, a low price to start and value that grows with use.
- **Choose the free door deliberately:** freemium, trial, card-upfront trial or reverse trial. Compare them on paying customers per 1,000 visitors, not conversion rate alone.
- **A loop bends the funnel back on itself:** users' output brings in the next users. Map it as input → action → output → re-entry.
- **Measure K and cycle time.** Multiply the arrows; fix the weakest one. K below 1 still cuts acquisition cost.
- **Activation is the hinge** of every loop. Shorten time to value first.
- **Loops amplify what you have.** Build them after product-market fit, add guardrails for the people they reach, and expect them to decay.

## Updates

*No updates yet.*
