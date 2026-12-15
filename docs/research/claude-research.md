# Nexus-CRM Research Reference: The Agentic Sales Hub for Solo Specialists (December 2026)

Nexus-CRM addresses a real, under-served gap: solo specialists say finding clients is their top problem, the market splits into team CRMs, freelancer back-office suites and fully autonomous AI SDRs, and none of them gives one person a cheap "approve-and-send" teammate that remembers every follow-up. The product is feasible today on Next.js/Supabase/Vercel/AI SDK 7. The biggest risks are not the AI. They are Google's restricted-scope Gmail verification (an annual CASA security assessment), deliverability rules, and the lesson from 11x and Artisan that autonomous outreach churns customers and gets accounts banned.

## TL;DR

- **The pain is validated, and it is mostly about pipeline, not admin.** 62% of freelancers in the freelancermap 2026 study name finding new projects as their biggest complaint. 53% of respondents to the Leapers 2025 survey had "significant periods of time without income." 99% of freelancers in The Mighty Marketer's 2025 survey find marketing a challenge. Meanwhile 74% of U.S. independents already use generative AI (MBO Partners 2025), so the user is ready for an AI teammate.
- **The gap is "one-person, human-approved, memory-first."** HubSpot, Attio and folk are seat-priced and team-shaped. HoneyBook and Dubsado manage booked clients, not prospecting, and both raised prices sharply in 2025. AI-native CRMs (Clarify, Day.ai, Lightfield) target funded startup teams. AI SDRs like 11x faced reported 70–80% early churn. No one owns "a $30–50/month teammate that drafts, reminds and turns calls into tasks, and never sends without my approval."
- **Build it as a human-in-the-loop queue, not an autonomous agent.** Use AI SDK 7 tool approvals plus durable workflows. Send through the user's own mailbox at low volume. Start with the Gmail `gmail.send` (sensitive, not restricted) scope or a CASA-certified email API (Nylas/Unipile) to avoid a 6–12-week verification delay. Never scrape LinkedIn. Proxycurl was sued and shut down in 2025.

## Key Findings

1. **The target segment is large and growing.** MBO Partners counted 72.9 million U.S. independents in 2025, including 27.6 million full-time and a record 5.6 million earning over $100,000. Staffing Industry Analysts reported that MBO's 2026 study raised the total to 74.9 million and found that full-time independents are now 22% of the U.S. full-time workforce, up from 10% in 2019.
2. **Client acquisition is the top stressor, and it is getting harder.** In The Mighty Marketer's 2025 survey, 75% of freelancers said marketing was their biggest or a major challenge, up 20% in two years.
3. **Solos are AI-native already.** 74% of independents used generative AI in 2025, up from 65% in 2024 and about one-third in 2023, and report saving nine hours a week (MBO Partners 2025 AI Report). Upwork's Future Workforce Index found 54% of skilled freelancers report advanced AI proficiency, against 38% of full-time employees.
4. **Fully autonomous AI outreach has a credibility problem.** TechCrunch reported in March 2025 that former 11x employees described 70–80% customer churn, which 11x disputed, saying retention was 79%. Artisan's CEO told TechCrunch that first-generation AI SDRs "get a pretty low response rate" and have "relatively high churn."
5. **Inbox rules punish volume, so quality wins.** Gmail and Yahoo (since February 2024) and Microsoft Outlook.com (since May 5, 2025) require authentication for bulk senders and cap spam complaints at 0.3%. Instantly's 2026 benchmark puts the average cold-email reply rate at 3.43%, and 58% of replies come from the first email.
6. **AI cost is no longer the blocker.** Epoch AI's report "The plunging price of thought" (Luke Emberson and David Roodman, September 22, 2026) found that "the cost of achieving a given level of AI performance has fallen about 47% per quarter since 2023, or 13× per year," measured across five benchmarks.
7. **The stack has matured into exactly what this product needs.** AI SDK 6 (December 22, 2025) added ToolLoopAgent and human approval of tool calls. AI SDK 7 (June 25, 2026) added durable WorkflowAgent, agent-level `toolApproval` and unified telemetry. Vercel Functions now run up to 800 seconds on Pro, and Vercel Workflows have no overall run-duration limit.

---

## 1. User Insights

### Who the Solo Specialist is, in numbers

