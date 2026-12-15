# Product Requirements Document: Nexus CRM (v1 Beta)

| | |
|---|---|
| **Working name** | Nexus CRM, the Agentic Sales Hub (trademark check required before paid launch, OQ-11) |
| **Status** | Draft v1.6 (all decisions in 12.2 approved; no open **[Proposed]** items) |
| **Date** | 2026-12-16 |
| **Owner** | Product owner / solo developer (same person, see A1) |
| **Inputs** | `docs/basic-idea.txt`, `docs/research/claude-research.md`, `docs/research/gemini-research.md`, PM Q&A (24 answers), PM review decisions (v1.3) |
| **Planned stack** | Next.js (App Router), Supabase (Postgres, Auth, RLS), Vercel, Vercel AI SDK 7.x, Node 22 |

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

### 2.2 Business objectives (first 6–12 months)
1. **Validate weekly use.** ≥ 50% of activated beta users are weekly active by week 8 of the beta.
2. **Validate perceived time savings.** ≥ 60% of surveyed users report saving ≥ 2 hours a week.
3. **Validate trust.** Draft and notes outputs are saved at the rates in 2.1.
4. **Validate willingness to pay.** ≥ 30% of surveyed active users say they would pay for a single-user plan. Pricing is tested after beta; $29–49/month is the working hypothesis.

### 2.3 Non-goals
Maximizing email volume; replacing the user's judgment; competing on breadth with team CRMs; any autonomous action.

---

## 3. Scope

### 3.1 In scope for v1 (Must)
Invite-only sign-in; per-user data isolation; manual prospect creation; paste-based LinkedIn import (an optional URL is stored as a reference); tone profile; research brief with verified/inferred separation and fact flagging; first-touch draft; follow-up drafts; meeting-notes processing with per-item review; action items; pipeline (New, Drafted, Contacted, Replied, Meeting, Won, Lost) as a stage-grouped list; reply, note and "sent" logging; data export and delete; daily generation cap; onboarding; in-app feedback; usage events. Mobile-responsive web app. All AI input comes from user-provided data only.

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

### 3.4 Scope check (solo developer, 12 weeks)
The full Q&A Must list was too large for one developer once evals, security review, export/delete and hardening were included. **Stage recommendations (FR-M6)**, the **unified timeline (FR-L4)** and the **kanban view (FR-L3)** are Should and are built only in the week-11 buffer if every beta gate (section 11.4) is green. A Should item never delays beta launch.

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
4. She sets a tone profile or skips (a default is used with a non-blocking reminder).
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
- She navigates away with an unsaved suggestion: she is asked to confirm discarding it.

### J2: Follow-up
1. In a prospect record, Maya sees stage, last activity, open action items and *Suggest follow-up*.
2. She logs a reply (pasted text) or a note. Logging a reply on a Contacted prospect offers to mark it **Replied**.
3. She generates a follow-up draft that uses the saved brief, saved outreach, logged replies and notes. She edits, saves, sends externally and logs it as sent.

### J3: Meeting notes to next steps
1. After a call, Maya pastes rough notes into the prospect.
2. The system returns a summary, a follow-up draft, action items (owner: User / Prospect / Unclear; due date only when the notes support one) and risks or objections. (Should: a stage recommendation.)
3. She accepts, edits or discards each item individually, then clicks *Save selected*. The raw notes are saved with the accepted items. Stage changes only if she confirms.
4. She later marks action items done or reopens them.

### J4: Pipeline review
Maya opens the prospect list grouped by stage (New, Drafted, Contacted, Replied, Meeting, Won, Lost) and sees each prospect's stage, last activity, next open action item and a stalled cue (Should). She changes stage from a menu on the row. (Should: kanban with drag-and-drop.)

### J5: Control and privacy
Maya exports all her data, deletes a prospect, or deletes her account and all data.

### J6: Feedback (new)
From any page Maya opens *Send feedback*, types a message, and submits it with the page reference attached.

---

## 6. Functional Requirements

Priorities: **M** = Must (beta cannot launch without it), **S** = Should (week-11 buffer only), **C** = Could (post-beta unless free), **W** = Won't (see 3.2).

