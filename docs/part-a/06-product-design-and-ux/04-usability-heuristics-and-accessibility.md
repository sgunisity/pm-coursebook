---
id: A6.4
title: "Usability heuristics and accessibility"
last_reviewed: 2026-12-03
---

# A6.4 Usability heuristics and accessibility

## In one line

Usability heuristics are ten tried-and-tested rules of thumb for spotting design problems quickly, and accessibility makes sure people with disabilities (and anyone in a difficult situation) can use your product at all; together they are a PM's pre-launch quality check.

## Why this matters

Most product failures aren't dramatic. They are small frictions: a button people can't find, an error message nobody understands, a one-time password that expires before a slow typist finishes, a screen a blind customer can't get past. Each one quietly drains conversion, raises support costs and erodes trust.

You won't fix these by yourself, but you decide what gets reviewed before launch, how serious each problem is, and whether it blocks release. Accessibility is also no longer optional in many places. In India, the Supreme Court said in 2025 that digital access is part of the right to life, and regulators have followed. In the EU, the European Accessibility Act now applies to many digital services. A PM who can run a quick heuristic and accessibility review catches problems in hours that would otherwise take months of complaints to surface.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Usability** | How easily people can learn a product, get their task done, avoid mistakes and recover from them. |
| **Heuristic** | A rule of thumb: a broad guideline that usually leads to a good result, not a strict law. |
| **Heuristic evaluation** | Experts independently inspect a design against a list of heuristics and log where it breaks them. |
| **Severity rating** | A 0–4 score of how bad a usability problem is, used to decide what to fix first. |
| **Accessibility (a11y)** | Designing so people with disabilities can perceive, understand, navigate and use a product. "a11y" is shorthand: a, 11 letters, y. |
| **Assistive technology** | Tools people use to access digital products: screen readers (which read the screen aloud), magnifiers, switch controls, voice control. |
| **WCAG** | Web Content Accessibility Guidelines from the W3C (the body that sets web standards). The global reference for digital accessibility. |
| **Contrast ratio** | How different text colour is from its background. WCAG asks for at least 4.5:1 for normal text. |
| **Persona spectrum** | Microsoft's idea that disability can be permanent, temporary or situational, so accessible design helps far more people than you'd expect. |

## The idea, simply

!!! tip "Analogy: inspecting a new railway station"
    Before a new railway station opens, an inspector walks through it with a checklist. Can passengers see which platform their train is on? Do the signs use words people actually use? If someone takes the wrong staircase, can they easily get back? Are the ticket machines the same as at every other station? That checklist won't catch everything, but in a single morning it finds most of the problems that would otherwise annoy thousands of travellers. That's a **heuristic evaluation**.

    Then the inspector checks for ramps, lifts, tactile paving for blind passengers, announcements on screens for deaf passengers, and ticket counters at wheelchair height. That's **accessibility**. And notice who uses the ramp in practice: wheelchair users, yes, but also parents with prams, travellers dragging heavy suitcases, a person with a sprained ankle, and delivery workers with trolleys. Design for people at the edges, and almost everyone benefits.

Let's build both ideas up.

### 1. What "usable" actually means

A product is usable when people can:

- **learn it** quickly the first time
- **do their task efficiently** once they know it
- **remember** how it works after a break
- **avoid errors**, and recover easily when they happen
- **feel satisfied**, not stressed, while using it

Each part can fail independently. A trading terminal can be efficient for experts and impossible for first-timers. A banking app can be easy to learn but punishing when you make a mistake. When you review a design, ask about all five, for *your* users.

### 2. Nielsen's 10 usability heuristics

Jakob Nielsen developed a set of heuristics with Rolf Molich in 1990, then refined them into the list of ten in 1994 by analysing 249 real usability problems. Nielsen Norman Group (NN/g) refreshed the explanations and examples in 2020, but the heuristics themselves haven't changed since 1994 ([NN/g](https://www.nngroup.com/articles/ten-usability-heuristics/)). They've lasted three decades because they describe how people think, not how screens look.

| # | Heuristic | In plain words | Typical violation → fix |
|---|---|---|---|
| 1 | **Visibility of system status** | Always tell people what's happening | UPI payment spinner with no message → "Waiting for your bank. Don't press back. We'll update you within 2 minutes." |
| 2 | **Match between system and real world** | Use the user's words and familiar order | "Beneficiary addition pending cooling period" → "For your safety, you can send money to this new payee after a short wait. Time left: 24 min" |
| 3 | **User control and freedom** | Give clear exits and undo | Item deleted from cart with no way back → "Removed. Undo" for 5 seconds |
| 4 | **Consistency and standards** | Same words and actions everywhere, and follow platform norms | "Proceed", "Continue" and "Next" used for the same action; Android back button closes the app mid-form |
| 5 | **Error prevention** | Design so mistakes are hard to make | Show the payee's registered name before money is sent; disable "Pay" until the amount is valid |
| 6 | **Recognition rather than recall** | Show options; don't make people remember | Make users retype their address → show saved addresses and recently ordered items |
| 7 | **Flexibility and efficiency of use** | Shortcuts for experts that don't confuse beginners | No "Repeat last order" for a customer who orders the same thing weekly |
| 8 | **Aesthetic and minimalist design** | Every extra element competes with what matters | Home screen with 14 promotional banners above the search bar |
| 9 | **Help users recognise, diagnose and recover from errors** | Plain-language errors that name the problem and the fix | "Error 503" → "Your bank's server is slow. Your money is safe. Try again in 2 minutes." |
| 10 | **Help and documentation** | Ideally not needed; when needed, short and in context | A 40-question FAQ page → a one-line hint next to "Which ID proof can I use?" |

