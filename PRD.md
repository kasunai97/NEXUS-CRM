# Product Requirements Document: Nexus CRM (v1 Beta)

| | |
|---|---|
| **Working name** | Nexus CRM, the Agentic Sales Hub (trademark check required before paid launch) |
| **Status** | Draft v1.3 (PM review decisions applied) |
| **Date** | 2026-12-16 |
| **Inputs** | `docs/basic-idea.txt`, `docs/research/claude-research.md`, `docs/research/gemini-research.md`, PM Q&A (24 answers), PM review decisions |
| **Planned stack** | Next.js, Supabase, Vercel, Vercel AI SDK |

---

## 1. Overview

### 1.1 Summary
Nexus CRM is a web-first, suggestion-only sales copilot for one-person businesses. A solo specialist adds a prospect, and Nexus CRM prepares a research brief grounded only in what the user provides and a personalized first-touch draft. Later it turns pasted meeting notes into a summary, a follow-up draft, owned action items, risks and a stage recommendation. The user reviews, edits and saves everything. **Nexus CRM never sends email and never changes data without explicit confirmation.**

### 1.2 Problem
Solo specialists juggle 5–10 clients while looking for new ones, with no team to help. Writing personalized cold outreach is slow and awkward. Follow-ups depend on memory. Promises made on calls get lost in scattered notes. The result is irregular pipeline and income anxiety. Research context: 62% of freelancers name finding projects as their biggest complaint, and 74% of independents already use generative AI, mostly as unconnected chat sessions with no memory of prospects.

### 1.3 Value proposition
> "The CRM for one person, where AI prepares your outreach, remembers your calls, and never does anything you haven't approved."

Differentiators versus the market:
- **Solo-shaped.** Team CRMs (HubSpot, Attio, folk) are seat-priced and built around fields and reports.
- **Does work, with approval.** The AI drafts and suggests, where classic CRMs only store records.
- **Trust by design.** Facts are separated from inferences, and nothing is sent or changed automatically. This contrasts with autonomous AI SDRs (11x, Artisan), which carry churn and reputation risk.
- **No integrations to set up.** Paste-in workflows let a user reach value in minutes.

---

## 2. Goals and Objectives

### 2.1 Product goals
| # | Goal | v1 target (beta, ~10–25 users; initial targets, to be validated in beta) |
|---|---|---|
| G1 | Cut the effort to produce a personalized first-touch email | Median time from prospect saved to a saved draft ≤ 10 min |
| G2 | Make follow-up consistent without relying on memory | ≥ 70% of prospects in Contacted/Replied/Meeting have a saved follow-up draft or action item within 7 days of last activity |
| G3 | Turn meeting notes into clear next steps | ≥ 60% of generated notes outputs are saved or edit-and-saved |
| G4 | Earn trust in AI output | ≥ 60% of drafts saved or edit-and-saved; <10% of research briefs flagged by users for fabricated facts |
| G5 | Fast time to first value | ≥ 70% of new users save a first draft in their first session (≤ 20 min) |

### 2.2 Business objectives (first 6–12 months)
1. **Validate weekly use.** At least 50% of activated beta users are active in a given week by week 8 of the beta.
2. **Validate perceived time savings.** At least 60% of surveyed users report saving ≥ 2 hours a week.
3. **Validate trust.** Draft and notes outputs are saved or edit-and-saved at the rates above.
4. **Validate willingness to pay.** At least 30% of surveyed active users say they would pay for a single-user plan. Pricing is tested after beta, using $29–49/month as the working hypothesis from the research.

### 2.3 Non-goals
Maximizing email volume, replacing the user's judgment, and competing on breadth with team CRMs.

---

## 3. Scope

### 3.1 In scope for v1
Authentication; per-user data isolation; manual prospect creation; manual LinkedIn import (pasted text, with an optional URL stored as a reference); tone profile; research brief; first-touch draft; follow-up draft suggestions; meeting-notes processing; pipeline (New, Drafted, Contacted, Replied, Meeting, Won / Lost); inline review/edit/save/discard/regenerate; reply and note logging; data export and delete. The web app is mobile-responsive. **Stage recommendations and the unified prospect timeline are P1** (see 3.4). All AI input comes from user-provided data only.