### 6.1 Account, access and data safety
| ID | Requirement | Pri |
|---|---|---|
| FR-A1 | Sign-in with Supabase Auth: email magic link and Google OAuth (scopes `openid email profile` only). No passwords | M |
| FR-A2 | Per-user isolation with Row Level Security on every table, keyed to `auth.uid()`; tested in CI (11.1) | M |
| FR-A3 | Export all user data (profile, tone profile, prospects, artifacts, activities, action items, flags) as one ZIP with JSON and per-entity CSV. Ready within 60 s for a typical beta account | M |
| FR-A4 | Delete a prospect (hard delete with all its artifacts, activities and action items, after a confirmation). Delete account: immediate removal of access and hard delete of all user data within 30 days, including backups per the data RFC (OQ-4) | M |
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
| FR-P5 | Edit prospect fields at any time; editing the paste does not change saved briefs | M |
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
| FR-R6 | Flag any fact or inference as wrong, with an optional reason. Flags are stored and feed metric G4 | M |
| FR-R7 | Hovering or tapping a verified fact highlights its source snippet | S |

### 6.6 Outreach and follow-up drafts
| ID | Requirement | Pri |
|---|---|---|
| FR-D1 | Generate a first-touch draft from the saved brief (if any), prospect fields and tone profile: subject line plus body, target ≤ 100 words, one clear ask | M |
| FR-D2 | Show a one-line "why this angle" tied to a fact in the brief | S |
| FR-D3 | Generate a follow-up draft on demand from stage, saved brief, saved drafts, logged replies and notes (the FR-L5 activity list; not the Should timeline) | M |
| FR-D4 | Edit inline, save, discard, regenerate; copy subject and body to the clipboard | M |
| FR-D5 | **Log as sent** records a "sent" activity with the draft. It then offers a stage change to Contacted (first touch) and leaves the stage unchanged if the user declines | M |
| FR-D6 | Saving the first first-touch draft on a New prospect offers **Save & mark Drafted** (default) and **Save only**. The stage never changes without one of these explicit clicks | M |

### 6.7 Meeting notes
| ID | Requirement | Pri |
|---|---|---|
| FR-M1 | Paste meeting notes (max 30,000 characters) into a prospect record | M |
| FR-M2 | Return a summary (≤ 120 words) | M |
| FR-M3 | Return a follow-up draft | M |
| FR-M4 | Return action items with description, owner (User / Prospect / Unclear) and a due date only when the notes support one | M |
| FR-M5 | Return risks or objections mentioned in the notes | M |
| FR-M6 | Return a stage recommendation with rationale; requires user confirmation | S |
| FR-M7a | Accept, edit or discard each returned item independently; *Save selected* persists the accepted items and the raw notes | M |
| FR-M7b | Show the source snippet for each extracted item | S |
| FR-M8 | Mark action items done or reopen them in the prospect record | M |

### 6.8 Pipeline and activity
| ID | Requirement | Pri |
|---|---|---|
| FR-L1 | Fixed stages: New → Drafted → Contacted → Replied → Meeting → Won / Lost. Won and Lost are terminal but can be reopened manually | M |
| FR-L2 | Manual stage change at any time from the list row and the prospect record; every change is logged as an activity | M |
| FR-L3 | Kanban view with drag-and-drop | S |
| FR-L4 | Unified timeline of all artifacts, activities and stage changes | S |
| FR-L5 | Log replies and notes on the prospect record; show saved artifacts and activities as a reverse-chronological list | M |
| FR-L6 | `last_activity_at` updates on any saved artifact, logged activity or stage change | M |

### 6.9 Review and trust UX (cross-cutting)
| ID | Requirement | Pri |
|---|---|---|
| FR-U1 | AI output appears in a visually distinct "Suggested" state until saved | M |
| FR-U2 | Nothing generated is stored as a record without an explicit Save. Unsaved suggestions live in the browser only | M |
| FR-U3 | Regeneration never overwrites saved content unless the user chooses Replace | M |
| FR-U4 | Mobile-responsive layouts for all Must flows (≥ 360 px wide) | M |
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

**US-5 Meeting notes (FR-M1–M5, M7a, M8).** As Maya, I want my rough call notes turned into tasks, so that I keep my promises.
- Given notes ≤ 30,000 characters, when I process them, then I see a summary, a draft, action items with owners and risks within 30 s (p90).
- When I discard two of five action items and click *Save selected*, then exactly three are stored, linked to the saved raw notes.
- Due dates appear only when the notes mention a date or relative time.