- **Size:** 72.9M U.S. independents in 2025 (MBO Partners), rising to 74.9M in MBO's 2026 report, according to Staffing Industry Analysts. The PRD should target the 27.6 million full-time independents rather than "occasional independents" (37.4M in 2025), because the full-timers carry a 5–10-client book and have constant pipeline pressure.
- **Income tier:** 5.6 million independents earned more than $100,000 in 2025, up from 4.7 million in 2024 (MBO Partners). These high earners can afford a $30–50/month tool and lose real money when a follow-up slips.
- **Choice and permanence:** 63% say independence is fully by choice (MBO 2025). MBO's 2026 report says 77% are satisfied with independent work. These people are building durable businesses, so a system of record will earn its keep.
- **AI readiness:** 74% use generative AI, and one in four use it frequently (MBO 2025). Upwork reports 62% of skilled freelancers use AI tools at least several times a week and 84% are excited about AI reshaping their workflows.

**Why this matters for the PRD:** the user does not need to be "sold on AI." They already use ChatGPT or Claude ad hoc. Nexus-CRM's job is to turn that scattered, copy-paste AI use into a system with memory, which a chat window does not provide.

### What they do today (the "current stack")

Survey evidence and the competitive landscape point to a patchwork workflow:

1. **Lead capture by referral and passive inbound.** freelancermap's 2023 study found 64% of freelancers rely on passive acquisition methods and only 36% use active methods like cold calls and emails. The Mighty Marketer found 81% call LinkedIn "important" or "very important" for getting clients.
2. **Tracking in spreadsheets, Notion or a back-office suite.** Freelancer suites (HoneyBook, Dubsado, Bonsai) handle proposals, contracts and invoices after a client says yes. They are not built for the "who should I chase this week" problem.
3. **Writing outreach by hand or with a general chatbot.** Most AI use is ad hoc. MBO notes independents use generative AI mainly for research and writing, the same tasks Nexus-CRM automates.
4. **Meeting notes in a separate notetaker.** Fathom (free, unlimited recordings), Otter and Granola are widely used. Their action items usually die in a separate app rather than becoming scheduled follow-ups.
5. **Follow-ups held in memory or calendar reminders.** This is the failure point the user describes.

**Tool sprawl.** No rigorous survey counts the tools solo freelancers use, and vendor claims of "4–5" or "6–8 tools" have no data behind them. The closest proxy is an inTandem/vcita survey of small businesses: 59% run on two to four core tools, 67% added up to four new ones in the past year, and 91% said they'd rather have one all-in-one system. The 2021 Workgeist Report by Qatalog and Cornell University's Ellis Idea Lab (three surveys of about 1,000 U.S./UK remote workers each, as summarized secondhand) found workers take an average of 9.5 minutes to get back into productive work after switching apps and spend 59 minutes a day searching for information across apps.

### Where the pain peaks (moments of maximum frustration)

| Moment | Evidence | What Nexus-CRM should do |
|---|---|---|
| **The "dry pipeline" panic**, when a project ends and nothing is lined up | Leapers 2025 (via Design Week): 53% faced "significant periods of time without income, due to being unable to find work"; 45% said income fell last year, 27% significantly. freelancermap 2026: 43% cite income uncertainty and 28% find financial planning difficult. | A "pipeline health" view that warns 3–6 weeks before capacity frees up and queues outreach early, during the "feast" |
| **Getting started on outreach**: who to contact and what to say | Mighty Marketer 2025 top challenges: "understanding how and where to get better clients," "finding clients to market to," "learning how to market a freelance business." freelancermap 2023 reasons include "I can't sell myself and my skills." | Research briefs plus a ready-to-edit first draft, so the user starts from 80%, not from a blank page |
| **Time spent finding work** | freelancermap data (relayed by Clockify): 33% spend 7+ hours looking for work, 40% spend 3–6 hours, 27% 2 hours or under. Units are unclear in the secondary source. | Batch research and drafting into a 15-minute daily "review queue" |
| **The follow-up that never happened** | Instantly 2026: 58% of replies come from the first email, so the rest come from follow-ups. Belkins found step 3 of a sequence booked more meetings than steps 1 and 2 combined. | Automatic follow-up tasks with suggested drafts, surfaced in the queue at the right day |
| **Post-call drop-off**: promises made on a discovery call get lost | Notetakers capture action items, but they sit in a separate tool. | Transcript → structured tasks + recap-email draft + next-touch date, all linked to the contact |
| **Ghosting** | Leapers 2025: 49% had been ghosted by clients before a project kicked off. | Polite, varied nudge drafts and a "close the loop" breakup email after N touches |