### 3.2 Explicitly out of scope for v1
- Automatic or in-app email sending
- Gmail/Outlook inbox sync and calendar sync
- Full multi-step outbound sequences
- Browser extension capture
- Direct LinkedIn API integration or any automated scraping
- Transcript or meeting-bot integrations (Zoom, Meet, Teams, Recall)
- Native mobile apps
- Team collaboration, roles and permissions
- Proposal generation, invoicing, billing workflows
- Advanced forecasting and analytics
- CSV import (not core; revisit after beta)
- Live web search, URL fetching or any automatic retrieval of external data about prospects (see 3.3)

### 3.3 Future considerations (post-v1)
- **Live web search for research briefs** (e.g., a search API for recent signals such as news, funding, hiring). Deferred because it adds cost, sourcing and legal complexity. Until then, briefs state that no recent signals were verified.
- Automatic tone learning from the user's edits to drafts.
- Richer version history, configurable stages, a cross-prospect task view, richer enrichment, broader analytics.
- Email/calendar integration (the research recommends planning Google CASA verification early).
- Paid subscription billing.

### 3.4 Scope check (solo developer, 12 weeks)
The full P0 list from the Q&A was judged too large for one developer in 12 weeks once evals, security review, export/delete and hardening are included. Two items were moved from P0 to **P1**: **stage recommendations (FR-M6)** and the **unified prospect timeline (FR-L4)**. P0 keeps a simple list of logged replies and notes on the prospect record (FR-L5). The P1 items are built in the week 10–11 buffer only if P0 is stable.

---

## 4. Target Audience and Personas

**Segment:** the Solo Specialist, a freelance consultant, creative or technical expert who works alone, handles 5–10 clients and has no sales support.

| Priority | Segment | Notes |
|---|---|---|
| Primary (launch) | **Freelance marketers** | Comfortable with AI tools, sell on relationships, know cold outreach is slow |
| Secondary | Freelance developers / technical consultants | Dislike sales writing; value structure |
| Secondary | Freelance graphic designers / brand creatives | Portfolio-driven; need concise, personal outreach |

**Why marketers go first:** outreach is core to a freelance marketer's own work, so they feel the pain of writing personalized first-touch emails most often and can judge draft quality quickly. The research supports this: in The Mighty Marketer's 2025 survey, 99% of freelancers found marketing a challenge and 81% called LinkedIn important for getting clients (`claude-research.md`; note the sample was small, n=267, and mostly writers), and the Gemini report's survey breakdown puts about 4.9 hours a week into prospecting and proposals (`gemini-research.md`; an indicative platform sample, not a census).

### Persona: Maya, freelance marketing consultant (primary)
- **Context:** 7 active clients, bills about $8–12k/month, works alone.
- **Behaviors:** Keeps prospects in a spreadsheet and in Gmail threads. Uses ChatGPT ad hoc to draft emails, pasting context every time.
- **Pains:** Dreads writing the first line of cold emails. Follows up once, then forgets. Notes from calls stay in a notes app and her head. Worries about the pipeline when a project ends.
- **Needs:** A first draft that sounds like her and cites something real about the prospect. A place that remembers where every prospect stands and what to do next.
- **Trust threshold:** Will use AI drafts only if she can see where facts came from and edit freely. She will not tolerate invented claims about prospects.

### Persona: Dev, freelance technical consultant (secondary)
Strong at delivery, weak at selling. Needs short, plain outreach and structured next steps after discovery calls.

### Persona: Priya, freelance brand designer (secondary)
Relies on referrals and portfolio. Needs personalized outreach that references the prospect's brand and a lightweight way to track who she's talked to.

---

## 5. User Journeys

### J1: First-touch outreach (core)
1. Maya signs up and sets a tone profile (or skips; a safe default is used with a gentle prompt to set one later).
2. She creates a prospect manually, or pastes profile text. If she enters a LinkedIn URL, it is stored as a reference only and she is prompted to paste the profile content; Nexus CRM never fetches it. She may add company website or details that she provides herself.
3. The system parses the paste into fields. She **reviews and corrects** them, then saves.
4. She clicks *Generate research brief*. The brief is built only from what she provided: facts traceable to her input, clearly labelled inferences, fit rationale and personalization angles, and a statement that no recent signals were verified. She edits and saves it.
5. She clicks *Generate first-touch draft*. She edits, regenerates if needed, and saves.
6. She copies the draft and sends it from her own email (outside the product), then marks the prospect **Contacted**. The stage change is her explicit action.