**US-6 Data control (FR-A3, A4).** As Maya, I want to take my data or delete it, so that I trust the product.
- When I request an export, I get a ZIP containing every entity in my account.
- When I delete my account, I'm signed out, can't sign in again with the same data, and all rows with my `user_id` are gone from the primary database within 24 hours; backups age out within the window set in the data RFC.

**US-7 Cap (FR-C4, U7).** As the operator, I want each user limited to a daily number of generations, so that costs stay predictable.
- When a user has used 50 generations today, then generation endpoints return a "cap reached" error before calling the model, and the UI shows the reset time.

---

## 7. Technical Requirements

### 7.1 Architecture
- **Frontend and API:** Next.js App Router on Vercel. Server Actions or Route Handlers for all writes and AI calls; the browser never talks to the model provider.
- **Data:** Supabase Postgres as system of record; Supabase Auth; RLS on every table. The service-role key is used only in server code for account deletion and export jobs.
- **AI:** Vercel AI SDK 7.x with structured output (Zod schemas) for parse, brief and meeting notes, and streamed text for drafts. No tools are given to the model in v1.
- **Long calls:** each generation is one streamed server request with `maxDuration` 300 s (Vercel Fluid compute default). **The 300 s limit depends on the Vercel plan:** research reports 300 s as the Hobby cap and the Pro default (Pro can raise it to 800 s), but the plan's maximum function duration must be verified in the infrastructure RFC (OQ-14) for both the free build-phase plan and the paid plan. The longest target (research brief, 60 s p90) leaves wide headroom either way. Durable workflows (Vercel Workflows, Inngest) are **not needed in v1**, because there are no multi-step or delayed jobs. Revisit when follow-up scheduling or web research arrives.
- **UI kit:** shadcn/ui and Tailwind to avoid custom design-system work.
- **Region:** Supabase project and Vercel functions in the same EU region (for example Frankfurt); the specific region is recorded in the data RFC (OQ-4).

### 7.2 Data model (initial; all tables carry `user_id` with RLS `user_id = auth.uid()`)
| Table | Key fields |
|---|---|
| `profiles` | `user_id` (PK), display name, `baseline_missed_followups`, `terms_version`, `terms_accepted_at`, `created_at` |
| `beta_allowlist` | `email` (PK), `invited_at`, `note` (operator-only; no client access) |
| `tone_profiles` | `user_id` (PK), service focus, target customer, tone guidance, `banned_phrases text[]`, style prefs, `sample_emails text[]` (S) |
| `prospects` | `id`, `user_id`, name, company, role, email, website, linkedin_url, company_details, `profile_paste`, notes, `stage` (enum), `stage_changed_at`, `last_activity_at`, timestamps |
| `artifacts` | `id`, `user_id`, `prospect_id`, `type` (brief, first_touch, follow_up, meeting_summary), `content jsonb`, `source_generation_id`, `was_edited bool`, timestamps |
| `activities` | `id`, `user_id`, `prospect_id`, `type` (reply, note, sent, meeting_notes, stage_change), `body`, `meta jsonb`, `occurred_at` |
| `action_items` | `id`, `user_id`, `prospect_id`, `source_activity_id`, description, `owner` (user, prospect, unclear), `due_date`, `status` (open, done), timestamps |
| `fact_flags` | `id`, `user_id`, `artifact_id`, `fact_text`, `reason`, `created_at` |
| `generations` | `id`, `user_id`, `prospect_id`, `type`, `model`, tokens in/out, `cost_usd`, `latency_ms`, `outcome` (ok, error, timeout, cap_blocked), `error_code`, `created_at`. **No prompt or output text** |
| `events` | `id`, `user_id`, `name`, `props jsonb`, `created_at` |
| `feedback` | `id`, `user_id`, `route`, `body`, `created_at` |

All foreign keys to `prospects` use `ON DELETE CASCADE`; all user tables cascade from `auth.users`.

