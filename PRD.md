# Product Requirements Document: Nexus CRM (v1 Beta)

| | |
|---|---|
| **Working name** | Nexus CRM, the Agentic Sales Hub (trademark check required before paid launch, OQ-11) |
| **Status** | Draft v1.7 (all decisions in 12.2 approved; no open **[Proposed]** items) |
| **Date** | 2026-12-16 |
| **Owner** | Product owner / solo developer (same person, see A1) |
| **Inputs** | `docs/basic-idea.txt`, `docs/research/claude-research.md`, `docs/research/gemini-research.md`, PM Q&A (24 answers), PM review decisions (v1.3), `FEATURES.md` (feature list, effort estimates, release plan) |
| **Planned stack** | Next.js (App Router), Supabase (Postgres, Auth, RLS), Vercel, Vercel AI SDK 7.x, shadcn/ui + Tailwind, Node 24 LTS, TypeScript 6.0.x; Vitest and Playwright tests; GitHub Actions CI. Library-level choices: `CLAUDE.md` §3 |

### Changes in v1.7
- **Release plan (new 3.5):** v1 now ships in three releases. Effort is estimated in `FEATURES.md` at about 10 hours a week of developer time, with 15% contingency:
  - **v0.1 "core loop" public demo**, public at the end of week 48
  - **v1.0 invite-only beta**, launching in week 87
  - **v1.1 meeting notes**, around beta week 13
  The 12-week plan is replaced (10.3).
- **Meeting notes move to v1.1:** FR-M*, J3 and US-5. The go/no-go review moves to 4 weeks after v1.1 is live (9.4).
- **Public demo:** new requirements FR-V1–FR-V7 (6.12) and journey J7. The demo uses anonymous *Try the demo* sign-in with a per-visitor seeded copy, a cleanup script, a daily keep-alive cron, a synthetic-data notice, and separate LLM provider projects with their own hard spend limits, $10/month for the demo and $15/month for development (fallback: one $20/month limit).
- **Ten simplifications that keep the requirements:**
  - an operator script deletes accounts (FR-A4)
  - onboarding fits on one page (J0)
  - evals run manually, using LLM-generated synthetic profiles (11.1)
  - follow-up drafts reuse the first-touch pipeline
  - the pipeline is a list mode
  - the unsaved-suggestion guard is narrower (J1)
  - paste flows work on mobile but are not optimized (FR-U4)
  - accessibility relies on shadcn/ui defaults plus axe (8.1)
  - metrics come from saved SQL queries (8.1)
  - cost alerts are inline, backed by a provider spend limit (8.1)
- **Requirement clarifications:** FR-P5, FR-R6, FR-D4, FR-M4, FR-L5, FR-L6.
- **Updated:** team (10.1), critical path (10.2), budget (10.4), testing (11.1), environments (11.2), operations (11.3), release gates (11.4), assumptions (12.1), decisions (12.2), open questions (12.3) and risks (12.4).
- **Budget:** the total cap stays at ≤ $1,000 through the v1.0 beta launch, and the budget is re-checked at checkpoint 2 with real spend data (10.4).
- **Runtime:** the planned stack now uses Node 24 LTS instead of Node 22, because Node 22 leaves LTS support in April 2027, before v0.1 ships.
- **Stack gaps filled (leaf-level only, no architecture change):** the planned stack, 7.1 and 7.4 now name the tooling the requirements already implied: shadcn/ui runtime packages and sonner toasts, `@ai-sdk/react` streaming hooks, Vitest coverage and component tests, lefthook and commitlint, GitHub Actions CI (new dependency in 7.4), and, for v1.0, ZIP/CSV export libraries, SMTP mail from the app and Vercel Speed Insights. TypeScript is pinned to 6.0.x until typescript-eslint supports 7.x (re-checked at checkpoint 2). OQ-14 now defaults to CAPTCHA on anonymous demo sign-in.

### Changes in v1.6
- FR-A6 (custom email provider for magic links) approved as Must, using a provider whose free tier covers beta volume (for example Resend).
- FR-P6 (duplicate prospect warning) approved as Should.
- shadcn/ui approved as the UI kit.
- Paid UX review not approved. It is replaced by wireframe feedback from the 5+ freelance marketer interviews in weeks 0–1, moved to Could (post-beta), and removed from the budget.
- All four recorded in 12.2. No **[Proposed]** items remain.

### Changes in v1.5
- All nine v1.4 decisions in 12.2 approved and marked **Decided v1.5**.
- Long-running jobs decision: the 300 s duration depends on the Vercel plan; the plan's maximum function duration is verified in the new **infrastructure RFC** (OQ-14).
- Budget: free tiers during weeks 0–10; paid plans start at the end of week 10, just before closed alpha (10.4, 7.4).
- Added research-file references for the 62% and 74% statistics in 1.2; fixed the budget cross-reference in the Cost NFR.
- Checked and confirmed: FR-D3 uses the logged replies and notes list (FR-L5), not the timeline; usage events (FR-C3) are a Must in 6.10, not a "later" section; the NFR table has a single Cost row.