**Design implication:** the core emotional job is anxiety relief: "I know who to contact next and nothing is slipping." Measure success by "no follow-up overdue" and "pipeline coverage ≥ X weeks," not by emails sent.

---

## 2. Competitive Landscape

### The five categories and why each misfits the Solo Specialist

| Category | Examples & current pricing | Why it feels "too much" or "not enough" |
|---|---|---|
| **Classic team CRMs** | HubSpot: free for 2 users. The Starter Customer Platform lists at $20/seat/month, with a limited-time $7 new-customer promo. Sales Hub Professional is $90/seat/month annually plus a one-time $1,500 onboarding fee. Pipedrive Lite is $14/seat/month billed annually ($168 per seat per year) or $24 month-to-month, per third-party reviews of its pricing page (October–November 2026). Salesforce is enterprise-oriented. | Built for managers, pipelines and reports. Setup is heavy (fields, stages, sequences). Automation is gated behind Professional tiers. The AI features annotate records; they don't do the work. |
| **Modern relationship CRMs** | Attio: free for up to 3 seats; Plus $35/user/month annually ($44 monthly); Pro $79 ($99 monthly), and sequences are only on Pro. folk: Standard $24/member/month annually ($30 monthly; some sources still show $20); Premium $48; no free plan, 14-day trial; API only on Premium. | Better UX, but still a database you must fill and maintain. Pricing assumes teams. AI features (enrichment, AI fields, research) are credit-metered add-ons to a filing cabinet, not a daily plan. |
| **Freelancer back-office suites** | HoneyBook: Starter went from $19 to $36/month on February 4, 2025 (about 89%), $29 annually; Essentials $59/month. Dubsado: on December 1, 2025, Starter went from $20 to $35 and Premier from $40 to $55. Bonsai: $15–59/user/month. | Strong after a client signs (proposals, contracts, invoices, scheduling) but weak at prospecting and follow-up intelligence. The 2025 price hikes created switching intent. |
| **AI-native CRMs** | Clarify: free with unlimited seats and 1,000 AI credits/month; Starter about $50/month. Day.ai: priced per agent, Turbo $24/month annually; raised a $20M Series A led by Sequoia (February 2026). Lightfield: repriced repeatedly in 2026 (workspace plans around $999/month; its entry Starter plan was gone from its pricing page by December 10, 2026, per Ahoy's tracker); on September 9, 2026 it announced a $47M round led by a16z, with Maverick Ventures, Coatue, Greylock and Lightspeed participating, and Upstarts Media reported about 5,000 customer companies. | Aimed at seed-to-Series-A sales teams with CRM sync, Slack and call capture. Credit metering makes cost unpredictable. Pricing churn signals unsettled business models. They are strong on auto-capture but don't target the solo "who do I chase today" workflow. |
| **Outbound / data tools** | Clay (credit-based), Apollo, Lemlist, Instantly (deliverability and sequencing) | Volume-oriented. They push the user toward domain warm-up, multiple inboxes and sequences, which contradicts the relationship-led, low-volume sales of a consultant. Steep learning curve. |
| **Autonomous AI SDRs** | 11x, Artisan ("Ava") | Expensive annual commitments sold to sales orgs. TechCrunch (March 2025) reported former 11x employees describing 70–80% churn (11x disputed this). LinkedIn restricted Artisan's accounts in December 2025 over data-broker sourcing and trademark use; they were restored in January 2026. BuildWitt CRO Dan Briscoe, featured in an 11x case study in May, posted on September 29 "We fired our AI SDR agent last night" without naming the tool, and by October 1 the 11x case study page returned a 404 (Adam's GTM Report). Autonomy without taste damages the sender's reputation, which a solo cannot afford. |
| **Meeting notetakers** | Fathom: free with unlimited recordings; Premium $16/month annually. Otter Pro: $8.33 annually / $16.99 monthly. Granola Business: $14/user/month, bot-free capture. | Excellent capture, but action items are not wired into a pipeline or follow-up schedule. CRM sync is often gated to Business tiers. |

### The gap Nexus-CRM fills

Map the market on two axes: **who it's built for** (team vs. solo) and **what the AI does** (records/annotates vs. does the next piece of work with approval).