### 7.3 AI generation specification
| Generation | Model tier | Input sent to the model | Output | Latency target (p90) |
|---|---|---|---|---|
| Parse profile | Small/cheap | Pasted text only | Structured fields | 10 s |
| Research brief | Strong | Prospect fields, `profile_paste`, company details, prospect notes, tone profile service focus and target customer | `{facts[{text, source_quote}], inferences[{text, basis}], fit_rationale, angles[]}` | 60 s, first content ≤ 5 s |
| First-touch draft | Strong | Saved brief, prospect name/company/role, tone profile | Subject + body | 15 s |
| Follow-up draft | Strong | Saved brief, last saved draft, last 10 activities, tone profile | Subject + body | 15 s |
| Meeting notes | Strong | Notes paste, prospect name/company/stage, saved brief summary | `{summary, follow_up, action_items[], risks[]}` | 30 s |

Prospect email addresses are **never** sent to the model. This table is the seed of the data-flow document (NFR "Third-party data").

**Grounding check (FR-R2).** After the brief is generated, the server normalizes whitespace and case and checks that each `source_quote` (≥ 3 words) is a substring of the concatenated input. Facts that fail are moved to "Inferred" with the label "source not found." The pass rate is logged on the generation as a quality signal.

**Prompt-injection handling.** Pasted text and notes may contain instructions. User input is wrapped in clearly delimited data blocks; the system prompt tells the model to treat it as data only; the model has no tools; outputs are schema-validated and rendered as plain text (FR-U6). The impact of an injection is limited to the text of a suggestion the user reviews.

**Input limits.** Paste 20,000, company details 10,000, notes 30,000, reply/note 10,000 characters, enforced on client and server.

### 7.4 Integrations and dependencies
| Dependency | Use | Risk / note |
|---|---|---|
| Supabase | DB, Auth, RLS, daily backups | Free tier in weeks 0–10 (synthetic data only; free projects pause when idle and lack daily backups); Pro from the end of week 10 |
| Vercel | Hosting, functions | Hobby in weeks 0–10 (development only, no real users); Pro from the end of week 10, because Hobby is for non-commercial use. Max function duration per plan verified in the infrastructure RFC |
| LLM provider(s) via AI SDK | Generation | Chosen in OQ-3; terms must exclude training on API data; need a DPA |
| Email provider (Resend or similar, free tier) | Magic-link and feedback email via SMTP | Requires DNS (SPF, DKIM) on a sending domain; confirm in the infrastructure RFC (OQ-14) that the free-tier sending limit covers beta volume |
| Google Cloud OAuth client | Google sign-in | Basic scopes need no security assessment; publish the consent screen (test mode caps users and lists them manually) |
| Error monitoring (for example Sentry) | Exceptions | Must scrub request bodies; listed as a subprocessor |
| Domain | App and email | Buy in week 0; subject to trademark check before paid launch |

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
| **Cost** | Modeled LLM cost ≤ $10 per active user per month; alert the operator if any user exceeds $1/day or total spend exceeds the monthly budget (10.4) |
| **Performance** | LCP ≤ 2.5 s at p75 (Vercel Speed Insights); interaction latency (INP) ≤ 200 ms p75; generation latencies per 7.3 |
| **Reliability** | Generation success ≥ 98% (ok / (ok + error + timeout), excluding cap_blocked); one automatic retry on transient provider errors; target 99.5% monthly app availability (best effort, no SLA in beta) |
| **AI quality (pre-beta gates)** | On the eval set: 0 verified facts without a source quote in the input after the grounding check; ≤ 10% of brief facts judged wrong by human review; drafts ≤ 120 words in ≥ 95% of cases; 0 banned phrases after the post-check; action-item precision ≥ 85% and recall ≥ 70% |
| **Scalability** | Designed for 25 beta users; indexes on `(user_id, last_activity_at)` and `(user_id, stage)`; no redesign needed up to ~1,000 users |
| **Observability** | Every generation logged in `generations`; errors in error monitoring with PII scrubbing; a weekly metrics SQL view (8.2) |
| **Accessibility** | WCAG 2.1 AA target; core flows keyboard-operable; no serious or critical axe violations on Must screens |
| **Compatibility** | Latest two versions of Chrome, Safari, Edge, Firefox; iOS Safari and Android Chrome |
| **Compliance** | No scraping; template Privacy Policy and Terms before beta; users told the product doesn't send email and that they are responsible for CAN-SPAM/GDPR in their own outreach (EU/UK cold outreach usually relies on legitimate interest); legal review before paid launch (OQ-10) |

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
| Notes usefulness | Meeting generations with ≥ 1 saved item | ≥ 60% |
| Follow-up | Non-stalled share of active-stage prospects, versus the onboarding baseline and weeks 1–2 | ≥ 70% |
| Outcome | Prospects moved to Meeting per user per month (user-reported proxy) | Baseline in first 4 weeks |
| Reliability | Generation success rate | ≥ 98% |
| Review integrity | Median dwell time | Investigate if most saves take < 2 s |
| Business | Survey: saves ≥ 2 h/week; would pay | ≥ 60%; ≥ 30% |

