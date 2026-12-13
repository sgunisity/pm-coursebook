# Templates

Copy-paste templates for everyday PM work. More are added as chapters are written.

## Metric definition card

Use this whenever you add a metric to a dashboard. It stops two teams from measuring "active user" in two different ways. See [A8.1](../part-a/08-product-metrics/01-metric-basics-leading-lagging-input-output-vanit.md).

```text
Metric name:
One-line meaning (plain English):
Exact formula:
Counted when (event/trigger):
Time window (daily / weekly / 28-day):
Who is included / excluded:
Type: leading or lagging · input or output
Owner (team/person):
Counter metric to watch alongside it:
Where it lives (dashboard link):
```

## Metric drop investigation

A checklist for when a key number suddenly falls. See [A8.6](../part-a/08-product-metrics/06-diagnosing-a-metric-drop.md).

```text
1. What exactly dropped? (metric, by how much, since when)
2. Is it real? (tracking change, data pipeline, dashboard bug, definition change)
3. Internal or external? (our releases, experiments, pricing vs. season, holidays, competitors, outages, news)
4. Where is it concentrated? (platform, app version, country/city, new vs. old users, channel)
5. Which step of the funnel moved?
6. Best hypothesis + evidence for and against
7. Next action + owner + when we'll check again
```

## User session debrief note

Fill this in within 24 hours of any interview or observation. See [A1.1](../part-a/01-understanding-users-user-sense/01-building-user-sense-and-empathy.md).

```text
Who (segment, not name):           Date / place / format:
Context (where, when, with whom, under what pressure):
What they did (observed, step by step):
Quotes (their exact words):
Surprises (what didn't match our assumptions):
Candidate insight (a non-obvious truth that points to a decision):
How common might this be? How will we check?
Open questions for next session:
```

## System prompt spec

A one-page spec for any AI feature's system prompt. See [B1.1](../part-b/01-building-blocks/01-prompt-engineering-for-pms.md).

```text
Job (one sentence):
Users and their context:
Success criteria (3-5, measurable):
Role and goal:
Rules, each with a reason:
Examples (2-5, varied in topic, length, language, mood):
Input data and how it's tagged:
Output format (and how code validates it):
When unsure / out of scope, the model should:
Hard limits enforced in code, not the prompt:
Eval set (link, size, last score):
Model + version, token count, est. cost per 1,000 calls:
Owner, version, change log:
```

## Interview discussion guide

A one-page plan for a 30–45 minute story-based interview. See [A1.2](../part-a/01-understanding-users-user-sense/02-user-research-methods-and-interviews.md).

```text
Decision this research informs:
Research question:
Who (segment, defined by behaviour):        Interviewer / note-taker:
Consent and recording script:

1. Warm-up (3-5 min)
   - Tell me a bit about yourself and your day-to-day ...
2. The story (15-20 min)
   - Tell me about the last time you ...  (walk through it step by step)
3. Dig deeper (10-15 min)
   - What happened next? / What was hardest about that?
   - What did you try instead? / Can you show me?
4. Wrap-up (3-5 min)
   - Is there anything I should have asked but didn't?
   - Who else should we talk to?

Neutral probes: "Tell me more about that." "Why was that?" "What did you do then?"
Assumptions we are testing (write before sessions):
Stop rule (e.g. two sessions in a row with nothing new):
```

## RAG knowledge-base checklist

Decisions to settle before building an AI assistant over your documents. See [B1.2](../part-b/01-building-blocks/02-rag-giving-ai-your-knowledge.md).

```text
Job and top 30-50 real user questions (source):
Size of knowledge (tokens) — under ~200k? consider no retrieval:
Sources in / out, owner of each, review date:
Which source wins when two disagree:
Freshness needed (minutes / daily / weekly) and re-index trigger:
Access rules: who may see which documents (filtered before retrieval):
Live data that needs a tool call instead (orders, balances):
Golden set: size, owner, last run date:
Targets: recall@k, faithfulness, correct-answer rate, "I don't know" rate:
Citations shown to users (link, quoted passage):
Fallback when nothing is found (human handoff):
Counter metrics (repeat contacts, thumbs-down, uncited answers):
Cost per answer and latency budget:
```

## Persona and job story card

A one-page summary of a user type and their top jobs. Every line should trace back to research, or be marked "assumption". See [A1.3](../part-a/01-understanding-users-user-sense/03-personas-and-jobs-to-be-done.md).

```text
Persona name and one-line summary:
Research behind it (interviews, data, date):
Context (device, place, time, who else is involved):
Goals:
Current behaviours and workarounds:
Frustrations (in their words):
One real quote:

Top jobs (2-3), each as:
  When [situation], I want to [motivation], so I can [outcome].
  Functional / emotional / social layers:
  Push:            Pull:
  Anxiety:         Habit:
  Real alternatives they "fire" to hire us:
  Desired outcomes (how they judge "done well"):

Not this persona (anti-persona notes):
Last reviewed:
```

## Agent design canvas

Decisions to settle before building an AI agent. See [B1.3](../part-b/01-building-blocks/03-agents-tool-use-and-mcp.md).

```text
Job and definition of done:
Could a fixed workflow do it? (if yes, build that):
Tools (name, purpose, read/write, what it returns):
Autonomy per write action (suggest / draft / approve / act-and-report / autonomous):
Approval thresholds (e.g. refunds over Rs 1,000):
Rule of Two: untrusted input? private data? external actions? Mitigation if all three:
Limits: max steps, max cost per task, time limit:
Hand-off to human: when, and what summary they see:
Reversibility: undo, backups, staging for destructive actions:
Credentials and permissions (whose identity, what scope):
Eval set: size, source, runs per case, last run date:
Metrics: end-to-end success, wrong-action rate, cost and time per task:
Guardrails: complaints, repeat contacts, reversals:
Rollout plan (narrow start, criteria to widen):
Audit log location and owner:
```

## Journey map canvas

Use this for a current-state journey map of one actor in one scenario. See [A1.4](../part-a/01-understanding-users-user-sense/04-journey-maps-and-empathy-maps.md).