- Team + records: HubSpot, Pipedrive, Salesforce
- Team + does work: Attio Pro, Clarify, Day.ai, Lightfield, AI SDRs
- Solo + records: spreadsheets, Notion, HoneyBook, Dubsado, Bonsai
- **Solo + does work (with approval): largely empty.** This is Nexus-CRM.

**Positioning statement for the PRD:** "The only CRM priced and designed for one person, where the AI prepares tomorrow's outreach, remembers every promise from your calls, and never sends anything you haven't approved."

**Defensible wedges:**
1. **The daily review queue** is the product. Competitors show databases; Nexus shows a short to-do list of drafted actions.
2. **Meeting → tasks → follow-up loop** closed in one place, which notetakers and CRMs leave split.
3. **Voice-matched, research-grounded drafts** from the user's own sent mail, versus generic AI SDR copy.
4. **Flat solo pricing** (e.g., $29–49/month with fair-use AI) versus per-seat plus credit meters.

**Competitive threats to monitor:** Attio, folk and Clarify could add a "solo mode." HubSpot's $7 Starter promo is cheap. Granola and Fathom are moving into CRM-adjacent integrations. The moat is workflow focus and trust, not model access.

---

## 3. Market Timing ("Why Now")

### Why this was impractical two years ago

1. **Cost per useful output.** Epoch AI's March 2025 analysis found the price to reach a given benchmark score fell between 9× and 900× per year depending on the task, with a median of 50×; GPT-4-level performance on PhD-level science questions got 40× cheaper per year. Epoch's September 22, 2026 report "The plunging price of thought" estimates about 13× per year (47% per quarter) since 2023 for a fixed capability level; cost falls 66% per quarter (75× per year) for performance that has just debuted as state of the art, and "two years later, prices fall half as fast, at 32% per quarter (4.7× per year)." **Implication:** researching 50 prospects and drafting 50 personalized emails a month now costs cents to low dollars in model fees, which makes a $30–50/month solo price viable. In 2023 it would have broken the unit economics.
2. **Reliable tool calling and structured output.** AI SDK 6 (December 22, 2025) made structured output combined with tool calling stable and introduced human approval of tool calls. AI SDK 7 (June 25, 2026) added durable execution and agent-level approvals. Two years ago, builders hand-rolled fragile JSON parsing and pause/resume logic.
3. **Long-running agent infrastructure on serverless.** Vercel raised function defaults to 300 seconds, with an 800-second maximum on Pro. Vercel Workflows have no overall run-duration limit. Research and enrichment jobs no longer fight 10–60-second timeouts.
4. **Commodity meeting capture.** Recall.ai charges $0.50 per recording hour, cut from $0.70 in early 2026, plus $0.15/hour for transcription. It launched a bot-free Desktop Recording SDK at the same price. Meeting-to-tasks is now a cheap feature, not a research project.

### Why it's essential now (demand-side)

1. **A bigger, more professional solo workforce.** There are 74.9M U.S. independents (MBO 2026), with full-time independents at 22% of the full-time workforce.
2. **AI adoption is mainstream among solos.** 74% use generative AI (MBO 2025). The habit exists; the system doesn't.
3. **Generic AI outreach is getting punished, so quality beats volume.** Gmail and Yahoo bulk-sender rules (February 2024) and Microsoft's Outlook.com enforcement (May 5, 2025) require SPF, DKIM and DMARC above 5,000 messages/day and a spam-complaint rate below 0.3% (Google's target is under 0.1%). Gmail ramped up enforcement in November 2025. Average cold reply rates are low: 3.43% per Instantly's 2026 report, 4.5% per Hunter, 0.45% per Belkins' stricter count. Instantly reports top-quartile senders reach 5.5%+ and top-10% senders 10.7%+. **Implication:** the winning approach for a solo is a small number of highly relevant, well-timed emails from a real inbox. That is exactly the "agentic teammate with approval" model, not an AI SDR blasting volume.
4. **AI SDR backlash creates positioning room.** Buyers and sellers have watched 11x's churn controversy and Artisan's LinkedIn ban. "Human-approved, never auto-blasts" is now a selling point.
5. **Switching intent in freelancer tools.** HoneyBook (about 89% Starter increase, February 2025) and Dubsado (December 2025) price hikes pushed users to look for alternatives. HoneyBook's one-year discount for existing members expired in February 2026.