### J2: Follow-up
1. While in a prospect record, Maya sees the stage, last activity and a *Suggest follow-up* action.
2. She logs a reply or a note (free text) on the prospect record.
3. She generates a follow-up draft that uses the research brief, the saved outreach and the logged replies. She edits, saves and sends it externally.

### J3: Meeting notes to next steps
1. After a call, Maya pastes rough notes into the prospect.
2. The system returns: a concise summary, a follow-up draft, action items (owner: User / Prospect / Unclear; proposed due date if context supports it), risks or objections, and (P1) a stage recommendation.
3. She accepts, edits or discards each item individually, then saves. The stage change happens only when she confirms it.

### J4: Pipeline review
Maya opens the prospect list or kanban (New, Drafted, Contacted, Replied, Meeting, Won / Lost), sees each prospect's stage, last activity and next action, and moves cards manually.

### J5: Control and privacy
Maya exports all her data, deletes a prospect, or deletes her account and all data.

---

## 6. Functional Requirements

Priorities: **P0** = must ship in v1; **P1** = should have; **P2** = nice to have, may slip.

### 6.1 Account and data safety
| ID | Requirement | Pri |
|---|---|---|
| FR-A1 | Sign-up/login with Supabase Auth: **email magic link and Google OAuth** (basic profile and email only; no Gmail or other restricted scopes). **No passwords in v1** | P0 |
| FR-A2 | Per-user data isolation enforced in the database (Supabase Row Level Security on every table) | P0 |
| FR-A3 | Export all user data as JSON/CSV, available anytime | P0 |
| FR-A4 | Delete a prospect, and delete the account. Account deletion **hard-deletes all user and prospect data within 30 days** (exact timings to be confirmed in the data RFC) | P0 |

### 6.2 Prospects and import
| ID | Requirement | Pri |
|---|---|---|
| FR-P1 | Create a prospect manually (name, company, role, email optional, website, notes) | P0 |
| FR-P2 | Paste LinkedIn profile text and/or enter a LinkedIn URL. AI parses the paste into fields shown in a **review form**. Nothing is saved until the user confirms. The URL is stored as a reference only and is **not fetched or scraped**; if only a URL is given, prompt the user to paste the profile content | P0 |
| FR-P3 | Optional company website/details entered by the user | P0 |
| FR-P4 | Prospect list with search and filter by stage | P0 |
| FR-P5 | Edit prospect fields at any time | P0 |

### 6.3 Tone profile
| ID | Requirement | Pri |
|---|---|---|
| FR-T1 | Reusable tone profile: service focus, target customer description, tone guidance, banned phrases and style preferences | P0 |
| FR-T2 | If none exists, use a safe default and show a non-blocking prompt to set one | P0 |
| FR-T3 | Banned phrases are enforced in generation, with a post-generation check | P1 |
| FR-T4 | Optionally paste 1–3 sample emails as a style reference. Sample emails are covered by the data-flow documentation (they may contain third-party data). There is **no automatic learning from the user's edits** in v1 | P1 |

### 6.4 Research brief
| ID | Requirement | Pri |
|---|---|---|
| FR-R1 | Generate a brief from **only user-provided input** (pasted profile text, company details, notes). It contains prospect facts, company context when provided, fit rationale and suggested personalization angles | P0 |
| FR-R2 | **Verified facts and inferred suggestions are visually and structurally separated.** "Verified" in v1 means supported by the user's own input: each such fact points to the input snippet it came from. Anything not supported by that input is labelled "Inferred" | P0 |
| FR-R3 | The brief always states that **no recent signals were verified** (v1 has no live search). It never presents news, funding, hiring or posts unless the user supplied them, and then labels them as user-provided | P0 |
| FR-R4 | Edit, save, discard and regenerate the brief | P0 |
| FR-R5 | Research generation makes no outbound calls to fetch data about the prospect (no web search, no URL fetch) | P0 |

### 6.5 Outreach and follow-up drafts
| ID | Requirement | Pri |
|---|---|---|
| FR-D1 | Generate a first-touch draft using the saved brief, prospect data and tone profile; short by default (target under about 100 words, one clear ask) | P0 |
| FR-D2 | Show a one-line "why this angle" tied to a fact in the brief | P1 |
| FR-D3 | Generate follow-up draft suggestions on demand inside a prospect record, using stage, timeline, replies and notes | P0 |
| FR-D4 | Edit inline, save, discard and regenerate. Copy-to-clipboard for sending outside the product | P0 |
| FR-D5 | Log that a message was sent and mark the stage. Both are user actions, not automatic | P0 |