### 8.3 Event taxonomy (FR-C3)
`signed_up`, `onboarding_completed{baseline}`, `tone_profile_saved`, `prospect_created{method: manual|paste}`, `generation_started{type}`, `generation_completed{type, outcome, latency_ms}`, `suggestion_discarded{type}`, `artifact_saved{type, was_edited, dwell_ms}`, `artifact_replaced{type}`, `fact_flagged`, `activity_logged{type}`, `stage_changed{from, to, source: manual|prompt}`, `action_item_status_changed{to}`, `export_requested`, `account_deleted`, `cap_reached`, `feedback_sent`. Event properties never contain prospect content.

---

## 9. Business Considerations

### 9.1 Business model
Free beta. After beta, a flat single-user subscription in the $29–49/month range with fair-use AI limits, positioned below HoneyBook Essentials ($59/month) and against seat-plus-credit pricing. Pricing is tested with beta users before any billing is built.

### 9.2 Market factors
- Competitors that could add a "solo mode": Attio, folk, Clarify; HubSpot's cheap Starter promotions; Granola and Fathom moving toward CRM features. The moat is workflow focus and trust, not model access.
- HoneyBook and Dubsado price rises in 2025 created switching intent among freelancers (back-office tools, not prospecting, but the same buyer).

### 9.3 Regulatory
GDPR/UK GDPR and CCPA-style rights for users; processor role for prospect data; CAN-SPAM and GDPR responsibility stays with the user because the product doesn't send. Legal review and trademark check gate paid launch, not beta.

### 9.4 Post-beta go / no-go (6–8 weeks after beta launch)
- **Go to paid v1:** at least 3 of the 4 business objectives (2.2) met and brief flag rate < 10%.
- **Iterate:** 1–2 objectives met; run one more 6-week cycle focused on the weakest metric.
- **Rethink:** weekly use < 30% or would-pay < 15%; revisit the segment or the integration-free approach (the most likely cause is the manual paste workflow, see 12).

---

## 10. Implementation Plan

### 10.1 Team and skills
| Role | Who | Notes |
|---|---|---|
| Product, engineering, ops | Solo developer (A1) | Needs Next.js, Postgres/RLS, AI SDK structured output, prompt evals |
| UX | Solo developer using shadcn/ui | Wireframes are reviewed with the 5+ freelance marketers interviewed in weeks 0–1. Paid UX review is Could, post-beta (3.3) |
| Legal | Templates for beta; paid counsel before paid launch | OQ-10 |
| Beta testers | 3–5 alpha, 10–25 beta | Recruitment starts in week 0 (long lead time) |

### 10.2 Critical path
Provider and data RFC (OQ-3) → schema + RLS → generation service (cap, logging, errors) → **eval harness** → research brief with grounding check → drafts → meeting notes → beta gates.
Parallel tracks: beta recruitment and interviews, email provider and domain setup, legal templates.