```text
Actor (one user type):
Scenario and goal (one sentence):
Expectations (what they expect to happen):
Evidence used (interviews, funnel data, tickets, reviews, dates):

For each phase (5-7 phases, include offline and assisted steps):
  Phase:
  Touchpoints (screen, SMS, call, person, paper):
  Does:
  Thinks (real quotes where possible):
  Feels (-2 to +2, with evidence):
  Data (users reaching this step, drop-off %, tickets):
  Evidence or assumption?:
  Backstage (staff, processes, systems behind this step):

Moments that matter (2-3 biggest lows, plus the ending):
Opportunities (one per low):
  Opportunity:
  Owner:
  Metric that shows it improved:
  Estimated value and effort:
Riskiest assumptions to check next:
Next review date:
```

## Fine-tuning decision checklist

Run this before approving a fine-tuning project. See [B1.4](../part-b/01-building-blocks/04-prompting-vs-rag-vs-fine-tuning-how-to-decide.md).

```text
Task (narrow, stable, one sentence):
Eval set: size, source, who checked the answers:
Prompt baseline score (best prompt, strong model):
Break-even accuracy (value of right answer vs cost of wrong one):
Failure labels (count of 50-100 failures):
  Knowledge (missing, old or private facts) -> RAG or tools:
  Behaviour (format, tone, category mix-ups) -> prompt fixes, then fine-tune:
  Cost or speed -> caching, cheaper model, then fine-tune or distil:
All four true? behaviour problem / prompt gains stalled / task stable / enough good examples:
Volume per month:
Cost per call now (with caching) vs expected after fine-tuning:
Upfront cost (labelling, training, engineering):
Upkeep (retraining per year, hosting):
Payback period:
Data: consent, personal data removed, deletion plan:
Platform: can we export weights? base-model retirement date?:
Fallback (prompt-only version) ready?:
General-skills eval slice and A/B rollout plan:
```

## Opportunity solution tree (text version)

Keep this in a shared doc and update it weekly. See [A2.1](../part-a/02-problem-discovery/01-continuous-discovery-and-opportunity-solution-tr.md).

```text
Desired outcome (metric, baseline -> target, by when):
Opportunities (customer's words; children are smaller parts of parents):
  - Opportunity A
      - Sub-opportunity A1
  - Opportunity B
Target opportunity (and why: size, market, company, customer factors):
Solutions (at least 3):
  1.
  2.
  3.
Riskiest assumptions per solution (desirability / viability / feasibility / usability / ethical):
Tests (method, sample, success criterion written BEFORE running, result, decision):
Last updated:
```

## AI opportunity fit check

Run this on any proposed AI feature. See [B2.1](../part-b/02-discovery-and-design/01-finding-ai-opportunities-and-when-not-to-use-ai.md).

```text
User and task:
How it's done today, and what it costs (time, money, drop-off):
Volume per day/month:
Simpler answer (rules, better form, UI fix)? Would it cover most cases?:
Why AI (messy input? too many cases for rules?):
Cost of a wrong answer (low / medium / high) and who is harmed:
How easy is it to check the output, and who checks?:
Risk zone: sweet spot / monitor / augment / danger:
Automate or augment, and why:
Data and context the model needs at run time; permission to use it:
Value per task:
AI cost per task + checking cost + build and upkeep:
Break-even accuracy:
Prototype eval result (n = ___ real examples):
Guardrails (human approval, audits, fallback):
Go / no-go date and criteria:
```

## Problem statement card

Fill this in before any significant piece of work, and put it at the top of the PRD. See [A2.2](../part-a/02-problem-discovery/02-framing-the-problem-problem-statements.md).

```text
Request as received (if any):
Stakeholders' written definitions (one line each):
Who (specific segment):
Situation (when / where it happens):
Struggle (what goes wrong for them):
Cause (we believe... because...; what would prove it wrong):
Evidence and size (data + quotes; reach x frequency x severity):
Impact and measure (outcome metric: baseline -> target, by when):
Reframes tried (what's left out? when doesn't it happen? is the objective right?):
How might we... (3-5 questions; circle 1-2):
Out of scope (other causes or segments we're not tackling):
Agreed by (trio + stakeholders), date:
```

## AI pattern and autonomy plan

Use this when choosing how users will meet an AI feature. See [B2.2](../part-b/02-discovery-and-design/02-ai-ux-patterns-chat-copilot-agent-ambient.md).

```text
User and task:
Who knows the work is needed (user / product can see it):
One step or many:
Cost of a mistake; reversible?:
How easy is checking, and who checks:
How often it happens:
Chosen pattern (chat / copilot / agent / ambient, or a mix) and why:
Autonomy per action (act silently / act then show / draft for review / ask every time):
  - Action 1:
  - Action 2:
  - Action 3:
Trust signals (sources, reasons, plan, log, undo):
Consent and data access (what is watched; default on/off; how to switch off):
Latency target:
Steering metric, outcome metric, guardrails (edit rate, opt-outs, wrong actions):
How users move up or down the autonomy ladder:
```

## Assumption test card

Use one card per risky assumption, filled in before the test runs. See [A2.3](../part-a/02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md).

```text
Idea (one sentence):
Assumption (We believe that...):
Type (desirability / viability / feasibility / usability / ethical):
Why it's risky (importance; evidence so far):
Test (cheapest test that could prove it wrong):
Who (which users, how many, which channel):
Metric (behaviour or commitment, not opinion):
Success threshold (set now; go / iterate / stop zones):
Cost and time:
Ethics check (honest to users? no money taken for nothing?):
Result:
Learning (We observed... so we learned... so we will...):
Decision (persevere / pivot / stop) and next riskiest assumption:
```

## Trust and failure plan

Use this for any AI feature that can affect money, health, legal rights or customer trust. See [B2.3](../part-b/02-discovery-and-design/03-designing-for-trust-failure-and-human-in-the-loo.md).

```text
Feature and users (experts or novices? languages?):
Failure inventory (top 5-10):
  - Failure | how often (evals) | harm | would the user notice?
Actions and oversight level (automate / preview / undo + audit / human approves):
  - Action 1:
  - Action 2:
Routing rule (stakes first, then confidence threshold):
Trust signals (AI label, sources, uncertainty wording, stated limits):
Recovery (undo, edit, preview; graceful-failure messages and next steps):
Human handoff (triggers incl. emotion; context passed; promised reply time):
Feedback capture and where it goes (eval set, weekly review):
Oversight health metrics (reviewer agreement, override rate, canary catch rate, audit error rate):
Regulatory checks (disclosure, right to challenge, incident reporting):
```

