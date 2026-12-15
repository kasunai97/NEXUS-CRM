# Nexus-CRM Research Reference for Product Requirements

Nexus-CRM targets a large, under-served segment—independent consultants, creatives, and technical specialists managing 5–10 active clients—by replacing passive manual CRMs and fragmented spreadsheets with a lightweight, human-in-the-loop (HITL) sales copilot. Across 2025–2026 workforce, sales-operations, and API-pricing data, the core product hypothesis holds up strongly: solo specialists lose roughly 38–45% of their workweek to unpaid administration and prospecting in broad industry benchmarks, while existing tools fail them because they either demand heavy manual data entry (traditional CRMs and Notion templates), omit deal pipelines entirely (personal CRMs like Dex and Mesh), or price and blast at enterprise SDR scale ($250–$3,750/month). Meanwhile, a sharp drop in fixed-capability AI inference costs between 2023 and late 2026—up to 682x for GPT-4-class intelligence since March 2023 —brings modeled monthly variable COGS for an active solo user down to roughly $3.38 for core text workflows, or $5.96–$9.88 with 10 hours of audio transcription, making an illustrative $29–$49/month agentic SaaS tier economically viable for the first time.

Three strategic constraints should anchor the Product Requirements Document (PRD). First, *no independent population survey measures CRM abandonment specifically among solo freelancers*; abandonment must be inferred from broader B2B CRM data-decay surveys (76% of CRM users report less than half of their CRM data is accurate, per Validity's 2025 study), small-business reliance on Excel and email, and the widespread DIY market for Notion follow-up templates. Second, *autonomy must stop at external commitments*: Anthropic's August 2026 developer-tool data shows users approved 97% of granular permission prompts without catching errors, whereas they rejected 39% of higher-level plans, meaning Nexus-CRM should automate reversible internal prep while gating external emails behind an evidence-backed Approval Queue. Third, *Google's CASA security assessment imposes a 100-user cap and an "unverified app" warning* on apps requesting direct Gmail read access before verification, making a unified inbox API (such as Aurinko) or early CASA budgeting an immediate architectural decision.

---

## User Insights

### Target Market Scale and AI Readiness

The solo specialist persona sits inside the fastest-growing, highest-earning tier of the independent workforce. According to MBO Partners' 2026 *State of Independence* study (which follows a survey methodology of US residents including over 1,100 independent workers), a record 74.9 million Americans now earn independent income—up from 72.9 million in 2025—with full-time independent status growing 114% since 2020 to represent 22% of all full-time US workers. Within that pool, nearly 12 million Independent Service Professionals build businesses around specialized expertise, almost 6 million independents earn more than $100,000 annually (up from 5.6 million in 2025, an 86% jump since 2020), and 78% plan to stay independent or build a larger business. Upwork's July 2026 *Future Workforce Index* similarly reports that the share of skilled US knowledge workers freelancing rose from 28% in 2025 to 38% in 2026, with full-time skilled freelancers earning a median of $85,000 in 2024 (per Upwork's April 2025 report) and $67,000–$85,000 across 2026 industry benchmarks.

These specialists are already AI-fluent, yet standalone chat tools have not eliminated their administrative overhead. MBO Partners' 2025 study found 74% of independents use generative AI (versus 69% of traditional employees), saving an average of nine hours per week, and Upwork's July 2026 report notes 41% of freelancers already use AI agents for autonomous task execution. However, in Smallpdf's April 2026 survey of 397 freelancers, consultants, and solo operators, 48% reported that AI had done little to reduce their actual administrative work. The implication for the PRD is straightforward: the target user does not want another blank AI chat tab; they need AI wired directly into their inbox, calendar, and client pipeline so routine admin runs automatically.

### Current Habits, Time Loss, and the Feast-or-Famine Cycle

Solo specialists rarely stall from weak craft; they stall because client delivery and business development fight for the same fixed hours. Across self-reported 2026 benchmarks, non-billable work consumes roughly 38–45% of a typical week—though definitions vary widely by region and study, with freelancermap's 2026 DACH study reporting 12% non-billable time and Smallpdf's April 2026 survey reporting 204 administrative hours per year. In SoloHourly's 2026 pricing study (analyzing over 10,000 data points across 14 countries), freelancers bill for only 55% of hours worked, with sustainable billable capacity capping at 22–26 hours weekly; business consultants average just 16 billable hours against 24 unbillable admin hours per week. A self-reported 2026 survey of 5,000 users on Jobbers.io—an indicative platform sample rather than a population census—breaks down where non-billable hours leak:

| Weekly Activity Category | Avg. Hours / Week | Share of 40-Hr Week | Primary Friction Driver |
| --- | --- | --- | --- |
| Billable client work | 24.7 h | 61.8% | Capped by context-switching and unbilled admin |
| Client prospecting and proposals | 4.9 h | 12.3% | Cold research, manual outreach, proposal chasing |
| Admin, invoicing, and contracts | 3.2 h | 8.0% | Scattered docs, manual tracking |
| Unproductive communication | 2.6 h | 6.5% | Hunting email threads, re-explaining scope |
| Payment chasing and fee management | 2.5 h | 6.3% | Late invoices (91% paid late at least once in an Authors Guild/Freelancers Union survey) |
| Platform and profile management | 2.1 h | 5.3% | Updating profiles across marketplaces |
| Total non-billable time | 15.3 h | 38.2% | $25,704/yr unrealized at $35/hr; $2,000/mo illustrative value at $100/hr for 5 hrs/wk reclaimed |

This time compression drives the "feast-or-famine" revenue cycle. When a specialist is busy delivering for 5–10 clients, business development is the first calendar block dropped. As industry practitioners note, losing even one anchor client can trigger a 15–30% revenue hit, plunging an operator with an empty pipeline straight into famine mode. That income volatility carries measurable financial stress: the Federal Reserve Board's May 2026 survey found 22% of self-employed adults struggled to pay bills due to varying income, versus 10% of payroll employees. Moreover, marketplace commissions—such as Upwork's variable 0–15% fee (typically ~10% after its May 2025 overhaul) or Fiverr's flat 20%—cost $8,000–$16,000 annually on $80,000 in gross billings, giving mid-to-high-earning specialists a strong financial incentive to win direct clients via outbound outreach and referrals.

### Current Workarounds and Peak Frustration Moments

Today, solo specialists stitch together Gmail or Outlook, LinkedIn, Google Calendar, a general-purpose AI subscription (ChatGPT or Claude, used by ~58% of AI-adopting freelancers), and either a spreadsheet or a DIY Notion CRM template. Notion templates rely on strict manual discipline—requiring a "20-second habit" to log every call and assign a follow-up date, paired with a weekly 15-minute Monday or Friday sweep of a "Follow-Up Today" filtered view. Because Notion lacks native email sync, LinkedIn capture, or automated sequence triggers, the habit collapses as soon as client delivery peaks.

Four specific moments generate the sharpest daily frustration and lost revenue:

1. **Post-proposal silence and follow-up guilt.** Prospects vanish between a buried Gmail thread and row 47 of an unvisited spreadsheet. Freelancer sales guides commonly cite that 80% of sales require five or more touches—or two to three strategic follow-ups for solo consultants—yet most operators give up after one nudge because writing non-apologetic follow-ups feels awkward and emotionally draining.
2. **Pre-call context assembly.** Before a discovery or client check-in call, specialists routinely spend 15 minutes hunting across browser tabs to reconstruct an old email brief, locate a proposal, and check whether the contact changed jobs on LinkedIn.
3. **Post-call memory decay.** Commitments spoken aloud during calls sit trapped inside raw notes or transcripts without an assigned owner or deadline, causing action items to slip through the cracks.
4. **Slow inbound inquiry response.** Consulting playbooks cite that replying within 5 minutes rather than 30 minutes sharply improves booking conversion, yet solo operators in deep client work cannot monitor inboxes nonstop.

---

## Competitive Landscape

### Why Existing Tools Fail the Solo Specialist

Existing software splits into four categories, none of which solves automated context capture, pipeline tracking, and human-approved outreach for a team of one.

**Enterprise and SMB Pipeline CRMs (HubSpot, Pipedrive, Attio)** act as passive databases built on the assumption that a sales rep or RevOps admin is paid to update fields. Across B2B sales teams, Salesforce's 7th Edition *State of Sales* (2025–2026) finds reps spend only 40% of their week selling while ~17% goes to manual data entry. Validity's 2025 data-management study reports 76% of CRM users say less than half of their CRM data is accurate and complete. In LinkMatch's November 2026 telemetry study of 4.19 million LinkedIn-to-CRM saves across 5,061 users, automating LinkedIn capture eliminated a median of 30 manual entries/month (42/month for Pipedrive and Zoho Recruit users, and 379–782/month for top-decile users, saving ~8.1 hours/month), while median CRM users logged *zero* notes or conversations in a typical month. Pricing and complexity widen the mismatch: Pipedrive's $14/seat Lite tier omits email sync and automations (requiring Growth at $39/seat billed annually, or Advanced at $34 in earlier tiers), HubSpot jumps from Starter ($15–$20/seat) to $90/seat Sales Pro with a required ~$1,500 onboarding fee, and Attio ($0 for 3 seats, $35/seat Plus, $79/seat Pro billed annually) launches as a blank database requiring custom views and gates sequences behind Pro.

**Personal and Relationship CRMs (Dex, Mesh/formerly Clay.earth, Folk)** solve manual data entry via email, calendar, and social sync, but leave out revenue execution. Dex ($12–$20/month entry, $34/month Professional) and Mesh (acquired by Automattic; free up to 1,000 contacts, ~$10/month annual Pro) shine at pre-meeting briefs and "keep-in-touch" nudges. However, neither tracks deals, proposals, or retainer pipelines—their nudges cannot tell a £40k open proposal apart from an old colleague due for coffee—and neither sends or sequences outreach. Folk ($20–$24/user/month Standard annual) offers best-in-class LinkedIn Chrome capture, but is built and priced for small teams, gates email sequences behind its $40/user/month Premium tier, and still depends on manual note-taking.

**Prospecting Workbenches and Autonomous AI SDRs (Clay.com, 11x, Artisan, AiSDR)** fail solo specialists on budget, complexity, and brand risk. Clay.com is a pre-CRM enrichment spreadsheet starting at $149–$185/month with a 10–15 hour learning curve. Autonomous AI SDRs price for SDR headcount replacement: 11x Alice starts at $3,750/month billed annually ($45,000/year for 2,000 prospects/month), Artisan starts around $250–$280/month self-serve (~500 leads, mailboxes extra) and scales to $1,000–$3,000/month, and AiSDR charges $250/month Solo (200 contacts) or $900/month Explore billed quarterly. Equally fatal for a solo specialist selling into a tight-knit niche, unreviewed volume blasts risk destroying personal reputation; critical user reviews of AI SDRs cite generic copy and extreme failures such as 1,400 automated emails yielding zero responses or 0.07% positive replies.

**DIY Stacks (Notion + ChatGPT + Otter/Fathom)** keep direct software bills near $0–$20/month, yet force the user to act as human middleware—copying transcripts into ChatGPT, pasting tasks into Notion, and manually checking Gmail for replies.

| Tool Category & Examples | 2026 Entry / Useful Pricing | Strengths for Solo User | Why It Fails / Feels "Too Much" |
| --- | --- | --- | --- |
| Enterprise/SMB CRMs (HubSpot, Pipedrive, Attio) | HubSpot $0 / $15–$90/seat; Pipedrive $34–$39/seat (sync/sequences); Attio $0 / $35–$79/seat | Visual Kanban pipelines, native sequences on mid/top tiers | Passive databases needing manual entry; bloated marketing hubs or blank-slate setup; costly automation tiers |
| Personal CRMs (Dex, Mesh/Clay.earth, Folk) | Dex $12–$34/mo; Mesh $0–$20/mo; Folk $20–$40/user/mo | Auto inbox/calendar sync, pre-meeting briefs, LinkedIn capture | Dex and Mesh lack deal pipelines and proposal tracking; none run end-to-end outbound drafting |
| AI SDRs & Enrichers (Clay.com, 11x, Artisan, AiSDR) | Clay.com $149–$185/mo; Artisan $250–$1,000+/mo; AiSDR $250–$900/mo; 11x $3,750/mo | Automated list enrichment and multi-touch outbound | 5x–100x over-priced for 5–10 client operators; robotic unreviewed blasts threaten niche reputation |
| DIY Stacks (Notion + ChatGPT + Otter/Fathom) | $0–$20/mo | Flexible, familiar, zero lock-in | No live email state; breaks under delivery pressure; manual copy-paste across 3–4 tabs |

### The Strategic Gap

Nexus-CRM fills an open gap: the **Agentic Solo Revenue Copilot** (illustrative target pricing of $29–$49/month). It pairs the automatic inbox and calendar memory of personal CRMs with a simple 5-stage pipeline built around *proposals and active retainers*, plus an AI teammate that researches prospects, stages reply-aware follow-up drafts, and converts call commitments into dated tasks—while never sending an email without the specialist's explicit sign-off.

---

## Market Timing

### Why This Was Economically Impossible Two Years Ago

Two years ago (early to mid-2024), running an ambient agent that continuously triages email, scrapes live web signals, drafts voice-matched outreach, and extracts structured tasks from transcripts broke unit economics for a ~$29/month solo tool. Reliable agentic reasoning in early 2024 depended on GPT-4 ($30 input / $60 output per 1M tokens) or GPT-4 Turbo ($10 / $30) before GPT-4o arrived in May 2024 ($5 / $15, later $2.50 / $10).

By October 2026, an independent price index by The Brief Script highlights a crucial split: while top *frontier* reasoning models have grown more expensive (e.g., GPT-6 Astra at $10/$50 and GPT-5.5 Pro at $30/$180 per 1M tokens), the cost of a *fixed capability tier* has collapsed—682x cheaper for GPT-4-level intelligence since March 2023 ($37.50 blended to pennies) and 17x cheaper for GPT-5-level intelligence over 14 months ($3.44 in August 2025 to $0.20 on GPT-6 Luna and Claude Haiku 5.5). Workhorse mid-tier models like Claude Sonnet 5.5 and GPT-6.1 Sol list at $2.00/$10.00 per 1M tokens (with prompt caching discounting repeated system/style context by 90%, to $0.20/1M), while fast triage models like Claude Haiku 5.5, GPT-6 Luna, and Gemini 2.5 Flash-Lite cost $0.10/$0.40–$0.50 per 1M tokens.

To quantify this shift, an illustrative monthly unit-economics model for an active Solo Specialist—30 new prospects researched (2 web searches and 3 pages scraped each), 80 email drafts, 20 hours of meeting notes/transcripts processed, and 600 inbox emails triaged (1.07M Tier-1 input / 0.12M output tokens; 1.20M Tier-2 input / 0.18M output tokens)—shows how variable COGS flipped from unprofitable to SaaS-grade margins:

| Modeled Monthly COGS per Active User | Early 2024 (GPT-4 + GPT-4T) | Mid-2024 (GPT-4o + 3.5T) | Late 2026 (Mid-Tier Uncached) | Late 2026 (Routed LLM + Exa + Aurinko) |
| --- | --- | --- | --- | --- |
| Tier 1 Reasoning & Drafting (1.07M in / 0.12M out) | $39.30 | $7.15 | $3.34 | $1.16 (30% Sonnet 5.5 / 70% Flash/Mini) |
| Tier 2 Inbox Triage (1.20M in / 0.18M out) | $17.40 (GPT-4 Turbo) | $0.87 | $0.21 (Haiku 5.5 / Luna) | $0.21 |
| Live Web Prospect Research (Exa: 60 searches, 90 pages) | Not standard | Not standard | — | $0.51 |
| Unified Inbox & Calendar Sync (Aurinko <5 GB) | — | — | — | $1.50 |
| Total Modeled Monthly Variable COGS | $56.70+ (LLM only) | $8.02+ (LLM only) | $3.55 (LLM only) | $3.38 (Core) / $5.96 (+10h Deepgram) / $9.88 (+10h Recall.ai) |

At $3.38/month in modeled core COGS (or $5.96–$9.88 with 10 hours of audio transcription), an illustrative $29/month subscription retains roughly 66–88% gross margin before fixed Vercel/Supabase hosting and payment fees (`($29 - $9.88) / $29 = 65.9%`; `($29 - $3.38) / $29 = 88.3%`), whereas early-2024 inference alone cost nearly double a $29 retail price. Technically, schema-enforced structured outputs combined with tool calling (Vercel AI SDK 6/7) and serverless durable sleep/checkpoint primitives (Vercel Workflow/Inngest) also matured in 2025–2026, eliminating the brittle JSON parsing and function-timeout workarounds of 2024.

### Why This Product Is Essential Today

On the market side, generic cold outreach stopped paying off. Instantly's benchmark across billions of emails recorded a 3.43% average cold reply rate in 2025, and 2026 outbound analyses report typical reply rates compressing from 5–10% in 2020 to 1–3%. Meanwhile, Gmail and Yahoo (enforced February 2024, tightened November 2025) and Microsoft Outlook (enforced May 5, 2025) mandate SPF, DKIM, and DMARC alignment plus spam complaint rates below 0.3% (Gmail recommends under 0.1%), rejecting non-compliant mail with `5.7.26` or `550 5.7.515` errors. Safe 2026 outbound ceilings sit around 40–50 cold emails per inbox per day.

Because spray-and-pray volume is blocked or ignored, signal-driven relevance is essential. A Q1 2026 vendor analysis by Coffee.ai of 11,000 first-touch cold emails reported that messages referencing a specific, timely buying signal earned a **19.4% reply rate versus 3.1%** for merge-field templates under identical ICP conditions. A solo specialist juggling 5–10 active clients cannot manually research 30 prospects a month to capture that lift without an automated research-and-drafting partner.

---

## Feature Best Practices

### Human-in-the-Loop UX: Preventing Approval Fatigue

The sharpest UX risk in an "Agentic Sales Hub" is poorly designed human review. Research on human-AI collaboration shows that drowning users in micro-approvals creates rubber-stamping rather than safety: Anthropic's August 2026 developer-tool findings (cited in UX analyses) showed users clicked approve on **97% of individual permission prompts** and caught only **13.6%** of disguised risky commands, yet engaged seriously when reviewing *plans*, rejecting **39% of proposed plans**. Furthermore, as AI drafts get cleaner, reviewers stop reading closely and miss rare, high-stakes hallucinations.

To prevent an empty "approval ritual", Nexus-CRM should implement **Reversibility-Based Autonomy** (distinguishing two-way reversible doors from one-way irreversible commitments):

| Workflow Action | Risk / Reversibility | Recommended Autonomy Tier | UX Implementation Standard |
| --- | --- | --- | --- |
| Prospect web enrichment & signal detection | Reversible / Internal | Fully Autonomous | Run on lead creation/schedule; display clickable source URLs beside every fact |
| Inbox triage & reply detection | Reversible / Internal | Fully Autonomous | Auto-classify replies and *immediately* halt queued follow-up drafts |
| Meeting notes/transcript -> tasks & summary | Reversible / Internal | Autonomous + Quick Review | Stage under the client/deal card with owner & due date; allow 1-click edit/dismiss |
| Sending cold outreach or follow-up emails | Irreversible / External | Gated (Approval Queue) | Present daily batched queue with "Why Now" trigger evidence + 1-click Edit/Skip/Send |
| Archiving or closing stale leads | Reversible / Internal | Recommend + 1-Click | Surface cleanup suggestions in a weekly Friday/Monday digest rather than auto-deleting |

Four design rules make the Approval Queue work in practice: cap daily queue volume so reviews stay deliberate rather than rushed; **escalate with a concrete reason** (for example, *"Drafted Follow-Up #2: 6 days since proposal + prospect posted a hiring update yesterday"*); make **Skip / Snooze** as single-click cheap as **Approve & Send**; and track **review dwell time and edit rate** in product analytics—if most approvals happen in under two seconds, the UI is encouraging blind clicks rather than judgment.

### Prospect Research and Non-Robotic Email Drafting

Generic AI email writers sound robotic because they invent fluff from static model weights instead of grounding copy in real prospect context. Best-in-class 2026 personalization separates **live signal discovery** from **constrained three-layer drafting**. Every prospect dossier should prioritize timely external signals—funding events, leadership changes, new job postings, recent LinkedIn posts, or project milestones—over generic company summaries, with clickable citations so the specialist can verify every claim in five seconds.

When drafting, enforce a tight **5–6 sentence, sub-100-word structure**: a 1–2 sentence verified signal hook, a 1-sentence relevance bridge to the specialist's expertise, and a 1–2 sentence low-friction ask. Rather than generic "friendly/formal" tone dropdowns, match the user's natural voice by retrieving 3–5 of their own historical sent emails via vector similarity as few-shot style examples, and explicitly instruct the model to avoid apologetic clichés like *"Just circling back"* or *"Sorry to bother you"*. Build follow-up sequences around proven solo rhythms—such as a Day 2–5 specific proposal check-in, a Day 12–14 no-pressure resource share, and a Day 21 direct closure note—that auto-cancel within five minutes of any prospect reply via webhook. Finally, pair outbound drafting with an automated **Pre-Meeting Brief** delivered 60 minutes before calendar calls (combining past threads, open tasks, and fresh prospect news), which users of Dex and Mesh consistently rank among their most valuable daily workflows.

### Turning Messy Notes into Actionable Pipelines

Meeting summaries fail when commitments stay trapped inside prose documents. Modern meeting-intelligence tools extract three distinct structured outputs: **Decisions Made**, **Open Questions/Blockers**, and **Action Items**. Every extracted action item must require three fields—**task description**, **named owner** (specialist versus client, using speaker labels), and **due date**—because a vague bullet without an owner or deadline rarely gets executed.

Equally important, **do not force an external meeting bot onto every call**. Solo consultants often hold sensitive 1:1 discovery or advisory conversations where a third-party bot joining Zoom or Teams feels awkward or breaches client policy. Adopt Granola's low-friction hybrid standard: make (1) pasting messy rough notes or dropping a quick voice memo the instant default, (2) uploading an audio recording a one-click path, and (3) an optional calendar-triggered bot strictly opt-in with participant consent prompts. Across the pipeline board, enforce one simple hygiene rule: **every active lead or client must carry a Next Action and a Follow-Up Date** (or an explicit *Waiting on Client* / *Closed* status).

---

## Technical Recommendations

The chosen stack—**Next.js, Supabase, Vercel, and the Vercel AI SDK**—fits Nexus-CRM well, provided the PRD addresses three critical bottlenecks early: AI SDK v6/v7 structured-output rules, durable multi-day workflow execution, and Google's CASA OAuth gate.

### Vercel AI SDK (v6/v7) and Multi-Model Routing

Build on **AI SDK 6 or 7** rather than older v4/v5 patterns, as Vercel AI Gateway deprecates AI SDK 5 support for newer models after January 8, 2027. Two SDK behaviors directly shape agent reliability:

1. **Replace `generateObject` with `generateText` / `streamText` + `Output.object()`:** AI SDK v6 deprecated `generateObject` because it could not combine tool calling with strict Zod-validated structured outputs. Calling `generateText({ output: Output.object({ schema }) })` lets an agent invoke web-search or CRM-lookup tools and return a type-safe JSON object in a single execution loop. Watch for one common bug: generating the final structured output counts as its own step, so `stopWhen: stepCountIs(N)` (renamed `isStepCount(N)` in v7) must budget at least +1 step beyond the tool calls or the run throws `AI_NoOutputGeneratedError`.
2. **Use `ToolLoopAgent` with `needsApproval` and `toModelOutput`:** AI SDK 6's `ToolLoopAgent` provides built-in `needsApproval` flags to pause before irreversible tools like `sendEmail`, plus `toModelOutput` to strip verbose metadata before returning tool outputs to the LLM. Route calls via **Vercel AI Gateway** by task complexity: use ~$0.10/$0.50 per 1M token models (Claude Haiku 5.5, GPT-6 Luna, or Gemini 2.5 Flash-Lite) for email triage and classification, and ~$2/$10 mid-tier models (Claude Sonnet 5.5 or GPT-6.1 Sol, with prompt caching) for prospect synthesis, voice-matched drafting, and transcript extraction.

### Background Jobs and Durable Agent Workflows

Standard Next.js API routes cannot reliably orchestrate multi-minute prospect research or multi-day follow-up cadences. **Vercel Fluid Compute** (enabled by default since April 23, 2025) supports up to 300s default / 800s `maxDuration` on Pro (1,800s in beta) and pauses Active CPU billing while waiting on external LLM or API I/O, though Provisioned Memory remains billed during open requests and HTTP handlers cannot sleep for days awaiting a reply.

| Execution Layer | How It Runs & Sleeps | 2026 Pricing / Free Tier | Best Fit for Nexus-CRM |
| --- | --- | --- | --- |
| Vercel Workflow (`WorkflowAgent`) + Fluid Compute | Runs inside Vercel with `'use step'` checkpoints; unlimited run and sleep duration | 50K events/mo included on Hobby, then $0.02/1K events + Queues & compute | Best MVP default: zero extra ops and native `@ai-sdk/workflow` durability for multi-day cadences |
| Inngest | Event-driven step memoization inside Next.js `/api/inngest`; `waitForEvent()` resumes workflows | 50K–100K free executions/mo (varies by vendor tier doc); Pro jumps to $99/mo | Best if one approval event must fan out to resume multiple workflows; watch step-count billing and $99 jump |
| Trigger.dev | Plain TypeScript tasks on managed workers; no execution timeouts; `wait.forToken()` checkpoints | $0 free ($5 credit); $10/mo Hobby; $50/mo Pro (Apache 2.0 open source) | Best if running Playwright scraping or heavy audio jobs; smooth $10/mo entry tier |

**Recommendation:** Start with **`WorkflowAgent` (`@ai-sdk/workflow`)** on Vercel Pro ($20/deploying seat/month, including $20 usage credit and 1 TB Fast Data Transfer, $0.15/GB overage) to avoid operating another service in v1, or pair Vercel with **Trigger.dev ($10/month Hobby)** if heavy browser scraping or media tasks are required. Enforce idempotency keys on every email-send and database-write step so automatic retries never duplicate outreach.

### Email Sync APIs and the Google CASA Verification Trap

Bi-directional mailbox access is essential to detect replies, index history, and send from the specialist's real address. However, requesting Gmail restricted scopes (`gmail.readonly`, `gmail.modify`, or `mail.google.com`) directly triggers Google OAuth review **plus an annual CASA Tier 2 (Assurance Level 1) security assessment**. Until verified (4–12 weeks), Google enforces a hard **100-user cap** and displays an "unverified app" warning screen. Authorized lab fees (such as Secusy or TAC Security) run **$499–$1,000/year** for AL1 (and $2,999–$9,000+ if escalated to AL2), recurring every 12 months.

| Inbox Integration Path | 2026 Pricing | Channels & Sync Scope | Google CASA Burden | Strategic Verdict |
| --- | --- | --- | --- | --- |
| Aurinko Unified API | $1.00/acct/mo (<1 GB), $1.50 (<5 GB), $2.00 unlimited | Email, Calendar, Contacts, Tasks (Gmail, Outlook/M365) | Managed under Aurinko's OAuth app | Best MVP pick: lowest per-user cost and bypasses the 100-user launch cap |
| Nylas | Free (5 accts); $15/mo (10 accts); Pro $49/mo ($43 annual, 25 accts, then $2.00/acct) | Email, Calendar, Contacts, Notetaker (250+ providers) | Shared Google OAuth app requires a $2,400/yr Accelerator add-on on Pro Annual | Mature platform, but $2,400/yr shared-app fee slows early bootstrapping |
| Unipile | €49/mo (~$55/mo) for 10 accts, then €5/acct (~$5.50) scaling down | Email, Calendar + **LinkedIn DMs/InMail, WhatsApp, Instagram** | CASA Tier 2 listed as included | Strong option if LinkedIn DM workflows enter v1.5; high COGS on a $29/mo plan |
| Direct Gmail API + MS Graph | $0 variable fee (free Standard tier) | Full native Gmail & Outlook APIs | Requires $499–$1,000/yr CASA AL1 + 4–12 wk annual review | Migrate here post-PMF (above ~500–1,000 paid users) to remove $1–$2/user/mo middleware fees |

To protect deliverability from day one, verify SPF, DKIM, and DMARC status during onboarding, enforce a safe daily send ceiling (<=40–50 cold emails/inbox/day), and process reply webhooks within 5 minutes so active sequences stop the moment a prospect responds.

### Supabase Architecture: Security, Hybrid Search, and Auth

Supabase Pro ($25/month, 8 GB database) handles relational CRM records, authentication, and vector memory in one Postgres instance, eliminating external vector services. Four implementation practices prevent common security and scaling failures:

1. **Enforce Row Level Security (RLS) automatically:** Public breaches such as CVE-2025-48757—where 10.3% of analyzed Lovable-built apps shipped with publicly readable tables—occur because tables created via SQL migrations (unlike the dashboard Table Editor) default to RLS disabled. Install Supabase's **Postgres Event Trigger** (`enable_rls_on_new_tables`) so every migration enables RLS automatically, keep custom functions/extensions out of the exposed `public` schema, and adopt Supabase's newer **`sb_publishable_` / `sb_secret_` API keys** (as legacy JWT `anon`/`service_role` keys are scheduled for deprecation by end of 2026).
2. **Optimize RLS speed by 100x:** Add B-tree indexes on every `user_id` column referenced in RLS policies, and wrap `auth.uid()` in a scalar subselect—`(select auth.uid()) = user_id`—so Postgres caches the caller ID once per query (`initPlan`) rather than re-evaluating it on every row.
3. **Implement `pgvector` + Reciprocal Rank Fusion (RRF):** Chunk historical emails, call notes, and writing-style examples (~512 tokens with 50-token overlap) into `pgvector` (0.7+) with an HNSW cosine index for sub-10 ms p99 query latency up to ~5 million vectors. Combine vector similarity with Postgres full-text search via **Reciprocal Rank Fusion (RRF)** so exact client names, dollar figures, and semantic queries all rank accurately.
4. **Keep authentication in Supabase Auth (`@supabase/ssr`):** Unless enterprise customers demand WorkOS/SAML SSO later, keeping auth inside Supabase ensures Next.js Server Components/Actions share cookie sessions seamlessly and `auth.uid()` binds directly to RLS.

### Web Research and Meeting Capture APIs

For the **Prospect Research Agent**, pair **Exa** ($4–$7 per 1,000 searches + $1 per 1,000 Contents pages; $10/month free credits) for neural entity and news discovery with **Firecrawl** ($16/month annual for 5,000 credits) when extracting clean Markdown or structured JSON from a known, JS-heavy company website. In a December 2026 hand-graded benchmark of 21 research tasks (AgentGTMBench, published by competing search vendor Keirolabs), Exa outscored Tavily 75.8 to 63.1 at roughly 5.6x lower cost per task ($0.0142 vs. $0.0800). Because web-search APIs repriced upward across 2026 (Exa rose from $5 to $7/1k; Brave and Perplexity cut free allowances), cache prospect company research in Supabase for 7–30 days to avoid repeat lookups.

For **Meeting Capture**, deploy a two-tier pipeline that preserves low-tier gross margins:

1. **Default (Zero-Bot Notes + Audio Upload):** Parse typed or pasted notes directly via the LLM, and transcribe uploaded call audio with **Deepgram Nova-3 Pre-Recorded** at **$0.0043/minute ($0.26/hour)**, which includes speaker diarization at no extra charge (versus streaming, which costs $0.0048 + $0.0020/min = $0.41/hour). New accounts receive $200 in free credit (~775 pre-recorded hours).
2. **Optional Calendar Bot (Zoom/Meet/Teams):** Integrate **Recall.ai** ($0.50/hour recording + $0.15/hour built-in transcription = $0.65/hour, free Calendar API, 7-day storage, prorated to the second; early-stage startups can apply for **$0.25/hour** for their first 10,000 hours) or evaluate **MeetStream** ($0.35/hour + $0.10/hour transcription = $0.45/hour with 30-day storage, per vendor comparison pricing). Gate live bots behind a higher Pro tier ($49–$59/month) or monthly hour caps so heavy bot usage does not compress base-plan margins.

### Recommended MVP Build Sequence for the PRD

1. **Foundation & Inbox Core:** Ship Next.js + Supabase Auth/RLS (with DDL auto-RLS triggers) + Aurinko (Gmail/Outlook + Calendar sync) + `pgvector` HNSW hybrid RRF search over synced emails and notes.
2. **Zero-Entry Pipeline & Pre-Meeting Briefs:** Auto-generate 5-stage client/lead cards from active threads, require `Next Action + Due Date` on active deals, and run scheduled `WorkflowAgent` pre-meeting briefs 60 minutes before calendar events.
3. **Notes-to-Tasks & Approval Queue:** Launch rough-note paste + Deepgram Nova-3 batch audio upload feeding `Output.object()` task extraction (Decision / Open Question / Owner + Due Date), alongside Exa-grounded, voice-matched email drafts inside a reversible HITL Approval Queue with <5-minute stop-on-reply webhooks.
4. **Post-PMF Margin & Channel Expansion:** Submit for direct Google OAuth + CASA AL1 verification ($499–$1,000/yr) around 500–1,000 paid users to eliminate per-mailbox middleware fees, and introduce optional Recall.ai meeting bots and Unipile LinkedIn messaging on an upper Pro tier.