### 6.6 Meeting notes
| ID | Requirement | Pri |
|---|---|---|
| FR-M1 | Paste meeting notes into a prospect record | P0 |
| FR-M2 | Return a concise summary | P0 |
| FR-M3 | Return a suggested follow-up draft | P0 |
| FR-M4 | Return action items, each with a description, an owner (**User / Prospect / Unclear**) and a proposed due date only when the notes support one | P0 |
| FR-M5 | Return risks or objections mentioned in the notes | P0 |
| FR-M6 | Return a stage recommendation with a rationale that the user must confirm (moved to P1, see 3.4) | P1 |
| FR-M7 | Each item can be accepted, edited or discarded independently. Show the source snippet for each extracted item where possible | P1 |
| FR-M8 | Mark action items complete or reopen them within the prospect record | P0 |

### 6.7 Pipeline and timeline
| ID | Requirement | Pri |
|---|---|---|
| FR-L1 | Fixed default stages: **New → Drafted → Contacted → Replied → Meeting → Won / Lost** (Won and Lost are both terminal) | P0 |
| FR-L2 | Manual stage change at any time. AI stage recommendations require explicit confirmation | P0 |
| FR-L3 | Kanban view alongside the list view | P1 |
| FR-L4 | Unified prospect timeline: brief, drafts, logged sends, replies, notes, meeting outputs, action items and stage changes in chronological order (moved to P1, see 3.4) | P1 |
| FR-L5 | Log replies and free-text notes on the prospect record, shown with the saved artifacts as a simple reverse-chronological list | P0 |

### 6.8 Review and trust UX (cross-cutting)
| ID | Requirement | Pri |
|---|---|---|
| FR-U1 | AI output appears in a visually distinct "suggested" state until the user saves it | P0 |
| FR-U2 | Nothing generated is persisted as source of record without an explicit Save | P0 |
| FR-U3 | Regeneration never overwrites accepted/saved content unless the user explicitly chooses Replace | P0 |
| FR-U4 | Mobile-responsive layouts for all core flows | P0 |
| FR-U5 | Clear error and retry states for failed generations; failed generations never corrupt saved data | P0 |

### 6.9 Should-have / later
| ID | Requirement | Pri |
|---|---|---|
| FR-C1 | Light reminder cue on stalled prospects (visual cue only in the list; no scheduled or sent messages) | P1 |
| FR-C2 | Lightweight artifact version history | P2 |
| FR-C3 | Usage events for the success metrics in section 8 | P0 |

---

## 7. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Security** | Secure authentication; encryption in transit (TLS) and at rest; secrets only on the server; the service-role key is never exposed to the client; RLS enabled by default on all tables, with an automated check in CI |
| **Privacy** | Privacy-first; store the minimum necessary data; support export and deletion requests (GDPR/CCPA-style). Data is kept while the account is active; account deletion hard-deletes all user and prospect data within 30 days, with exact timings to be confirmed in the data RFC; a clear data-use statement; the user's content is **not** used to train models, and only AI providers with no-training terms are used; AI calls are server-side only |
| **AI provider** | Provider-agnostic through the Vercel AI SDK. The chosen provider's API terms must exclude training on customer data. The final provider is chosen in an RFC before beta |
| **Third-party data transparency** | Prospects are third parties, not our users. Document exactly which prospect fields are sent to the model for each generation type (research brief, draft, meeting notes), send only the fields needed, and keep this data-flow document current and consistent with the Privacy Policy |
| **AI failure handling** | A failed or timed-out generation shows a clear error with a retry action. **No partial saves:** a generation is saved only after it completes and the user explicitly saves it, and a failure never alters previously saved content. Retries are idempotent |
| **Cost control** | A per-user **daily generation cap** limits AI calls, shows the remaining allowance, gives a clear message when it is reached and resets daily. The initial cap is **50 generations per user per day**, configurable through an environment variable (to be tuned from beta usage data) |
| **Compliance** | No scraping of LinkedIn or other sites in violation of their terms; a Privacy Policy and Terms of Service based on a standard template before beta (a proper legal review is a gate before any paid launch); users are told the product does not send email and that they remain responsible for CAN-SPAM/GDPR compliance in their own outreach |
| **Performance** | Page loads under 2 s (p75). Research brief within 60 s (p90) and drafts within 15 s (p90), with visible progress indicators. Long jobs must not hit serverless time limits |
| **Reliability** | ≥ 98% generation success rate; retry on transient errors; idempotent writes so a retry never duplicates saved content |
| **AI quality** | Drafts usually need only light editing. Briefs must not state unsupported facts. Task extraction targets ≥ 85% precision on a labeled test set before beta. An eval set covers research faithfulness, draft quality (length, clichés, banned phrases) and extraction |
| **Cost** | Modeled variable cost ≤ about $10 per active user per month; use cheaper models for parsing and classification, stronger models for the brief and draft; enforced by the per-user daily generation cap below |
| **Scalability** | Sized for 10–25 beta users, with an architecture that scales to hundreds without redesign |
| **Observability** | Log each generation (inputs by reference, model, latency, cost, outcome) for debugging while minimizing stored personal data. Track the metrics in section 8 |
| **Accessibility** | Keyboard-navigable core flows; WCAG 2.1 AA as a target |
| **Compatibility** | Latest two versions of Chrome, Safari, Edge, Firefox; mobile browsers |