## Eval plan

Use this before launching or changing any AI feature. See [B3.1](../part-b/03-quality/01-evals-the-ai-pm-s-most-important-skill.md).

```text
Feature and quality owner:
Quality bar (3-5 sentences: what great looks like, what must never happen):
Traces reviewed (how many, from where, which languages/user types):
Failure modes (from error analysis):
  - Failure | count in sample | harm (high/med/low) | grader (code / AI judge / human)
AI judge check (labelled cases | failures caught % | passes correct %):
Eval set (real failures | typical | edge/adversarial) and trials per case:
Launch thresholds (set before running):
  - Check | bar
Run on: every prompt/model change | weekly trace review owner:
Online signals to watch after launch:
```

## Outcome statement card

Use this to turn a feature request into an outcome. See [A2.4](../part-a/02-problem-discovery/04-outcomes-over-outputs-escaping-the-build-trap.md).

```text
Request as received (the output):
Direction it serves (company strategy):
Who (which customers or users):
Does what (observable behaviour):
From ___ to ___ (current value and target):
By when:
Leading indicator we can check within 4 weeks:
Evidence the behaviour drives business results:
Cheapest ways to move it (at least one that isn't a feature):
Guardrail metric:
When we'll check results after launch:
```

## Market sizing worksheet

Use this to size a product, segment or feature bottom-up. See [A3.1](../part-a/03-market-research/01-market-sizing-tam-sam-som.md).

```text
Decision this sizing informs:
Customer and unit (who pays, for what, how often):
Spend or revenue? (state which):
TAM = units ___ × price per year ___ = ___   (source for each number)
SAM cuts (each with reason and % kept):
  - Cut | reason | remaining
SAM = ___
SOM from ability to win:
  New customers per month (channel capacity × conversion):
  Monthly churn:
  Customers after 3 years:
SOM = ___ (low / base / high)
Top-down cross-check:
Riskiest assumption (from ±30% sensitivity) and how we'll test it:
```

## AI production scorecard

Use this to set up monitoring for a live AI feature. See [B3.2](../part-b/03-quality/02-ai-product-metrics-and-production-monitoring.md).

```text
Task success, in one sentence (user's view):
Steering metric (and did-it-stick check):
Slices to watch (language, platform, user type, model version):
Quality checks: code checks on 100% | AI judge on __% | human review __ traces/week
Operations: TTFT p50/p95 | error rate | cost per successful task (incl. human fallback)
Safety: guardrail triggers | harmful outputs found | complaints | privacy incidents
Alert thresholds and owners:
  - Metric | normal range | alert if | who is paged
Model and prompt versions pinned? Rollback owner and time:
Trace logging: what's masked | retention period | who can read
Weekly trace review owner and time:
```

## Data loop plan

Use this when starting an AI feature or when its quality plateaus. See [B4.1](../part-b/04-data-safety-and-law/01-data-strategy-and-feedback-loops.md).

```text
Decision the AI makes, and cost of a wrong answer:
Data jobs:
  Teach (training / examples):   have ___ | need ___
  Inform (RAG / live knowledge): have ___ | need ___
  Judge (evals / reviewed traces): have ___ | need ___
Sources for each gap (product use / records / experts / licensed / public / synthetic) + risk:
Signals captured:
  - Signal | explicit / implicit / outcome | how it could mislead
Labelling: who | cases per week | which cases first | rubric link | agreement check
Loop rhythm and owner (finding -> eval case / prompt / docs / retrain):
Guards: consent wording | retention | holdout the model never shapes | bias checks by segment
Advantage test: does more data still help? could a rival get similar data?
```

## Competitive landscape sheet

Use this before roadmap, positioning or pricing work. See [A3.2](../part-a/03-market-research/02-competitive-analysis.md).

```text
Decision this informs:
Customer segment and job (one sentence):
Alternatives by ring:
  Direct: | Indirect: | Substitutes: | Status quo: | Future entrants:
Comparison (5-8 dimensions customers choose on; Strong / OK / Weak):
  Dimension | Us | Alt 1 | Alt 2 | Alt 3
Win-loss: deals lost to each alternative (count, %) and top buyer reasons:
Switching costs customers face (data, learning, risk, contract, social):
For each alternative: compete / differentiate / ignore, and why:
Refresh owner and cadence:
```

## AI safety and guardrail plan

Use this when you're preparing an AI feature for launch and need to agree its harms, guardrails, thresholds and incident response with engineering, legal and trust and safety. See [B4.2](../part-b/04-data-safety-and-law/02-responsible-ai-safety-and-guardrails.md).

```text
Feature and users:          [what the AI does, for whom, what it can access or do]
Risk owner:                 [named person]          Approver for launch: [name/role]
Harms (taxonomy):           [harmful content / bias / privacy / misinformation / over-reliance / misuse / security]
Risk score per harm:        [severity 1-5] x [likelihood 1-5], reach: [users exposed]
Guardrail layers per harm:  [structural control] + [input / prompt / output / human review]
Thresholds:                 [classifier cut-offs; harms caught vs good replies blocked on sample of N]
Metrics:                    harm rate [target]   refusal rate on "should answer" set [target]   by language
Red teaming:                internal [date]   external [who, date]   automated [every release]
Kill switches:              [feature / tool / strict mode / human fallback] - who can pull, tested on [date]
Incident and grievance:     on-call [name], user report channel [link], review cadence [weekly]
```

## Positioning canvas

Use this when you launch a product, enter a new segment, or keep losing deals to the wrong comparison. See [A3.3](../part-a/03-market-research/03-positioning.md).

```text
Product / segment:
1. Competitive alternatives (what they'd do without us, incl. "nothing"):
2. Differentiated capabilities (true today, missing in alternatives):
3. Value (after "so what?" x2, with a number):
4. Value themes (2-3):
5. Best-fit customers (traits we can find and target):
6. Market category (head-to-head / subcategory / new) and why:
7. Relevant trend (optional, only if real for these buyers):
8. Positioning statement: For ___ who ___, [product] is a ___ that ___. Unlike ___, we ___.
9. Test plan (sales repeat-back, landing page, win/loss) and success threshold:
```