---

## 4. Feature Best Practices

### Cross-cutting principle: "Drafts, not sends"

Every outbound action is a **proposal in a queue** that the user approves, edits or dismisses. Reasons:
- The AI SDR record shows autonomy without judgment drives churn and reputational damage.
- A solo's personal domain *is* their brand. One bad email to a dream client costs more than the time saved.
- The approval step is technically first-class now: AI SDK tool approvals pause the agent and wait for the human.

**Recommended autonomy ladder (user-controlled per action type):**
1. *Suggest*: AI creates a task ("Follow up with Dana, 7 days since proposal").
2. *Draft*: AI writes the email; the user approves in one click (default for all outbound).
3. *Auto with undo*: only for low-risk internal actions, such as creating tasks, updating deal stage, or logging notes, with a visible activity log and undo.
4. *Never automatic in v1*: sending to new prospects, deleting records, anything that touches money.

### Feature 1: Prospect research

- **Cite everything.** Each research brief should show 3–6 facts with source links and dates ("Raised Series A, March 2026 — source"). This gives trust and lets the user catch hallucinations before they reach a prospect's inbox.
- **Relevance over volume.** Ask: "Why might this person need *me*, now?" Output one "hook" plus one "proof point from my portfolio," not a 2-page dossier.
- **Freshness indicator.** Show when research was gathered and re-run it before drafting if it is older than 30 days.
- **Legal sourcing.** Use public web search and crawling APIs and user-provided data. Do not scrape LinkedIn: LinkedIn sued Proxycurl in January 2025, and Proxycurl shut down on July 4, 2025, with its founder writing "there is no winning in fighting this." Let users paste a LinkedIn URL or text and capture via their own browsing (e.g., a "save this profile" extension that reads only what the user is viewing). Have counsel review even that.

### Feature 2: Email drafting

- **Voice matching from the user's sent mail.** Build a style profile (greeting habits, sentence length, sign-off, formality) from 20–50 of the user's own sent emails. Store it as an editable "voice card" so the user can see and correct it.
- **Short by default.** Instantly's 2026 report says the best-performing campaigns keep emails under 80 words. Default to 50–125 words with one clear ask.
- **Anti-slop guardrails.** Run a linter pass that flags clichés ("I hope this finds you well," "I came across your profile," "leverage," "synergy"), fake familiarity, and claims not backed by the research brief. Show the user what was flagged.
- **Explain the draft.** A one-line "Why this angle" with a link to the source fact.
- **Follow-up drafts get new value.** Each nudge should add something new (a relevant article, a case study, a smaller ask), not "just bumping this."
- **Send from the user's real mailbox at human pace.** Cap daily new-prospect sends (e.g., 10–25 per day) and space them. This keeps the user far below bulk-sender thresholds and complaint-rate risk.

### Feature 3: Meeting notes → task list

- **Structured extraction with a schema:** commitments (who, what, due date), client pain points, budget/timeline signals, next meeting date, and a recap-email draft.
- **Separate "my tasks" from "their tasks."** Solos often lose track of what the client promised (e.g., "send brand assets").
- **Confidence and quotes.** Each extracted task links to the transcript snippet that produced it, so the user can verify it in one tap.
- **Capture options:** let users import from Fathom, Granola or Otter, or upload a transcript, before building recording. If you build recording, prefer bot-free capture for client calls. Granola's growth shows many consultants dislike a visible bot in a first client call.

### Feature 4: Next-best-action (the agentic core)

- **One daily digest, not a stream of pings.** A morning "Today's 5" queue (e.g., 2 follow-ups, 1 recap, 1 re-engagement, 1 new prospect) beats constant notifications.
- **Rank by revenue impact and decay risk:** open proposals older than X days, warm leads going cold, past clients due for a check-in (repeat and referral work is the cheapest pipeline), and capacity gaps on the calendar.
- **Proactive but bounded.** Agents run in the background (overnight research, reply detection) but surface results only in the queue. Notify in real time only for high-signal events, such as a reply from a prospect.
- **Feedback loop.** Every approve, edit or dismiss is a training signal. Track the edit distance between draft and sent email as the core quality metric.

### Trust and control checklist for the PRD

- Visible activity log of everything the AI did and why.
- Per-action autonomy settings with conservative defaults.
- "Never contact" lists and per-contact AI opt-out.
- Clear data-use statement: the user's email is not used to train shared models. This is also required by Google's Limited Use policy if you access Gmail data.
- An easy kill switch that pauses all agents.