### 10.3 Timeline (12 weeks)
| Week | Milestone | Deliverables |
|---|---|---|
| 0–1 | Discovery and setup | 5+ interviews with freelance marketers, including wireframe feedback; recruitment started; provider, data and infrastructure RFCs (OQ-3, OQ-4, OQ-14) decided by end of week 1; wireframes; repo, CI, Supabase, Vercel, domain, SMTP, Google OAuth |
| 2–3 | Foundation | Auth + allowlist + Terms acceptance; full schema with RLS and RLS tests; prospect CRUD, list, search; tone profile; onboarding; events table; generation service skeleton with cap, logging and error handling; export/delete framework |
| 4–5 | Import and research | **Eval harness and labeled set first (week 4)**; paste-to-parse with review form; research brief with grounding check and flagging; suggested-state UX pattern |
| 6–7 | Outreach and follow-up | First-touch and follow-up drafts; sent/reply/note logging; stage changes; stage-grouped list |
| 8–9 | Meeting notes | Summary, draft, action items, risks; per-item review; action item status |
| 10 | Hardening | Upgrade to Vercel Pro and Supabase Pro and confirm backups (end of week); eval gates; security checklist; accessibility and performance pass; export/delete completed for all entities; Privacy Policy and Terms published; feedback form |
| 11 | Closed alpha | 3–5 users; fix bugs; **Should buffer** (stage recommendation, kanban, timeline, stalled cue) only if all gates are green |
| 12 | Beta launch | 10–25 users; weekly metrics review |
| 12+ | Beta evaluation | Go / no-go at 6–8 weeks (9.4) |

### 10.4 Budget (estimates; re-verify prices in the infrastructure RFC)
**Rule:** weeks 0–10 use free tiers wherever possible. Paid plans start at the end of week 10, just before closed alpha, when real user data first enters the system. No real user data is stored on free tiers.

| Item | Weeks 0–10 (build, ~2.5 months) | From week 11 (alpha + 8-week beta, ~2.5 months) |
|---|---|---|
| Vercel | Hobby, $0 | Pro, ~$20/month |
| Supabase (production + staging) | Free tier (2 projects), $0 | Pro for production, ~$25/month; staging stays free |
| LLM usage | Development and eval runs, ≤ $50/month | Alpha ≤ $50; beta ≤ $250/month (25 users × ≤ $10) |
| Email provider (Resend free tier), error monitoring | Free tiers, $0 | Free tiers, $0–20/month |
| Domain | ~$15/year | Included |
| **Subtotal** | **≤ ~$140** | **≤ ~$720** |

**Total cap: ≤ $1,000 for build, alpha and an 8-week beta** (about $860 estimated plus contingency), excluding developer time. No paid UX review is budgeted. Monthly run rate at full beta: ≤ ~$315.

---

## 11. Quality, Testing and Release

### 11.1 Testing strategy
| Layer | What | Tooling (proposed) |
|---|---|---|
| Unit | Zod schemas, grounding check, cap logic, stage rules | Vitest |
| Database | RLS: a second user cannot read or write the first user's rows on every table; cascade deletes | SQL tests (pgTAP or Supabase test helpers) in CI |
| Integration | Server actions with a mocked model provider | Vitest + AI SDK mock provider |
| End-to-end | J0–J5 happy paths and the main error paths on desktop and a mobile viewport | Playwright |
| AI evals | ≥ 30 synthetic or consented prospect profiles and ≥ 20 meeting-note samples, labeled; run on every prompt or model change; results stored per run | Script in repo |
| Accessibility | axe checks on Must screens | Playwright + axe |
| Manual | Alpha feedback; weekly review of flagged facts and feedback | — |

**Eval data rule:** no scraped profiles of real people; use synthetic profiles or profiles from people who consented.

### 11.2 Environments and deployment
- **Local** (Supabase CLI), **Preview** (Vercel preview per PR, against a staging Supabase project), **Production**.
- Schema changes only through versioned migrations; CI applies them to staging before merge; production migrations run before the deploy that needs them; no destructive migration without a backup check.
- Rollback: Vercel instant rollback for app code; forward-fix migrations for schema.
- Feature flags (env variables) for Should features so they can ship dark.

### 11.3 Operations
- Weekly: metrics view, cost per user, flagged facts, feedback.
- Incident: if RLS or data exposure is suspected, disable sign-in, investigate, notify affected users within 72 hours where required.
- Support: feedback form plus a reply-to email address.

### 11.4 Beta-readiness gates (all required)
1. All Must requirements meet their acceptance criteria (6.11).
2. RLS CI tests pass for every table; security checklist signed off.
3. AI quality gates in 8.1 met on the eval set.
4. Export and account deletion verified end to end.
5. Privacy Policy, Terms and data-flow document published and consistent.
6. Generation success ≥ 98% during alpha; cost per alpha user within model.
7. No open critical or high-severity bugs.

---

## 12. Assumptions, Decisions, Open Questions and Risks