## AI regulation check

Use this in the PRD for any AI feature, and again before entering a new country. See [B4.3](../part-b/04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md). Not legal advice: share the filled-in sheet with your legal or privacy team.

```text
Feature and intended use:    [what the AI does, for whom, what decision its output feeds]
Markets and users:           [countries; children? regulated sector?]
Our role per law:            EU AI Act [provider / deployer]   DPDP [fiduciary / processor]   other [ ]
EU AI Act level:             [prohibited / high-risk / transparency / minimal] - reasoning: [ ]
Personal data map:           in [ ]  out [ ]  stored [where, how long]  used for training? [yes/no, basis]
Notices and consent:         [what users see, when, in which languages; how to withdraw]
Controls to build:           [AI disclosure / content labels / human review / logging / erasure / age checks]
Evidence:                    [evals, bias tests, system card, decision log - links]
Owner and response:          [named owner; incident runbook; breach and takedown deadlines]
Regulatory watch:            [laws or drafts to re-check]   next review: [date]
```

## Five Forces and TOWS sheet

Use this when entering a new market, planning a new product line, or explaining weak margins. See [A3.4](../part-a/03-market-research/04-industry-analysis-porter-s-five-forces-and-swot.md).

```text
Industry (product, customer, geography):
Force                 Rating 1-5   Evidence                  Direction (2-3 yrs)
Rivalry               [ ]          [ ]                       [up / flat / down]
New entrants          [ ]          [ ]                       [ ]
Supplier power        [ ]          [ ]                       [ ]
Buyer power           [ ]          [ ]                       [ ]
Substitutes           [ ]          [ ]                       [ ]
Other factors (regulation, complements, technology):
Strengths (relative, evidenced):      Weaknesses:
Opportunities:                        Threats:
SO option:            ST option:            WO option:            WT option:
Chosen option, outcome and metric:
```

## Product vision one-pager

Use this when writing or refreshing a product vision for your area. See [A4.1](../part-a/04-strategy-and-vision/01-vision-and-mission.md).

```text
Mission (why we exist, one sentence):
Target user (who, where, device, language):
Vision statement (2-3 sentences, 2-5 years out, the user's life when it's true):
Vision narrative (link to a one-page story or visiontype):
Product principles (3-5 real trade-offs):
  1. [X] beats [Y]
  2.
  3.
Ideas this vision says NO to (at least 2):
How we'll know we're getting closer (North Star + guardrail):
Owner:                     Last reviewed:
"Same answer" test (3 people asked separately): [pass / fail]
```

## AI pricing worksheet

Use this when pricing a new AI feature or checking an existing one's margin. See [B5.1](../part-b/05-strategy-and-business/01-ai-pricing-and-unit-economics.md).

```text
Unit of value (what does "done well" mean?):
Cost per attempt:  input tokens [ ] + output/reasoning [ ] + tools/retrieval [ ]
                   + guardrails [ ] + retries/logging [ ] = [ ]
Success rate: [ ]%     Cost per successful task = cost per attempt / success rate = [ ]
Human fallback cost per failed task: [ ]
Top-10% users: cost per user [ ]   vs average [ ]
Floor (cost per success + target margin):
Reference (competitor / human / doing nothing):
Ceiling (value per task to the customer):
Pricing unit chosen (seat / usage / credits / task / outcome / hybrid) and why:
Limits, tiers, caps and usage alerts:
Margin at low / expected / high success rate:
Outcome definition (if outcome-based) and its guardrail metric:
```

## Strategy kernel one-pager

Use this when writing a product or team strategy. See [A4.2](../part-a/04-strategy-and-vision/02-good-strategy-vs-bad-strategy-the-kernel.md).

```text
Challenges (list 5-10):
Crux (most important AND solvable in 6-12 months):
Diagnosis (2-4 sentences, with the 2-3 key facts):
Guiding policy (1-2 sentences):
We will NOT (at least 2 attractive options ruled out):
Coherent actions (3-5):
  1. Action / owner / resources / proximate objective
  2.
  3.
  Stop doing:
Key belief the diagnosis depends on:
We'll revisit if (signal + check date):
Bad-strategy check: fluff? faces the problem? more than goals? <= 5 actions?
```

## AI moat memo

Use this when someone asks "what stops a rival copying us?" See [B5.2](../part-b/05-strategy-and-business/02-ai-native-strategy-and-moats.md).

```text
Value we create (one sentence, with how we measure it):
Model upgrade test (2x better, half-price model): helps us / hurts us / replaces us. Why:
Copycat test (funded rival, same model, 8 weeks): what they could NOT copy:
Seven powers score (benefit 0-3 / barrier 0-3):
  Scale economies:      Network economies:    Counter-positioning:
  Switching costs:      Branding:             Cornered resource:
  Process power:
Primary power (next 12 months):            Secondary power:
Evidence (e.g. churn by integration count, eval gains from our own data):
Roadmap items that strengthen it:          Metric that tracks it:
Platform risks (supplier / what if 3x price, cut-off, or they launch this):
Tested backup model? yes / no
What would break this moat:
```

## OKR one-pager

Use this to draft a team's OKRs for a quarter. See [A4.3](../part-a/04-strategy-and-vision/03-okrs-and-goal-setting.md).

```text
Strategy this traces back to (one line):
Objective (qualitative change for a customer or the business):
Key results (metric · baseline → target · date · committed/aspirational):
  KR1:
  KR2:
  KR3 / backstop:
Health metrics that must stay in range:
Initiatives (bets, below the line; can change):
Dependencies on other teams:
Weekly check-in: day/time, owner, confidence % per KR
End-of-quarter grade (0.0–1.0 per KR) and what we learned:
```

## Personal AI workflow audit

Use this to decide where AI should help in your own PM work. See [B6.1](../part-b/06-the-ai-pm-role/01-ai-pm-careers-teams-and-using-ai-in-your-own-pm.md).

```text
Task | hours/week | cost of a mistake (L/M/H) | easy to check? (Y/N) | box
Boxes: let AI do it / AI drafts, you verify / explore with AI / keep it yourself
Top 3 tasks to trial (by hours):
Trial (2 weeks): time before | time with AI incl. checking | errors caught
Approved tool used? Personal data removed? yes / no
Keep / drop, and what I'll do with the saved time:
```