---

## 5. Technical Recommendations

### Reference architecture

- **Next.js (App Router) on Vercel:** UI, the review queue, server actions for approve/edit.
- **AI SDK 7:** `ToolLoopAgent`/`WorkflowAgent` for research and drafting agents. Use structured output (`Output.object` with Zod schemas) for research briefs and meeting extraction. Use `toolApproval` set to `'user-approval'` on any `sendEmail` tool.
- **Durable execution:** Vercel Workflows (or Inngest/Trigger.dev) for multi-step jobs: research → enrich → draft → wait N days → check for reply → draft follow-up.
- **Supabase:** Postgres as the system of record, Auth, Row Level Security on every table keyed to `user_id`, pgvector for semantic memory (past emails, notes, transcripts), Storage for transcripts, and pg_cron or Vercel cron for daily digest triggers.
- **Integrations:** email provider (direct Gmail/Graph or a unified API), a web research API, optional enrichment, meeting capture.

### Vercel limits and long-running agents

- Fluid compute functions default to **300 seconds** on all plans. Pro and Enterprise can set **800 seconds** (generally available) and up to **1,800 seconds** in beta. Hobby is capped at 300 seconds.
- **Vercel Workflows have no overall run or sleep duration limit**, but each step must finish within the function's max duration.
- **Recommendation:** model every agent as a workflow of short, idempotent steps (one search, one crawl, one LLM call per step). Persist intermediate results to Supabase. This survives timeouts, deploys and retries, and makes "wait 5 days then follow up" trivial with durable sleeps.
- **Portability caveat:** WorkflowAgent durability is built on Vercel's Workflow DevKit. If you want to stay cloud-neutral, Inngest or Trigger.dev are mature alternatives. Pick one early and don't mix.

### AI SDK: what to use (latest version)

- **Version timeline:** AI SDK 5 (July 31, 2025), AI SDK 6 (December 22, 2025: ToolLoopAgent, `needsApproval`, stable structured output with tools, MCP), AI SDK 7 (June 25, 2026: WorkflowAgent, agent-level `toolApproval`, typed tool and runtime context, `registerTelemetry()`, timeouts). Vercel reported more than 16 million weekly downloads at the v7 launch. The 7.x line was at 7.0.182 as of November 25, 2026.
- **Breaking requirements in v7:** Node.js 22 and ESM-only imports (no CommonJS `require()`). Start greenfield on v7.
- **Approval pattern:** in v7, the older per-tool `needsApproval` is deprecated in favor of `toolApproval` on `generateText`/`streamText`/agents, with statuses `'user-approval'`, `'approved'`, `'denied'`, `'not-applicable'`. Persist approval requests (`approvalId`) in Supabase so a draft can sit in the queue for days, then resume the run when the user clicks Approve.
- **Bound every loop:** set `stopWhen` step caps (the v6 default was 20 steps) and a domain "done" tool. Keep one-shot tasks (summarize, classify, extract) as single `generateText` calls with output schemas rather than agents. This is cheaper and more predictable.

### Email integration: the biggest roadblock

**Google scope classes (this decides your launch timeline):**
- `gmail.send` is **sensitive**: OAuth verification only, no security assessment.
- `gmail.readonly`, `gmail.modify`, `gmail.compose`, `gmail.metadata` and full `mail.google.com` are **restricted**. They require restricted-scope verification plus an **annual third-party CASA security assessment** if the data reaches your servers. Note that even saving a draft into Gmail (`gmail.compose`) and reading metadata are restricted.
- **CASA cost and time:** Google states assessor fees range from about $500 to $4,500 depending on complexity. Developers report Tier 2 pricing via TAC Security of roughly $540–$1,800/year (one founder reported paying $720). Expect 6–12 weeks end to end for a first submission, including remediation. Older posts quoting $15,000–$75,000 appear outdated or relate to higher tiers.