---

## 8. Success Metrics

| Category | Metric | Beta target (initial; to be validated in beta) |
|---|---|---|
| Engagement | Weekly active users / activated users | ≥ 50% by week 8 |
| Activation | Time to first value (signup to first saved draft) | ≤ 20 min for ≥ 70% of users |
| Draft quality | Draft saved or edit-and-saved rate; discard rate | ≥ 60% saved; track edit distance as a quality signal |
| Brief trust | Briefs saved; briefs flagged as containing wrong facts | ≥ 60% saved; <10% flagged |
| Notes usefulness | Meeting outputs saved or edit-and-saved | ≥ 60% |
| Follow-up behavior | Prospects with a follow-up draft or action item within 7 days of last activity | ≥ 70%; improvement versus each user's self-reported onboarding baseline and their behavior in the first 2 weeks |
| Outcome | Meetings booked, measured when the user moves a prospect to the **Meeting** stage (sending happens outside the product, so this is a user-reported proxy) | Tracked; set a baseline in the first 4 weeks |
| Reliability | Generation success rate | ≥ 98% |
| Review integrity | Median review dwell time per draft | Monitor. If most saves happen in under 2 s, the UX is encouraging blind approval |
| Business | Share of surveyed users who say they save ≥ 2 h per week; would pay | ≥ 60%; ≥ 30% |

**30-day user success:** the user saves time each week, follows up more consistently, and moves more prospects toward meetings without feeling buried in admin.

---

## 9. Timeline (8–12 week MVP, planned at 12 weeks)

| Weeks | Milestone | Deliverables |
|---|---|---|
| 0–1 | **Discovery and setup** | Confirm open questions; 5+ user interviews with freelance marketers; LLM provider RFC started; design system and wireframes; repo, CI, Supabase and Vercel projects |
| 2–3 | **Foundation** | Auth; schema with RLS; prospect CRUD; list view; tone profile; responsive shell; provider RFC decided |
| 4–5 | **Import and research** | Paste-to-parse with review form; research brief generation with verified/inferred separation; save/edit/discard/regenerate pattern |
| 6–7 | **Outreach and follow-up** | First-touch and follow-up drafts; reply/note logging; stage changes (including Won / Lost); kanban view |
| 8–9 | **Meeting notes** | Summary, follow-up draft, action items, risks; per-item accept/edit/discard |
| 10 | **Hardening** | Evals and prompt tuning; export/delete; security and RLS review; daily generation cap; analytics events; **P1 buffer** (stage recommendations, unified timeline, reminder cue) only if P0 is stable |
| 11 | **Closed alpha** | 3–5 users, bug fixing, quality fixes |
| 12 | **Beta launch** | 10–25 users; feedback loop and survey; start the weekly metrics review |
| 12+ | **Beta evaluation** | Evaluate against success metrics after 6–8 weeks of use; decide on pricing and v1.x scope |

**Risks to the schedule:** prompt and eval iteration for research grounding (the largest unknown); solo-developer capacity (mitigated by the P1 deferrals in 3.4); finding beta users; scope pressure toward integrations.

---

## 10. Assumptions and Open Questions