## Product-market fit check

Use this to judge fit for one segment and plan the next quarter. See [A4.4](../part-a/04-strategy-and-vision/04-product-market-fit.md).

```text
Segment (specific: who, context, job):
Who we surveyed (recent active users, how defined) · responses:
Ellis score: very disappointed % overall | by segment:
Main benefit, in fans' words:
What holds back "somewhat disappointed" users:
Retention: natural frequency · month-3 / month-6 by segment · does it flatten?
Money signal (NRR, payback, contribution margin):
Without discounts/ads, would usage hold? evidence:
Lever to change next (persona / problem / promise / product):
Roadmap split: 50% double down on ______ | 50% fix ______
Target score and re-survey date:
What could cause PMF collapse here:
```

## AI PM interview answer sheet

Use this to practise AI product cases. See [B6.2](../part-b/06-the-ai-pm-role/02-ai-pm-interviews.md).

```text
1 Clarify: goal · platform · constraints (privacy, cost)
2 User + job (one each) · top pain point:
3 AI fit: fuzzy task? cost of a wrong answer? easy for user to check?
  Parts I would NOT use AI for:
4 Pattern (chat / copilot / agent / ambient) · happy path · unsure path · wrong path
5 Evals: # cases · tricky cases · grader · launch bar (hard bar on worst error)
6 Metrics: primary (task success) · inputs · guardrails · cost per successful task
7 Risks (wrong info, injection, privacy, bias) · rollout stages · human fallback
8 Two-sentence summary:
```

## Now / Next / Later roadmap card

Use one card per problem on an outcome-based roadmap. See [A5.1](../part-a/05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md).

```text
Horizon: Now / Next / Later        Theme:
Problem (who struggles with what):
Outcome (metric: from → to, by when):
Objective / OKR it serves:
Current bets (Now/Next only):
Confidence: high / medium / low     Why:
Real deadline? (what happens if it slips 2 weeks):
Changelog (date · what moved · why):
```

## Research filter card

Use before a research finding shapes a product decision. See [B7.1](../part-b/07-living-research-tracker/01-living-research-tracker.md).

```text
Item (title · date · link):
1 What exactly was tested (models, tasks, people, when):
2 How measured (behaviour / self-report / benchmark):
3 Who did it · any stake:
4 How solid (peer-reviewed / preprint / survey / law) · interval:
5 What I'd change if true (model / guardrail / metric / roadmap / nothing):
Test in our product (pass/fail threshold):
Re-check date:
```

## Prioritisation scoring sheet

Use in quarterly planning to score and commit. See [A5.2](../part-a/05-roadmaps-and-prioritisation/02-prioritisation-frameworks-rice-ice-moscow-kano.md).

```text
Goal (metric: from → to, by when):           Capacity (person-months):
Separate lane (legal / security / broken basics): 
| Option (as a problem) | Kano | Reach/qtr (source) | Impact 3/2/1/0.5/0.25 | Confidence % (evidence) | Effort (range) | RICE | Cost of delay? |
Sanity check: strategy fit · dependencies · one bigger bet?
MoSCoW: Must (≤60%) · Should · Could (~20%) · Won't this time (+ reason)
After launch: estimated vs actual reach and impact
```

## Backlog triage and "no" card

Use in the weekly triage and when declining a request. See [A5.3](../part-a/05-roadmaps-and-prioritisation/03-managing-the-backlog-and-saying-no.md).

```text
Request (who · date · link):
Duplicate of:                 Type: bug / usability / request / idea
Problem behind it (who struggles with what):
Goal it serves (or none):
Decision: now / next / maybe / no      Kind of no: not now · not this way · not us · no
Reply sent (date):
  Reason (linked to goal):
  Instead / workaround:
  What would change our mind:
```

## Double Diamond plan

Use when a brief arrives as a solution, or a problem isn't well understood. See [A6.1](../part-a/06-product-design-and-ux/01-design-thinking-and-the-double-diamond.md).

```text
Brief as given (who · what · by when):
Hidden hypothesis in the brief:
DISCOVER (dates):   users to talk to · data to pull · tickets/reviews to read
DEFINE:             problem statement (who, situation, struggle, cause, evidence)
                    success measure (from → to, by when) · signed off by:
                    HMW 1 / 2 / 3:
DEVELOP:            concept A / B / C (genuinely different)
                    riskiest assumption · cheapest test · pass threshold · result
DELIVER:            chosen concept · first slice · rollout plan · counter metric
Loop back if:       (what result would send us back to Discover/Define)
```

## Story map session card

Use to run and record a story-mapping session. See [A6.2](../part-a/06-product-design-and-ux/02-user-story-mapping.md).

```text
User(s) and goal:
Outcome we want:
Constraints (devices, compliance, "must not break"):
Backbone (left → right): 1 ___ → 2 ___ → 3 ___ → 4 ___ → 5 ___ → 6 ___
Failure paths found by walking it:
Slice 1 (walking skeleton): name · outcome to learn · stories · rough size
  Crutches (manual workarounds):
Slice 2: name · outcome · stories · rough size
Later:
Next re-walk date (after release 1):
```

## Prototype plan card

Use to plan one prototype round before you build anything. See [A6.3](../part-a/06-product-design-and-ux/03-wireframes-and-prototypes.md).

```text
Feature / flow:
Question (ends with "?"):
Type:            role · look and feel · implementation
Fidelity:        visuals ___ · interactivity ___ · content ___ · data ___  (low / medium / high, one line why)
Prototype:       paper · wireframe · clickable · code · live-data / beta
Throwaway or evolutionary:
States included: empty · loading · error · success
Task for testers (don't name the button):
Testers (who, how many, how recruited):
Pass line (set before testing):
Round 1 result → decision:
Round 2 result → decision:
What this prototype can NOT tell us:
```

## Usability and accessibility review sheet

Use for a half-day pre-launch review of one flow. See [A6.4](../part-a/06-product-design-and-ux/04-usability-heuristics-and-accessibility.md).