### 12.1 Assumptions
| ID | Assumption |
|---|---|
| A1 | One solo developer builds v1; the product is an early venture to validate demand |
| A2 | Beta is free; no payment system in v1 |
| A3 | Beta recruitment through personal network and freelancer communities (LinkedIn, Reddit, local groups); target 10–25 users |
| A4 | Users are English-speaking, mainly US/UK/EU |
| A5 | Pasted LinkedIn text is user-provided data; the user is responsible for the right to use it |
| A6 | Sends and replies are logged manually; there is no automatic reply detection |
| A7 | Stage list is fixed in v1 |
| A8 | Follow-up baseline = onboarding answer (FR-O1) plus behavior in weeks 1–2 |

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
| Meeting-output per-item review | Must (FR-M7a); source snippets Should (FR-M7b) | **Decided v1.5** |
| Fact flagging | Must (FR-R6), required for G4 | **Decided v1.5** |
| Beta access | Invite-only allowlist (FR-A5) | **Decided v1.5** |
| Long-running jobs | Single streamed request, `maxDuration` 300 s; no durable workflow in v1. **Note:** the 300 s duration depends on the Vercel plan; verify the plan's max function duration in the infrastructure RFC (OQ-14) | **Decided v1.5** |
| Analytics | First-party `events` table; no third-party analytics SDK | **Decided v1.5** |
| Grounding | Server-side source-quote substring check (7.3) | **Decided v1.5** |
| Hosting region | EU region for DB and functions; specific region recorded in data RFC | **Decided v1.5** |
| Budget phasing | Free tiers in weeks 0–10; paid plans from the end of week 10, before closed alpha (10.4) | **Decided v1.5** |
| Magic-link email | Custom email provider via SMTP, Must (FR-A6); free tier sufficient for beta, for example Resend | **Decided v1.6** |
| Duplicate prospect warning | Should (FR-P6) | **Decided v1.6** |
| UI kit | shadcn/ui with Tailwind | **Decided v1.6** |
| UX review | No paid review before beta; wireframe feedback from the 5+ marketer interviews in weeks 0–1. Paid UX review is Could, post-beta; not in the budget | **Decided v1.6** |

### 12.3 Open questions
| ID | Question | Owner / due | Why it matters |
|---|---|---|---|
| OQ-3 | Which provider(s) and model routing meet no-training terms, cost and latency targets? Confirm the per-generation data flow (7.3) | Developer, end of week 1 | Privacy promise, cost model, blocks the generation service |
| OQ-4 | Exact deletion and backup purge timings; hosting region | Developer, end of week 1 | GDPR commitments; Privacy Policy text |
| OQ-10 | Legal review of Terms, Privacy Policy and outreach disclaimers | Before paid launch | Compliance risk before charging |
| OQ-11 | Trademark check and domain for "Nexus CRM" | Before paid launch (domain in week 0) | Branding and legal risk |
| OQ-12 | **New:** Is Maya's main device a laptop? If many beta users work on phones, mobile paste flows need more design time | Interviews, week 1 | Scope of FR-U4 |
| OQ-13 | **New:** What is the reset time zone for the cap (UTC vs user local)? Default UTC | Developer, week 2 | UX clarity |
| OQ-14 | **New (v1.5):** Infrastructure RFC: confirm the maximum function duration on Vercel Hobby (build phase) and Pro (from week 10), current Vercel and Supabase plan limits and prices, and Supabase free-tier limits (project pausing, backups) | Developer, end of week 1 | Validates the 300 s long-running-jobs decision and the budget |

### 12.4 Key risks
| Risk | Likelihood / impact | Mitigation |
|---|---|---|
| AI invents facts about prospects | Medium / High | Grounding check, verified/inferred split, flagging, evals from week 4 |
| Manual paste workflow feels like work, weak retention | High / High | Measure time to value; fast review form; interviews; extension or inbox integration as first post-beta bet |
| Users rubber-stamp drafts | Medium / Medium | Dwell time and edit-rate monitoring; "why this angle" (S) |
| Solo-developer capacity | High / High | Should items deferred to buffer; shadcn/ui; no durable workflows; evals early |
| Beta recruitment shortfall | Medium / High | Start in week 0; waitlist; target 30 invites for 15 active |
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