**How to recognise them in the wild:** most complaints in app-store reviews and support tickets map to one of these ten. "I don't know if my payment went through" is #1. "I accidentally cancelled and couldn't undo" is #3. Tagging tickets by heuristic is a quick way to see your product's weakest areas.

### 3. Heuristic evaluation: a fast, cheap expert review

A **heuristic evaluation** is a structured way to use the ten heuristics. NN/g's current guidance ([Kate Moran and Kelley Gordon, 2023](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/?lm=slips&pt=article)) looks like this:

1. **Prepare.** Agree the scope (which tasks, which platform, which user type). Make sure evaluators know the heuristics. Pick a shared way to log issues.
2. **Evaluate independently.** Three to five people each review the design alone for about 1–2 hours. They do one pass to understand the product, then a second pass to log each problem and which heuristic it breaks. They don't see each other's notes until they finish.
3. **Consolidate.** Merge duplicates, discuss disagreements, and prioritise.

**Why several evaluators, working alone?** Any single reviewer misses many problems, and different people miss different ones. Working alone prevents the first person's opinions from shaping everyone else's.

**Severity ratings.** Nielsen's 1994 scale is still the standard ([NN/g](https://www.nngroup.com/papers/heuristic/severityrating.html)):

| Score | Meaning | Typical action |
|---|---|---|
| 0 | Not a usability problem | None |
| 1 | Cosmetic | Fix if time allows |
| 2 | Minor | Low priority |
| 3 | Major | High priority; fix soon |
| 4 | Catastrophe | Fix before release |

Severity combines three things: **frequency** (how often people hit it), **impact** (how hard it is to get past) and **persistence** (does it hurt once, or every time?). Nielsen also suggested considering market impact. He found one evaluator's severity scores unreliable and recommended averaging about three evaluators' ratings.

**What it can't do:** NN/g is explicit that heuristic evaluation can't replace research with real users. Experts guess at problems; users reveal them. Use the evaluation to clean up obvious issues cheaply, *then* test with users, so your test sessions aren't wasted on problems you could have spotted yourself.

### 4. Accessibility: who it is for (hint: more people than you think)