```text
Flow and critical tasks:
Platform / device / font size tested:
Evaluators (3-5, working alone):
Accessibility checks:  automated scan [ ]  screen reader [ ]  largest font / 200% zoom [ ]
                       keyboard or switch [ ]  time limits and gestures [ ]
Issue | Where | Heuristic (H1-H10) or WCAG check | Severity (avg 0-4) | Owner
  1.
  2.
  3.
Release blockers (severity 4 + anything that blocks assistive-tech users):
Next sprint (severity 3):
Backlog with owner and date (severity 1-2):
Verify with: ___ users, incl. ___ who use assistive technology daily
```

## Design brief and system check card

Use when you bring a new problem to a designer, and again at design review. See [A6.5](../part-a/06-product-design-and-ux/05-working-with-designers-and-design-systems.md).

```text
Problem brief
  Who (user and situation):
  What goes wrong today (evidence: data, quotes, recordings):
  Why it matters (business number):
  Constraints (deadline, tech, legal, brand):
  Success metric + guardrail:

Design review (goal -> observation -> why it matters -> question)
  Goal restated:
  Feedback 1:
  Feedback 2:
  Decision needed today? (critique or approval):

System check, per new screen
  Follow / extend / break:
  New component or variant needed:      Contribute back to system? [ ]
  All states designed: loading [ ] empty [ ] error [ ] offline [ ] large font [ ]
  Design QA on real devices before launch: owner ___ date ___
```

## One-page PRD

Use to agree the bet before detailed work, then grow it into a full PRD. See [A7.1](../part-a/07-execution-and-delivery/01-prds-and-specs.md).

```text
Title:                       Status: Draft / In review / Approved / Shipped
Owner:                       Last updated:
1. Summary (3 sentences: problem, idea, expected result):
2. Problem and evidence (facts vs assumptions):
3. Why now:
4. Goals:
   Non-goals (each with a reason):
5. Success metrics: primary ___ (baseline -> target)  input ___  guardrails ___
6. Users and use cases:
7. Requirements:  # | requirement as testable user outcome | P0/P1/P2
8. Non-functional: speed (device, network) | peak load | privacy/DPDP | accessibility | languages | compliance
9. Design links:
10. Edge cases and failure behaviour:
11. Analytics events needed:
12. Rollout: phases, feature flag, rollback, who is told
13. Risks / open questions (owner, date):
14. Decision log (date: decision, reason):
```

## User story card

Use for any story with real risk (money, dates, limits, permissions). See [A7.2](../part-a/07-execution-and-delivery/02-user-stories-and-acceptance-criteria.md).

```text
Title:
Links: PRD ___  design ___  story map slice ___
As a [specific type of user]
I want [goal, not a button]
so that [reason / value]

Acceptance criteria (rules, 3-8):
- 
Scenarios (for risky cases):
  Given ___  When ___  Then ___
Edge-case check: empty state | errors | limits | dates | retries |
  permissions | device & network | language & accessibility | tracking | outside rules
Open questions (owner, date):
INVEST: Independent / Negotiable / Valuable / Estimable / Small / Testable
Done = these criteria + the team's Definition of Done
```

## Delivery health check

Use every few sprints, or when a team feels busy but slow. See [A7.3](../part-a/07-execution-and-delivery/03-agile-scrum-and-kanban.md).

```text
Team:                    Period:              Rhythm: Scrum / Kanban / hybrid
Work in progress (WIP):         Throughput (items/week):
Cycle time = WIP / throughput:   Median actual: ___  85th percentile: ___
Oldest item in progress (age, column):
Unplanned work share (% of capacity):
Sprint goals met (last 6):      Committed items carried over (%):
Where do items wait longest? (column):
Current WIP limits:             Expedite lane limit:
Discovery time protected this sprint? (yes/no, what):
One change to try next (owner):
How we'll know it worked (metric, by when):
```

## Estimate and tech debt card

Use when a date leaves the team, or when proposing to pay down a piece of debt. See [A7.4](../part-a/07-execution-and-delivery/04-working-with-engineers-estimates-and-tech-debt.md).

```text
DATE QUESTION
Asked by:            It is a: target / estimate / forecast / commitment
Scope: ___ stories   Expected growth (from past projects): ___%
Biggest unknowns (spike planned?):
Throughput, last 8-12 weeks (items/week):
Forecast: 50% by ___   85% by ___
Date we commit to (only if needed) and why:
Re-forecast checkpoint:

DEBT ITEM
What / where:                       Owner:
Quadrant: deliberate|inadvertent x reckless|prudent
Interest: ___ engineer-days per sprint, ___ incidents/month, ___ support cost
How often we touch this area:
Principal (best / likely / worst):  PERT = (B + 4L + W) / 6 = ___
Risk if never paid:
Payback = principal / interest saved per sprint = ___ sprints
Repay style: capacity share / pay as you touch / project / cool-down
Review date:
```

## Launch plan and go/no-go card

Use for every Tier 1 and risky Tier 2 launch. See [A7.5](../part-a/07-execution-and-delivery/05-launches-and-release-management.md).

```text
Feature:                     Tier: 1 / 2 / 3       Launch owner:
Release strategy: staff | beta | city/segment | % rollout | A/B inside rollout
Blast radius at 1% and 100% (users, money per day):
What a flag can't undo (money, messages, data, app versions) and mitigation:

Success metric (from -> to):
Guardrails (2-4, with limits):
Pause triggers:
Rollback triggers:             Who can turn it off (no approval needed):

Stages:  exposure | min. duration | gate to pass
Timing check: peaks / sales / salary days / market hours / partner availability

Readiness (owner, done?):
  quality | load test | monitoring & alerts | kill switch tested |
  support briefing | sales/partners | legal & compliance | comms | on-call
Go / no-go decision, date, attendees:
Hypercare period:           Announce after:
Post-launch review date:    Release flag removal date:
```

## Experiment brief

Fill in before any code is written. See [A9.1](../part-a/09-experimentation/01-a-b-testing-basics.md).

```text
Experiment name:                         Owner (PM):          Analyst:
Decision this test informs:
Hypothesis: If we [change] for [users], then [metric] will [rise/fall] by about [amount], because [reason].

Variants:   A (control):                 B (treatment):
Unit of randomisation: user | device | session | store | city      Split: __ / __
Eligible users (who could notice the change):
Primary metric (decider), with exact definition:
Secondary metrics (explain why):
Guardrails (2-4) and tolerable harm for each:
Quality checks: sample ratio | event logging in both variants | A/A (new platform)
Marketplace/interference risk? (do groups compete for supply?)  yes / no -> design:
Ethics/legal check needed? (pricing, money, vulnerable users)   yes / no
```