### 10.1 Assumptions (confirmed in PM review unless noted)
| ID | Assumption |
|---|---|
| A1 | A single solo developer builds v1 (scope checked against this in 3.4); the product is an early venture to validate demand |
| A2 | Beta is free; no payment system is built in v1 |
| A3 | **Beta recruitment (assumption, not a requirement):** personal network plus freelancer communities (LinkedIn, Reddit, local freelancer groups); target 10–25 users |
| A4 | Users are English-speaking and based mainly in the US/UK/EU, so GDPR and CCPA-style expectations apply |
| A5 | Pasted LinkedIn text is user-provided data. The user is responsible for the right to use it |
| A6 | Sent messages are logged manually by the user; there is no way to detect replies automatically |
| A7 | The stage list is fixed in v1, with no custom stages |
| A8 | The follow-up baseline is self-reported at onboarding (one question: "How many follow-ups did you miss last month?") plus observed behavior in the first 2 weeks of use |

### 10.2 Decisions made in PM review
| Topic | Decision |
|---|---|
| Research sources | v1 uses **only user-provided input**. No live web search; it moves to Future considerations (3.3). Briefs state that no recent signals were verified |
| LinkedIn URL | Stored as a reference only; the user is prompted to paste profile content. No fetching or scraping |
| LLM provider | Provider-agnostic via the Vercel AI SDK; API terms must exclude training on customer data; final choice in an RFC. Exact prospect data sent to the model is documented |
| Pipeline stages | New → Drafted → Contacted → Replied → Meeting → Won / Lost |
| Scope | Stage recommendations and unified timeline moved to P1 for solo-developer feasibility |
| Sign-in | Supabase Auth with email magic link and Google OAuth. No passwords in v1 |
| Retention and deletion | Data is kept while the account is active. Account deletion hard-deletes all user and prospect data within 30 days. Export (JSON/CSV) is available anytime. **Exact timings to be confirmed in the data RFC** |
| Tone learning | v1 tone profile is the structured form only. Optionally pasting 1–3 sample emails as a style reference is P1. Automatic learning from edits is a Future consideration |
| Follow-up baseline | Self-reported at onboarding plus behavior in the first 2 weeks (assumption A8) |
| Legal review | Free beta: standard-template Privacy Policy and Terms of Service are enough. Proper legal review is required before any paid launch (still open as a pre-paid-launch gate, OQ-10) |
| Daily generation cap | Initial cap of **50 generations per user per day**, configurable via an environment variable. To be tuned from beta usage data |
| Product name | "Nexus CRM" (no hyphen) is the working name everywhere. Trademark check required before paid launch (OQ-11) |

### 10.3 Open questions (IDs kept from v1.0; resolved ones are in 10.2)
| ID | Question | Why it matters |
|---|---|---|
| OQ-3 | RFC: which provider(s) and model routing meet the no-training requirement, and what is the exact per-generation prospect data-flow? | Privacy promise, cost model, and the third-party data document |
| OQ-4 | Exact retention and deletion timings (30-day hard delete, backup purge window): to be confirmed in the data RFC | GDPR/CCPA commitments |
| OQ-10 | **Pre-paid-launch gate (not a beta blocker):** proper legal review of Terms, Privacy Policy and cold-outreach disclaimers | Compliance risk before charging users |
| OQ-11 | **Pre-paid-launch gate (not a beta blocker):** trademark check for "Nexus CRM" and domain availability | Branding and legal risk before charging users |

### 10.4 Key risks
| Risk | Mitigation |
|---|---|
| AI invents facts about prospects | Verified/inferred separation, references to the user's own input, an explicit "cannot verify" state, research-faithfulness evals |
| Users rubber-stamp drafts | Monitor dwell time and edit rate; show the "why this angle"; keep the review surface simple |
| Manual paste workflow feels like work | Measure time to first value; keep the parse-and-review form fast; reconsider extension/integration after beta |
| Weak retention without inbox sync | Interview users early; treat reminders and integrations as the first post-beta bets |
| Cost overruns | Model routing, caching of briefs, usage caps |
| Data breach from misconfigured RLS | Automatic RLS on new tables, CI checks, review before beta |

---

## 11. Appendix: Research references
- Market, competitor and pricing context, and technical options for later phases (email integration paths, Google CASA verification, durable workflows): `docs/research/claude-research.md`, `docs/research/gemini-research.md`.
- The research pricing and benchmark figures are from secondary sources and should be re-verified before external use.