The World Health Organization estimates that about **1.3 billion people, roughly 1 in 6 worldwide, experience a significant disability** ([WHO fact sheet](https://www.who.int/News-Room/Fact-Sheets/Detail/Disability-and-Health)). That includes people who are blind or have low vision, deaf or hard of hearing, people with motor impairments, and people with cognitive or learning disabilities. Many more face age-related decline in vision, hearing or dexterity, which matters as India's population ages.

Microsoft's **Inclusive Design toolkit** adds a powerful idea, the **persona spectrum**: the same limitation can be **permanent, temporary or situational** ([Microsoft Inclusive Design toolkit](https://download.microsoft.com/download/b/0/d/b0d4bf87-09ce-4417-8f28-d60703d672ed/inclusive_toolkit_manual_final.pdf)).

| Ability | Permanent | Temporary | Situational |
|---|---|---|---|
| **Touch** | One arm | Arm in a cast | Holding a baby or a grocery bag |
| **See** | Blind | Eye infection or dilated pupils after an eye test | Bright sunlight on the phone screen |
| **Hear** | Deaf | Ear infection | Noisy railway platform |
| **Speak** | Non-verbal | Laryngitis | A strong accent the voice assistant wasn't trained on |

**Why this matters to a PM:** a fix designed for a small group usually helps a large one. Captions help deaf users and everyone watching videos on a crowded metro. High contrast helps low-vision users and everyone using a phone outdoors. Big tap targets help people with tremors and everyone using a phone one-handed on a moving bus.

### 5. WCAG and the four POUR principles

WCAG, published by the W3C, is the reference standard most laws point to. Its current version, **WCAG 2.2**, became a W3C Recommendation on **5 October 2023** ([W3C](https://w3.org/WAI/standards-guidelines/wcag/new-in-22/)). It has three conformance levels: **A** (minimum), **AA** (the level most laws and policies require) and **AAA** (the highest, rarely required for a whole product).

WCAG is organised under four principles, remembered as **POUR**:

| Principle | Question | Examples |
|---|---|---|
| **Perceivable** | Can everyone *sense* the content? | Text alternatives ("alt text") for images; captions for video; enough colour contrast; don't use colour alone to show meaning |
| **Operable** | Can everyone *use* the controls? | Works with a keyboard or switch; tap targets big enough; no time limits that can't be extended; no flashing content |
| **Understandable** | Can everyone *understand* it? | Clear labels; predictable behaviour; helpful error messages; the page's language is declared |
| **Robust** | Does it work with assistive technology? | Buttons and fields are coded so screen readers can announce them correctly |

WCAG 2.2 added **nine new success criteria**. Several matter directly to mobile-first products:

- **Target Size (Minimum), AA:** tap targets at least **24 × 24 CSS pixels**, with some exceptions.
- **Accessible Authentication (Minimum), AA:** don't force people to pass a memory or puzzle test to log in (like retyping a code from memory) unless there's an alternative, such as paste or a password manager.
- **Redundant Entry, A:** don't make people re-enter information they already gave in the same process.
- **Dragging Movements, AA:** anything done by dragging (like a slider) must also work with a simple tap.
- **Focus Not Obscured (Minimum), AA:** sticky headers or chat bubbles mustn't hide the item a keyboard user is on.
- **Consistent Help, A:** if help is offered, keep it in the same place on every screen.

### 6. The most common accessibility failures are boringly fixable

Every year WebAIM, a non-profit at Utah State University, scans the home pages of the top one million websites. In its 2026 report, **95.9% of home pages had detectable WCAG failures**, averaging **56.1 errors per page** ([WebAIM Million](https://webaim.org/projects/million/)). Six error types made up 96% of everything found:

| Error (share of home pages, 2026) | What it means for a user | Fix |
|---|---|---|
| Low-contrast text (83.9%) | Low-vision users and anyone in sunlight can't read it | Check colours against 4.5:1; fix in the design system once |
| Missing image alt text (53.1%) | A screen reader says "image" or a file name | Describe meaningful images; mark decorative ones as such |
| Missing form labels (51.0%) | A blind user hears "edit text" with no idea what to type | Every field gets a visible, coded label |
| Empty links (46.3%) | The screen reader announces "link" with no destination | Give icon links an accessible name ("Cart, 2 items") |
| Empty buttons (30.6%) | An icon-only button is announced as just "button" | Same: name every icon button |
| Missing document language (13.5%) | Screen readers mispronounce everything | Declare the page language (and switch it for Hindi or Tamil text) |

None of these is hard. They persist because nobody owns them. That's a product management problem as much as an engineering one.

### 7. Accessibility is now a legal and regulatory requirement

*This section is general information, not legal advice. Check with your legal team for your product and market.*

- **India.** The Rights of Persons with Disabilities Act, 2016 already set accessibility duties. In *Amar Jain v. Union of India* and *Pragya Prasun v. Union of India* (30 April 2025), the Supreme Court held that the right to digital access is part of the right to life under Article 21, and issued twenty directions to make digital KYC accessible ([LiveLaw](https://www.livelaw.in/supreme-court/right-to-digital-access-part-of-article-21-supreme-court-directs-to-make-ekyc-process-accessible-to-persons-with-disabilities-290778)). In August 2025, the Reserve Bank of India directed regulated entities to comply, including alternatives to blinking-based liveness checks and accessible formats ([Taxscan summary](https://www.taxscan.in/top-stories/rbi-directs-kyc-reforms-in-finance-sector-for-persons-with-disabilities-follows-supreme-court-mandate-in-pragya-prasun-amar-jain-1430270)). The full story is in the real-world examples below.
- **European Union.** The **European Accessibility Act** has applied since **28 June 2025**. It covers services such as e-commerce, banking and payments, passenger transport, telecoms and media, and applies to companies offering those services in the EU wherever they are based. Member States enforce it through national laws, with possible fines and product withdrawals. Some existing products and contracts have transition periods running to 2030 ([Bird & Bird](https://www.twobirds.com/en/insights/2025/eu-accessibility-deadline--the-european-accessibility-act-comes-into-force)). Indian SaaS and consumer companies with EU customers are in scope.

The practical lesson: accessibility belongs in the same lane as security and legal requirements. It's not a "nice to have" that competes with features in a scoring sheet ([A5.2](../05-roadmaps-and-prioritisation/02-prioritisation-frameworks-rice-ice-moscow-kano.md)).

## Framework: The pre-launch usability and accessibility review

This combines NN/g's heuristic evaluation method ([2023 guide](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/?lm=slips&pt=article)), Nielsen's severity scale ([1994](https://www.nngroup.com/papers/heuristic/severityrating.html)), WCAG 2.2 ([W3C, 2023](https://w3.org/WAI/standards-guidelines/wcag/new-in-22/)) and Microsoft's persona spectrum ([toolkit](https://download.microsoft.com/download/b/0/d/b0d4bf87-09ce-4417-8f28-d60703d672ed/inclusive_toolkit_manual_final.pdf)). It fits in about half a day for one flow.

**Step 1: Scope to the tasks that matter.** Pick two or three critical tasks (sign-up, pay, cancel, claim) and the platform most of your users have. Flows involving money, identity, health or consent always make the list.

**Step 2: Heuristic pass, alone.** Three to five people (a mix of PM, designer, engineer, support lead) each walk the tasks for 60–90 minutes. They log each problem, where it occurs, and which heuristic it breaks.

**Step 3: Accessibility quick pass.** One person runs five checks anyone can learn:

1. **Automated scan** with a free accessibility checker in the browser or design tool. It finds contrast, labels and missing names fast, but only some kinds of problem.
2. **Screen reader walk-through** of the key task using the phone's built-in reader (TalkBack on Android, VoiceOver on iPhone). Can you finish the task with your eyes closed?
3. **Large text and zoom.** Set the phone's font size to the largest setting, or zoom a web page to 200%. Does anything overlap, cut off or disappear?
4. **Keyboard or switch only** (for web). Can you reach and operate every control, and see where you are?
5. **Time and motion.** Any time limits (OTPs, sessions)? Any action that needs dragging, shaking, blinking or precise gestures? Is there an alternative?

**Step 4: Rate severity (0–4)** for every issue, using the average of the evaluators' scores. Tag each with its heuristic or WCAG criterion so engineers can look up the expected behaviour.

**Step 5: Triage.** Severity 4 and anything that **blocks a task for assistive-technology users** become release blockers. Severity 3 goes into the next sprint. 1–2 go to the backlog with an owner ([A5.3](../05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md)).

**Step 6: Verify with real people,** including at least one person who uses assistive technology every day. The Supreme Court's 2025 directions for digital KYC specifically call for involving persons with blindness in user acceptance testing ([SCC Online](https://www.scconline.com/blog/post/2025/05/01/directives-issued-to-ease-digital-kyc-for-acid-attack-victims-visually-impaired-sc-legal-news/)).

```mermaid
flowchart LR
    S["1. Scope<br/>critical tasks"] --> H["2. Heuristic pass<br/>3-5 people, alone"]
    S --> A["3. Accessibility<br/>quick pass"]
    H --> R["4. Rate<br/>severity 0-4"]
    A --> R
    R --> T["5. Triage:<br/>blockers, next sprint,<br/>backlog"]
    T --> V["6. Verify with<br/>real users, incl.<br/>assistive tech users"]
```
<p class="caption">The two passes run in parallel and feed one severity-rated list. Expert review cleans up the obvious; real users confirm what matters.</p>

**When to use:** before any launch of a new or redesigned flow; when a key funnel step underperforms and you don't yet know why; when inheriting a product; on competitors' products, to find openings ([A3.2](../03-market-research/02-competitive-analysis.md)).

**When not to rely on it alone:** for brand-new concepts where the real question is "is this useful at all?" (that needs discovery and prototype testing, [A6.3](03-wireframes-and-prototypes.md)); and for formal legal compliance, which needs a full audit by certified accessibility professionals against WCAG, not a half-day review.

## Diagram

![An annotated generic sign-up screen with numbered pins marking six usability and accessibility problems, each tagged with a heuristic or WCAG criterion and a severity](../../assets/A6.4/annotated-review.svg)
<p class="caption">One ordinary-looking screen can hide six problems. Tagging each pin with a heuristic or WCAG criterion and a severity turns opinions into a prioritised fix list.</p>

## Worked example

You're the PM for digital savings-account opening at a mid-sized bank's app. About **100,000 people start** the flow each month, and only **52% finish**. Leadership wants the completion rate up. The bank must also comply with RBI's 2025 direction on accessible KYC.

*All numbers below are illustrative, for practice.*

**Step 1: Find where people drop.** Your funnel shows the biggest losses at two steps:

| Step | Drop-off at this step |
|---|---|
| Mobile number and OTP | 9% |
| PAN and personal details | 6% |
| Aadhaar OTP | 7% |
| Selfie liveness check | 12% |
| Address and nominee | 8% |
| Add money | 6% |

**Step 2: Run the review.** You, the designer and the customer-support lead each walk the flow for 90 minutes. An engineer runs the accessibility pass with TalkBack on a budget Android phone at large font size. Consolidated, the top issues are:

| # | Issue | Heuristic / WCAG | Severity |
|---|---|---|---|
| 1 | OTP expires in 30 seconds; no visible timer; "Resend" hidden until expiry | #1 visibility; WCAG Timing Adjustable | 4 |
| 2 | Liveness check only accepts blinking and head turns; no alternative | Accessibility; RBI 2025 direction | 4 |
| 3 | PAN mismatch error says only "Validation failed" | #9 recover from errors | 3 |
| 4 | Back button wipes everything typed on the screen | #3 control and freedom | 3 |
| 5 | Info icons are unlabelled; TalkBack says "button" | WCAG Name, Role, Value (empty buttons) | 3 |
| 6 | Grey placeholder text used as field labels, contrast about 2.9:1 | WCAG Contrast (Minimum); missing labels | 3 |
| 7 | Nominee address must be retyped even when same as yours | WCAG Redundant Entry | 2 |
| 8 | No progress indicator across 6 steps | #1 visibility | 2 |

**Step 3: Size the fixes.**

| Fix | Effort | Expected effect |
|---|---|---|
| Show a 2-minute OTP timer, "Resend" after 30 s, auto-read OTP where allowed | 1 engineer-week | OTP drop 9% → 5% |
| Add an alternative liveness route (for example, assisted video KYC without blinking) | 2 engineer-weeks + ops | Liveness drop 12% → 9%; meets RBI direction |
| Plain-language PAN error with the exact mismatch ("Name on PAN: R KUMAR") | 2 days | Fewer support tickets |
| Keep data on back; label icons; real labels with 4.5:1 contrast; "Same as my address"; step counter | 1.5 engineer-weeks | 1–2 points across steps |

**Step 4: Estimate the result.** If the fixes move overall completion from **52% to 58%**:

| | Value |
|---|---|
| Starts per month | 100,000 |
| Extra completed accounts (6 points) | 6,000 per month |
| Assumed first-year contribution per account | ₹800 |
| **Extra value per month** | **≈ ₹48 lakh** |
| Cost of fixes (≈ 5 engineer-weeks + 1 design week at ₹1.5 lakh/week) | ≈ ₹9 lakh, one-time |

**Step 5: Decide.** Issues 1 and 2 are **release blockers**: one is a severity-4 usability failure, the other a regulatory requirement. Issues 3–6 go into the next sprint. 7–8 go to the backlog with an owner and a date.

**Step 6: Verify.** Run a usability test with five recent applicants, including two who use TalkBack daily and one older user who uses the largest font size. Track the funnel for four weeks after release, and compare completion for users with large-font settings against everyone else, if your analytics can see device settings with appropriate consent.

The key insight: the same fixes that help blind or older users (a visible timer, labelled fields, a non-blink liveness option, plain errors) help *everyone* with a slow phone, a weak network or a busy day.

## Going deeper: nuances and trade-offs

### 1. Heuristics are guidelines, not laws

NN/g stresses that breaking a heuristic isn't automatically a problem; context matters ([NN/g](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/?lm=slips&pt=article)). Heuristics also pull against each other, and good design is about the balance:

| Tension | Example | How to resolve |
|---|---|---|
| Minimalism (#8) vs visibility (#1) | Hiding fees keeps the screen clean but hides important status | Show what affects decisions; hide only what doesn't |
| Efficiency (#7) vs error prevention (#5) | One-tap payments are fast; confirmations prevent mistakes | Confirm only risky or irreversible actions (large amounts, new payees) |
| Consistency (#4) vs a better new pattern | A new gesture may be better but surprises users | Change only with evidence, and teach it in context |

If you deliberately break a heuristic, write down why and check it with real users.

### 2. Expert review, user testing, automated checks and analytics find different things

| Method | Finds | Misses |
|---|---|---|
| Heuristic evaluation | Obvious friction, inconsistencies, poor errors, quickly and cheaply | Problems specific to your users' context and mental models |
| Usability testing ([A1.2](../01-understanding-users-user-sense/02-user-research-methods-and-interviews.md)) | Where real people actually get stuck, and why | Rare issues; scale |
| Automated accessibility scans | Contrast, missing labels and names, at scale | Whether the experience makes sense with a screen reader; most judgement calls |
| Manual accessibility testing | Whether disabled users can really complete tasks | Can't run on every screen every day |
| Funnel analytics ([A8.5](../08-product-metrics/05-funnels-cohorts-and-retention-curves.md)) | *Where* people drop, and how many | *Why* they drop |

Use them together: analytics to find the leak, heuristics and accessibility checks to generate likely causes, user testing to confirm.

### 3. There's no one-click accessibility fix

"Accessibility overlay" widgets promise to make any site compliant by adding a script. In January 2025 the US Federal Trade Commission proposed, and in April 2025 finalised, an order requiring accessiBe to pay **$1 million**. The FTC alleged the company's claim that its AI-powered widget could make any website WCAG-compliant was false or unsupported, and that it had presented reviews as independent without disclosing its connections ([FTC](https://ftc.gov/news-events/news/press-releases/2025/04/ftc-approves-final-order-requiring-accessibe-pay-1-million)). The PM lesson: accessibility is built into design and code, not sprinkled on top. Be sceptical of any vendor, including AI tools, that promises compliance without changing your product.

### 4. Accessibility in AI and dynamic interfaces

New interface styles bring new problems:

- **Chat and streaming text.** If an AI response streams in word by word, a screen reader may read fragments or nothing at all. Engineers need to announce the completed response properly.
- **Voice interfaces** can be a huge help for blind users or people with low literacy, but a barrier for people with speech differences or strong accents. Offer a typed route too.
- **AI-generated alt text and captions** help at scale, but can be confidently wrong. Review them for important images (product photos, documents, charts).
- **More complexity, more errors.** WebAIM found pages using ARIA (code meant to help assistive technology) averaged *more* errors than those without, 59.1 vs 42, which usually signals ARIA added incorrectly ([WebAIM Million](https://webaim.org/projects/million/)). The same report links rising errors partly to heavier frameworks and AI-assisted coding.

### 5. Indian realities: language, literacy, devices and assisted use

- **Languages and scripts.** Declare the right language for each piece of text so screen readers pronounce Hindi, Tamil or Bengali correctly. Test labels in every language you ship, not just English.
- **Literacy and older users.** Plain words, icons with text labels, and voice or video help can matter as much as WCAG. A heuristic like "match the real world" (#2) means using the words your users use, which may be Hinglish rather than banking English.
- **Budget phones and big fonts.** Many older users set the largest font size. Test at that setting on a real budget Android phone, where layouts break most.
- **Slow networks and OTPs.** A 30-second OTP window is a usability problem on a weak 4G connection and an accessibility barrier for slow typists and screen-reader users at the same time.
- **Assisted use.** A family member, a bank mitra or a shopkeeper often operates the app on someone's behalf. Design consent and confirmation screens so the actual customer can understand and approve.

### 6. Shift left: accessibility debt compounds

Fixing an accessibility problem in a design file takes minutes. Fixing it after launch means redesign, re-coding, re-testing and sometimes legal exposure. Like technical debt ([A7.4](../07-execution-and-delivery/04-working-with-engineers-estimates-and-tech-debt.md)), it compounds: every new screen built on an inaccessible component copies the problem.

The highest-leverage move is to fix accessibility **in the design system** ([A6.5](05-working-with-designers-and-design-systems.md)): accessible colours, labelled form fields, properly named icon buttons and large-enough tap targets, built once and reused everywhere. Then add accessibility checks to the team's definition of done and to acceptance criteria ([A7.2](../07-execution-and-delivery/02-user-stories-and-acceptance-criteria.md)), so new work doesn't add new debt.

### 7. Measuring and prioritising accessibility and usability

What you measure gets fixed. Useful measures:

- **Open usability and accessibility issues by severity**, with a target such as "zero severity-4 issues in core flows".
- **Task success rate** for core tasks, including in sessions with assistive-technology users.
- **Support tickets tagged by heuristic** (for example, "didn't know if payment worked" = #1).
- **Funnel completion by device setting** (large font, screen reader on), where you can collect it lawfully and with consent.

Be careful with claims. "WCAG 2.2 AA conformant" is a specific statement that needs a proper audit. Saying it without one is the kind of unsupported claim the FTC acted on in the accessiBe case.

### 8. The ethical line: heuristics can be used in reverse

Every heuristic can be deliberately broken to manipulate users: hiding the cancel button (breaking #3), pre-ticking add-ons (breaking #5), burying fees (breaking #1 and #8). These are **dark patterns**, and they often raise short-term numbers while destroying trust. Your heuristic review is also an ethics review. If a flow is hard to leave, hard to understand or easy to get wrong *on purpose*, call it out, even if it "performs".

## Real-world examples (2023 onwards)

!!! example "Supreme Court of India and RBI, April–August 2025: when a liveness check locks people out of banking"
    Amar Jain, who is fully blind, told the Supreme Court that digital KYC demanded things he couldn't do: take a selfie, sign on screen, print, fill and rescan forms, and enter OTPs with very short validity. In a connected case, acid-attack survivors with facial or eye disfigurement said they couldn't complete eKYC steps such as **blinking, moving their head or positioning their face inside a frame**, which stopped them opening bank accounts or accessing schemes. On 30 April 2025, Justices J.B. Pardiwala and R. Mahadevan held that the right to digital access is part of the right to life under Article 21, and issued twenty directions ([LiveLaw](https://www.livelaw.in/supreme-court/right-to-digital-access-part-of-article-21-supreme-court-directs-to-make-ekyc-process-accessible-to-persons-with-disabilities-290778)). These included alternative ways to verify "liveness" beyond blinking, periodic accessibility audits by certified professionals, involving blind users in acceptance testing, a paper KYC option, human review of rejected applications, and WCAG 2.1 compliance ([SCC Online](https://www.scconline.com/blog/post/2025/05/01/directives-issued-to-ease-digital-kyc-for-acid-attack-victims-visually-impaired-sc-legal-news/)). On 14 August 2025, RBI directed regulated entities to comply, and amended its KYC directions to include accessibility safeguards ([Taxscan](https://www.taxscan.in/top-stories/rbi-directs-kyc-reforms-in-finance-sector-for-persons-with-disabilities-follows-supreme-court-mandate-in-pragya-prasun-amar-jain-1430270)).

    **PM lesson:** each step in that flow probably made sense on its own: blink detection to stop fraud, short OTPs for security. Nobody asked who couldn't do them. A persona-spectrum check ("who can't blink, see, sign or type fast?") and one test with a blind user would have caught every issue. Security and accessibility weren't actually in conflict; the flow simply lacked alternatives.

!!! example "accessiBe and the FTC, January–April 2025: you can't buy compliance with a widget"
    accessiBe sold an AI-powered plug-in, accessWidget, claiming it could make any website compliant with WCAG. In January 2025 the US Federal Trade Commission announced a proposed order, finalised on 22 April 2025, requiring the company to pay **$1 million**. The FTC alleged the compliance claims were false, misleading or unsubstantiated, and that the company had formatted articles and reviews to look independent without disclosing its connections. The order bans claims that its automated products can make any site WCAG-compliant without evidence ([FTC](https://ftc.gov/news-events/news/press-releases/2025/04/ftc-approves-final-order-requiring-accessibe-pay-1-million); [TechCrunch](https://techcrunch.com/2025/01/03/ftc-orders-ai-accessibility-startup-accessibe-to-pay-1m-for-misleading-advertising)).

    **PM lesson:** when the European Accessibility Act deadline and similar rules arrive, there's pressure to find a quick fix. There isn't one. Budget for real design and engineering work, prioritise the core flows, and treat "100% compliant" promises from any vendor, AI or otherwise, as a claim to verify, not a solution.

## Common mistakes

!!! warning "Watch out for"
    - **Treating accessibility as a final QA step.** By then, fixes mean rework. Build it into designs, components and acceptance criteria.
    - **One person reviewing alone.** A single evaluator misses many problems and gives unreliable severity scores. Use three to five, working independently.
    - **Heuristic review instead of user testing.** It's a cheap filter, not a replacement. Real users still surprise you.
    - **Relying only on automated scans.** They catch contrast and missing labels; they can't tell you whether a blind user can finish the task.
    - **Using placeholder text as labels.** It disappears when people type, usually fails contrast, and confuses screen readers.
    - **Assuming "our users don't have disabilities".** One in six people does, plus everyone with temporary or situational limits.
    - **Short, fixed time limits** on OTPs, sessions and forms, with no way to extend.
    - **Accepting "fully compliant" claims** from vendors or overlays without an audit.

## Common questions

**How many heuristics should I memorise?**
All ten are worth knowing by name, but in practice #1 (system status), #3 (control and freedom), #5 (error prevention) and #9 (recovering from errors) catch the most expensive problems in transactional apps such as payments, shopping and banking.

**Is accessibility only about blind users?**
No. It covers vision, hearing, motor, speech and cognitive disabilities, plus temporary and situational limits. Contrast, tap target size, plain language, captions and time limits affect far more people than screen readers alone.

**Do we need to meet WCAG AAA?**
Rarely for a whole product. AA is the level most laws and policies point to. AAA criteria are worth adopting selectively where they help your users, such as larger targets or simpler language.

**Who owns accessibility on a product team?**
Everyone has a part. Designers own accessible designs and components, engineers own correct code, QA tests it. The PM owns making it a requirement: in the definition of done, in prioritisation, and in launch criteria. Large companies often have an accessibility specialist who audits and trains.

**Does accessibility slow us down?**
Retrofitting does. Building it into the design system and reviewing early adds very little time, and it often improves the product for everyone (clearer labels, better errors, bigger targets).

**Can AI do our heuristic evaluation?**
AI tools can help draft a first list of likely issues from screenshots, and that can be a useful warm-up. But they share the limits of any expert review without users, and can be confidently wrong. Treat AI output like one more evaluator, never as the final word.

## In the interview

!!! question "In the interview"
    **How it's tested:** "Critique this app" or "What's one product you think is badly designed, and how would you fix it?" are classic product sense openers. Heuristics give you a structured vocabulary. Accessibility questions increasingly come up in design and execution rounds, especially for fintech, government and large consumer apps.

    **Sample question:** *"Pick an app you use. What's wrong with its sign-up flow, and what would you fix first?"*

    **Outline of a strong answer:**

    1. **Set the goal and user:** "The flow's job is to get a first-time user from install to a verified account. The user is often on a budget phone, maybe filling it in for a parent."
    2. **Walk the flow and name problems with heuristics:** "No progress indicator (#1). OTP expires with no timer (#1, #9). Back wipes the form (#3)."
    3. **Include accessibility:** "Icon buttons with no labels are unusable with TalkBack; grey placeholder labels fail contrast; the face check has no alternative for people who can't blink or see the screen."
    4. **Prioritise by severity and reach:** "The OTP and the face check block completion entirely, so they're severity 4. The rest are 2–3."
    5. **Propose fixes and a metric:** "Visible timer and resend, an alternative verification route, persistent form data. I'd measure step completion and support tickets, and test with five users including a screen-reader user."

    Interviewers listen for structure (not random opinions), user context, severity-based prioritisation, and accessibility treated as a core requirement, not an afterthought.

## Research happening now

!!! info "Research happening now"
    - **Web accessibility got worse in 2026 (WebAIM, data from February 2026).** WebAIM's annual scan of the top one million home pages found detectable WCAG failures on 95.9% of them, up from 94.8% in 2025, with average errors per page up about 10%. Page complexity and ARIA use both rose, and the report connects the trend partly to heavier frameworks and AI-assisted coding ([WebAIM Million](https://webaim.org/projects/million/)). *Status: large automated scan of home pages only; automated tools detect only some kinds of failure, so the real picture is likely worse.*
    - **Measuring accessibility from web archives (Common Crawl, February 2026).** Thom Vaughan and Pedro Ortiz Suarez tested whether colour contrast can be audited from archived crawl data without loading live sites. Across the top 500 domains, 40.9% of the colour pairings they found failed the 4.5:1 threshold, and about 80% of sites had at least one failing pair ([arXiv](https://arxiv.org/html/2602.24067)). *Status: preprint, not peer-reviewed; the authors say it's a lower bound because the method ignores external stylesheets and scripts.*
    - **Implementing India's digital-KYC accessibility directions.** Regulated entities are working through the Supreme Court's 2025 directions and RBI's August 2025 notification: alternative liveness checks, audits and testing with blind users ([Taxscan](https://www.taxscan.in/top-stories/rbi-directs-kyc-reforms-in-finance-sector-for-persons-with-disabilities-follows-supreme-court-mandate-in-pragya-prasun-amar-jain-1430270)). *Status: in progress; how consistently it's applied across banks and fintechs is not yet clear from public sources.*

## Try it yourself (30 minutes)

Pick one task in an app you use often, such as booking a train ticket, paying a bill or ordering groceries.

1. **Heuristic pass (15 min):** walk the task and log every problem you notice, tagging each with a heuristic number (1–10).
2. **Accessibility pass (10 min):** turn on your phone's screen reader (TalkBack or VoiceOver) and try the first two screens with your eyes closed. Then set the font to the largest size and repeat the task.
3. **Rate and rank (5 min):** give each problem a severity from 0 to 4 and pick the top three to fix.

??? success "Check your answer"
    A strong result has:

    - **At least 6–8 issues**, each tagged with a heuristic or an accessibility category, not just "this is confusing".
    - **At least two accessibility findings**, for example an unlabelled icon button ("button" read aloud), text cut off at large font size, a time limit, or colour-only status (a red dot meaning "failed").
    - **Severity based on impact on the task**: anything that stops you finishing is a 4; slowdowns are 2–3; visual nitpicks are 1.
    - **Fixes that are specific**, such as "Label the heart icon 'Save to wishlist'", not "Improve accessibility".

    Self-check: did you find anything with the screen reader that you'd never have noticed by looking? Most people do, which is the point of the exercise.

## How this connects

- [A6.3 Wireframes and prototypes](03-wireframes-and-prototypes.md): review prototypes against the heuristics before you test them with users.
- [A6.5 Working with designers and design systems](05-working-with-designers-and-design-systems.md): the best place to fix accessibility once, for every screen.
- [A1.2 User research methods and interviews](../01-understanding-users-user-sense/02-user-research-methods-and-interviews.md): usability testing, the essential partner to expert review.
- [A7.2 User stories and acceptance criteria](../07-execution-and-delivery/02-user-stories-and-acceptance-criteria.md): where accessibility requirements become testable.
- [B4.3 AI regulation](../../part-b/04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md): how to treat legal rules as product requirements, the same mindset accessibility law needs.

## Go deeper

- **Article:** [NN/g: 10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/). The original list with modern explanations and examples.
- **Article:** [NN/g: How to Conduct a Heuristic Evaluation](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/?lm=slips&pt=article). A practical step-by-step guide.
- **Article:** [Jakob Nielsen: Severity Ratings for Usability Problems](https://www.nngroup.com/papers/heuristic/severityrating.html). The 0–4 scale and how to use it.
- **Standard:** [W3C: What's New in WCAG 2.2](https://w3.org/WAI/standards-guidelines/wcag/new-in-22/). Plain-language summaries of the nine newest criteria.
- **Toolkit:** [Microsoft Inclusive Design toolkit](https://download.microsoft.com/download/b/0/d/b0d4bf87-09ce-4417-8f28-d60703d672ed/inclusive_toolkit_manual_final.pdf). The persona spectrum and how to design for exclusion.
- **Report:** [WebAIM Million](https://webaim.org/projects/million/). The most common accessibility errors, updated every year.
- **Book:** [*Don't Make Me Think, Revisited*](https://www.sensible.com/buythebook.html) by Steve Krug. A short, funny classic on usability and cheap testing, ideal for PMs.

## Key takeaways

- **Nielsen's ten heuristics** describe how people think, which is why they've lasted since 1994. Use them as a shared vocabulary for design problems.
- **Heuristic evaluation is fast and cheap:** 3–5 people, working alone, then merging and rating severity 0–4. It complements user testing; it never replaces it.
- **Accessibility serves about 1 in 6 people directly**, and everyone with temporary or situational limits. Fixes for the edges help the middle.
- **WCAG 2.2 AA** is the usual target. Remember POUR: perceivable, operable, understandable, robust.
- **The most common failures are simple:** contrast, labels, alt text, unnamed buttons, time limits. Fix them in the design system.
- **It's the law in more places:** India's 2025 Supreme Court ruling and RBI's follow-up, and the EU's European Accessibility Act. There's no one-click fix.
- **Treat severity-4 usability issues and accessibility blockers as release blockers**, not backlog items.

## Updates

*No updates yet.*