## Test sizing and decision rule card

Agree before the test starts; apply mechanically at the end. See [A9.2](../part-a/09-experimentation/02-statistics-in-plain-english.md).

```text
Baseline (primary metric):          Eligible users per week:
MDE (smallest effect worth shipping):         why:
Alpha:  0.05 two-sided (stricter if risky)    Power: 80%
Users per group (calculator):        Duration (full weeks):     Read date:
Stopping: fixed horizon | sequential (method: ______)
Decision rule: Ship if primary is significantly better AND every guardrail
               is not worse than its margin AND quality checks pass.
Readout: estimate | 95% CI | p-value | CI pattern (win / loss / flat-precise / flat-vague)
Value at cautious end of CI (per year):     Cost to build and maintain:
Decision:            Holdout kept? (size, length):     Learning (one line):
```

## Experiment review and learning log

Use the review before launch and the log entry after every test, including losses and flats. See [A9.3](../part-a/09-experimentation/03-experiment-pitfalls-and-culture.md).

```text
PRE-LAUNCH REVIEW (15 min, peer PM or analyst)
Decision rule card signed?  yes / no     Powered for the MDE?  yes / no
Unit of randomisation right?  yes / no   Interference risk handled?  yes / no / n.a.
Events fire in both variants?  yes / no  Other live tests on the same screen?  ______
Pre-registered segments (if any):

LEARNING LOG ENTRY
Test name:              Dates:            Owner:
Hypothesis:
Result vs rule: estimate | 95% CI | guardrails
Outcome: win | regression caught | powered flat | unpowered | invalid | aborted
Why (if no learning):
Decision taken:                  Learning (one line):
Readout link:

QUARTERLY PORTFOLIO
Tests run:    Win rate:    Learning rate:    Top reasons for no learning:
Sum of claimed wins:       Holdout-measured combined effect:
```

## GTM one-pager

One page, reviewed monthly. See [A10.1](../part-a/10-growth-and-go-to-market/01-go-to-market-strategy.md).

```text
Product / feature:                       Owner (PM):         PMM / Sales / Partner owners:
ICP (one sentence):
Beachhead segment (who, where, how many):
Message:  user: ____________  buyer: ____________  influencer: ____________
Whole product gaps (set-up, data import, training, language, integrations, support):
Motion: product-led | sales-led | marketing-led | partner-led | community-led | hybrid
  Why not the others (one line each):
Channel tests (Bullseye, 3 max):  channel | test | budget | target CAC | result
Unit economics per channel: CAC | monthly profit/customer | churn | LTV | payback
First 90 days:
Expansion triggers (measurable):
Risks and trust checks (end-of-offer, renewal, pricing changes):
```

## Growth loop map

One per loop, reviewed monthly. See [A10.2](../part-a/10-growth-and-go-to-market/02-product-led-growth-and-growth-loops.md).

```text
Product:                         Loop name:                     Owner:
Loop type: viral (invite / exposure) | content (UGC / SEO) | paid | sales | referral
Free door: freemium | free trial | card-upfront trial | reverse trial
Activation event (and median time to value):
1. Input (who enters):
2. Action (what they do that creates output):
3. Output and channel (what carries it to new people):
4. Re-entry (how a new person becomes an input):
Arrow rates:  step 1 ____%  step 2 ____%  step 3 ____%  step 4 ____%
K per cycle = ____     Cycle time = ____     K last month / last quarter:
Weakest arrow and next experiment:
PQL definition (behaviour that signals ready to buy):
Guardrails (people the loop reaches; spam, blocks, complaints):
Saturation check (are we reaching new people or the same ones?):
```

## Pricing decision card

One per plan or price change. See [A10.3](../part-a/10-growth-and-go-to-market/03-pricing-and-monetisation.md).

```text
Product / plan:                       Owner (PM):        Finance / marketing owners:
Monetisation model(s):                Who pays:
Value metric (what we charge per) and why it tracks value and cost:
Segments and value ceiling for each (evidence):
Cost floor per user per month (serving cost + fees):
Reference alternatives and their prices:
WTP evidence: interviews | Van Westendorp range | Gabor-Granger | conjoint | price test
Packaging:  tier | who it's for | fences | price | annual price
Test plan: arms | population (new users only?) | duration | primary metric (lifetime contribution)
Guardrails: refunds, reviews mentioning price, free-user activation, churn
Existing customers: grandfather? for how long? notice date:
Fairness check: total price shown upfront | easy cancel | no sensitive traits | test clean-up
```

## Retention diagnosis card

Use this before starting any "improve retention" project. See [A10.4](../part-a/10-growth-and-go-to-market/04-retention-and-engagement.md).

```text
Product:                         Owner (PM):
Natural frequency (daily / weekly / monthly / yearly) and why:
"Active" means (core value action, not app open):
Where users leak:  early (to day 7) | middle (weeks 2-8) | late (month 3+)
User states and rates this period:  new → current (NURR) | current → current (CURR) | at-risk → current | dormant → resurrected
Lever with the biggest simulated impact (same relative change for each):
What stayers do that slippers don't (evidence):
Hook for this product:  trigger | action | variable reward | investment
Churn split: voluntary % | involuntary % (failed payments, expired mandates)
Experiments: hypothesis | primary metric | guardrail (opt-outs, uninstalls, complaints)
Ethics check: is cancelling as easy as joining? Would users thank us for this habit?
```

## Stakeholder map and RACI

One per cross-team project or launch. See [A11.1](../part-a/11-stakeholder-management-and-com/01-stakeholder-mapping-and-raci.md).

```text
Project:                         PM:                     Sponsor (settles disputes):
Stakeholders (up / across / inside / outside):
  Name | power 1-5 | interest 1-5 | quadrant | attitude now → needed | main concern | low power but high legitimacy? (Y/N)

RACI (exactly one A per row; at least one R; few Cs)
  Task / decision | PM | ... | ... | ... | ...

Big decisions and their decider (DACI / RAPID):
  Decision | Driver | Approver (one) | Contributors | Informed | due date

Engagement plan (key stakeholders):
  Stakeholder | what they care about | what we need from them | channel | rhythm | relationship owner

Review the map on: each milestone | after reorgs or leadership changes | after public feedback
```