### Changes in v1.4
- Priorities converted to **MoSCoW** (Must / Should / Could / Won't); the old P0/P1/P2 map to M/S/C.
- Fixed contradictions: kanban, per-item review of meeting outputs, the "Drafted" stage, timeline references and the hardening week (see section 13, R-list).
- Added: user stories with acceptance criteria, a data model, the AI generation and grounding spec, prompt-injection and input-limit rules, metric definitions and an event taxonomy, testing and deployment strategy, environments, dependencies, budget, team skills, beta-readiness gates and post-beta go/no-go criteria.
- Added missing Must requirements that the goals already depended on: **flag a wrong fact** (needed for G4), **invite-only beta access**, **onboarding baseline question** (needed for A8), **in-app feedback**, and **custom SMTP for magic links**.

---

## 1. Overview

### 1.1 Summary
Nexus CRM is a web-first sales copilot for one-person businesses. It only makes suggestions. A solo specialist adds a prospect, and Nexus CRM prepares a research brief grounded only in what the user provides, plus a personalized first-touch draft. Later it turns pasted meeting notes into a summary, a follow-up draft, owned action items and risks. The user reviews, edits and saves everything. **Nexus CRM never sends email and never changes data without an explicit user action.**

### 1.2 Problem statement
**Who:** solo specialists (freelance consultants, creatives, technical experts) who handle 5–10 clients and look for new ones without sales help.
**Pain:** writing personalized cold outreach is slow and awkward; follow-ups depend on memory; promises made on calls get lost in scattered notes.
**Consequence:** irregular pipeline and income anxiety ("feast or famine").
**Evidence:** 62% of freelancers name finding new projects as their biggest complaint (freelancermap 2026 study, `claude-research.md`); 74% of independents already use generative AI (MBO Partners 2025, `claude-research.md` and `gemini-research.md`), mostly as unconnected chat sessions with no memory of prospects; prospecting and proposals take about 4.9 hours a week (indicative sample, `gemini-research.md`).
**Why now:** model costs for a fixed capability fell about 13× per year since 2023 (Epoch AI, Sept 2026), so drafting and research for one person now costs dollars a month, not tens of dollars.

### 1.3 Product vision
In 12 months, a solo specialist starts each working day in Nexus CRM, sees who needs attention, and leaves with outreach and follow-ups ready to send, without ever worrying that the AI said something they didn't approve.

### 1.4 Value proposition
> "The CRM for one person, where AI prepares your outreach, remembers your calls, and never does anything you haven't approved."

Differentiators:
- **Solo-shaped.** Team CRMs (HubSpot, Attio, folk) are seat-priced and built around fields and reports.
- **Does work, with approval.** The AI drafts and suggests, where classic CRMs only store records.
- **Trust by design.** Facts are separated from inferences, and nothing is sent or changed automatically, unlike autonomous AI SDRs (11x, Artisan), which carry churn and reputation risk.
- **No integrations to set up.** Paste-in workflows let a user reach value in minutes.

---

## 2. Goals and Objectives

### 2.1 Product goals (beta, ~10–25 users; initial targets, validated in beta)
| # | Goal | Target | Metric definition (see 8.2) |
|---|---|---|---|
| G1 | Cut the effort to produce a personalized first-touch email | Median ≤ 10 min | `prospect_created` → first `artifact_saved{type=first_touch}` for the same prospect |
| G2 | Make follow-up consistent without relying on memory | ≥ 70% "covered" | Share of prospects in Contacted/Replied/Meeting that are **not stalled** (8.2) at the weekly snapshot |
| G3 | Turn meeting notes into clear next steps | ≥ 60% | Meeting-notes generations with at least one item saved |
| G4 | Earn trust in AI output | ≥ 60% drafts saved; < 10% briefs flagged | Saved or edit-and-saved drafts / completed draft generations; briefs with ≥ 1 `fact_flagged` / saved briefs |
| G5 | Fast time to first value | ≥ 70% within 20 min | Users whose first `artifact_saved{type=first_touch}` is ≤ 20 min after `signed_up` |

**Measurement:** goals are measured in the v1.0 beta only; the v0.1 demo records no events (3.5). G3 is measured from v1.1, when meeting notes ship.

### 2.2 Business objectives (first 6–12 months)
1. **Validate weekly use.** ≥ 50% of activated beta users are weekly active by week 8 of the beta (checked again at the go/no-go review, 9.4).
2. **Validate perceived time savings.** ≥ 60% of surveyed users report saving ≥ 2 hours a week.
3. **Validate trust.** Draft and notes outputs are saved at the rates in 2.1.
4. **Validate willingness to pay.** ≥ 30% of surveyed active users say they would pay for a single-user plan. Pricing is tested after beta; $29–49/month is the working hypothesis.

### 2.3 Non-goals
Maximizing email volume; replacing the user's judgment; competing on breadth with team CRMs; any autonomous action.

---

## 3. Scope

### 3.1 In scope for v1 (Must)
v1 is delivered in three releases (3.5).
- **v1.0 beta:**
  - access and data: invite-only sign-in; per-user data isolation; data export and delete
  - prospects: manual prospect creation; paste-based LinkedIn import (an optional URL is stored as a reference)
  - AI: tone profile; research brief with verified/inferred separation and fact flagging; first-touch draft; follow-up drafts; daily generation cap
  - pipeline: New, Drafted, Contacted, Replied, Meeting, Won, Lost, shown as a stage-grouped list; reply, note and "sent" logging
  - product: onboarding; in-app feedback; usage events
  - a mobile-responsive web app; all AI input comes from user-provided data only
- **v1.1, a post-launch beta update:** meeting-notes processing with per-item review, and action items.
- **v0.1 public demo:** the core-loop subset of the above, plus the demo requirements in 6.12.

### 3.2 Won't have in v1
- Automatic or in-app email sending
- Gmail/Outlook inbox sync and calendar sync
- Multi-step outbound sequences
- Browser extension capture
- LinkedIn API integration or any automated scraping
- Transcript or meeting-bot integrations (Zoom, Meet, Teams, Recall)
- Native mobile apps
- Team collaboration, roles and permissions
- Proposals, invoicing, billing
- Advanced forecasting and analytics
- CSV import (revisit after beta)
- Live web search, URL fetching or any automatic retrieval of external data about prospects
- Payments and subscriptions
- Non-English UI (input in other languages may work but is not tested)

### 3.3 Future considerations (post-v1)
- Live web search for research briefs (recent news, funding, hiring). Until then, briefs say no recent signals were verified.
- Automatic tone learning from the user's edits.
- Version history, configurable stages, a cross-prospect task view, enrichment, analytics.
- Email/calendar integration. Start Google CASA planning early ($500–4,500, 6–12 weeks per research); `gmail.send` or a unified email API (Nylas/Unipile) are lower-friction first steps.
- Subscription billing.
- **Could (post-beta):** paid UX review of the core flows, informed by beta usage and feedback.

### 3.4 Scope check (solo developer, about 10 h/week)
`FEATURES.md` estimated the full Must list at 97 developer-days (1 d = 8 h). That is more than twice what the original 12-week plan allowed, even full-time. The decisions recorded in 12.2 (v1.7):
- ten simplifications that keep the requirements (−11 d)
- meeting notes moved to v1.1 (−9.5 d)
- developer availability of about 10 h/week
- a two-release plan with a public demo first (3.5)

At 10 h/week with 15% contingency, the beta launches in week 87 (10.3). No buffer is reserved for Should items. They are built only if a velocity checkpoint (10.3) shows spare capacity, behind feature flags. A Should item never delays a release.

### 3.5 Release plan
v1 ships in three releases. `FEATURES.md` (sections 2.4 and 7) has the effort and phase detail; 10.3 has the timeline.

| | **v0.1, "core loop" demo** | **v1.0, invite-only beta** | **v1.1, meeting notes** |
|---|---|---|---|
| Purpose | Portfolio milestone: the core loop working end to end in public | Validate the product with real users (goals in 2.1) | Complete the v1 scope during the beta |
| Audience | Anonymous visitors (*Try the demo*); the owner via magic link | 10–25 allowlisted beta users, after a closed alpha with 3–5 | Beta users |
| Data | **Synthetic only.** Each visitor gets a seeded copy, deleted after 7 days | Real user data | Real user data |
| Environment | Separate demo deployment and Supabase project on free tiers, with a daily keep-alive | Beta production on Vercel Pro and Supabase Pro; anonymous sign-in disabled | Beta production |
| Must scope | FR-A1 (magic link, owner only), FR-A2, FR-P1–P5, FR-T1–T2, FR-R1–R5, FR-D1, FR-D3, FR-D4, FR-L1, FR-L2, FR-L5, FR-L6, FR-U1–U3, FR-U5–U7, FR-C4, FR-V1–FR-V6 | All other Must requirements: FR-A1 (Google OAuth, beta users), FR-A3–A7, FR-O1–O3, FR-R6, FR-D5, FR-D6, FR-U4, FR-C3, FR-V7; AI quality gates and evals (8.1, 11.1); all NFRs | FR-M1–M5, FR-M7a, FR-M8 (Should: FR-M6, FR-M7b) |
| Not included | Allowlist, Google sign-in, custom SMTP, Terms acceptance, export and delete, onboarding, feedback, events and metrics, fact flagging, *Save & mark Drafted*, *Log as sent*, mobile and accessibility polish, evals | Meeting notes | — |
| Effort (with 15% contingency) | ≈ 475 h (451 build + 24 non-build) | ≈ 382 h (290 build + 92 non-build) | ≈ 87 h |
| Timing at 10 h/week | Weeks 1–48; **public at the end of week 48** | Weeks 48–86; **beta launch in week 87** | **≈ beta week 13** (≈ week 99) |
| Readiness | v0.1 gates (11.4) | v1.0 gates (11.4) | v1.1 gates (11.4) |

**How v0.1 differs:**
- Without *Save & mark Drafted* (FR-D6), a first-touch draft is saved with *Save*, and the stage changes only through a manual stage change.
- Without *Log as sent* (FR-D5), follow-ups have no "sent" history.
- No events are recorded.

v0.1 code carries into v1.0, which budgets about 2 days of rework: eval-driven prompt tuning, event tracking, and separating the demo from the beta.

**Go/no-go:** after v1.1 has been live for 4 weeks (9.4).

---

## 4. Target Users and Personas

**Segment:** the Solo Specialist, a freelance consultant, creative or technical expert who works alone, handles 5–10 clients and has no sales support.

| Priority | Segment | Notes |
|---|---|---|
| Primary (launch) | **Freelance marketers** | Comfortable with AI tools, sell on relationships, feel cold-outreach pain most often |
| Secondary | Freelance developers / technical consultants | Dislike sales writing; value structure |
| Secondary | Freelance graphic designers / brand creatives | Portfolio-driven; need concise, personal outreach |

**Why marketers first:** outreach is part of their craft, so they feel the pain often and can judge draft quality fast. In The Mighty Marketer's 2025 survey, 99% of freelancers found marketing a challenge and 81% called LinkedIn important for getting clients (n=267, mostly writers).

### Persona: Maya, freelance marketing consultant (primary)
- **Context:** 7 active clients, bills about $8–12k/month, works alone, works from laptop and phone.
- **Behaviors:** Keeps prospects in a spreadsheet and Gmail threads. Uses ChatGPT ad hoc, pasting context every time.
- **Pains:** Dreads the first line of cold emails. Follows up once, then forgets. Call notes stay in a notes app.
- **Needs:** A first draft that sounds like her and cites something real about the prospect. One place that remembers where each prospect stands and what to do next.
- **Trust threshold:** Uses AI drafts only if she can see where facts came from and edit freely. Will not tolerate invented claims.
- **Success in 30 days:** sends 2–3 extra personalized emails a week and misses no promised follow-up.

### Persona: Dev, freelance technical consultant (secondary)
Strong at delivery, weak at selling. Needs short, plain outreach and structured next steps after discovery calls.

### Persona: Priya, freelance brand designer (secondary)
Relies on referrals and portfolio. Needs outreach that references the prospect's brand and a light way to track conversations.

---

## 5. User Journeys

### J0: Onboarding (new)
1. Maya opens an invite link or the sign-in page and signs in with a magic link or Google. If her email is not on the beta allowlist, she sees a "join the waitlist" message and no account is created.
2. She accepts the Terms and Privacy Policy and reads a short data notice: what is sent to the AI provider, that nothing is used for training, and that Nexus CRM never sends email.
3. She answers one baseline question: "How many follow-ups did you miss last month?" (0, 1–2, 3–5, 6+, not sure).
4. On the same page as the data notice and baseline question, she can follow a link to set a tone profile, or skip it (a default is used with a non-blocking reminder).
5. She lands on an empty prospect list with one clear call to action: *Add your first prospect*.

### J1: First-touch outreach (core)
1. Maya creates a prospect manually or pastes profile text. A LinkedIn URL is stored as a reference only; if she gives only a URL, she is asked to paste the profile content.
2. The system parses the paste into fields. She **reviews and corrects** them, then saves. Nothing is saved before she confirms.
3. She clicks *Generate research brief*. The brief streams in: verified facts (each linked to the snippet of her input it came from), labelled inferences, fit rationale, personalization angles and the statement that no recent signals were verified. She can flag any fact as wrong. She edits and saves it.
4. She clicks *Generate first-touch draft*. She edits, regenerates if needed, and chooses **Save & mark Drafted** (default for a New prospect) or **Save only**.
5. She copies the draft, sends it from her own email, and clicks **Log as sent**, which offers to mark the prospect **Contacted**.

**Alternative and error paths**
- Parse fails or returns nothing useful: the review form opens with empty fields and the paste kept, so she can fill them in by hand.
- She generates a draft without a saved brief: allowed; the draft uses only prospect fields and shows "No research brief saved; personalization may be weaker."
- Generation fails or times out: an error with *Retry*; prior saved content is unchanged and the failed attempt does not count against the cap.
- Daily cap reached: generation buttons are disabled with "Daily limit reached; resets at 00:00 UTC."
- She closes or reloads the tab, or follows a link from the prospect record, while a suggestion is unsaved: she is asked to confirm discarding it. Other in-app navigation is not guarded in v1 (decision v1.7).

### J2: Follow-up
1. In a prospect record, Maya sees stage, last activity, open action items (from v1.1) and *Suggest follow-up*.
2. She logs a reply (pasted text) or a note. Logging a reply on a Contacted prospect offers to mark it **Replied**.
3. She generates a follow-up draft that uses the saved brief, saved outreach, logged replies and notes. She edits, saves, sends externally and logs it as sent.

### J3: Meeting notes to next steps (v1.1)
1. After a call, Maya pastes rough notes into the prospect.
2. The system returns a summary, a follow-up draft, action items (owner: User / Prospect / Unclear; due date only when the notes support one, with relative dates resolved against the processing date and editable before saving) and risks or objections. (Should: a stage recommendation.)
3. She accepts, edits or discards each item individually, then clicks *Save selected*. The raw notes are saved with the accepted items. Stage changes only if she confirms.
4. She later marks action items done or reopens them.

### J4: Pipeline review
Maya opens the prospect list grouped by stage (New, Drafted, Contacted, Replied, Meeting, Won, Lost) and sees each prospect's stage, last activity, next open action item (from v1.1) and a stalled cue (Should). She changes stage from a menu on the row. (Should: kanban with drag-and-drop.)

### J5: Control and privacy
Maya exports all her data, deletes a prospect, or deletes her account and all data.

### J6: Feedback (new)
From any page Maya opens *Send feedback*, types a message, and submits it with the page reference attached.

### J7: Demo visit (v0.1 only)
1. A visitor opens the public demo URL and sees the notice: "Demo: use synthetic data only. Do not paste real people's information."
2. They click *Try the demo*. An anonymous session starts with their own seeded copy of synthetic prospects, briefs, drafts and activities. No email is needed.
3. They try the core loop: open a prospect; generate, regenerate and save a brief and drafts; create a prospect from synthetic pasted text; change stages. The daily generation cap applies.
4. Their demo data is deleted after 7 days.

---

## 6. Functional Requirements

Priorities: **M** = Must (the release it belongs to cannot ship without it), **S** = Should (built only if a velocity checkpoint shows spare capacity), **C** = Could (post-beta unless free), **W** = Won't (see 3.2).

**Release:** a Must requirement ships in **v1.0** unless 3.5 places it in **v0.1** (the core-loop subset, which ships first and carries into v1.0) or it is marked **(v1.1)**.

### 6.1 Account, access and data safety
| ID | Requirement | Pri |
|---|---|---|
| FR-A1 | Sign-in with Supabase Auth: email magic link and Google OAuth (scopes `openid email profile` only). No passwords. In the v0.1 demo, magic link is for the owner only, and visitors use FR-V1 | M |
| FR-A2 | Per-user isolation with Row Level Security on every table, keyed to `auth.uid()`; tested in CI (11.1) | M |
| FR-A3 | Export all user data (profile, tone profile, prospects, artifacts, activities, action items, flags) as one ZIP with JSON and per-entity CSV. Ready within 60 s for a typical beta account | M |
| FR-A4 | Delete a prospect (hard delete with all its artifacts, activities and action items, after a confirmation). Delete account: immediate sign-out and account disabled. An operator script, following a written runbook, hard-deletes all user data within 24 hours (30 days at most), including backups per the data RFC (OQ-4) | M |
| FR-A5 | Invite-only beta: sign-in is allowed only for emails on an allowlist managed by the operator (SQL table, no admin UI). Others see a waitlist message | M |
| FR-A6 | Magic-link emails (and operator feedback emails, FR-O3) are sent through a custom email provider configured as Supabase Auth's SMTP sender, from a verified sending domain (SPF, DKIM). Use a provider whose free tier covers beta volume, for example Resend. Supabase's built-in sender is rate-limited and not meant for production | M |
| FR-A7 | Accept Terms and Privacy Policy at first sign-in; record the accepted version and timestamp | M |

### 6.2 Onboarding and feedback
| ID | Requirement | Pri |
|---|---|---|
| FR-O1 | One baseline question at first sign-in (J0 step 3); skippable; stored on the profile | M |
| FR-O2 | Empty states on the prospect list and prospect record that point to the next action | M |
| FR-O3 | In-app *Send feedback* form (free text plus current route), stored in the database and emailed to the operator | M |
| FR-O4 | In-app survey prompt at beta weeks 4 and 8 (time saved, would-pay), or a link to an external form | S |

### 6.3 Prospects and import
| ID | Requirement | Pri |
|---|---|---|
| FR-P1 | Create a prospect manually. Required: name. Optional: company, role, email, website, LinkedIn URL, company details, notes | M |
| FR-P2 | Paste profile text (max 20,000 characters) and/or a LinkedIn URL. AI parses the paste into a **review form**; nothing is saved until the user confirms. The URL is never fetched. The raw paste is stored on the prospect as the grounding source for briefs | M |
| FR-P3 | Optional company website and details entered by the user (max 10,000 characters) | M |
| FR-P4 | Prospect list with search (name, company) and stage filter; sorted by last activity by default | M |
| FR-P5 | Edit prospect fields at any time; editing the paste does not change saved briefs; field edits do not update `last_activity_at` (FR-L6) | M |
| FR-P6 | Warn on a likely duplicate (same email, or same name and company) before saving; the user may save anyway | S |

### 6.4 Tone profile
| ID | Requirement | Pri |
|---|---|---|
| FR-T1 | One tone profile per user: service focus, target customer, tone guidance, banned phrases (list), style preferences | M |
| FR-T2 | If none exists, use a documented default and show a non-blocking prompt | M |
| FR-T3 | Banned phrases are passed to generation and checked after generation; any hit is highlighted in the suggestion before save | S |
| FR-T4 | Paste 1–3 sample emails as a style reference (covered by the data-flow document). No learning from edits | S |

### 6.5 Research brief
| ID | Requirement | Pri |
|---|---|---|
| FR-R1 | Generate a brief from **only** user-provided input (paste, company details, notes): facts, company context if provided, fit rationale, 2–4 personalization angles | M |
| FR-R2 | **Verified facts and inferences are visually and structurally separated.** A fact is "Verified" only if the server confirms that its source quote appears in the user's input (see 7.3); otherwise it is shown as "Inferred" | M |
| FR-R3 | Every brief shows the fixed line "No recent signals verified. Based only on information you provided." News, funding, hiring or posts appear only if the user supplied them, labelled "From your notes" | M |
| FR-R4 | Edit, save, discard and regenerate the brief; one saved brief per prospect (regenerate + Replace overwrites it) | M |
| FR-R5 | No outbound calls to fetch data about the prospect (no web search, no URL fetch, no model tools) | M |
| FR-R6 | Flag any fact or inference in a **saved** brief as wrong, with an optional reason. Flags are stored and feed metric G4 | M |
| FR-R7 | Hovering or tapping a verified fact highlights its source snippet | S |

### 6.6 Outreach and follow-up drafts
| ID | Requirement | Pri |
|---|---|---|
| FR-D1 | Generate a first-touch draft from the saved brief (if any), prospect fields and tone profile: subject line plus body, target ≤ 100 words, one clear ask | M |
| FR-D2 | Show a one-line "why this angle" tied to a fact in the brief | S |
| FR-D3 | Generate a follow-up draft on demand from stage, saved brief, saved drafts, logged replies and notes (the FR-L5 activity list; not the Should timeline) | M |
| FR-D4 | Edit inline, save, discard, regenerate; copy subject and body to the clipboard. One saved first-touch draft per prospect, which a new one overwrites only through Replace; follow-up drafts accumulate | M |
| FR-D5 | **Log as sent** records a "sent" activity with the draft. It then offers a stage change to Contacted (first touch) and leaves the stage unchanged if the user declines | M |
| FR-D6 | Saving the first first-touch draft on a New prospect offers **Save & mark Drafted** (default) and **Save only**. The stage never changes without one of these explicit clicks | M |

### 6.7 Meeting notes
| ID | Requirement | Pri |
|---|---|---|
| FR-M1 | Paste meeting notes (max 30,000 characters) into a prospect record | M (v1.1) |
| FR-M2 | Return a summary (≤ 120 words) | M (v1.1) |
| FR-M3 | Return a follow-up draft | M (v1.1) |
| FR-M4 | Return action items with description, owner (User / Prospect / Unclear) and a due date only when the notes support one. Relative dates are resolved against the processing date, and the proposed due date is editable before saving | M (v1.1) |
| FR-M5 | Return risks or objections mentioned in the notes | M (v1.1) |
| FR-M6 | Return a stage recommendation with rationale; requires user confirmation | S (v1.1) |
| FR-M7a | Accept, edit or discard each returned item independently; *Save selected* persists the accepted items and the raw notes | M (v1.1) |
| FR-M7b | Show the source snippet for each extracted item | S (v1.1) |
| FR-M8 | Mark action items done or reopen them in the prospect record | M (v1.1) |

### 6.8 Pipeline and activity
| ID | Requirement | Pri |
|---|---|---|
| FR-L1 | Fixed stages: New → Drafted → Contacted → Replied → Meeting → Won / Lost. Won and Lost are terminal but can be reopened manually | M |
| FR-L2 | Manual stage change at any time from the list row and the prospect record; every change is logged as an activity | M |
| FR-L3 | Kanban view with drag-and-drop | S |
| FR-L4 | Unified timeline of all artifacts, activities and stage changes | S |
| FR-L5 | Log replies and notes on the prospect record; show saved artifacts and activities as a reverse-chronological list. A mistakenly logged reply or note can be deleted after a confirmation | M |
| FR-L6 | `last_activity_at` updates only on sales actions: a saved artifact, a logged activity, a stage change, or an action-item status change (v1.1). Prospect field edits, tone profile changes and fact flags do not update it. Deleting an activity recalculates it from the remaining sales actions | M |

### 6.9 Review and trust UX (cross-cutting)
| ID | Requirement | Pri |
|---|---|---|
| FR-U1 | AI output appears in a visually distinct "Suggested" state until saved | M |
| FR-U2 | Nothing generated is stored as a record without an explicit Save. Unsaved suggestions live in the browser only | M |
| FR-U3 | Regeneration never overwrites saved content unless the user chooses Replace | M |
| FR-U4 | Mobile-responsive layouts for all Must flows (≥ 360 px wide). Long-paste flows (profile paste, meeting notes) must work at 360 px but need not be optimized | M |
| FR-U5 | Clear error and retry states; failures never corrupt saved data | M |
| FR-U6 | AI output is rendered as plain text (no HTML, no clickable links generated by the model) | M |
| FR-U7 | Show remaining daily generations near generation buttons | M |

### 6.10 Usage, cost and reminders
| ID | Requirement | Pri |
|---|---|---|
| FR-C1 | Stalled cue on prospects in Contacted/Replied/Meeting with no activity for 7 days and no open action item (visual only) | S |
| FR-C2 | Artifact version history | C |
| FR-C3 | Record the events in 8.3 in a first-party `events` table | M |
| FR-C4 | Per-user daily generation cap (default 50, env `GENERATION_DAILY_CAP`), resetting at 00:00 UTC. Every model call started by the user counts, including parse; failed calls do not | M |

### 6.11 User stories and acceptance criteria (Must)

**US-1 Paste import (FR-P2).** As Maya, I want to paste a LinkedIn profile and have fields filled in, so that I don't retype them.
- Given a paste of ≤ 20,000 characters, when I click *Parse*, then a review form shows name, company, role and other fields within 10 s (p90), and nothing is saved.
- Given the review form, when I click *Save*, then the prospect and the raw paste are stored and I land on the prospect record.
- Given only a LinkedIn URL, when I submit, then the URL is stored and I am asked to paste the profile text; no network request is made to that URL.

**US-2 Grounded brief (FR-R1–R3, R6).** As Maya, I want a brief that separates what I told it from what it guessed, so that I never send an invented claim.
- Given a saved prospect, when I generate a brief, then every item under "Verified" has a source quote that exists in my input (server-checked), and items without one appear under "Inferred".
- Every brief shows the fixed no-recent-signals line.
- When I flag a fact, then the flag is stored with the fact text and the brief stays editable.

**US-3 First-touch draft (FR-D1, D4, D6).** As Maya, I want a short draft in my tone, so that I can send it after light edits.
- Given a tone profile with banned phrases, when I generate a draft, then the body is ≤ 120 words (target ≤ 100) and contains one ask.
- When I click *Save & mark Drafted* on a New prospect, then the draft is saved and the stage becomes Drafted; *Save only* leaves the stage New.
- When I regenerate after saving, the saved draft stays until I choose Replace.

**US-4 Log sent and replies (FR-D5, FR-L5).** As Maya, I want to record what I sent and what they replied, so that follow-ups have context.
- When I click *Log as sent*, then a "sent" activity is stored with a timestamp and I'm offered *Mark Contacted*.
- When I log a reply on a Contacted prospect, then I'm offered *Mark Replied*.

**US-5 Meeting notes (FR-M1–M5, M7a, M8), v1.1.** As Maya, I want my rough call notes turned into tasks, so that I keep my promises.
- Given notes ≤ 30,000 characters, when I process them, then I see a summary, a draft, action items with owners and risks within 30 s (p90).
- When I discard two of five action items and click *Save selected*, then exactly three are stored, linked to the saved raw notes.
- Due dates appear only when the notes mention a date or relative time.

**US-6 Data control (FR-A3, A4).** As Maya, I want to take my data or delete it, so that I trust the product.
- When I request an export, I get a ZIP containing every entity in my account.
- When I delete my account, I'm signed out, my account is disabled, I can't sign in again with the same data, and the operator deletion script (11.3) removes all rows with my `user_id` from the primary database within 24 hours; backups age out within the window set in the data RFC.

**US-7 Cap (FR-C4, U7).** As the operator, I want each user limited to a daily number of generations, so that costs stay predictable.
- When a user has used 50 generations today, then generation endpoints return a "cap reached" error before calling the model, and the UI shows the reset time.

### 6.12 Public demo (v0.1)
| ID | Requirement | Pri |
|---|---|---|
| FR-V1 | *Try the demo* starts a Supabase **anonymous** session (no email, no personal data collected). Magic-link sign-in works only for the owner's email; public email sign-up is disabled | M (v0.1) |
| FR-V2 | Each new anonymous visitor gets their own **seeded copy** of synthetic demo data (a tone profile and about 5 prospects across stages, with saved briefs, drafts and activities). Visitors never see each other's data (RLS, FR-A2) | M (v0.1) |
| FR-V3 | A persistent notice on every page, repeated next to every paste field: "Demo: use synthetic data only. Do not paste real people's information." | M (v0.1) |
| FR-V4 | A cleanup script deletes anonymous demo users older than 7 days, with all their data | M (v0.1) |
| FR-V5 | A daily keep-alive cron prevents the free-tier demo project from pausing | M (v0.1) |
| FR-V6 | The demo and development use **separate LLM provider projects or API keys**, each with its own hard spend limit in the provider console: **demo $10/month**, **development $15/month**. Both are set in phase A0 and kept for the whole v0.1 build and demo period. If the provider does not support per-project limits (OQ-3), a single $20/month limit covers both. The demo URL is not shared until the demo limit is verified. When the demo limit is reached, generation shows "Demo limit reached, try again later" and saved demo data stays usable. The per-user cap (FR-C4) applies to each visitor | M (v0.1) |
| FR-V7 | The demo and the beta run as separate deployments and Supabase projects. Anonymous sign-in is disabled in beta production | M |

---

## 7. Technical Requirements

### 7.1 Architecture
- **Frontend and API:** Next.js App Router on Vercel. Server Actions or Route Handlers for all writes and AI calls; the browser never talks to the model provider.
- **Data:** Supabase Postgres as system of record; Supabase Auth; RLS on every table. The service-role key is used only in server code for export jobs, and in the operator's account-deletion and demo-cleanup scripts, which run outside the app.
- **Deployments:** the v0.1 demo and the v1.0 beta are separate Vercel deployments and Supabase projects (FR-V7). The demo uses Supabase anonymous sign-ins and Vercel Cron (keep-alive and cleanup).
- **AI:** Vercel AI SDK 7.x with structured output (Zod schemas) for parse, brief and meeting notes, and streamed text for drafts. No tools are given to the model in v1.
- **Long calls:** each generation is one streamed server request with `maxDuration` 300 s (Vercel Fluid compute default). **The 300 s limit depends on the Vercel plan:** research reports 300 s as the Hobby cap and the Pro default (Pro can raise it to 800 s), but the plan's maximum function duration must be verified in the infrastructure RFC (OQ-14) for both the free build-phase plan and the paid plan. The longest target (research brief, 60 s p90) leaves wide headroom either way. Durable workflows (Vercel Workflows, Inngest) are **not needed in v1**, because there are no multi-step or delayed jobs. Revisit when follow-up scheduling or web research arrives.
- **UI kit:** shadcn/ui and Tailwind to avoid custom design-system work, with sonner for toasts.
- **Tooling:** TypeScript (pinned to 6.0.x for lint compatibility), Vitest and Playwright for tests, GitHub Actions for CI, and git hooks that enforce Conventional Commits. Leaf-level libraries, their versions and their release (v0.1 or v1.0) are listed in `CLAUDE.md` §3; none of them changes this architecture.
- **Region:** Supabase project and Vercel functions in the same EU region (for example Frankfurt); the specific region is recorded in the data RFC (OQ-4).

### 7.2 Data model (initial; all tables carry `user_id` with RLS `user_id = auth.uid()`)
| Table | Key fields |
|---|---|
| `profiles` | `user_id` (PK), display name, `baseline_missed_followups`, `terms_version`, `terms_accepted_at`, `created_at` |
| `beta_allowlist` | `email` (PK), `invited_at`, `note` (operator-only; no client access) |
| `tone_profiles` | `user_id` (PK), service focus, target customer, tone guidance, `banned_phrases text[]`, style prefs, `sample_emails text[]` (S) |
| `prospects` | `id`, `user_id`, name, company, role, email, website, linkedin_url, company_details, `profile_paste`, notes, `stage` (enum), `stage_changed_at`, `last_activity_at`, timestamps |
| `artifacts` | `id`, `user_id`, `prospect_id`, `type` (brief, first_touch, follow_up, meeting_summary), `content jsonb`, `source_generation_id`, `was_edited bool`, timestamps. In a brief's `content`, each fact carries `kind` (profile, signal); `signal` marks user-supplied news, funding, hiring or posts, labelled "From your notes" (FR-R3) |
| `activities` | `id`, `user_id`, `prospect_id`, `type` (reply, note, sent, meeting_notes, stage_change), `body`, `meta jsonb`, `occurred_at` |
| `action_items` | `id`, `user_id`, `prospect_id`, `source_activity_id`, description, `owner` (user, prospect, unclear), `due_date`, `status` (open, done), timestamps |
| `fact_flags` | `id`, `user_id`, `artifact_id`, `fact_text`, `reason`, `created_at` |
| `generations` | `id`, `user_id`, `prospect_id`, `type`, `model`, tokens in/out, `cost_usd`, `latency_ms`, `outcome` (ok, error, timeout, cap_blocked), `error_code`, `created_at`. **No prompt or output text** |
| `generation_cap_locks` | `user_id`, `usage_day` (PK together). One lock row per user and cap day, locked `FOR UPDATE` so the daily-cap check and reservation are atomic (FR-C4). Written only by the generation lifecycle function; no content |
| `events` | `id`, `user_id`, `name`, `props jsonb`, `created_at` |
| `feedback` | `id`, `user_id`, `route`, `body`, `created_at` |

All foreign keys to `prospects` use `ON DELETE CASCADE`; all user tables cascade from `auth.users`.

### 7.3 AI generation specification
| Generation | Model tier | Input sent to the model | Output | Latency target (p90) |
|---|---|---|---|---|
| Parse profile | Small/cheap | Pasted text only | Structured fields | 10 s |
| Research brief | Strong | Prospect fields, `profile_paste`, company details, prospect notes, tone profile service focus and target customer | `{facts[{text, source_quote, kind}], inferences[{text, basis}], fit_rationale, angles[]}` | 60 s, first content ≤ 5 s |
| First-touch draft | Strong | Saved brief, prospect name/company/role, tone profile | Subject + body | 15 s |
| Follow-up draft | Strong | Saved brief, last saved draft, last 10 activities, tone profile, prospect stage and name/company/role (never email) | Subject + body | 15 s |
| Meeting notes (v1.1) | Strong | Notes paste, prospect name/company/stage, saved brief summary | `{summary, follow_up, action_items[], risks[]}` | 30 s |

Prospect email addresses are **never** sent to the model. This table is the seed of the data-flow document (NFR "Third-party data").

**Grounding check (FR-R2).** After the brief is generated, the server normalizes whitespace and case and checks that each `source_quote` (≥ 3 words) is a substring of the concatenated input. Facts that fail are moved to "Inferred" with the label "source not found." The pass rate is logged on the generation as a quality signal.

**Prompt-injection handling.** Pasted text and notes may contain instructions. User input is wrapped in clearly delimited data blocks; the system prompt tells the model to treat it as data only; the model has no tools; outputs are schema-validated and rendered as plain text (FR-U6). The impact of an injection is limited to the text of a suggestion the user reviews.

**Input limits.** Paste 20,000, company details 10,000, notes 30,000, reply/note 10,000 characters, enforced on client and server.

### 7.4 Integrations and dependencies
| Dependency | Use | Risk / note |
|---|---|---|
| Supabase | DB, Auth (including anonymous sign-ins for the demo), RLS, daily backups | Free tier for the v0.1 demo and staging (synthetic data only; free projects pause when idle, so the demo has a daily keep-alive; no daily backups). Beta production on Pro from the end of phase B5 (≈ week 84, before alpha) |
| Vercel | Hosting, functions, cron | Hobby for development and the v0.1 demo (non-commercial, no real users); Pro for beta production from ≈ week 84, because Hobby is for non-commercial use. Max function duration per plan verified in the infrastructure RFC. Speed Insights measures the Performance NFR (8.1) from v1.0 |
| LLM provider(s) via AI SDK | Generation | Chosen in OQ-3; terms must exclude training on API data; need a DPA. Separate provider projects or API keys for development ($15/month) and the demo ($10/month), each with a hard spend limit. The provider must support per-project limits (OQ-3); otherwise a single $20/month limit applies (FR-V6) |
| Email provider (Resend or similar, free tier) | Magic-link and feedback email via SMTP, from v1.0 (the demo uses anonymous sign-in) | Requires DNS (SPF, DKIM) on a sending domain; confirm in the infrastructure RFC (OQ-14) that the free-tier sending limit covers beta volume |
| Google Cloud OAuth client | Google sign-in | Basic scopes need no security assessment; publish the consent screen (test mode caps users and lists them manually) |
| Error monitoring (for example Sentry) | Exceptions | Must scrub request bodies; listed as a subprocessor |
| Domain | App and email | Buy in phase A0 (weeks 1–2); subject to trademark check before paid launch |
| GitHub | Source hosting and CI (GitHub Actions) | Never handles user or prospect data, so not a subprocessor. CI runs lint, typecheck, tests, pgTAP and the dependency audit on every PR |

All prices quoted in research are secondary; re-verify before committing.

---

## 8. Non-Functional Requirements and Metrics

### 8.1 Non-functional requirements
| Area | Requirement (testable) |
|---|---|
| **Security** | TLS everywhere; encryption at rest (Supabase default); secrets in Vercel env only; service-role key server-only; RLS on every table, with a CI test that fails if any public table lacks RLS or a cross-user read succeeds; auth endpoints rate-limited (Supabase defaults plus custom SMTP limits); dependency audit in CI; security checklist review before beta (11.4) |
| **Privacy** | Collect the minimum; no prompt or output text in logs; content never used for training; AI calls server-side only; export and delete per FR-A3/A4 |
| **Third-party data** | Prospects are third parties. For prospect data the user acts as controller and Nexus CRM as processor; for account data Nexus CRM is the controller. Keep the data-flow document (7.3) consistent with the Privacy Policy; list subprocessors (Supabase, Vercel, LLM provider, SMTP, error monitoring) |
| **AI failure handling** | Failed or timed-out generations show an error with Retry; no partial saves; failures don't count toward the cap; retries are idempotent (client-generated request ID) |
| **Cost** | Modeled LLM cost ≤ $10 per active user per month. A hard spend limit in the LLM provider console from v0.1 (demo $10/month and development $15/month on separate provider projects; fallback $20/month combined). Alert the operator (from v1.0) if any user exceeds $1/day. Total spend is capped by the provider limit and checked against the monthly budget (10.4) |
| **Performance** | LCP ≤ 2.5 s at p75 (Vercel Speed Insights); interaction latency (INP) ≤ 200 ms p75; generation latencies per 7.3 |
| **Reliability** | Generation success ≥ 98% (ok / (ok + error + timeout), excluding cap_blocked); one automatic retry on transient provider errors; target 99.5% monthly app availability (best effort, no SLA in beta) |
| **AI quality (pre-beta gates)** | On the eval set: 0 verified facts without a source quote in the input after the grounding check; ≤ 10% of brief facts judged wrong by human review; drafts ≤ 120 words in ≥ 95% of cases; 0 banned phrases after the post-check; action-item precision ≥ 85% and recall ≥ 70% (gate for v1.1) |
| **Scalability** | Designed for 25 beta users; indexes on `(user_id, last_activity_at)` and `(user_id, stage)`; no redesign needed up to ~1,000 users |
| **Observability** | Every generation logged in `generations`; errors in error monitoring with PII scrubbing; weekly metrics from saved SQL queries in the repo (8.2) |
| **Accessibility** | WCAG 2.1 AA target; core flows keyboard-operable; no serious or critical axe violations on Must screens. Relies on shadcn/ui (Radix) defaults plus automated axe checks; no manual screen-reader pass before beta |
| **Compatibility** | Latest two versions of Chrome, Safari, Edge, Firefox; iOS Safari and Android Chrome |
| **Compliance** | No scraping; template Privacy Policy and Terms before beta; users told the product doesn't send email and that they are responsible for CAN-SPAM/GDPR in their own outreach (EU/UK cold outreach usually relies on legitimate interest); legal review before paid launch (OQ-10) |

**Release applicability:** v0.1 must meet Security, Privacy, AI failure handling and Cost (provider hard limit and per-user cap). Performance, Accessibility, Reliability targets, Observability beyond generation logging, and the Compliance documents apply from v1.0.

### 8.2 Metric definitions
| Term | Definition |
|---|---|
| Activated user | Has saved at least one first-touch draft |
| Weekly active user | Performed at least one core action (save artifact, log activity, change stage, generate) in the last 7 days |
| Stalled prospect | Stage Contacted, Replied or Meeting; `last_activity_at` older than 7 days; no open action item; no follow-up draft saved since the last activity |
| Saved / edit-and-saved | Artifact saved unchanged / saved after the user edited the suggestion (`was_edited`) |
| Review dwell time | Time from suggestion fully shown to Save |

| Category | Metric | Beta target |
|---|---|---|
| Engagement | WAU / activated users | ≥ 50% by week 8 |
| Activation | Signup to first saved draft ≤ 20 min | ≥ 70% of users |
| Draft quality | Saved + edit-and-saved rate; track discard rate and edit distance | ≥ 60% |
| Brief trust | Briefs saved; briefs with ≥ 1 flag | ≥ 60%; < 10% |
| Notes usefulness | Meeting generations with ≥ 1 saved item (from v1.1) | ≥ 60% |
| Follow-up | Non-stalled share of active-stage prospects, versus the onboarding baseline and weeks 1–2 | ≥ 70% |
| Outcome | Prospects moved to Meeting per user per month (user-reported proxy) | Baseline in first 4 weeks |
| Reliability | Generation success rate | ≥ 98% |
| Review integrity | Median dwell time | Investigate if most saves take < 2 s |
| Business | Survey: saves ≥ 2 h/week; would pay | ≥ 60%; ≥ 30% |

### 8.3 Event taxonomy (FR-C3)
`signed_up`, `onboarding_completed{baseline}`, `tone_profile_saved`, `prospect_created{method: manual|paste}`, `generation_started{type}`, `generation_completed{type, outcome, latency_ms}`, `suggestion_discarded{type}`, `artifact_saved{type, was_edited, dwell_ms}`, `artifact_replaced{type}`, `fact_flagged`, `activity_logged{type}`, `stage_changed{from, to, source: manual|prompt}`, `action_item_status_changed{to}`, `export_requested`, `account_deleted`, `cap_reached`, `feedback_sent`. Event properties never contain prospect content. Events are recorded from v1.0; `action_item_status_changed` from v1.1.

---

## 9. Business Considerations

### 9.1 Business model
Free beta. After beta, a flat single-user subscription in the $29–49/month range with fair-use AI limits, positioned below HoneyBook Essentials ($59/month) and against seat-plus-credit pricing. Pricing is tested with beta users before any billing is built.

### 9.2 Market factors
- Competitors that could add a "solo mode": Attio, folk, Clarify; HubSpot's cheap Starter promotions; Granola and Fathom moving toward CRM features. The moat is workflow focus and trust, not model access.
- HoneyBook and Dubsado price rises in 2025 created switching intent among freelancers (back-office tools, not prospecting, but the same buyer).

### 9.3 Regulatory
GDPR/UK GDPR and CCPA-style rights for users; processor role for prospect data; CAN-SPAM and GDPR responsibility stays with the user because the product doesn't send. Legal review and trademark check gate paid launch, not beta.

### 9.4 Post-beta go / no-go (after v1.1 has been live for 4 weeks, ≈ beta week 17)
- **Go to paid v1:** at least 3 of the 4 business objectives (2.2) met and brief flag rate < 10%.
- **Iterate:** 1–2 objectives met; run one more 6-week cycle focused on the weakest metric.
- **Rethink:** weekly use < 30% or would-pay < 15%; revisit the segment or the integration-free approach (the most likely cause is the manual paste workflow, see 12).

---

## 10. Implementation Plan

### 10.1 Team and skills
| Role | Who | Notes |
|---|---|---|
| Product, engineering, ops | Solo developer (A1), about 10 h/week | Needs Next.js, Postgres/RLS, AI SDK structured output, prompt evals |
| UX | Solo developer using shadcn/ui | 3 × 1-hour interviews with freelance marketers in weeks 2–6, before paste-to-parse and the research brief are built. The remaining interviews and wireframe reviews happen in v1.0 (phase B1), using the v0.1 demo. Paid UX review is Could, post-beta (3.3) |
| Legal | Templates for beta; paid counsel before paid launch | OQ-10 |
| Beta testers | 3–5 alpha, 10–25 beta | Recruitment starts in phase B1 (≈ week 48, about 39 weeks before launch), with a run-up before alpha |

### 10.2 Critical path
**v0.1:** provider and infrastructure RFCs (OQ-3, OQ-14) → setup, magic link, schema + RLS → prospects and tone → generation service (cap, input limits, errors) → paste parse → research brief with grounding check → drafts → pipeline → demo access → v0.1 public.
**v1.0:** interviews and data RFC (OQ-4) → access, compliance and onboarding → **eval harness** and prompt rework → data control and operations → hardening → alpha → beta launch.
**v1.1:** meeting notes → 4 weeks live → go/no-go.
Parallel tracks: 3 interviews in weeks 2–6; recruitment from ≈ week 48; email provider and legal templates in v1.0.
**Trade-off accepted:** the eval harness now comes after the v0.1 brief and drafts. The grounding check guards facts from v0.1 on, and v1.0 budgets about 2 days of prompt rework once evals exist.

### 10.3 Timeline (about 10 h/week, three releases)
Estimates come from `FEATURES.md`: 1 d = 8 h, with 15% contingency on build work. Week numbers are calendar weeks from the start of the build.

| Weeks | Phase | Deliverables |
|---|---|---|
| 1–2 | A0 Decisions | Provider and infrastructure RFCs (OQ-3, OQ-14); region; domain; **separate development and demo provider projects with hard spend limits ($15/month and $10/month)** |
| 2–6 | A1 Interviews (alongside A2) | 3 × 1-hour freelance-marketer interviews, finished before paste parse and brief are built |
| 2–9 | A2 Setup | Repo, CI, Supabase, Vercel, migrations; magic link (owner); schema with RLS and RLS tests. **Checkpoint 1** |
| 9–15 | A3 Prospects and tone | Create, edit, list and search prospects; company details; tone profile and default |
| 15–29 | A4 AI platform and import | Generation service with cap, input limits and error states; suggested-state UX; paste-to-parse. **Checkpoint 2** |
| 29–36 | A5 Research brief | Brief generation, grounding check, review, save and replace |
| 36–41 | A6 Drafts | First-touch and follow-up drafts; edit, copy, save and replace |
| 41–46 | A7 Pipeline | Stages, stage-grouped list, activity logging and list, last activity |
| 46–48 | A8 Demo | Anonymous demo access, per-visitor seed, cleanup, keep-alive, notice; **$10/month demo spend limit verified**, including the "Demo limit reached, try again later" message; v0.1 gates; **v0.1 public (end of week 48)** |
| 48–53 | B1 Discovery round 2 | Remaining interviews and wireframe reviews using the demo; data RFC (OQ-4); re-verify research, competitors and pricing; recruitment starts |
| 53–61 | B2 Access, compliance, onboarding | Google OAuth, allowlist, custom SMTP, Terms, Privacy Policy and data-flow document, onboarding, empty states, feedback |
| 61–68 | B3 Trust and quality | Eval harness and labeled set, prompt rework, banned-phrase checker, fact flagging, *Save & mark Drafted*, *Log as sent* |
| 68–75 | B4 Data control and operations | Export, delete prospect, account-deletion script and runbook, events, metrics queries (including stalled), cost alert, error monitoring |
| 75–84 | B5 Hardening | Mobile, accessibility, E2E suite, security and performance pass, eval gates, recruitment run-up; **upgrade to Vercel Pro and Supabase Pro and confirm backups** |
| 84–86 | B6 Closed alpha | 3–5 users; fixes |
| 87 | **v1.0 beta launch** | 10–25 users; weekly metrics review |
| Beta weeks 1–13 | v1.1 | Meeting notes, per-item review, action items, meeting-notes evals; **v1.1 ≈ beta week 13** |
| ≈ Beta week 17 | Go/no-go | 4 weeks after v1.1 is live (9.4) |

**Velocity checkpoints:**
1. End of A2 (≈ week 9): actual weekly hours, and actual against estimated hours for the first 3 build features.
2. End of A4 (≈ week 29): actual against estimate for the first AI path, and a **budget re-check with real spend data** (10.4).

After each checkpoint, re-plan: remaining hours × (actual ÷ estimate) ÷ actual weekly hours. Should items are built only if a checkpoint shows spare capacity.

**Sensitivity:** at 15 h/week the beta launches around week 58; at 20 h/week, around week 43.

### 10.4 Budget (estimates; re-verify prices in the infrastructure RFC)
**Rule:** the v0.1 build, the demo and staging use free tiers. Beta production moves to paid plans at the end of phase B5 (≈ week 84), just before closed alpha, when real user data first enters the system. No real user data is stored on free tiers.

**LLM spend limits (decided v1.7):** development and the demo use **separate LLM provider projects or API keys**, each with a hard limit in the provider console: **development $15/month** and **demo $10/month**. Both are set in phase A0 and kept for the whole v0.1 build and demo period. When the demo limit is reached, the demo shows "Demo limit reached, try again later" (FR-V6). **Fallback:** if the provider does not support per-project limits (OQ-3), a single $20/month limit covers both.

**Total cap (decided v1.7):** **≤ $1,000 through the v1.0 beta launch.** The budget is re-checked at checkpoint 2 (≈ week 29, 10.3) using real spend data.

| Item | Build and demo (weeks 1–84, ≈ 19 months) | Paid plans and alpha (weeks 84–87, ≈ 1 month) |
|---|---|---|
| Vercel | Hobby, $0 | Pro, ~$20 |
| Supabase | Free tier (demo and staging), $0 | Pro for beta production, ~$25; demo and staging stay free |
| LLM usage | Development and evals: hard limit $15/month (≤ ~$290). Demo: hard limit $10/month, used from deployment in phase A8 (≈ week 46) (≤ ~$90) | Alpha ≤ $50, on a separate beta production key whose limit is set at the checkpoint-2 re-check |
| Email provider, error monitoring | Free tiers, $0 | ≤ ~$20 |
| Domain | ~$15/year (≈ $30) | Included |
| **Ceiling** | **≤ ~$410** | **≤ ~$115** |

**Through beta launch: ≤ ~$525 against the $1,000 cap, leaving ≈ $475 of headroom.** Under the single $20/month fallback it is ≤ ~$530. No paid UX review is budgeted.

**Not covered by the cap:** running the beta from launch to the go/no-go review (weeks 87–104, ≈ 4 months). At the modeled ceilings it could cost up to ≈ $315/month: Vercel and Supabase ~$45, LLM ≤ $250 (25 users × ≤ $10) and email/monitoring ≤ $20. That is ≈ $1,240 in total. The $470 headroom covers about 1.5 months of that worst case. Keeping the demo and development limits after launch adds up to $25/month to that. The budget for beta operation is set at the checkpoint-2 re-check, before launch.

**Separate limits (decided v1.7):** development and eval runs cannot use up the demo's budget, and demo traffic cannot block development. Under the single-limit fallback, a heavy eval month could trigger the demo-limit message again. Whether v1.0 eval runs fit in $15/month is reviewed at the checkpoint-2 re-check.

---

## 11. Quality, Testing and Release

### 11.1 Testing strategy
| Layer | What | Tooling (proposed) |
|---|---|---|
| Unit | Zod schemas, grounding check, cap logic, stage rules | Vitest |
| Database | RLS: a second user (including an anonymous demo user) cannot read or write the first user's rows on every table; cascade deletes | SQL tests (pgTAP or Supabase test helpers) in CI |
| Integration | Server actions with a mocked model provider | Vitest + AI SDK mock provider |
| End-to-end | J0–J2, J4 and J5 happy paths and the main error paths on desktop and a mobile viewport (v1.0); J3 (v1.1) | Playwright |
| AI evals | ≥ 30 synthetic (LLM-generated, hand-labeled) or consented prospect profiles (v1.0) and ≥ 20 meeting-note samples (v1.1); run manually before merging any prompt or model change, with the run recorded in the PR checklist; results stored per run | Script in repo |
| Accessibility | axe checks on Must screens | Playwright + axe |
| Manual | Alpha feedback; weekly review of flagged facts and feedback | — |

**Eval data rule:** no scraped profiles of real people; use synthetic profiles or profiles from people who consented.

**v0.1 testing:** unit, integration and RLS tests for the v0.1 features. The full E2E suite, axe checks and evals are built in v1.0.

### 11.2 Environments and deployment
- **Local** (Supabase CLI), **Preview** (Vercel preview per PR, against a staging Supabase project), **Demo** (v0.1, its own free-tier project, anonymous sign-in on), **Production** (v1.0 beta, paid plans, anonymous sign-in off).
- Schema changes only through versioned migrations; CI applies them to staging before merge; production migrations run before the deploy that needs them; no destructive migration without a backup check.
- Rollback: Vercel instant rollback for app code; forward-fix migrations for schema.
- Feature flags (env variables) for Should features so they can ship dark.

### 11.3 Operations
- Weekly: metrics view, cost per user, flagged facts, feedback.
- Incident: if RLS or data exposure is suspected, disable sign-in, investigate, notify affected users within 72 hours where required.
- Support: feedback form plus a reply-to email address.
- Account deletion: run the operator deletion script within 24 hours of a request, following the runbook (FR-A4).
- Demo (v0.1): daily keep-alive cron; the cleanup script removes anonymous demo users older than 7 days; check provider spend against the hard limit monthly.
- During the beta, about 3 h/week goes to operations (metrics, feedback, support, fixes).

### 11.4 Release readiness gates (all required)
**v0.1 demo**
1. All v0.1 Must requirements (3.5) meet their acceptance criteria.
2. RLS CI tests pass for every table, including for anonymous users.
3. Separate hard spend limits for the demo ($10/month) and development ($15/month) set in the LLM provider console, or the single $20/month fallback, and the "Demo limit reached, try again later" message verified (FR-V6); generation cap active.
4. Synthetic-data notice, cleanup script and keep-alive cron working.
5. Provider no-training terms confirmed (OQ-3).
6. No open critical or high-severity bugs.

**v1.0 beta**
1. All v1.0 Must requirements meet their acceptance criteria (6.11).
2. RLS CI tests pass for every table; security checklist signed off.
3. AI quality gates in 8.1 met on the eval set, except the action-item gate (v1.1).
4. Export and account deletion verified end to end, including the deletion runbook.
5. Privacy Policy, Terms and data-flow document published and consistent.
6. Generation success ≥ 98% during alpha; cost per alpha user within the model.
7. No open critical or high-severity bugs.
8. Demo and beta separated; anonymous sign-in disabled in beta production (FR-V7).

**v1.1 meeting notes**
1. FR-M requirements meet US-5.
2. Action-item precision ≥ 85% and recall ≥ 70% on ≥ 20 labeled meeting-note samples.
3. J3 E2E passes on desktop and a mobile viewport.
4. No open critical or high-severity bugs.

---

## 12. Assumptions, Decisions, Open Questions and Risks

### 12.1 Assumptions
| ID | Assumption |
|---|---|
| A1 | One solo developer builds v1, working about 10 hours a week; the product is an early venture to validate demand |
| A2 | Beta is free; no payment system in v1 |
| A3 | Beta recruitment through personal network and freelancer communities (LinkedIn, Reddit, local groups); target 10–25 users |
| A4 | Users are English-speaking, mainly US/UK/EU |
| A5 | Pasted LinkedIn text is user-provided data; the user is responsible for the right to use it |
| A6 | Sends and replies are logged manually; there is no automatic reply detection |
| A7 | Stage list is fixed in v1 |
| A8 | Follow-up baseline = onboarding answer (FR-O1) plus behavior in weeks 1–2 |
| A9 | Effort estimates (`FEATURES.md`): 1 developer-day = 8 focused hours, ±30%, plus 15% contingency on build work |
| A10 | Closed alpha takes 2 calendar weeks; during the beta, about 3 h/week goes to operations |

### 12.2 Decisions
| Topic | Decision | Status |
|---|---|---|
| Research sources | User-provided input only; no live search | Confirmed v1.3 |
| LinkedIn URL | Reference only; never fetched | Confirmed v1.3 |
| LLM provider | Provider-agnostic via AI SDK; no-training terms; final choice in RFC | Confirmed v1.3 |
| Stages | New → Drafted → Contacted → Replied → Meeting → Won / Lost | Confirmed v1.3 |
| Sign-in | Magic link + Google OAuth; no passwords | Confirmed v1.3 |
| Retention | Kept while active; hard delete within 30 days of account deletion; exact timings in data RFC | Confirmed v1.3 |
| Tone learning | Structured form only; sample emails Should; no learning from edits | Confirmed v1.3 |
| Daily cap | 50/day, env-configurable | Confirmed v1.3 |
| Legal | Templates for beta; legal review before paid launch | Confirmed v1.3 |
| Name | "Nexus CRM"; trademark check before paid launch | Confirmed v1.3 |
| "Drafted" stage | Set only by *Save & mark Drafted* (FR-D6) | **Decided v1.5** |
| Kanban | Should; Must pipeline is a stage-grouped list | **Decided v1.5** |
| Meeting-output per-item review | Must (FR-M7a); source snippets Should (FR-M7b) | **Decided v1.5**; both move to v1.1 (v1.7) |
| Fact flagging | Must (FR-R6), required for G4 | **Decided v1.5** |
| Beta access | Invite-only allowlist (FR-A5) | **Decided v1.5** |
| Long-running jobs | Single streamed request, `maxDuration` 300 s; no durable workflow in v1. **Note:** the 300 s duration depends on the Vercel plan; verify the plan's max function duration in the infrastructure RFC (OQ-14) | **Decided v1.5** |
| Analytics | First-party `events` table; no third-party analytics SDK | **Decided v1.5** |
| Grounding | Server-side source-quote substring check (7.3) | **Decided v1.5** |
| Hosting region | EU region for DB and functions; specific region recorded in data RFC | **Decided v1.5** |
| Budget phasing | Free tiers in weeks 0–10; paid plans from the end of week 10, before closed alpha (10.4) | **Decided v1.5**; superseded in v1.7: free tiers for the build and demo, paid plans for beta production from ≈ week 84 (10.4) |
| Magic-link email | Custom email provider via SMTP, Must (FR-A6); free tier sufficient for beta, for example Resend | **Decided v1.6** |
| Duplicate prospect warning | Should (FR-P6) | **Decided v1.6** |
| UI kit | shadcn/ui with Tailwind | **Decided v1.6** |
| UX review | No paid review before beta; wireframe feedback from the 5+ marketer interviews in weeks 0–1. Paid UX review is Could, post-beta; not in the budget | **Decided v1.6** (interview timing changed in v1.7) |
| Fact flagging scope | Flags only on saved briefs (FR-R6) | **Decided v1.7** |
| First-touch drafts | One saved per prospect; a new one overwrites it only through Replace; follow-ups accumulate (FR-D4) | **Decided v1.7** |
| Due dates from meeting notes | Relative dates resolved against the processing date; the proposed due date is editable before saving (FR-M4) | **Decided v1.7** |
| Last activity | Only sales actions update it: saved artifacts, logged activities, stage changes and action-item status changes. Field edits, tone changes and flags do not. Recalculated when an activity is deleted (FR-P5, FR-L6) | **Decided v1.7** |
| Deleting logged activity | A mistaken reply or note can be deleted after a confirmation (FR-L5) | **Decided v1.7** |
| Should items with Must logic | The banned-phrase checker (FR-T3) and the stalled-prospect query (FR-C1) are built as Must work; their UI stays Should. Source snippets for meeting items (FR-M7b) stay fully Should | **Decided v1.7** |
| Capacity simplifications | Ten simplifications that keep the requirements: operator deletion script (FR-A4); one-page onboarding (J0); manual eval runs with LLM-generated synthetic profiles (11.1); follow-up drafts reuse the first-touch pipeline; pipeline as a list mode; narrower unsaved-suggestion guard (J1); paste flows work on mobile but are not optimized (FR-U4); accessibility via shadcn/ui and axe (8.1); metrics as saved SQL queries (8.1); inline per-user cost alert plus provider limit (8.1) | **Decided v1.7** |
| Meeting notes | Moved to v1.1, a post-launch beta update (FR-M*, J3, US-5). Paste-to-parse stays Must | **Decided v1.7** |
| Developer availability | About 10 h/week (A1) | **Decided v1.7** |
| Release plan | v0.1 "core loop" public demo, v1.0 invite-only beta, v1.1 meeting notes (3.5) | **Decided v1.7** |
| Demo access | Anonymous *Try the demo* sign-in with a per-visitor seeded copy, cleanup script, daily keep-alive cron and synthetic-data notice; magic link for the owner only (6.12) | **Decided v1.7** |
| v0.1 scope details | Paste-to-parse is in v0.1; *Save & mark Drafted* (FR-D6) and *Log as sent* (FR-D5) are in v1.0 | **Decided v1.7** |
| Interviews | 3 × 1-hour interviews with freelance marketers in weeks 2–6, finished before paste-to-parse and the brief are built; the remaining interviews and wireframe reviews happen in v1.0, using the demo | **Decided v1.7** |
| v1.1 timing and go/no-go | v1.1 expected around beta week 13; the go/no-go review happens after v1.1 has been live for 4 weeks (9.4) | **Decided v1.7** |
| Demo spend control | Hard monthly spend limit set in the LLM provider console before the demo is public (FR-V6) | **Decided v1.7** |
| Budget and LLM spend limit (was OQ-15) | Hard LLM spend limits for the whole v0.1 build and demo period (see "Separate provider projects"; fallback $20/month combined); when the demo limit is reached the demo shows "Demo limit reached, try again later". Total cap stays ≤ $1,000 through the v1.0 beta launch. The budget is re-checked at checkpoint 2 with real spend data (10.4) | **Decided v1.7** |
| Demo data retention | Anonymous demo users and their data are deleted after 7 days (FR-V4) | **Decided v1.7** |
| Separate provider projects | Development and the demo use separate LLM provider projects or API keys, each with its own hard limit: demo $10/month, development $15/month. The provider RFC (OQ-3) must confirm per-project spend limits; if they are not supported, a single $20/month limit applies (FR-V6, 10.4) | **Decided v1.7** |
| Velocity checkpoints | After the first 3 build features (≈ week 9) and after the first AI path (≈ week 29) (10.3) | **Decided v1.7** |

### 12.3 Open questions
| ID | Question | Owner / due | Why it matters |
|---|---|---|---|
| OQ-3 | Which provider(s) and model routing meet no-training terms, cost and latency targets? Confirm the per-generation data flow (7.3). **Requirement (v1.7):** the provider supports hard spend limits per project or API key; if not, fall back to a single $20/month limit (10.4) | Developer, phase A0 (weeks 1–2); confirmed before the demo is public | Privacy promise, cost model, blocks the generation service |
| OQ-4 | Exact deletion and backup purge timings; hosting region | Developer: region in phase A0 (needed for the demo project); deletion and backup timings in phase B1 | GDPR commitments; Privacy Policy text |
| OQ-10 | Legal review of Terms, Privacy Policy and outreach disclaimers | Before paid launch | Compliance risk before charging |
| OQ-11 | Trademark check and domain for "Nexus CRM" | Before paid launch (domain in phase A0) | Branding and legal risk |
| OQ-12 | **New:** Is Maya's main device a laptop? If many beta users work on phones, mobile paste flows need more design time | Interviews, weeks 2–6 | Scope of FR-U4 |
| OQ-13 | **New:** What is the reset time zone for the cap (UTC vs user local)? Default UTC | Developer, before the cap is built (phase A4) | UX clarity |
| OQ-14 | **New (v1.5):** Infrastructure RFC: confirm the maximum function duration on Vercel Hobby (build phase and demo) and Pro (beta production, from ≈ week 84), current Vercel and Supabase plan limits and prices, and Supabase free-tier limits (project pausing, backups). **v1.7:** also Supabase anonymous sign-in limits and abuse protection (CAPTCHA, rate limits; **default answer: CAPTCHA on anonymous demo sign-in**, unless the RFC shows another way to protect the $10/month demo budget from bots; a CAPTCHA provider is then listed in 7.4), built-in email limits for the owner's magic link, and Vercel Cron on Hobby. Also decide the Supabase API key type: legacy `anon`/`service_role` keys vs the newer publishable/secret keys | Developer, phase A0 (weeks 1–2) | Validates the 300 s long-running-jobs decision, the demo design and the budget |

### 12.4 Key risks
| Risk | Likelihood / impact | Mitigation |
|---|---|---|
| AI invents facts about prospects | Medium / High | Grounding check and verified/inferred split from v0.1; flagging and evals in v1.0, before beta |
| Manual paste workflow feels like work, weak retention | High / High | Measure time to value; fast review form; interviews; extension or inbox integration as first post-beta bet |
| Users rubber-stamp drafts | Medium / Medium | Dwell time and edit-rate monitoring; "why this angle" (S) |
| Solo-developer capacity (about 10 h/week) | High / High | Ten scope simplifications; meeting notes in v1.1; two-release plan; velocity checkpoints at ≈ weeks 9 and 29; shadcn/ui; no durable workflows |
| Long build (≈ 87 weeks to beta) lets market, model and pricing facts go stale | High / Medium | Re-verify research, competitors (9.2), provider and pricing (OQ-3) and library versions in phase B1 |
| Building v0.1 after only 3 interviews causes rework | Medium / Medium | Interviews in weeks 2–6, before paste parse and brief; the remaining interviews in B1, using the demo |
| Public demo abuse (cost; real personal data pasted) | Medium / Medium | Provider hard spend limit, per-visitor cap, input limits, synthetic-data notice, 7-day cleanup, no content logging |
| Part-time context switching slows delivery | Medium / Medium | Measured at checkpoint 1; re-plan |
| Prompt rework once evals arrive in v1.0 | Medium / Low | About 2 days of rework budgeted (`FEATURES.md` 7.3) |
| Beta recruitment shortfall | Medium / High | Start in phase B1 (≈ week 48); waitlist; target 30 invites for 15 active |
| Prompt injection via pasted content | Medium / Low | No tools, schema output, plain-text rendering, user review |
| Cost overruns | Low / Medium | Model routing, daily cap, spend alerts |
| Data breach from misconfigured RLS | Low / High | RLS CI tests, security review gate |
| Magic-link deliverability | Medium / Medium | Custom email provider (FR-A6) with SPF/DKIM; Google OAuth as fallback |

---

## 13. Appendix

### 13.1 Research references
- Market, competitors, pricing and later-phase technical options (email integration, Google CASA, durable workflows): `docs/research/claude-research.md`, `docs/research/gemini-research.md`.
- Pricing and benchmark figures are from secondary sources; re-verify before external use.

### 13.2 v1.4 review: inconsistencies resolved
- R1: Kanban was P1 (FR-L3) but scheduled in weeks 6–7 and described as core in J4 → Should, buffer only; J4 uses the list.
- R2: Per-item accept/edit/discard (FR-M7) was P1 but required by J3 and the Must meeting flow → split into M7a (Must) and M7b (Should).
- R3: "Drafted" stage had no defined trigger and conflicted with "nothing changes without confirmation" → FR-D6.
- R4: FR-D3 used the "timeline", which is P1 → now uses the Must activity list (FR-L5).
- R5: G4 needed flagged briefs, but no flagging requirement existed → FR-R6.
- R6: A8 needed an onboarding question, but no requirement existed → FR-O1.
- R7: Section 3.4 said "week 10–11 buffer" while the timeline put alpha in week 11 and P1 in week 10 → buffer is week 11, gated.
- R8: Week 10 held evals, export/delete, security, cap and analytics → spread across weeks 2–5; eval harness moved to week 4.
- R9: The Cost NFR referred to a cap "below" that was defined above → consolidated into FR-C4.