**Recommended phased approach:**
1. **MVP (weeks 0–8):** keep drafts in Nexus-CRM's own database and send via `gmail.send` (sensitive scope). Detect replies with the user forwarding or BCC'ing to a Nexus inbound address, or through the Microsoft Graph API for Outlook users. Microsoft does not require a CASA-style annual assessment for basic Graph access.
2. **Option B: unified email API.** Nylas (its own pricing page: free for 5 connected accounts; Essentials $15/month including 10 accounts, then $2.25 each; Pro $49/month including 25, then $2.00 each) or Unipile (€49/month minimum for up to 10 accounts, then about $5.50 per account for 11–50, decreasing with volume; advertises CASA and SOC 2). These handle OAuth, sync and threading across Gmail, Outlook and IMAP. **Confirm in writing whether their verified Google project covers your use case**, because inheritance only applies to scopes they expose.
3. **V1.x:** once traction justifies it, pass restricted-scope verification and CASA yourself for full inbox sync, reply detection and voice learning from sent mail. Start the paperwork early, because the calendar, not the code, is the risk.

**Deliverability:** because users send from their own mailbox at low volume, most bulk-sender rules won't technically apply. Still, check the user's domain for SPF, DKIM and DMARC at onboarding, cap daily sends, include a simple opt-out line, and stop sequences automatically on reply, bounce or "not interested." Avoid sending through a shared transactional ESP (e.g., Resend) for prospect outreach. Use Resend only for the app's own notifications and digests.

### Research and enrichment APIs

| Need | Recommended | Pricing as reported (verify on vendor pages) | Notes |
|---|---|---|---|
| Semantic web search on people and companies | **Exa** | About $7 per 1,000 searches (auto/fast), $4 (lite), deep search $12–15; contents $1 per 1,000 pages; $10 free credit/month | Strong for "find companies like X" and recent news |
| Agent-oriented search with answers | **Tavily** | 1,000 free credits/month, then $0.008/credit; Project plan $30 for 4,000 credits. Nebius agreed to acquire Tavily in February 2026. | Simple; good default for research briefs |
| Crawl or extract a prospect's website | **Firecrawl** | 1,000 free credits/month; Hobby $19/month for 5,000 credits; Standard $99 for 100,000 | 1 credit per page; JSON extraction +4 credits/page |
| Verified contact data | **People Data Labs** (optional, on demand) | Pro person data about $98/month for 350 credits (about $0.28/match); free tier hides emails and phones | Charge per successful match only; most solos already know who they want to contact |
| LinkedIn | **No scraping** | n/a | Proxycurl lawsuit and shutdown (2025); Artisan's LinkedIn ban (December 2025) over data-broker sourcing |

**Recommendation:** make Exa or Tavily plus Firecrawl the default research path. Make paid enrichment an explicit, user-triggered action so per-user costs stay predictable.

### Meeting transcription

- **Recall.ai:** $0.50/recording hour (Meeting Bot API or bot-free Desktop Recording SDK), $0.15/hour built-in transcription, 5 free hours. Its startup program offers $0.25/hour for the first 10,000 hours. It covers Zoom, Google Meet, Teams, Webex, GoTo and Slack Huddles.
- **Alternatives:** Skribby (from $0.35/hour, three platforms) or Nylas Notetaker (about $0.70/hour bundled with transcription and calendar sync). Deepgram or AssemblyAI work for bring-your-own transcription of uploaded audio.
- **Recommendation:** v1 accepts transcript imports and uploads (zero infrastructure). v1.5 adds Recall.ai's Desktop SDK for bot-free capture. At 10 client calls a month, recording plus transcription costs about $6.50 per user per month at list price.

### Calendar

Use Google Calendar (Calendar scopes are generally sensitive, not restricted) or Microsoft Graph to read upcoming meetings, auto-create "prep brief" tasks 24 hours before a call, and detect capacity gaps for the pipeline-health view.

### LLM cost management

- **Route by task:** small, cheap models for classification, extraction and linting; a frontier model only for the final draft and research synthesis.
- **Cache research briefs** per company (shared, non-personal facts) and per contact. Re-run only when stale.
- **Use prompt caching** for the static voice card and system instructions.
- **Set per-user monthly budgets** with graceful degradation (e.g., fewer auto-research runs) rather than surprise overages. Credit-metered pricing is a common complaint about AI-native CRMs.
- **Rough per-user cost model (list prices):** research for 50 prospects at about 10 searches each ≈ $3.50 on Exa; crawling 50 sites ≈ under $1 on Firecrawl; 10 meetings ≈ $6.50 on Recall.ai; email API ≈ $2 on Nylas Pro; LLM tokens likely a few dollars. Total ≈ $12–20 per active user per month, which supports a $39–49 price with healthy margin. Paid enrichment (about $0.28/match on PDL) should be metered or capped.

