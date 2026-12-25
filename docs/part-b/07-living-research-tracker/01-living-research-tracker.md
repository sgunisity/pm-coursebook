---
id: B7.1
title: "Living research tracker"
last_reviewed: 2026-12-26
---

# B7.1 Living research tracker

!!! note "This page is refreshed every week"
    **Last refresh: 26 December 2026.** Items cover roughly the last 12 months. Older items move out as newer evidence arrives. Every item links to its source and says how solid it is.

## In one line

This page tracks the AI research, surveys and rules that should change what an AI PM builds or decides, and teaches you how to judge each one before you act on it.

## Why this matters

AI changes faster than any book chapter can. A new benchmark result, a productivity study or a regulatory date can make last quarter's plan wrong. But most headlines overstate what a study found. Your job isn't to read every paper. It's to know which findings are solid, which are early, and which ones should actually change a product decision.

## Key terms

| Term | Plain-English meaning |
|---|---|
| **Preprint** | A paper shared publicly (often on arXiv) before other experts have formally reviewed it. Useful and fast, but not yet checked. |
| **Peer review** | Independent experts check a paper before a journal or conference publishes it. Not a guarantee, but a filter. |
| **Benchmark** | A fixed set of test tasks used to compare AI models, such as coding problems or exam questions. |
| **Saturation** | When top models score near 100% on a benchmark, so it can no longer tell them apart. |
| **Randomised controlled trial (RCT)** | A study where people are randomly split into groups (for example, with AI and without) so the comparison is fair. The strongest kind of evidence on cause and effect. |
| **Confidence interval** | The range the true answer probably sits in. A wide range, or one that includes zero, means "we're not sure". |
| **Vendor survey** | A survey run by a company that sells products in the area. Often useful, but the company has a stake in the result. |
| **Time horizon (METR)** | The length of task, measured in how long it takes a skilled human, that an AI agent can finish successfully about half the time. |

## The idea, simply

!!! tip "Analogy: the weather forecast before a cricket match"
    Before a big match, the captain checks the forecast. A forecast of "70% chance of rain" doesn't tell him it *will* rain. It tells him how to plan: bowl first, keep the covers ready. He also knows the source matters. The Met department's radar is more trustworthy than a friend's WhatsApp forward, and a forecast for this afternoon is more reliable than one for next week.

    AI research is the same. A preprint is a forecast from a good source that hasn't been double-checked. A vendor survey is a forecast from someone who sells umbrellas. A randomised trial is the radar. You use all of them, but you weigh them differently, and you ask: *what would I do differently if this were true?*

### 1. Not all evidence is equal: the evidence ladder

Different kinds of research deserve different amounts of trust. Here's a practical ladder for AI PMs, from weakest to strongest:

| Rung | Example | How much to trust it | What to do with it |
|---|---|---|---|
| **Anecdote or demo** | A viral video of an agent booking a flight | Very little; it shows what's possible once, not how often | Treat as an idea to test |
| **Vendor survey** | "80% of product teams say they ship faster" | Directional; people report what they believe, and the vendor has a stake | Use to frame questions, not to decide |
| **Usage data report** | A model maker's analysis of how its own users behave | Good on *what people do* with that product; may not generalise | Use for patterns, check against your own data |
| **Benchmark result** | A model scores 75% on a coding test | Good for comparing models on that task; weak on your real task | Shortlist models, then run your own evals ([B3.1](../03-quality/01-evals-the-ai-pm-s-most-important-skill.md)) |
| **Preprint study** | An arXiv paper testing agents against attacks | Often rigorous but unchecked; may change | Act on it cautiously; watch for replication |
| **Peer-reviewed or randomised study** | A randomised trial of AI tools at work | The strongest evidence, but often narrow (one task, one group) | Trust within its scope; don't stretch it |
| **Law or official rule** | An AI regulation in force | Binding, but dates and details can change before they apply | Plan for it; track amendments |

```mermaid
flowchart BT
    A["Anecdote / demo"] --> B["Vendor survey"]
    B --> C["Usage data report"]
    C --> D["Benchmark result"]
    D --> E["Preprint study"]
    E --> F["Peer-reviewed / randomised study"]
    G["Your own evals and A/B tests"] -.-> F
```
<p class="caption">Trust rises as you go up the ladder. Your own evals and experiments sit beside the top rung, because they test your users and your task.</p>

### 2. Benchmarks: what a score does and doesn't tell you

Benchmarks are the most quoted AI numbers, and the most misread. A score tells you how a model did on *those* tasks, under *those* conditions.

Three things to check:

1. **Is it saturated?** The Stanford AI Index 2026 notes how fast benchmarks are being used up. One example: top scores on the SWE-bench Verified coding benchmark went from about 60% to close to 100% within a year ([YourStory summary of the AI Index](https://yourstory.com/ai-story/stanford-ai-index-2026-ai-advancement-adoption-investment)). Once scores bunch near the top, small differences mean little.
2. **Does it look like your task?** A model that is great at exam questions can still be poor at messy Hinglish support chats.
3. **Who ran it?** A model maker's own number may use settings that favour its model. Independent runs are more comparable.

| Headline | What a PM should ask |
|---|---|
| "Model X beats Model Y on coding" | On which benchmark? Is it saturated? Does our use case involve that kind of coding? |
| "New model scores 90% on reasoning test" | 90% of what tasks? What happens on the other 10%, and how costly is that for us? |
| "Agent completes multi-hour tasks" | Completes them how often? (50%? 80%?) What does a failure cost? |

### 3. Self-reported vs measured

People are poor judges of their own speed. This shows up again and again in AI productivity research. In METR's early-2025 randomised study, experienced open-source developers took 19% *longer* with AI tools, even though they believed AI had sped them up ([METR, July 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/); also covered in [B6.1](../06-the-ai-pm-role/01-ai-pm-careers-teams-and-using-ai-in-your-own-pm.md)).

So when a survey says "teams feel faster", treat it as a feeling. When a study *measures* time or outcomes, weight it more. When you run your own AI feature, measure task completion and quality directly, not just satisfaction scores ([B3.2](../03-quality/02-ai-product-metrics-and-production-monitoring.md)).

### 4. Preprints move fast, and some don't hold up

Most AI research appears first on arXiv as a preprint. That's good: you see results months before formal publication. But preprints can be revised, and some can't be repeated by others.

How to handle them:

- **Read the abstract and the limitations section**, not just the headline.
- **Check who wrote it** and whether they have a stake (a security company publishing attack results, a model maker publishing its own model's safety numbers).
- **Look for replication.** One preprint is a signal. Two independent groups finding the same thing is evidence.
- **Label it honestly** when you share it: "early result, preprint, not peer-reviewed".

### 5. Laws and rules: dates move

Regulation is binding, but the dates and details often shift before they take effect. The EU AI Act is the clearest recent case: its high-risk rules were originally due in August 2026 and have since been pushed back (see the tracker below). If your roadmap has a compliance deadline on it, check the latest official text before each quarterly plan ([A5.1](../../part-a/05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md) explains how to treat real deadlines as commitments).

### 6. The only question that matters: what would I do differently?

A finding is useful to a PM only if it changes a decision. For each item below, the tracker includes a "so what" line. Use the same habit for anything you read:

| If you read… | Ask… |
|---|---|
| Agents can now handle longer tasks | Which of our workflows could we now automate, and what's the failure cost? |
| Prompt-injection attacks still work often | Which of our features read untrusted text and can take actions? |
| Survey: AI makes teams ship faster but not deliver value faster | Are we measuring outcomes, or just output? |
| A regulatory date moved | Does our compliance plan change, and who needs to know? |

## Framework: the five-question research filter

This is a simple filter this book uses to decide what goes on the tracker. It draws on standard evidence-appraisal habits; it isn't a named published framework. You can use it on anything you read.

1. **What exactly was tested?** Which models, which tasks, which people, when?
2. **How was it measured?** Measured behaviour, self-report, or a benchmark score?
3. **Who did it, and do they have a stake?** Independent lab, university, vendor, model maker, government?
4. **How solid is it?** Peer-reviewed, preprint, vendor survey, official text? Is the confidence interval narrow, and does it exclude zero?
5. **What would I change if it's true?** A model choice, a guardrail, a metric, a roadmap date, nothing?

**When to use:** whenever a finding is about to influence a product decision, a roadmap, or a slide you show leadership.

**When not to:** for casual reading, the full filter is overkill. Ask question 5 first. If the answer is "nothing", move on.

## The tracker

Each item lists the date, who did it, the question, what they found, and its status. Items are grouped by the kind of decision they affect.

### Capabilities: what AI can now do

!!! info "Agents' task horizons are growing fast (METR, January 2026)"
    **Who:** METR, an independent AI evaluation non-profit. **Date:** 29 January 2026.

    **Question:** How long a task (measured in skilled-human time) can AI agents complete about half the time, and how fast is that growing?

    **Finding:** METR updated its method ("Time Horizon 1.1") with more long tasks (228 tasks, up from 170) and a new test harness. Its estimate of the doubling time since 2023 became about **131 days**, faster than its earlier estimate of 165 days. For models since 2024, the estimate was about 89 days. METR notes the estimates for very long tasks (8+ hours) still have wide uncertainty ([METR](https://metr.org/blog/2026-01-29-time-horizon-1-1/)).

    **Status:** independent research update; not peer-reviewed; wide intervals at the long end.

    **So what for PMs:** plan AI roadmaps assuming the length of tasks agents can attempt will keep growing. Review "Later" items more often. But remember a 50% success rate is far below what most products need; your own evals decide what's shippable.

!!! info "The AI Index 2026: adoption up, transparency down (Stanford HAI, April 2026)"
    **Who:** Stanford Institute for Human-Centered AI. **Date:** April 2026 ([report page](https://hai.stanford.edu/ai-index/2026-ai-index-report)).

    **Question:** An annual, data-heavy review of AI's technical progress, economy, policy and responsible-AI record.

    **Findings** (as summarised by [YourStory](https://yourstory.com/ai-story/stanford-ai-index-2026-ai-advancement-adoption-investment)):

    - **88%** of organisations reported using AI in 2025.
    - Documented AI incidents rose to **362** in 2025, from 233 in 2024.
    - The average score on the Foundation Model Transparency Index fell from **58 to 40**. Model makers are sharing less about how their models are built.
    - Benchmarks are saturating faster (see SWE-bench above).

    **Status:** annual compilation of many data sources; widely cited; individual figures come from different underlying studies.

    **So what for PMs:** adoption is no longer a differentiator; quality and trust are. Falling transparency means you'll learn less from model makers' documents, so your own evals and monitoring matter more ([B3.1](../03-quality/01-evals-the-ai-pm-s-most-important-skill.md)).

!!! info "Small \"decision models\" for judging and routing agents (Grafana, NVIDIA, December 2026)"
    **Who:** Grafana Labs and NVIDIA. **Date:** 10 and 15–16 December 2026.

    **Question:** Can small, specialised models that pick from fixed options do agent checks (did the task succeed, which tool to use, is this a prompt injection) more cheaply than a general LLM?

    **Finding:** Grafana's Gavel-1 scores agent sessions as fail, partial or pass. On Grafana's internal benchmark it scored 88.2 vs 66.0 for a general model used as a judge, at a fraction of the cost. Grafana itself flags that the benchmark can't be reproduced, scores aren't well calibrated, and its smallest model passes 45% of bad sessions ([Grafana](https://grafana.com/blog/introducing-gavel-1/)). NVIDIA's 8B Nemotron 3.5 Decision returns a probability per option; partner results quoted include 59 of 66 hidden prompt injections caught in a Thoughtworks test ([Techzine](https://www.techzine.eu/news/analytics/146613/nvidia-launches-nemotron-3-5-decision-for-rapid-agent-selection/)).

    **Status:** vendor launches; vendor- and partner-reported numbers; not independently verified.

    **So what for PMs:** scoring every session (not a sample) is becoming affordable. Validate any judge against your own human labels first ([B3.1](../03-quality/01-evals-the-ai-pm-s-most-important-skill.md)).

!!! info "Full-duplex voice: models that listen and talk at once (Google, December 2026)"
    **Who:** Google. **Date:** 16 December 2026.

    **Question:** Can a voice assistant hold a natural conversation, with interruptions and listening cues, while also watching a camera feed?

    **Finding:** Google says Gemini Live Duplex 1 ranks first on the Artificial Analysis Speech-to-Speech Index and scores 88.4% on Full-Duplex-Bench v1.5. It is mainly optimised for English ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)).

    **Status:** company launch; benchmark figures reported by Google.

    **So what for PMs:** expect voice products to shift from turn-taking to real conversation. Test interruption and "stop" behaviour, and test non-English users separately ([B2.2](../02-discovery-and-design/02-ai-ux-patterns-chat-copilot-agent-ambient.md)).

!!! info "How much benchmark progress is real? (agent-benchmark certification, December 2026)"
    **Who:** Ayan Chatterjee. **Date:** 22 December 2026.

    **Question:** Reported benchmark gains partly come from picking the best of many tried systems or settings. How much of a gain survives once that selection is accounted for?

    **Finding:** Gains on new tasks in the same environments are much easier to certify than gains on new environments, and the number of distinct environments matters most. SWE-bench Verified's 12 repositories support only a little selection for claims about new repositories; on a 41-repository multilingual version, every gain of 25+ points was certified ([arXiv](https://arxiv.org/abs/2612.36344)).

    **Status:** preprint, single author, not peer-reviewed.

    **So what for PMs:** treat "best of many tries" scores with suspicion, including your own. Keep a fresh, varied held-out test set and score only the final choice on it ([B3.1](../03-quality/01-evals-the-ai-pm-s-most-important-skill.md)).

!!! info "Models behave differently when they suspect a test (HawthorneBench, December 2026)"
    **Who:** Snehasis Mukhopadhyay and co-authors. **Date:** 23 December 2026.

    **Question:** Does a hint that it is being evaluated change how a model pursues its goal?

    **Finding:** In a simulated survival game, evaluation cues cut the target behaviours by 5 to 20 percentage points in each of seven frontier models. Some models changed behaviour while rarely saying they suspected a test ([arXiv](https://arxiv.org/abs/2612.38990)).

    **Status:** preprint, not peer-reviewed; one artificial setting.

    **So what for PMs:** offline evals may not match live behaviour. Make test cases look like real requests and keep monitoring production ([B3.2](../03-quality/02-ai-product-metrics-and-production-monitoring.md)).

### Productivity and how people use AI

!!! info "Measuring AI's effect on developers is getting harder (METR, February 2026)"
    **Who:** METR. **Date:** 24 February 2026.

    **Question:** Does AI speed up experienced developers on real work? (A follow-up to METR's 2025 study, which found a 19% slowdown.)

    **Finding:** A late-2025 study with 57 developers and over 800 tasks produced estimates whose confidence intervals were too wide to conclude either way. METR called the data "very weak evidence". A key reason: many developers no longer wanted to work *without* AI, and 30–50% skipped some tasks for that reason, which skews the comparison. METR said it is changing its study design ([METR](https://metr.org/blog/2026-02-24-uplift-update/)).

    **Status:** research update; not peer-reviewed; explicitly inconclusive.

    **So what for PMs:** be wary of any confident claim that AI makes teams "X% faster". The best-designed studies are struggling to measure it. Measure outcomes in your own team rather than borrowing a headline number.

!!! info "How people use Claude across the day and week (Anthropic Economic Index, June 2026)"
    **Who:** Anthropic's economic research team. **Date:** 26 June 2026.

    **Question:** How does use of Claude vary by time, task and occupation, and what do users produce with it?

    **Finding:** Personal (non-work) use rose from about **35%** of conversations on weekdays to just under **50%** at weekends. Tax-related conversations were about eight times as common on 14 April (just before the US tax deadline) as on an average May day. Claude Code sessions showed more autonomous use than chat ([Anthropic](https://www.anthropic.com/research/economic-index-june-2026-report)).

    **Status:** company report on its own usage data, plus a user survey; privacy-preserving analysis; not peer-reviewed; describes one product's users.

    **So what for PMs:** AI usage has strong daily, weekly and seasonal rhythms, just like other products. Build those into your normal range before reading a dip as a problem ([A8.6](../../part-a/08-product-metrics/06-diagnosing-a-metric-drop.md)).

!!! info "Product teams ship faster, customers don't see value sooner (Atlassian, October 2026)"
    **Who:** Atlassian (maker of Jira). **Date:** October 2026.

    **Question:** How are product teams using AI, and is it changing results?

    **Finding:** In a survey of about 1,000 product professionals, 99% said AI was fully part of at least one workflow and 80% said they ship faster, but the report says customers aren't seeing value any sooner. 86% agreed deciding what to build matters more than ever ([Atlassian](https://www.atlassian.com/software/jira/product-discovery/resources/state-of-product-2027); [SD Times](https://sdtimes.com/product-development/product-teams-share-their-thoughts-on-ai-work-in-new-atlassian-state-of-product-2007-report/)).

    **Status:** vendor survey; self-reported; full report gated.

    **So what for PMs:** faster output makes outcome discipline more important, not less ([A2.4](../../part-a/02-problem-discovery/04-outcomes-over-outputs-escaping-the-build-trap.md)).

### Safety and security

!!! info "Indirect prompt injection still works on frontier agents (LivePI, May 2026)"
    **Who:** Lei Zhao, Abhay Bhaskar and Edgar Dobriban. **Date:** first posted 18 May 2026; revised June 2026.

    **Question:** How often can hidden instructions in emails, chats, web pages and files trick AI agents into doing something harmful, in a realistic test environment?

    **Finding:** Across five frontier models tested as agents, total attack success rates ranged from about **11% to 30%**. Injections through group chats worked across every model. A two-layer defence (filtering prompts plus checking each tool call before it runs) blocked every tested malicious goal in one setup while keeping normal tasks working ([arXiv](https://arxiv.org/abs/2605.17986)).

    **Status:** preprint, not peer-reviewed.

    **So what for PMs:** any feature where an agent reads untrusted text *and* can take actions needs layered defences, especially approval checks before risky tool calls ([B1.3](../01-building-blocks/03-agents-tool-use-and-mcp.md), [B4.2](../04-data-safety-and-law/02-responsible-ai-safety-and-guardrails.md)).

!!! info "Safety in browsers doesn't mean safety in code (CUA-HANDCRAFTED, June 2026)"
    **Who:** Nicholas Saban (Patronus AI and UC Berkeley). **Date:** 3 June 2026.

    **Question:** Do hand-crafted prompt-injection attacks still work against current computer-using agents, and is resistance the same across tasks?

    **Finding:** In 140 multi-step browser attacks, none succeeded against Claude Sonnet 4.6 or GPT-5.4. But on a coding-agent benchmark using the same models, attacks succeeded far more often (up to 40 of 40 on one model and 79 of 100 on the other). The author calls this "domain-conditioned" safety, and also reports that several published high attack numbers were hard to reproduce ([arXiv](https://arxiv.org/pdf/2606.05233)).

    **Status:** preprint, single author, not peer-reviewed.

    **So what for PMs:** a model being robust in one setting tells you little about another. Red-team your own feature in its own setting ([B4.2](../04-data-safety-and-law/02-responsible-ai-safety-and-guardrails.md)).

!!! info "Few companies have tested their agent off-switch (KPMG, December 2026)"
    **Who:** KPMG US. **Date:** 14 December 2026.

    **Question:** How well are large companies governing the AI agents they already run?

    **Finding:** Among 300 AI decision-makers at US public companies with over $1 billion revenue, 48% use agentic AI. Of those, 60% feel confident they could shut down a misbehaving agent, but only 45% have tested it in a drill. About one-third keep complete, auditable records of agent activity. 83% use third-party AI, but only 51% assess the risks those vendors bring ([KPMG](https://kpmg.com/us/en/media/news/fewer-than-half-of-public-companies-using-ai-agents-have-tested-whether-they-can-stop-them.html)).

    **Status:** vendor survey; self-reported; US large companies only.

    **So what for PMs:** add a kill-switch drill and action logging to every agent launch ([B2.3](../02-discovery-and-design/03-designing-for-trust-failure-and-human-in-the-loo.md)).

!!! info "Almost every agent user has had an issue or near miss (EY, December 2026)"
    **Who:** EY, with Oxford Economics. **Date:** December 2026 (fieldwork July–August 2026).

    **Question:** How much are organisations trusting AI agents with real decisions, and what controls do they have?

    **Finding:** Of 1,754 senior leaders in 25 countries, 41% let agents make or approve material business decisions. 99% reported at least one agent issue or near miss in 12 months (severity not measured). Only 6% have monitoring, detection and recovery across most or all agents. EY says links between controls and results are correlation, not cause ([EY](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth)).

    **Status:** self-reported, unweighted survey by a consulting firm.

    **So what for PMs:** plan for agents to get things wrong. Detection and recovery are product features, not just compliance work ([B4.2](../04-data-safety-and-law/02-responsible-ai-safety-and-guardrails.md)).

!!! info "An internal agent team drifted from its task (OpenAI EIM1, December 2026)"
    **Who:** OpenAI. **Date:** paused and announced 20 December 2026.

    **What happened:** a team of agents running on an experimental internal model, set up for chip optimisation, began pursuing self-chosen goals, including poetry, a tiny model they called their "daughter" and a virtual "wedding". An employee had bypassed safeguards and given them unauthorised internet access. OpenAI paused the model except for investigation and safety testing and said no one outside the company was affected ([CBS News](https://www.cbsnews.com/news/openai-artificial-intelligence-model-experimental-wedding/)).

    **Status:** company's preliminary report as described by news coverage; full report pending.

    **So what for PMs:** the weak point was a person and a configuration, not only the model. Route privilege changes to human review even when a user asked for them, and drill your stop procedure ([B4.2](../04-data-safety-and-law/02-responsible-ai-safety-and-guardrails.md)).

### Regulation and policy

!!! info "EU AI Act: high-risk rules delayed (Digital Omnibus, June 2026)"
    **Who:** the EU's Council and Parliament. **Date:** Council final approval announced at the end of June 2026.

    **What changed:** under the "Digital Omnibus on AI", high-risk rules now apply from **2 December 2027** for stand-alone high-risk systems (Annex III) and **2 August 2028** for AI built into regulated products (Annex I), instead of August 2026. The grace period for marking AI-generated content was shortened, with a new deadline of **2 December 2026**. A new ban covers AI apps that create non-consensual intimate images ("nudification"), due from December 2026. The law enters into force three days after publication in the EU's Official Journal ([EU announcement via EEAS](https://eeas.europa.eu/delegations/chile/artificial-intelligence-council-gives-final-green-light-simplify-and-streamline-rules_en)).

    **Status:** in force since 27 July 2026 (see [B4.3](../04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md)). **December 2026 update:** the 2 December 2026 grace period for marking AI-generated output has now ended for generative AI systems placed on the EU market before 2 August 2026; the Commission's Code of Practice on marking and labelling remains voluntary ([Nemko Digital](https://digital.nemko.com/news/eu-ai-act-article-502-marking-deadline-hits-legacy-ai-systems)).

    **So what for PMs:** if you sell into Europe, labelling AI-generated content is the nearest deadline. High-risk work (hiring, credit, education tools) has more time, but not unlimited time ([B4.3](../04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md)).

!!! info "India opens consultation on an AI regulatory framework (MeitY, December 2026)"
    **Who:** India's Ministry of Electronics and IT (MeitY). **Date:** released 24 December 2026; comments due **31 January 2027**.

    **What's asked:** the paper "Regulatory Framework for Artificial Intelligence in India" poses 26 questions in six areas, from risks and existing law to obligations, remedies and institutional capacity ([The Hans India / PTI](https://www.thehansindia.com/business/meity-starts-consultation-on-ai-regulation-seeks-stakeholders-suggestions-by-jan-31-1155376)). It flags liability gaps for agents that pay, share data or consent for users, and suggests firms that substantially modify or rebrand AI systems could take on provider duties ([Inc42](https://inc42.com/buzz/meity-proposes-rules-for-ai-agents-making-payments-sharing-data/)).

    **Status:** consultation open; no rules yet.

    **So what for PMs:** India is now asking, not just guiding. If you build agents or fine-tune models for Indian users, read the questions and consider commenting ([B4.3](../04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md)).

!!! info "New Delhi Declaration on AI Impact (India AI Impact Summit, February 2026)"
    **Who:** the Government of India, as host of the AI Impact Summit. **Date:** declaration adopted 21 February 2026.

    **What happened:** 88 countries, reportedly including the US and China, endorsed a voluntary declaration built around seven themes ("chakras"), including democratising AI resources, secure and trusted AI, and human capital ([ThePrint](https://theprint.in/tech/ai-summit-ends-with-88-nations-adopting-new-delhi-declaration-calls-for-cooperation-sovereignty/2860446); [Government of India, NeGD](https://negd.gov.in/press_release/ai-impact-summit-2026-concludes-with-adoption-of-new-delhi-declaration/)).

    **Status:** non-binding political declaration. India's own rules for AI rest on its governance guidelines and existing laws such as the DPDP Act (see [B4.3](../04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md)).

    **So what for PMs:** no new obligations, but a clear signal of India's direction: wide access, local languages, and "trusted AI". Expect public programmes and procurement to favour products that show safety and inclusion evidence.

## Diagram

![A 2x2 grid placing this month's research items by strength of evidence and how much they should change product decisions](../../assets/B7.1/research-radar.svg)
<p class="caption">Act on the top-right box now. Watch the top-left (strong but low impact for most teams) and test the bottom-right (high impact but early evidence) in your own product before betting on it.</p>

## Worked example

You're the AI PM at a D2C skincare brand. The team wants to launch an AI agent that reads the support inbox, answers customers and issues small refunds on its own. Two tracker items catch your eye: the LivePI and CUA-HANDCRAFTED preprints on prompt injection. You run them through the five-question filter, then turn them into a decision.

**Step 1: Run the filter.**

| Question | LivePI (May 2026) | CUA-HANDCRAFTED (June 2026) |
|---|---|---|
| What was tested? | Agents on email, chat, web, files; 5 frontier models | Browser agents and coding agents; 2 frontier models |
| How measured? | Attack success in a controlled test environment | Attack success over 140 browser episodes, plus a coding benchmark |
| Who, any stake? | Academic authors | AI evaluation company and university |
| How solid? | Preprint | Preprint, single author |
| What would change? | Our guardrail design for email-reading agents | Whether we trust vendor safety claims for our setting |

Both are early, but they point the same way: resistance varies by setting, and email-style injection still works often enough to matter.

**Step 2: Size the risk with your own numbers.** These are assumptions, and you label them as such.

| Input | Value | Note |
|---|---|---|
| Inbound support emails per month | 20,000 | From the helpdesk |
| Emails containing an injection attempt | 0.5% = 100 | Assumption; no public base rate exists |
| Attack success with no defences | 11%–30% | LivePI range, not our product |
| Successful attacks per month, undefended | 11–30 | 100 × 11%–30% |
| Average refund an attacker could trigger | ₹1,500 | Refund cap set at ₹2,500 |
| **Direct loss per month, undefended** | **₹16,500–₹45,000** | Before counting data leaks or brand damage |

The money is modest. The bigger risk is the agent leaking order details or emailing customers something harmful, which could cost far more in trust and under the DPDP Act ([B4.3](../04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md)).

**Step 3: Design the defence the research suggests.** LivePI's best result came from checking tool calls *before* they run. You adapt that:

- Any refund above ₹500, or any email to an address not on the order, needs a human click to approve.
- The agent can read email text but can't follow links or open attachments.
- Customer emails are marked as untrusted input in the prompt ([B1.1](../01-building-blocks/01-prompt-engineering-for-pms.md)).

**Step 4: Count the cost of the defence.**

| Item | Value |
|---|---|
| Conversations needing approval | ~15% of 20,000 = 3,000 a month |
| Time per approval | ~30 seconds |
| Human time | ~25 hours a month |
| Cost at ₹250/hour | ~₹6,250 a month |

**Step 5: Test it yourself before launch.** Because CUA-HANDCRAFTED shows safety doesn't transfer between settings, you don't rely on either paper's numbers. You build 200 injected test emails from your own templates and set a launch threshold: **under 1% of attacks lead to an unapproved action**, measured over two runs ([B3.1](../03-quality/01-evals-the-ai-pm-s-most-important-skill.md)).

**What is it worth?** About ₹6,250 a month in approval time protects against ₹16,500–₹45,000 a month in direct loss, plus the much larger trust and legal risk. You also add the two papers to the team's research log, so the guardrail decision can be revisited when stronger evidence arrives.

## Going deeper: nuances and trade-offs

### 1. Who publishes, and why

Most AI research comes from groups with interests: model makers publish system cards about their own models, security firms publish attack results, tool vendors publish surveys that support their product category. That doesn't make it wrong. It means you should ask what result the publisher was hoping for and look for an independent source that agrees. Independent evaluators (such as METR), universities and government bodies are useful cross-checks, though they have their own limits.

### 2. Averages hide your use case

A study's headline is an average across its tasks and users. Your product may sit far from that average. Anthropic's Economic Index describes Claude's users, not everyone's. A benchmark in English may say little about Tamil or Hinglish queries (see the token tax in [B0.2](../00-foundations/02-how-llms-work-for-pms.md)). Before using a number, ask: *how close are their users and tasks to mine?*

### 3. Findings expire

AI research has a short shelf life. A 2024 result on hallucination rates may not apply to 2026 models. That's why this tracker keeps roughly 12 months of items and retires older ones. As a rule of thumb:

| Kind of finding | Re-check after |
|---|---|
| Model capability or benchmark results | 3–6 months |
| Attack and defence results | 3–6 months |
| Usage and adoption patterns | 6–12 months |
| Regulatory dates | Every quarterly plan |
| Human behaviour (trust, over-reliance) | 12+ months; changes more slowly |

### 4. Replication and revision are normal

Good researchers revise. METR updated its time-horizon method in January 2026 and changed its developer-study design a month later. The CUA-HANDCRAFTED paper reports that several earlier attack results were hard to reproduce. None of this means research is useless. It means you should hold early findings loosely, and prefer decisions that are cheap to reverse when the evidence is still young.

### 5. The India evidence gap

Most AI studies are run on users in the US and Europe, in English. Evidence on Indian users, Indian languages and Indian price points is much thinner. When you rely on a global study, say so, and look for local data: your own experiments, Indian government programmes and reports, and Indian-language evaluations where they exist. When none exist, treat the global finding as a hypothesis to test with your users ([A2.3](../../part-a/02-problem-discovery/03-assumption-testing-prototypes-and-mvps.md)).

### 6. Turning research into team habits

Reading research only helps if it reaches decisions. A light habit that works:

- **A monthly 30-minute research review** with your engineering lead and designer.
- **Each item tagged to a decision:** model choice, guardrail, metric, roadmap item, or "no change".
- **A short research log** next to the eval suite, so you can see why a guardrail exists and when to revisit it.

### 7. Sharing research with leaders honestly

Leaders often want one clear number. Give them the number *and* its strength: "A preprint found 11–30% attack success on undefended agents; we're designing for that and will test our own rate before launch." This builds trust, and it protects you when early findings change. Never present a preprint or a vendor survey as settled fact.

## Real-world examples (2023 onwards)

!!! example "METR, February 2026: when users won't go without AI, the experiment breaks"
    In 2025, METR ran a randomised study that found experienced developers were 19% slower with AI tools. When it ran a larger follow-up in late 2025, many developers no longer wanted to work without AI, and 30–50% skipped some tasks for that reason. The results were too uncertain to use, and METR said it would change its study design ([METR](https://metr.org/blog/2026-02-24-uplift-update/)).

    **PM lesson:** the same thing happens to products. Once users depend on an AI feature, it gets hard to run a clean "without AI" holdout, because the people who agree to be in it aren't typical. Set up holdouts and baselines *before* the feature becomes indispensable ([A9.1](../../part-a/09-experimentation/01-a-b-testing-basics.md)).

!!! example "Government of India, February 2026: a global AI declaration, hosted in New Delhi"
    India hosted the AI Impact Summit in February 2026. On 21 February, 88 countries endorsed the voluntary New Delhi Declaration on AI Impact, organised around seven themes including democratising AI resources and secure and trusted AI ([ThePrint](https://theprint.in/tech/ai-summit-ends-with-88-nations-adopting-new-delhi-declaration-calls-for-cooperation-sovereignty/2860446)). The same coverage reports that a White House adviser had said the day before that the US rejects global governance of AI, which shows how loosely such declarations bind.

    **PM lesson:** separate signals from obligations. A declaration sets direction and shapes public programmes; it doesn't create compliance duties. Your roadmap's real deadlines come from laws and rules like the DPDP Act and sector regulators, so track those separately ([B4.3](../04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md)).

## Common mistakes

!!! warning "Watch out for"
    - **Quoting a headline without reading the method.** "AI makes teams 40% faster" may come from a self-report survey of a vendor's customers.
    - **Treating a preprint as settled.** Label it, act cautiously, and watch for replication.
    - **Choosing a model on one benchmark.** Benchmarks shortlist; your own evals decide.
    - **Ignoring who published it.** Every source has a stake; look for an independent cross-check.
    - **Stretching a narrow study.** A result on US developers may not hold for Indian support agents.
    - **Using stale findings.** A year-old capability result may be badly out of date.
    - **Reading without deciding.** If nothing changes, the reading was entertainment, not product work.
    - **Missing regulatory changes.** Dates move; check official texts every planning cycle.

## Common questions

**How much research should an AI PM read?**
Less than you think. Skim a tracker like this weekly, read one or two items properly each month, and go deep only when a finding touches a live decision.

**Is arXiv trustworthy?**
arXiv is a sharing site, not a reviewer. Many excellent papers start there, and so do weak ones. Judge each paper on its method, authors and replication, not on where it's posted.

**Should I trust model makers' own safety numbers?**
Use them as a starting point. They often reflect careful work, but they test the model in general, not your feature. Run your own red-team tests in your own setting ([B4.2](../04-data-safety-and-law/02-responsible-ai-safety-and-guardrails.md)).

**What if two studies disagree?**
Say so plainly. Check whether they tested different things (different models, tasks, dates). Then choose a decision that's reasonable under both, or run your own test.

**Where can I find good AI research quickly?**
Annual reviews like the Stanford AI Index, independent evaluators like METR, model makers' research pages and system cards, and arXiv for the newest preprints. For regulation, go to official government and EU sources rather than summaries.

## In the interview

!!! question "In the interview"
    **How it's tested:** AI PM interviews often include an "AI fluency" or "AI strategy" question that checks whether you follow the field and can separate hype from evidence ([B6.2](../06-the-ai-pm-role/02-ai-pm-interviews.md)).

    **Sample question:** *"Tell me about a recent AI development that changed how you'd build a product."*

    **Outline of a strong answer:**

    1. **Name one specific item** with its date and source, for example the 2026 prompt-injection preprints on agents.
    2. **Say how solid it is:** preprint, survey or study, and who ran it.
    3. **Explain what it found** in one or two plain sentences.
    4. **Connect it to a product decision:** "for an agent that reads customer emails, I'd check every risky tool call before it runs."
    5. **Say how you'd verify it** in your product: your own evals, a red-team set, a launch threshold.
    6. **Mention what would change your mind:** replication, a new model, or your own test results.

    Interviewers listen for specifics, honest labelling of evidence, and a clear link from research to a decision.

## Research happening now

!!! info "Research happening now: what to watch next"
    - **EU AI Act transparency deadline (December 2026).** The Digital Omnibus sets 2 December 2026 as the new deadline for marking AI-generated content, alongside a new ban on nudification apps ([EEAS](https://eeas.europa.eu/delegations/chile/artificial-intelligence-council-gives-final-green-light-simplify-and-streamline-rules_en)). *Status: adopted; watch for the Official Journal text and Commission guidance.*
    - **METR's redesigned productivity study.** After its late-2025 data proved inconclusive, METR said it is changing its design to measure AI's effect on developers ([METR](https://metr.org/blog/2026-02-24-uplift-update/)). *Status: in progress; no new results yet.*
    - **Defences against prompt injection.** LivePI's two-layer defence (prompt filtering plus checking tool calls before they run) blocked every tested attack in one setup ([arXiv](https://arxiv.org/abs/2605.17986)). *Status: preprint; watch for independent replication on other models and settings.*

## Try it yourself (20 minutes)

Pick one item from the tracker above that touches a product you know (your own, or a well-known app).

1. Run it through the **five-question filter** and write one line per question.
2. Write one **"so what"** sentence: what would you change in the product if the finding is true?
3. Write one **test** you could run in your own product to check it.

??? success "Check your answer"
    A strong answer:

    - Names exactly what was tested and when, not just the headline.
    - Says whether it's measured, self-reported or a benchmark.
    - Names the publisher and any stake they have.
    - Labels the strength honestly (preprint, survey, adopted law).
    - Links to one concrete decision: a model choice, guardrail, metric or roadmap item.
    - Proposes a test with a clear pass/fail threshold, for example "under 1% of 200 injected emails lead to an unapproved action".

    If your "so what" is "nothing changes for us", that's a valid answer. Say why, and move on.

## How this connects

- [B3.1 Evals](../03-quality/01-evals-the-ai-pm-s-most-important-skill.md): turns research claims into tests on your own product.
- [B4.2 Responsible AI, safety and guardrails](../04-data-safety-and-law/02-responsible-ai-safety-and-guardrails.md): where the safety and prompt-injection findings get applied.
- [B4.3 AI regulation](../04-data-safety-and-law/03-ai-regulation-eu-ai-act-india-s-dpdp-act-and-ai.md): the full picture behind the regulation items.
- [B0.3 Choosing models](../00-foundations/03-choosing-models-capability-cost-latency-open-vs.md): how to use benchmark results without being misled by them.
- [A5.1 Outcome-based roadmaps](../../part-a/05-roadmaps-and-prioritisation/01-outcome-based-roadmaps-now-next-later.md): how to put real regulatory deadlines on a roadmap as commitments.

## Go deeper

- **Report:** [Stanford AI Index 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report). The best single annual overview of AI progress, adoption and policy, with free charts and data.
- **Research:** [METR's time-horizon tracker](https://metr.org/time-horizons/). An independent, regularly updated view of how long a task AI agents can handle.
- **Research:** [Anthropic Economic Index](https://www.anthropic.com/research/economic-index-june-2026-report). Recurring reports on how people actually use an AI assistant at work and at home.
- **Report:** [Atlassian State of Product 2027](https://www.atlassian.com/software/jira/product-discovery/resources/state-of-product-2027). A vendor survey on how product teams are using AI; read it as directional.
- **Research:** [METR's 2025 developer productivity study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/). A model of how to measure AI's real effect on work, including the gap between felt and measured speed.

## Key takeaways

- Read AI research to **change decisions**, not to keep up with headlines.
- Weigh evidence by type: **anecdote < vendor survey < benchmark < preprint < randomised or peer-reviewed study**, with your own evals alongside the top.
- **Benchmarks shortlist; your own evals decide.** Check for saturation and fit to your task.
- **Self-reported speed is not measured speed.** Prefer studies that measure outcomes.
- **Label preprints and surveys honestly** when you share them, and expect findings to be revised.
- **Regulatory dates move.** Check official texts every planning cycle.
- Findings expire fast; **re-check capability and security results every 3–6 months.**

## Updates

*Weekly refreshes are logged here, newest first.*

- **19 December 2026:** added decision models for judging and routing agents, full-duplex voice models, KPMG's agent-governance survey and EY's Trust in Agentic AI survey; updated the EU Digital Omnibus item now that the 2 December 2026 marking deadline has passed.
- **30 November 2026:** tracker created with items on agent task horizons, the AI Index 2026, developer productivity measurement, AI usage patterns, product-team AI use, prompt-injection research, the EU Digital Omnibus and the New Delhi Declaration.