## Influence plan

Fill in before a big ask of someone outside your reporting line. See [A11.2](../part-a/11-stakeholder-management-and-com/02-influence-without-authority.md).

```text
Person / team:                    My ask (what, how much, by when):
Must-have vs nice-to-have parts of the ask:
Their world:  measured on | current pressures | what "yes" costs them | what they worry about | how they like to decide
Currencies I can honestly offer:  inspiration | task | position | relationship | personal
Trust today (1-5):  credibility | reliability | intimacy | self-orientation (lower is better)  → one action to improve the weakest
Pre-wiring order:  supporter first: ____  sceptic next: ____  question to ask: "What would worry you about this?"
My fallback (BATNA) if they say no:
If stuck: joint escalation to ____ with options A / B and a decision date
What I deliver first, and when:
```

## Decision memo (BLUF)

For any decision you need from a leader. See [A11.3](../part-a/11-stakeholder-management-and-com/03-writing-and-presenting-for-leaders.md).

```text
Subject: Decision needed by <day, time>: <the decision in a few words>

Recommendation (1-2 lines): <what you recommend> — I need <the decision / action> by <date> because <why the date>.

Why (2-4 non-overlapping reasons, each with a number):
  1.
  2.
  3.

What changed / context (SCQA, 2-3 lines):
Options considered:  A ____ | B ____ | C ____ (recommended) — with impact, cost and main risk for each
Risks and how we'll handle them:
What happens next if you agree (owners, dates):
Details: <link to doc / data>
```
</content>
</invoke>

## Positive no and conflict prep card

Fill in before a hard "no" or a tense disagreement. See [A11.4](../part-a/11-stakeholder-management-and-com/04-handling-conflict-and-saying-no.md).

```text
Their request (position):                     Requested by / by when:
Conflict type:  task | process | relationship | status
Mode I'll use (and why):  competing | collaborating | compromising | avoiding | accommodating
Their likely interests (2-3):                 My interests:
Criteria we can agree on:  revenue at risk | users affected | strategic fit | legal need | other:
Options (at least 3, incl. one middle path):  A ____  B ____  C ____
Expected value / cost of each:
If it's my call — positive no:
  Yes! (what I'm protecting, that they also value):
  No.  (one clear sentence):
  Yes? (offer, later date, or condition):
If it's not my call — joint escalation to ____ with options and a decision date ____
Repair: thank-you / follow-up on result by ____
```

## PM competency self-assessment

Rate yourself, then compare with your manager. See [A12.1](../part-a/12-career-and-interviews/01-the-pm-career-ladder-and-skills.md).

```text
Current level:            Target level:            Review date:
Competency (1-5)              Me   Manager   Next-level bar   Example / evidence
Execution:  feature specification | product delivery | product quality
Customer insight:  fluency with data | voice of the customer | UX design
Strategy:  business outcome ownership | vision and roadmapping | strategic impact
Influence:  stakeholder management | team leadership | managing up
Biggest perception gaps (me vs manager):
Two gaps I'll close:   1. ____  action ____  evidence ____  checkpoint ____
                       2. ____  action ____  evidence ____  checkpoint ____
Sponsor(s) who know my work:
```


## Product sense answer sheet

A one-page structure for design questions. See [A12.2](../part-a/12-career-and-interviews/02-product-sense-and-design-interviews-circles.md).

```text
Prompt:
Comprehend:  goal ____  context / constraints ____  my restatement ____
Identify:    segments (3) ____ | criteria ____ | chosen segment + why ____
Report:      user story 1 ____  user story 2 ____  pain points (4) ____
Cut:         frequency x severity -> chosen pain point ____
List:        small fix ____ | new feature ____ | new product ____ | bold idea ____
Evaluate:    impact | effort | risk | goal fit  ->  choice ____  what I'm NOT doing ____
Summarise:   one-sentence recommendation ____
Metrics:     success ____  inputs ____  guardrail ____
Main risk (safety / trust / ethics) and how I'd reduce it:
```

## Metrics and estimation answer sheet

Checklists for analytical rounds. See [A12.3](../part-a/12-career-and-interviews/03-metrics-estimation-and-execution-interviews.md).

```text
DEFINE SUCCESS (GAME)
  Goals (user / business):        Actions users take:
  Primary metric:   Inputs:        Guardrails:
  Weakness of my metrics, and how I'd check:

METRIC DROP (DEC)
  Definition, size, normal swing, sudden or gradual:
  Is it real? (tracking, releases, second data source)
  Internal (launches, outages) vs external (festival, weather, rivals, rules):
  Segments checked:            Funnel step that broke:
  Top 2 hypotheses + data to test:      Fix + what I'll watch:

ESTIMATE (FERMI)
  What exactly am I counting, where, per what period?
  Approach: top-down / bottom-up      Formula:
  Assumptions + one reason each:
  Result:        Range:        Most sensitive assumption:
  Sanity check (second method or known figure):

TRADE-OFF
  Goal right now:   Both sides in one unit:   Short vs long term:
  Who is hit hardest (segments):   Decision + guardrail + rollback trigger:
```

## Behavioural story bank and STAR card

Prepare 8–12 true stories; every competency needs at least two. See [A12.4](../part-a/12-career-and-interviews/04-behavioural-interviews-and-building-a-pm-portfol.md).

```text
STORY BANK GRID (tick what each story can prove)
  Story | Ownership | Influence | Conflict | Ambiguity | Failure | Data | Coaching
  ...
  Gaps (columns with fewer than 2 ticks):

STAR + L CARD (one per story, 5–7 bullets, ~2 minutes out loud)
  Title:                         Date / role / level:
  Situation (20 sec, what was at stake):
  Task (my goal + the constraint):
  Action (my 2–3 decisions; "I chose X over Y because…"):
  Result (before → after number; time window):
  What it was worth (rough business value + assumptions):
  Learning (what I'd do differently):
  Probes ready: What did I do? / Options? / Who disagreed? / What next?
  Confidential details to round or leave out:
```