### Evals and observability

- AI SDK 7's `registerTelemetry()` and OpenTelemetry integration (`@ai-sdk/otel`) can export traces to Langfuse (open source, self-hostable) or Braintrust.
- **Core evals to build before launch:**
  1. Research faithfulness: every claim in a brief is backed by a cited source.
  2. Draft quality: length, cliché rate, personalization grounded in the brief.
  3. Meeting extraction: precision and recall of commitments against a labeled set of transcripts.
  4. Production metrics: approval rate, edit distance, reply rate per user.
- Log every agent decision with inputs and outputs so you can debug the user-facing "why did it suggest this?"

### Security, privacy and compliance

- **Supabase RLS on every table** plus encrypted storage of OAuth refresh tokens (e.g., Supabase Vault). Never expose the service-role key to the client.
- **Google API Services User Data Policy (Limited Use):** do not use Gmail data to train generalized models, and restrict transfers to third parties. Review this before sending email content to an LLM provider; use providers with zero-retention or no-training terms.
- **CAN-SPAM (U.S.):** B2B cold email is allowed without prior consent, but each commercial email needs accurate headers and subject lines, a valid physical postal address, and a working opt-out honored promptly. Build these into templates by default.
- **GDPR/UK GDPR (EU/UK prospects):** cold B2B outreach typically relies on legitimate interest, which requires a documented balancing test. Where personal data wasn't collected from the person directly, transparency obligations apply (telling them the source and their rights). Honor objections immediately with a global suppression list. Some countries' ePrivacy rules are stricter for email marketing, so get counsel review per launch market.
- **Data minimization:** store research facts with source and date, auto-expire stale prospect data, and give users one-click export and delete.

---

## Recommendations for the PRD

1. **Define the MVP around the daily review queue.** Scope: contacts and deals (lightweight), research brief with citations, voice-matched draft, follow-up scheduler, transcript-to-tasks via import. Defer recording, enrichment and multichannel.
2. **Default to human approval for all outbound.** Market it ("Nexus never sends without you").
3. **Ship email with `gmail.send` plus Microsoft Graph first, or via Nylas or Unipile.** Begin CASA planning in parallel, budgeted at roughly $500–$4,500 and 6–12 weeks.
4. **Build on AI SDK 7 and durable workflows from day one.** Node 22, ESM, `toolApproval`, Workflow steps with persisted state.
5. **Price flat for one person ($29–49/month) with fair-use AI.** This differentiates against seat-plus-credit pricing and stays below HoneyBook Essentials ($59/month).
6. **Instrument quality from launch:** approval rate, edit distance, follow-ups overdue, replies per 100 sends.
7. **Go-to-market wedge:** target HoneyBook and Dubsado switchers and consultant communities with "the prospecting brain your back-office tool is missing." Integrate with, rather than replace, invoicing tools at first.

## Caveats

- **Freelancer statistics vary in rigor.** MBO Partners and Upwork are large, recurring studies. freelancermap skews toward German-speaking IT freelancers. The Mighty Marketer (n=267, mostly writers) and Leapers (UK-centric) are smaller. Several widely circulated "freelancer stats" on aggregator sites misattribute figures and were excluded. The freelancermap hours-looking-for-work data came via a secondary source (Clockify) with unclear units.
- **No verified Reddit or Indie Hackers quotes** were gathered for this reference. Run 10–15 user interviews and a targeted Reddit or Indie Hackers review before finalizing personas.
- **Competitor pricing is volatile and often comes from interested parties.** Much AI-native CRM pricing and funding data comes from comparison pages published by competing vendors (e.g., Ahoy, Coffee, folk). Lightfield alone repriced several times in 2026. Re-verify on vendor pages before publishing the PRD.
- **11x churn figures are allegations** from former employees reported by TechCrunch. 11x disputed them.
- **Cold-email benchmarks disagree** (0.45% to 4.5%) because vendors count replies differently. Use them for direction, not targets.
- **API pricing for Exa, Tavily, Firecrawl, People Data Labs and Unipile** came from third-party comparison pages, not vendor pages. CASA cost figures come from secondary sources citing Google and assessor pricing.
- **Legal points (CAN-SPAM, GDPR, LinkedIn data, Google Limited Use)** are summarized for product planning and are not legal advice.