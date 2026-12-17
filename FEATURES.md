# Nexus CRM: Feature List (v1 Beta)

| | |
|---|---|
| **Source** | `PRD.md` v1.7 (2026-12-16) |
| **Purpose** | Implementation planning across three releases: v0.1 public demo, v1.0 invite-only beta, v1.1 meeting-notes update |
| **Prioritization** | MoSCoW. Must = required for the release it is assigned to (v0.1, v1.0 or v1.1). Should = built only if a velocity checkpoint shows spare capacity, behind feature flags. Could = post-beta unless free. Won't = out of scope for v1 |
| **Releases** | **v0.1** = "core loop" public demo on free tiers, synthetic data only (portfolio milestone). **v1.0** = invite-only beta. **v1.1** = post-launch beta update with meeting notes (F40–F44). Details in section 7 |
| **Status** | Updated 2026-12-16 with product-owner decisions on assumptions, capacity and the release plan (sections 6 and 7). Matches `PRD.md` v1.7 |
| **Traceability** | Each feature cites its PRD requirement IDs (FR-*, US-*, J*, NFR) |

---

## 1. Product Overview

**Nexus CRM** is a web-first sales copilot for one-person businesses: freelance consultants, creatives and technical experts who look after 5–10 clients and find new ones without sales help. The user adds a prospect, by hand or by pasting profile text. Nexus CRM then produces:

1. A **research brief** grounded only in what the user provided. Verified facts are kept separate from inferences, and every verified fact is checked on the server against the user's input.
2. A **personalized first-touch email draft** in the user's tone.
3. **Follow-up drafts** built from logged replies, notes and earlier outreach.
4. **Meeting-note processing**: a summary, a follow-up draft, owned action items and risks, each of which the user reviews separately.

Prospects move through a fixed pipeline (New → Drafted → Contacted → Replied → Meeting → Won / Lost).

**Core principle: suggest, never act.** Nexus CRM never sends email, never fetches outside data about prospects, and never changes a record without an explicit user click. Every AI output stays in a "Suggested" state until the user saves it.

**Primary launch segment:** freelance marketers (persona *Maya*). **Secondary segments:** technical consultants (*Dev*) and brand designers (*Priya*).
**Stack:** Next.js App Router on Vercel, Supabase (Postgres, Auth, RLS), Vercel AI SDK 7.x, shadcn/ui + Tailwind, Resend (or similar) over SMTP. EU region.
**Releases:** one solo developer working about 10 hours a week. **v0.1 public demo at the end of week 48**, **v1.0 invite-only beta (free, 10–25 users) launching in week 87**, and **v1.1 meeting notes around beta week 13**. See section 7.

### Persona tags used in this document
| Tag | Who |
|---|---|
| `ALL` | Every solo-specialist end user (Maya, Dev, Priya) |
| `MAYA` | Primary persona, freelance marketer: high outreach volume, needs voice-matched drafts and cited facts |
| `DEV` | Technical consultant: short, plain outreach and structured next steps after calls |
| `PRIYA` | Brand designer: outreach that references the prospect's brand, light conversation tracking |
| `OPERATOR` | The product owner running the beta (allowlist, cost, feedback, metrics) |
| `ENG` | Internal engineering and quality capability (not visible to users) |
| `DEMO` | Anonymous visitor to the v0.1 public demo (portfolio audience); synthetic data only |

### Feature type
- **Core**: required for the core value loop or for trust and safety.
- **Enhancement**: improves a core feature but is not needed for it to work.

---

## 2. Summary

### 2.1 Feature counts by priority
| Priority | Count | Notes |
|---|---|---|
| **Must** | 50 | By release: v0.1 = 27, v1.0 = 21, v1.1 = 3. F1 is split across v0.1 and v1.0, so it is counted in both (see 2.4) |
| **Should** | 12 | Only if capacity appears; 2 of them (F43, F44) belong to v1.1 |
| **Could** | 2 | Post-beta |
| **Won't (v1)** | 18 | Listed in section 5 (W1–W18) |
| **Total in-scope features (F1–F64)** | 64 | |

> **Release plan (section 7), at 10 h/week with 15% contingency:**
> - **v0.1 demo:** ≈ 475 h, ≈ 48 weeks; public at the end of **week 48**.
> - **v1.0 beta:** ≈ 382 h, ≈ 38 weeks; launch in **week 87**.
> - **v1.1 meeting notes:** ≈ 87 h; around **beta week 13**.
> - **Go/no-go review:** after v1.1 has been live for 4 weeks (≈ beta week 17).
>
> Section 8 maps every Must FR in the PRD to features.

### 2.2 Feature counts by category and priority
| # | Category | IDs | Must | Should | Could | Total |
|---|---|---|---|---|---|---|
| 1 | Authentication & Access | F1–F4 | 4 | 0 | 0 | 4 |
| 2 | Data Security, Privacy & Compliance | F5–F9 | 5 | 0 | 0 | 5 |
| 3 | Onboarding & Feedback | F10–F14 | 3 | 1 | 1 | 5 |
| 4 | Prospect Management | F15–F20 | 5 | 1 | 0 | 6 |
| 5 | Tone Profile | F21–F24 | 2 | 2 | 0 | 4 |
| 6 | AI Generation Platform | F25–F28 | 4 | 0 | 0 | 4 |
| 7 | Research Brief | F29–F33 | 4 | 1 | 0 | 5 |
| 8 | Outreach & Follow-up Drafts | F34–F39 | 5 | 1 | 0 | 6 |
| 9 | Meeting Notes & Action Items **(v1.1)** | F40–F44 | 3 | 2 | 0 | 5 |
| 10 | Pipeline & Activity | F45–F52 | 4 | 3 | 1 | 8 |
| 11 | Review & Trust UX (cross-cutting) | F53–F57 | 5 | 0 | 0 | 5 |
| 12 | Analytics, Cost & Operations | F58–F61 | 4 | 0 | 0 | 4 |
| 13 | Platform, Delivery & Demo | F62–F64 | 2 | 1 | 0 | 3 |
| | **Total** | | **50** | **12** | **2** | **64** |

### 2.3 Feature counts by complexity
| Complexity | Count | Features |
|---|---|---|
| **High** | 7 | F8, F25, F27, F29, F30, F40, F53 |
| **Medium** | 30 | F1, F2, F5, F6, F7, F10, F15, F17, F18, F26, F28, F31, F34, F35, F36, F41, F42, F43, F44, F45, F46, F49, F50, F51, F55, F56, F57, F59, F62, F64 |
| **Low** | 27 | F3, F4, F9, F11, F12, F13, F14, F16, F19, F20, F21, F22, F23, F24, F32, F33, F37, F38, F39, F47, F48, F52, F54, F58, F60, F61, F63 |

### 2.4 Must features by release
| Release | Count | Features | Effort (d, before contingency) |
|---|---|---|---|
| **v0.1** demo | 27 | F1 (magic link), F5, F15, F16, F17, F18, F19, F21, F22, F25, F26, F28, F29, F30, F31, F34, F35, F36, F45, F46, F47, F48, F53, F54, F55, F62, F64 | 49 |
| **v1.0** beta | 21 | F1 (Google OAuth), F2, F3, F4, F6, F7, F8, F9, F10, F11, F12, F27, F32, F37, F38, F56, F57, F58, F59, F60, F61; also the F23 and F51 logic, shared work and v0.1 rework | 31.5 |
| **v1.1** update | 3 | F40, F41, F42 (plus Should F43 and F44) | 9.5 (including the meeting-notes eval set) |

### 2.5 Quick index
| ID | Feature | Pri | Cx | Type | Effort (d) | Release |
|---|---|---|---|---|---|---|
| F1 | Passwordless sign-in (magic link + Google) | M | Med | Core | 2 | v0.1 + v1.0 |
| F2 | Invite-only beta allowlist and waitlist | M | Med | Core | 1.5 | v1.0 |
| F3 | Custom SMTP sender for auth and operator email | M | Low | Core | 1 | v1.0 |
| F4 | Terms and Privacy acceptance | M | Low | Core | 0.5 | v1.0 |
| F5 | Per-user data isolation (RLS) with CI tests | M | Med | Core | 3 | v0.1 |
| F6 | Full data export (ZIP) | M | Med | Core | 2 | v1.0 |
| F7 | Delete prospect (cascade) | M | Med | Core | 1 | v1.0 |
| F8 | Delete account and all data | M | High | Core | 1 | v1.0 |
| F9 | Legal pages, data notice and data-flow document | M | Low | Core | 2 | v1.0 |
| F10 | Onboarding flow with baseline question | M | Med | Core | 1 | v1.0 |
| F11 | Empty states | M | Low | Core | 0.5 | v1.0 |
| F12 | In-app feedback form | M | Low | Core | 1 | v1.0 |
| F13 | In-app survey prompt (weeks 4 and 8) | S | Low | Enhancement | – | Unscheduled |
| F14 | Paid UX review of core flows | C | Low | Enhancement | – | Post-beta |
| F15 | Manual prospect creation | M | Med | Core | 1.5 | v0.1 |
| F16 | Company website and details | M | Low | Core | 0.5 | v0.1 |
| F17 | Paste import with AI parse and review form | M | Med | Core | 3 | v0.1 |
| F18 | Prospect list with search, filter and sort | M | Med | Core | 1.5 | v0.1 |
| F19 | Prospect record view and edit | M | Low | Core | 2 | v0.1 |
| F20 | Duplicate prospect warning | S | Low | Enhancement | – | Unscheduled |
| F21 | Tone profile | M | Low | Core | 1 | v0.1 |
| F22 | Default tone and non-blocking reminder | M | Low | Core | 0.5 | v0.1 |
| F23 | Banned-phrase post-check and highlighting | S | Low | Enhancement | 0.5 (logic) | v1.0 (logic) · UI unscheduled |
| F24 | Sample emails as style reference | S | Low | Enhancement | – | Unscheduled |
| F25 | Generation service (server-side AI pipeline) | M | High | Core | 5 | v0.1 |
| F26 | Daily generation cap and remaining counter | M | Med | Core | 1.5 | v0.1 |
| F27 | AI eval harness and quality gates | M | High | Core | 2.5 | v1.0 |
| F28 | Input limits and prompt-injection defenses | M | Med | Core | 1 | v0.1 |
| F29 | Research brief generation | M | High | Core | 4 | v0.1 |
| F30 | Grounding check (verified vs inferred) | M | High | Core | 2 | v0.1 |
| F31 | Brief review: edit, save, regenerate, replace | M | Med | Core | 2 | v0.1 |
| F32 | Flag a wrong fact | M | Low | Core | 1 | v1.0 |
| F33 | Source-snippet highlight for verified facts | S | Low | Enhancement | – | Unscheduled |
| F34 | First-touch draft generation | M | Med | Core | 2.5 | v0.1 |
| F35 | Follow-up draft generation | M | Med | Core | 1 | v0.1 |
| F36 | Draft editing, copy, save, regenerate, replace | M | Med | Core | 2 | v0.1 |
| F37 | Save & mark Drafted | M | Low | Core | 0.5 | v1.0 |
| F38 | Log as sent | M | Low | Core | 1 | v1.0 |
| F39 | "Why this angle" explanation | S | Low | Enhancement | – | Unscheduled |
| F40 | Meeting-notes processing | M | High | Core | 4 | v1.1 |
| F41 | Per-item review and *Save selected* | M | Med | Core | 3 | v1.1 |
| F42 | Action item status (done / reopen) | M | Med | Core | 1 | v1.1 |
| F43 | Stage recommendation from meeting notes | S | Med | Enhancement | – | v1.1 |
| F44 | Source snippets for extracted meeting items | S | Med | Enhancement | – | v1.1 |
| F45 | Fixed stage model and manual stage change | M | Med | Core | 1.5 | v0.1 |
| F46 | Pipeline view (stage-grouped list) | M | Med | Core | 1 | v0.1 |
| F47 | Log replies and notes, activity list | M | Low | Core | 2 | v0.1 |
| F48 | Last-activity tracking | M | Low | Core | 0.5 | v0.1 |
| F49 | Kanban view with drag-and-drop | S | Med | Enhancement | – | Unscheduled |
| F50 | Unified timeline | S | Med | Enhancement | – | Unscheduled |
| F51 | Stalled-prospect cue | S | Med | Enhancement | 0.5 (logic) | v1.0 (logic) · UI unscheduled |
| F52 | Artifact version history | C | Low | Enhancement | – | Post-beta |
| F53 | Suggested state and unsaved-suggestion handling | M | High | Core | 2 | v0.1 |
| F54 | Plain-text rendering of AI output | M | Low | Core | 0.5 | v0.1 |
| F55 | Error and retry states | M | Med | Core | 1.5 | v0.1 |
| F56 | Mobile-responsive layouts | M | Med | Core | 1.5 | v1.0 |
| F57 | Accessibility (WCAG 2.1 AA) | M | Med | Core | 1.5 | v1.0 |
| F58 | First-party event tracking | M | Low | Core | 1.5 | v1.0 |
| F59 | Generation logging and weekly metrics view | M | Med | Core | 1 | v1.0 |
| F60 | Cost and spend alerts | M | Low | Core | 0.5 | v1.0 |
| F61 | Error monitoring with PII scrubbing | M | Low | Core | 0.5 | v1.0 |
| F62 | Environments, migrations and CI pipeline | M | Med | Core | 3 | v0.1 |
| F63 | Feature flags for Should features | S | Low | Enhancement | – | Unscheduled |
| F64 | Public demo access (anonymous, seeded, synthetic) | M | Med | Core | 2 | v0.1 |

---

## 3. Feature Details

Field legend: **Pri** = MoSCoW priority · **Cx** = complexity · **Personas** = persona tags · **Source** = PRD references · **Depends on** = features that must exist first.

---

### Category 1: Authentication & Access

#### F1 · Passwordless sign-in (magic link + Google OAuth)
**Pri:** Must · **Release:** v0.1 (magic link, owner only) + v1.0 (Google OAuth) · **Type:** Core · **Cx:** Medium · **Effort:** 2 d · **Personas:** ALL · **Source:** FR-A1, J0.1 · **Depends on:** F3, F62

Users sign in with an email magic link or with Google OAuth through Supabase Auth. There are no passwords.

**Release split (decided 2026-12-16):** in **v0.1**, magic link works for the **owner only** (demo visitors use anonymous sign-in, F64), so the 1 d magic-link part is in v0.1. **Google OAuth and beta-user sign-in** (1 d) come in **v1.0**.

**Acceptance criteria**
- A user can request a magic link, receive it, and land signed in.
- A user can sign in with Google. The only requested scopes are `openid email profile`.
- No password field or password-reset flow exists anywhere.
- Sign-out ends the session on that device.
- Auth endpoints are rate-limited (Supabase defaults plus custom SMTP limits).

**Technical considerations**
- Google Cloud OAuth client with a **published** consent screen. Test mode caps users and needs each one listed manually.
- Basic scopes need no Google security assessment.
- Session handling via `@supabase/ssr` in App Router middleware.

**Edge cases**
- The same email used through both a magic link and Google must resolve to one account (Supabase identity linking).
- An expired or reused magic link shows a clear "link expired, request a new one" state.
- A magic link opened in a different browser or device from the one that requested it.
- Email-client link scanners that "click" the link first and use up the token.

---

#### F2 · Invite-only beta allowlist and waitlist
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Medium · **Effort:** 1.5 d · **Personas:** OPERATOR, ALL · **Source:** FR-A5, J0.1, 7.2 `beta_allowlist` · **Depends on:** F1

Only emails on an operator-managed allowlist can sign in. Anyone else sees a "join the waitlist" message, and **no account is created**.

**Acceptance criteria**
- An allowlisted email can complete sign-in by magic link or Google.
- A non-allowlisted email sees the waitlist message, and no row is created in `auth.users` or `profiles`.
- The operator manages the allowlist with SQL only. There is no admin UI.
- `beta_allowlist` is not readable or writable from any client role.

**Technical considerations**
- Enforce in a Supabase **"before user created" Auth hook** (or equivalent) so that no account is created. Checking after sign-in is not enough.
- Store emails normalized (lowercase, trimmed).

**Edge cases**
- Google sign-in where the Google account email differs in case or format from the allowlisted email.
- Plus-addressing (`maya+crm@…`): treat as a distinct email unless the operator adds it.
- A user removed from the allowlist after creating an account. Decide whether existing sessions keep working (assumption: removal blocks new sign-ins only).
- Waitlist capture: the PRD says only "waitlist message". Assume it links to an external form or email rather than storing waitlist emails in-app.

---

#### F3 · Custom SMTP sender for auth and operator email
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 1 d · **Personas:** OPERATOR, ALL · **Source:** FR-A6, 7.4, Risk "Magic-link deliverability" · **Depends on:** domain purchase (phase 1)

Magic-link emails and operator feedback emails (F12) go through a custom email provider (for example Resend, free tier), configured as Supabase Auth's SMTP sender from a verified sending domain.

**Acceptance criteria**
- Magic-link emails come from the product domain with SPF and DKIM passing.
- Supabase's built-in email sender is not used in any environment that real users touch.
- Feedback notification emails reach the operator inbox.
- The infrastructure RFC (OQ-14) confirms that the provider's free-tier sending limit covers beta volume.

**Technical considerations**
- **Third-party integration:** email provider plus DNS (SPF, DKIM, ideally DMARC).
- Customize the Supabase Auth email templates (branding, plain explanation).

**Edge cases**
- Provider outage or free-tier quota exhausted. Google OAuth is the fallback sign-in path.
- Corporate spam filters. Test with Gmail, Outlook and a custom-domain mailbox.

---

#### F4 · Terms and Privacy acceptance
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** ALL · **Source:** FR-A7, J0.2 · **Depends on:** F1, F9

At first sign-in the user must accept the Terms and Privacy Policy before using the app. The accepted version and timestamp are recorded.

**Acceptance criteria**
- A user who has not accepted cannot reach any app route other than the acceptance screen and the legal pages.
- `profiles.terms_version` and `terms_accepted_at` are stored on acceptance.
- When the Terms version changes, users are asked to accept again (assumption: same gate, compared by version).

**Edge cases**
- The user closes the tab mid-acceptance and is gated again on the next visit.

---

### Category 2: Data Security, Privacy & Compliance

#### F5 · Per-user data isolation (RLS) with CI tests
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 3 d · **Personas:** ENG, ALL · **Source:** FR-A2, NFR Security, 7.2, 11.1, Gate 2 · **Depends on:** F62

Every user table carries `user_id`, with Row Level Security restricting reads and writes to `user_id = auth.uid()`. A CI test suite proves isolation.

**Acceptance criteria**
- RLS is enabled on every table in the `public` schema.
- A CI test **fails** if any public table lacks RLS.
- For every table, a CI test shows that user B cannot read, insert, update or delete user A's rows.
- Cascade deletes are tested: deleting a prospect removes its artifacts, activities and action items, and deleting a user removes all of their rows.
- The service-role key appears only in server code paths for export and account deletion.

**Technical considerations**
- pgTAP or the Supabase test helpers, run in CI against a local Supabase instance.
- Indexes on `(user_id, last_activity_at)` and `(user_id, stage)`.
- `beta_allowlist` has no client policies at all (deny by default).

**Edge cases**
- An insert that sets `user_id` to another user's ID must be rejected (`WITH CHECK`).
- Foreign keys across users, for example inserting an artifact that points at another user's `prospect_id`. Policies or triggers must also check ownership of the parent row.

---

#### F6 · Full data export (ZIP)
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Medium · **Effort:** 2 d · **Personas:** ALL · **Source:** FR-A3, US-6, J5 · **Depends on:** F5, all data features

The user exports everything they own as a single ZIP containing JSON plus a CSV per entity.

**Acceptance criteria**
- The ZIP contains: profile, tone profile, prospects, artifacts, activities, action items and fact flags. Every entity in the account is included.
- The export is ready within 60 s for a typical beta account.
- An `export_requested` event is recorded.
- It contains no other user's data.

**Technical considerations**
- Generate in a server route, streaming the ZIP. No durable job is needed at beta scale.
- CSV escaping of multi-line text (pastes and notes). `jsonb` content is flattened or serialized for CSV.
- Decide whether `generations`, `events` and `feedback` rows are included (assumption: `feedback` yes; `generations` and `events` hold metadata only and are optional, but include them to satisfy "every entity").

**Edge cases**
- A large account near the input limits (20k-character pastes × many prospects).
- An export requested twice concurrently.
- Non-ASCII content (UTF-8 BOM for Excel compatibility).

---

#### F7 · Delete prospect (cascade)
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Medium · **Effort:** 1 d · **Personas:** ALL · **Source:** FR-A4, J5 · **Depends on:** F5, F15

Hard delete of a prospect and all of its artifacts, activities, action items and fact flags, after a confirmation.

**Acceptance criteria**
- A confirmation dialog names the prospect and what will be deleted.
- After confirmation, no rows referencing the prospect remain (`ON DELETE CASCADE`).
- The user returns to the prospect list.

**Edge cases**
- Deleting while a generation for that prospect is streaming. The later save must fail gracefully rather than create orphan rows.
- Deleting from a second tab while the record is open in the first.
- `generations` rows keep `prospect_id`. Decide between cascade and set-null (assumption: set-null, so cost history survives).

---

#### F8 · Delete account and all data
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** High · **Effort:** 1 d · **Personas:** ALL · **Source:** FR-A4, US-6, J5, OQ-4 · **Depends on:** F5, F7

The user deletes their account. Access is removed immediately and all of their data is hard-deleted.

**Simplified scope (decided 2026-12-16, option A2):** self-serve *Delete account* immediately signs the user out and disables the account. The hard delete runs from an **operator script with a written runbook** within 24 hours.

**Acceptance criteria**
- The user is signed out right away, the account is disabled (no sign-in by magic link or Google), and they cannot sign back in to the same data.
- The deletion request is recorded and the operator is notified (email via F3).
- The operator script deletes all rows with their `user_id` from the primary database within 24 hours (US-6), and within 30 days at most (FR-A4). The runbook covers running and verifying it.
- Backups age out within the window set in the data RFC (OQ-4).
- An `account_deleted` event is recorded with no personal content.
- The flow is verified end to end before beta (Gate 4).

**Technical considerations**
- The operator script (service role, run outside the app) deletes `auth.users`, which cascades to every user table. The script is idempotent and prints a verification count of remaining rows (should be 0).
- Risk: depends on the operator acting within 24 hours. At ≤ 25 users this is acceptable; automate it before paid launch.
- All sessions must be revoked, not only the current one.
- The privacy policy must match the actual backup-retention window.
- An anonymized `account_deleted` event must survive the cascade, or be logged before it without a `user_id` foreign key.

**Edge cases**
- A user who is deleted and later allowlisted again signs up as a fresh, empty account.
- A partial failure during deletion must be retried until complete and never leave half-deleted data unnoticed.
- In-flight generations at the moment of deletion.

---

#### F9 · Legal pages, data notice and data-flow document
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 2 d · **Personas:** ALL, OPERATOR · **Source:** J0.2, NFR Compliance / Third-party data, 7.3, Gate 5 · **Depends on:** OQ-3, OQ-4

Publish the Privacy Policy, the Terms and an onboarding data notice explaining what goes to the AI provider, that nothing is used for training, and that Nexus CRM never sends email. Keep an internal data-flow document consistent with the policy.

**Acceptance criteria**
- Public `/privacy` and `/terms` pages, reachable without signing in.
- The data notice appears in onboarding (F10).
- The subprocessor list is complete: Supabase, Vercel, the LLM provider, the SMTP provider and error monitoring.
- Users are told they are responsible for CAN-SPAM and GDPR compliance in their own outreach.
- The data-flow document matches the generation inputs table (PRD 7.3). Prospect emails are never sent to the model.

**Technical considerations:** templates for beta. Legal review is needed before paid launch (OQ-10).

---

### Category 3: Onboarding & Feedback

#### F10 · Onboarding flow with baseline question
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Medium · **Effort:** 1 d · **Personas:** ALL, OPERATOR · **Source:** J0, FR-O1, A8, 8.3 · **Depends on:** F1, F4, F9, F21

A first-run flow: accept the Terms (F4), read the data notice, answer one baseline question, then set a tone profile or skip it. The user lands on an empty prospect list.

**Simplified scope (decided 2026-12-16, option A10):** after Terms acceptance, onboarding is **one page**: the data notice, the baseline question, and an optional link to the tone profile (no separate tone step).

**Acceptance criteria**
- Baseline question: "How many follow-ups did you miss last month?" with options 0, 1–2, 3–5, 6+ and "not sure". It is skippable and stored in `profiles.baseline_missed_followups`.
- The tone-profile link is optional. Not setting a tone profile uses the default (F22).
- The flow ends on the empty prospect list with a single call to action, *Add your first prospect*.
- Events: `signed_up` on account creation, `onboarding_completed{baseline}` at the end.
- Completed onboarding is not shown again.

**Edge cases**
- The user abandons the onboarding page and sees it again on the next visit until it is submitted.
- A skipped baseline is stored as null, distinct from "not sure".

---

#### F11 · Empty states
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** ALL · **Source:** FR-O2 · **Depends on:** F18, F19

Empty states on the prospect list and the prospect record point to the next action.

**Acceptance criteria**
- Empty list: *Add your first prospect* (manual or paste).
- Empty record: suggests *Generate research brief* or *Generate first-touch draft*. From v1.1, it also suggests pasting meeting notes once a draft exists.
- A filter or search with no matches shows "no results" with a way to clear it, not the first-run state.

---

#### F12 · In-app feedback form
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 1 d · **Personas:** ALL, OPERATOR · **Source:** FR-O3, J6, 11.3 · **Depends on:** F3, F5

A *Send feedback* entry point on every page. The user's free text is stored together with the current route and emailed to the operator.

**Acceptance criteria**
- Reachable from every authenticated page, including on mobile.
- A row is stored in `feedback` (`user_id`, `route`, `body`).
- The operator receives an email. A failed email must not lose the stored row.
- A `feedback_sent` event is recorded with no body content.
- A length limit is enforced (assumption: 10,000 characters, as for notes).

---

#### F13 · In-app survey prompt (beta weeks 4 and 8)
**Pri:** Should · **Type:** Enhancement · **Cx:** Low · **Personas:** ALL, OPERATOR · **Source:** FR-O4, 2.2, 8.2 Business · **Depends on:** F63

A prompt at beta weeks 4 and 8 asks about time saved and willingness to pay. It may simply link to an external form.

**Acceptance criteria**
- Shown once per window per user, and dismissible.
- Week 4 and week 8 are counted from beta launch (or the user's activation date; decide when building).

**Note:** the business objectives (2.2) depend on this survey. With no Should buffer in the extended plan (section 7.5), plan to run the survey by email outside the product unless capacity appears.

---

#### F14 · Paid UX review of core flows
**Pri:** Could (post-beta) · **Type:** Enhancement (non-engineering) · **Cx:** Low · **Personas:** OPERATOR · **Source:** 3.3, 10.1, Decision v1.6

An external UX review of the core flows, informed by beta usage and feedback. It is not budgeted for v1. Before beta, wireframe feedback from 5+ freelance-marketer interviews (weeks 0–1) takes its place.

---

### Category 4: Prospect Management

#### F15 · Manual prospect creation
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1.5 d · **Personas:** ALL · **Source:** FR-P1, J1.1, 8.3 · **Depends on:** F5

Create a prospect by hand. Name is required. Optional fields: company, role, email, website, LinkedIn URL, company details (F16) and notes.

**Acceptance criteria**
- The form cannot be submitted without a name.
- A new prospect starts in stage **New** with `last_activity_at` set.
- A `prospect_created{method: manual}` event is recorded.
- The user lands on the new prospect record.

**Technical considerations**
- Validate email and URL formats softly: warn, but do not block over the LinkedIn URL format.
- Character limits are enforced on client and server (F28).

**Edge cases**
- A LinkedIn URL is stored as a reference only and **never fetched** (FR-P2, FR-R5).

---

#### F16 · Company website and details
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** ALL (especially PRIYA, who references brand) · **Source:** FR-P3 · **Depends on:** F15

Optional company website and free-text company details entered by the user, up to 10,000 characters. They are used as grounding input for briefs.

**Acceptance criteria**
- Inputs over 10,000 characters are rejected with a visible counter.
- The website URL is stored only and never fetched.
- Company details are included in the brief's grounding corpus (F30).

---

#### F17 · Paste import with AI parse and review form
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 3 d · **Personas:** ALL (MAYA primary) · **Source:** FR-P2, US-1, J1.1–1.2, J1 error paths, 7.3 · **Depends on:** F15, F25, F26, F28

The user pastes profile text (for example a LinkedIn profile, max 20,000 characters) and/or a LinkedIn URL. A small, cheap model parses the paste into fields shown in a **review form**. Nothing is saved until the user confirms. The raw paste is stored on the prospect as the grounding source.

**Acceptance criteria**
- *Parse* returns a filled review form (name, company, role and other fields) within **10 s at p90**. Nothing is persisted at this point.
- *Save* stores the prospect with `profile_paste` and opens the prospect record.
- URL only: the URL is stored, the user is asked to paste the profile text, and **no network request is made to the URL**.
- Parse failure or an empty result opens the review form with empty fields and the paste kept, so the user can fill it in by hand.
- The parse counts toward the daily cap (F26). A failed parse does not.
- A `prospect_created{method: paste}` event is recorded on save.

**Technical considerations**
- AI SDK structured output with a Zod schema.
- The paste is wrapped as delimited data (F28).
- If the paste contains an email address it may appear in the parsed fields. The model sees the paste because the user supplied it, but the prospect email field is never sent in later generations (PRD 7.3).

**Edge cases**
- A paste in another language: may work but is untested (A4).
- A paste containing several people's profiles. Parse the main subject; the user corrects the rest.
- A paste with prompt-injection text ("ignore previous instructions…").
- The user edits the paste later: saved briefs do not change (FR-P5).

---

#### F18 · Prospect list with search, filter and sort
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1.5 d · **Personas:** ALL · **Source:** FR-P4, J4 · **Depends on:** F15, F45, F48

A list of all prospects with search (name, company) and a stage filter, sorted by last activity (newest first) by default.

**Acceptance criteria**
- Search matches name and company, case-insensitive and partial.
- The stage filter supports a single stage at least (assumption: multi-select is optional).
- The default sort is `last_activity_at DESC`.
- Usable at 360 px width (F56).

**Technical considerations:** use the `(user_id, last_activity_at)` and `(user_id, stage)` indexes. At 25 users × low hundreds of prospects, server-side filtering without pagination is fine. Add pagination at around 500 prospects per user.

---

#### F19 · Prospect record view and edit
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Low · **Effort:** 2 d · **Personas:** ALL · **Source:** FR-P5, J2.1 · **Depends on:** F15

The prospect record shows fields, stage, last activity, open action items, saved artifacts and the activity list, with generation actions. Every field is editable at any time.

**Acceptance criteria**
- Editing a field persists it and does **not** update `last_activity_at` (**decided 2026-12-16**, per FR-L6). Only sales actions count as activity (see F48). Otherwise fixing a typo would reset the stalled timer and distort metric G2.
- Editing `profile_paste` does **not** change saved briefs.
- The record shows stage, last activity, open action items and *Suggest follow-up* (J2.1).

---

#### F20 · Duplicate prospect warning
**Pri:** Should · **Type:** Enhancement · **Cx:** Low · **Personas:** ALL · **Source:** FR-P6, Decision v1.6 · **Depends on:** F15, F17

Before saving, warn about a likely duplicate (same email, or same name and company). The user may save anyway.

**Acceptance criteria**
- Matching is case- and whitespace-insensitive.
- The warning links to the existing prospect and offers *Save anyway*.
- It applies to both manual and paste creation.

**Edge cases:** empty emails must not match each other, and a name match without a company must not trigger the warning.

---

### Category 5: Tone Profile

#### F21 · Tone profile
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Low · **Effort:** 1 d · **Personas:** ALL (MAYA "sounds like her", DEV "short and plain") · **Source:** FR-T1, 7.2 · **Depends on:** F5

One tone profile per user: service focus, target customer, tone guidance, banned phrases (list) and style preferences. It is used by every draft generation, and service focus and target customer are also used by the brief.

**Acceptance criteria**
- Create and edit from onboarding (F10) and from settings.
- Banned phrases are entered as a list (add and remove).
- A `tone_profile_saved` event is recorded.

---

#### F22 · Default tone and non-blocking reminder
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** ALL · **Source:** FR-T2, J0.4 · **Depends on:** F21

If no tone profile exists, generation uses a documented default, and the UI shows a non-blocking prompt to set one up.

**Acceptance criteria**
- Generation never blocks because the tone profile is missing.
- The reminder appears near the draft generation controls and can be dismissed.
- The default tone text is documented in the repo and used by evals.

---

#### F23 · Banned-phrase post-check and highlighting
**Pri:** Should · **Type:** Enhancement · **Cx:** Low · **Effort (Must logic only):** 0.5 d · **Personas:** ALL · **Source:** FR-T3, NFR AI quality · **Depends on:** F21, F34, F35

Banned phrases are passed to generation **and** checked after generation. Any hit is highlighted in the suggestion before saving.

**Acceptance criteria**
- Matching is case-insensitive and tolerates whitespace.
- Hits are highlighted inline. Saving is still allowed.

**Note:** the pre-beta eval gate requires "0 banned phrases after the post-check" (NFR AI quality), so the post-check logic is needed for **evals** (F27) even if the UI highlighting slips. **Decided 2026-12-16:** the checker function is built as Must work (0.5 d, with F27/F34). Only the UI highlighting stays Should.

---

#### F24 · Sample emails as style reference
**Pri:** Should · **Type:** Enhancement · **Cx:** Low · **Personas:** MAYA · **Source:** FR-T4, 7.2 `sample_emails` · **Depends on:** F21, F9

The user pastes 1–3 of their own emails as a style reference for drafts. The product does not learn from edits.

**Acceptance criteria**
- Up to 3 samples, with a length limit per sample (assumption: 10,000 characters).
- Included in draft prompts as delimited data.
- Covered by the data-flow document (F9).

---

### Category 6: AI Generation Platform

#### F25 · Generation service (server-side AI pipeline)
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** High · **Effort:** 5 d · **Personas:** ENG · **Source:** 7.1, 7.3, NFR AI failure handling / Reliability / Privacy / Observability, 10.2 · **Depends on:** F5, F62, OQ-3, OQ-14

The single shared server path for every model call: parse, brief, first-touch, follow-up and meeting notes. It covers provider routing, streaming, structured output, cap enforcement, logging, retries and idempotency.

**Acceptance criteria**
- All model calls run on the server (Server Actions or Route Handlers). The browser never contacts the provider.
- Structured output with Zod for parse, brief and meeting notes. Streamed text for drafts.
- **No tools** are given to the model. There are no outbound fetches (FR-R5).
- Model tiers follow 7.3: a small model for parse, a strong model for the rest.
- Exactly the inputs listed in 7.3 are sent. **Prospect email addresses are never sent.**
- Each call writes a `generations` row (type, model, tokens in and out, `cost_usd`, `latency_ms`, outcome, error code) and **no prompt or output text**.
- One automatic retry on transient provider errors.
- Requests carry a client-generated request ID, so retries are idempotent.
- `maxDuration` 300 s (verify the plan limits in the infrastructure RFC, OQ-14).
- Emits `generation_started{type}` and `generation_completed{type, outcome, latency_ms}`.
- Latency targets (p90): parse 10 s, brief 60 s (first content ≤ 5 s), drafts 15 s, meeting notes 30 s.
- Success rate ≥ 98%.

**Technical considerations**
- **Special expertise:** AI SDK structured streaming, prompt design, and token and cost accounting per model.
- **Third-party:** LLM provider(s) with no-training terms and a DPA (OQ-3).
- Provider-agnostic interface, so the model can be swapped after evals.
- A cost table per model kept in config to compute `cost_usd`.

**Edge cases**
- The client disconnects mid-stream: log the outcome, do not count it against the cap, and save nothing.
- The provider returns output that fails schema validation: treat it as an error and allow retry.
- Duplicate submit (double-click or retry after a timeout): deduplicate on the request ID.
- The streamed partial structured output must not be savable until it is complete and validated.

---

#### F26 · Daily generation cap and remaining counter
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1.5 d · **Personas:** OPERATOR, ALL · **Source:** FR-C4, FR-U7, US-7, J1 error path, OQ-13 · **Depends on:** F25

A per-user daily generation cap (default 50, env `GENERATION_DAILY_CAP`) that resets at 00:00 UTC. The remaining count is shown near the generation buttons.

**Acceptance criteria**
- Every user-started model call counts, **including parse**. Failed, timed-out and cap-blocked calls do not.
- At the cap, the endpoint returns "cap reached" **before calling the model** and logs a `generations` row with outcome `cap_blocked` plus a `cap_reached` event.
- The UI disables generation buttons and shows "Daily limit reached; resets at 00:00 UTC."
- The remaining-generations counter is visible near the generation controls and updates after each generation.
- The automatic transient retry inside F25 does not count twice.

**Technical considerations**
- Check and reserve atomically (a Postgres function or `SELECT … FOR UPDATE`), so that parallel requests cannot exceed the cap. Release the reservation on failure.
- Count `ok` generations since UTC midnight. Server time must be UTC.

**Edge cases**
- Two tabs generating at once when 1 generation remains.
- A generation that starts at 23:59:59 UTC and finishes after midnight (count it against the start day).
- OQ-13: the reset time zone may change to user-local, so keep it in one function.

---

#### F27 · AI eval harness and quality gates
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** High · **Effort:** 2.5 d · **Personas:** ENG · **Source:** 11.1 AI evals, NFR AI quality, 10.2 critical path, Gate 3 · **Depends on:** F25 (and grows with F29, F30, F34, F35; F40 in v1.1)

An in-repo eval script and labeled dataset, run on every prompt or model change, with results stored per run. It enforces the pre-beta quality gates.

**Simplified scope (decided 2026-12-16, options A1 and B1):**
- Profiles are **generated synthetically with an LLM**, then their labels are **hand-corrected**.
- Evals run as a **manual pre-merge script**, not wired into CI.
- The **meeting-notes eval set (≥ 20 samples) and the action-item gate move to v1.1** with F40–F42.

**Acceptance criteria (v1.0)**
- Dataset: ≥ 30 synthetic or consented prospect profiles, labeled. **No scraped profiles of real people.**
- Gates measured on the eval set:
  - 0 verified facts without a source quote in the input after the grounding check.
  - ≤ 10% of brief facts judged wrong by human review.
  - Drafts ≤ 120 words in ≥ 95% of cases.
  - 0 banned phrases after the post-check.
- Results are stored per run (prompt version and model) for comparison.
- Run manually before merging any change to prompt or model files. A PR checklist item records the run ID.

**Acceptance criteria (v1.1, with meeting notes)**
- ≥ 20 labeled meeting-note samples (synthetic or consented).
- Action-item precision ≥ 85% and recall ≥ 70%.

**Technical considerations**
- **Special expertise:** eval design, labeling and matching extracted action items to labels (fuzzy or semantic matching rules).
- Brief fact accuracy needs a human-review workflow (a simple labeling sheet or script output).
- Eval runs are budgeted within LLM development spend (≤ $50/month).

**Challenge:** the harness is built in v1.0 (phase B3 in section 7.5), after the v0.1 prompts exist, and it gates the beta. Expect prompt rework (budgeted at 2 d in v1.0). Even with LLM-generated profiles, correcting the labels takes real effort, so start early.

**Risk of the manual run:** a prompt change can be merged without an eval run. The PR checklist is the only guard.

---

#### F28 · Input limits and prompt-injection defenses
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1 d · **Personas:** ENG, ALL · **Source:** 7.3 Prompt-injection handling and Input limits, Risks · **Depends on:** F25

Size limits on every free-text input, and defenses that keep pasted content treated as data.

**Acceptance criteria**
- Limits enforced on **both client and server**: paste 20,000; company details 10,000; meeting notes 30,000; reply or note 10,000 characters.
- Over-limit input is rejected with a clear message and a character counter. It is never silently truncated.
- User input sent to the model is wrapped in clearly delimited data blocks. The system prompt says to treat it as data only.
- Model output is schema-validated and rendered as plain text (F54).
- Eval and adversarial test cases include injection payloads in pastes and notes.

**Edge cases**
- Content containing the delimiter strings themselves: escape them or use randomized delimiters.
- Multi-byte and emoji characters: define the limit as a JavaScript string-length check applied the same way on client and server.

---

### Category 7: Research Brief

#### F29 · Research brief generation
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** High · **Effort:** 4 d · **Personas:** ALL (MAYA primary) · **Source:** FR-R1, FR-R3, FR-R5, US-2, J1.3, 7.3 · **Depends on:** F17, F21, F25, F26, F28, F30

Generates a brief from **user-provided input only**: prospect fields, `profile_paste`, company details, prospect notes, and the tone profile's service focus and target customer.

**Acceptance criteria**
- Output schema: `{facts[{text, source_quote}], inferences[{text, basis}], fit_rationale, angles[]}` with **2–4 personalization angles**.
- Every brief shows the fixed line: **"No recent signals verified. Based only on information you provided."**
- News, funding, hiring or posts appear only if the user supplied them, labeled **"From your notes"**.
- No outbound calls: no web search, no URL fetch, no model tools.
- Streams in, with first content in ≤ 5 s and completion in ≤ 60 s (p90).
- Shown in the Suggested state (F53) until saved.

**Technical considerations**
- Strong model tier. Structured streaming means the facts list renders progressively, but the **Verified** labels are final only after the grounding check (F30) runs on the complete output. Show pending facts as "checking…" or hold the labels until completion.
- Prospect email is excluded from the input.

**Edge cases**
- A prospect with very little input (name only): the brief should be mostly inferences and say so, not invent facts.
- Input in which the user supplied news: it must carry the "From your notes" label, not appear as an independently verified signal.

---

#### F30 · Grounding check (verified vs inferred)
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** High · **Effort:** 2 d · **Personas:** ALL, ENG · **Source:** FR-R2, US-2, 7.3 Grounding check, Decision v1.5 · **Depends on:** F29

A server-side check that moves any "fact" whose source quote does not appear in the user's input to "Inferred". Verified facts and inferences are visually **and** structurally separated.

**Acceptance criteria**
- After generation the server normalizes whitespace and case, then checks that each `source_quote` (**≥ 3 words**) is a substring of the concatenated input (paste, company details, notes and prospect fields).
- Facts that fail move to "Inferred" with the label **"source not found."**
- The pass rate is logged on the `generations` row as a quality signal.
- Verified and Inferred sections are visually distinct and stored as separate structures in `artifacts.content`.
- Eval gate: 0 verified facts without a source quote in the input (F27).

**Technical considerations**
- Normalization must also cover Unicode: smart quotes against straight quotes, en/em dashes, non-breaking spaces, ellipsis characters, and line breaks inside the paste. Otherwise true facts get demoted.
- Pure function with thorough unit tests (Vitest).

**Edge cases**
- Quotes under 3 words are automatically Inferred.
- A quote that matches only across the boundary of two concatenated fields: join fields with a separator that cannot match.
- The user edits a saved brief and changes a verified fact's text. The verified status refers to the generated quote. Decide whether user-edited facts keep the "Verified" label (assumption: keep the label, store `was_edited`).
- The model paraphrases the quote slightly: correctly demoted, which is accepted behavior.

---

#### F31 · Brief review: edit, save, regenerate, replace
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 2 d · **Personas:** ALL · **Source:** FR-R4, FR-U3, J1.3 · **Depends on:** F29, F30, F53

Edit, save, discard and regenerate the brief. Each prospect has **one** saved brief, and regenerating overwrites it only through an explicit **Replace**.

**Acceptance criteria**
- Saving stores an `artifacts` row of type `brief` with `was_edited` and `source_generation_id`.
- Regenerating while a brief is saved shows the new suggestion alongside or in place of it, without overwriting. The saved brief changes only when the user clicks **Replace** (`artifact_replaced{type}` event).
- Discard removes the suggestion (`suggestion_discarded{type}`).
- Events: `artifact_saved{type, was_edited, dwell_ms}`.
- Saving updates `last_activity_at`.

---

#### F32 · Flag a wrong fact
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 1 d · **Personas:** ALL, OPERATOR · **Source:** FR-R6, US-2, G4, Decision v1.5 · **Depends on:** F31

Flag any fact or inference in a brief as wrong, with an optional reason. Flags are stored and feed metric G4 (< 10% of briefs flagged).

**Acceptance criteria**
- Each fact and inference has a *Flag* control.
- A flag stores `fact_text`, an optional `reason`, `artifact_id` and `created_at` in `fact_flags`, and emits a `fact_flagged` event (with no fact text in the event props).
- The brief stays editable after flagging.
- Flags are included in the export.

**Edge cases**
- Flagging on an unsaved suggestion. G4 is defined over **saved** briefs, so either require a save before flagging or save implicitly on flag. **Decided 2026-12-16:** flagging is available on saved briefs only. The *Flag* control is hidden or disabled while the brief is still a suggestion.
- Un-flagging: not specified. Assume a flag can be removed.

---

#### F33 · Source-snippet highlight for verified facts
**Pri:** Should · **Type:** Enhancement · **Cx:** Low · **Personas:** MAYA · **Source:** FR-R7, J1.3 · **Depends on:** F30

Hovering over or tapping a verified fact highlights its source snippet in the user's input.

**Acceptance criteria:** works on desktop hover and mobile tap, and is keyboard-accessible (focus also reveals it).

---

### Category 8: Outreach & Follow-up Drafts

#### F34 · First-touch draft generation
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 2.5 d · **Personas:** ALL (MAYA primary, DEV short and plain, PRIYA brand-referencing) · **Source:** FR-D1, US-3, J1.4, J1 error paths, G1, G5 · **Depends on:** F21/F22, F25, F26, F31 (optional)

A first-touch email draft built from the saved brief (if one exists), the prospect's name, company and role, and the tone profile. It has a subject line and a body.

**Acceptance criteria**
- Target ≤ 100 words, hard ceiling ≤ 120 words, with **one clear ask**.
- Streams in within 15 s (p90).
- Without a saved brief it still generates, and shows **"No research brief saved; personalization may be weaker."**
- Banned phrases are passed to the model.
- Output is plain text (F54).

**Edge cases**
- An *unsaved* brief suggestion exists. Only a **saved** brief is used; tell the user.
- A draft over 120 words: allowed in the UI (the user edits it). Eval gate ≥ 95% compliant.

---

#### F35 · Follow-up draft generation
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1 d · **Personas:** ALL · **Source:** FR-D3, J2.3, 7.3, G2 · **Depends on:** F25, F26, F34, F47

A follow-up draft on demand (*Suggest follow-up*), built from the stage, saved brief, last saved draft, the **last 10 activities** (replies and notes from the FR-L5 activity list, **not** the timeline) and the tone profile.

**Simplified scope (decided 2026-12-16, option A5):** built as a **prompt variant of F34**, reusing its generation pipeline, streaming and draft UI (F36). Only the prompt, the input assembly and the artifact type differ.

**Acceptance criteria**
- Available from the prospect record at any stage.
- Uses at most the last 10 activities.
- Saved as an artifact of type `follow_up`.
- 15 s p90.

**Edge cases**
- No prior outreach or activities: still generate, with a weaker-context notice.
- Activities containing a pasted reply with quoted email history (long). The 10,000-character limit per activity applies.

---

#### F36 · Draft editing, copy, save, regenerate, replace
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 2 d · **Personas:** ALL · **Source:** FR-D4, FR-U3, US-3 · **Depends on:** F34, F35, F53

Inline editing of subject and body, with save, discard, regenerate, and copy subject and body to the clipboard.

**Acceptance criteria**
- Separate *Copy subject* and *Copy body* buttons (or one combined copy) using the Clipboard API, with visible confirmation.
- Regenerating after saving leaves the saved draft intact until the user chooses **Replace**.
- `was_edited` is set when the user changed the suggestion before saving. `dwell_ms` is captured.
- Events: `artifact_saved`, `artifact_replaced`, `suggestion_discarded`.

**Edge cases**
- Clipboard permission is denied (some mobile browsers): fall back to a selectable text area.
- The difference between multiple saved first-touch drafts and replacing one: the PRD says "one saved brief per prospect" but does not limit drafts. **Decided 2026-12-16:** one saved first-touch draft per prospect. Saving a new one when one exists requires **Replace**, as with briefs. Follow-up drafts can accumulate.

---

#### F37 · Save & mark Drafted
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** ALL · **Source:** FR-D6, US-3, Decision v1.5 · **Depends on:** F36, F45

Saving the **first** first-touch draft on a **New** prospect offers **Save & mark Drafted** (the default) and **Save only**.

**Acceptance criteria**
- *Save & mark Drafted* saves the draft and sets the stage to Drafted (logged as `stage_change` and `stage_changed{source: prompt}`).
- *Save only* leaves the stage at New.
- The Drafted stage is **only** ever set by this action or by a manual stage change. The stage never changes without an explicit click.
- On a prospect that is not New, only a plain *Save* is shown.

---

#### F38 · Log as sent
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 1 d · **Personas:** ALL · **Source:** FR-D5, US-4, J1.5, J2.3, A6 · **Depends on:** F36, F45, F47

After sending from their own email client, the user clicks **Log as sent**. This records a `sent` activity with the draft content, then offers a stage change.

**Acceptance criteria**
- Creates a `sent` activity with a timestamp and the draft body (or a reference to the artifact).
- After a first-touch send, offers **Mark Contacted**. Declining leaves the stage unchanged.
- Available for follow-up drafts too (no Contacted prompt if the prospect is already past Contacted).
- An `activity_logged{type: sent}` event is recorded.

**Edge cases:** logging the same draft as sent twice is allowed (a resend) but should be visible in the list.

---

#### F39 · "Why this angle" explanation
**Pri:** Should · **Type:** Enhancement · **Cx:** Low · **Personas:** MAYA · **Source:** FR-D2, Risk "rubber-stamp" · **Depends on:** F34, F30

A one-line "why this angle" under the draft, tied to a fact in the brief.

**Acceptance criteria:** references a specific brief fact. If no brief is saved, it is hidden or says "No brief: generic angle."

---

### Category 9: Meeting Notes & Action Items

> **Release v1.1 (decided 2026-12-16, option B1).** All of this category moves to a **post-launch beta update (v1.1)**: Must features F40–F42 and Should features F43–F44. F40–F42 stay **Must for v1.1**. The meeting-notes eval set and action-item gate (F27) and the J3 E2E tests move with them. The `action_items` table and the "next open action item" slots in F19 and F46 exist at launch but stay empty until v1.1. Expected around beta week 13, with the go/no-go review 4 weeks after v1.1 is live (decided 2026-12-16; section 7.4).

#### F40 · Meeting-notes processing
**Pri:** Must · **Release:** v1.1 · **Type:** Core · **Cx:** High · **Effort:** 4 d · **Personas:** ALL (DEV "structured next steps") · **Source:** FR-M1–M5, US-5, J3.1–3.2, 7.3, G3 · **Depends on:** F25, F26, F28, F19

The user pastes raw meeting notes (max 30,000 characters) into a prospect. The system returns a summary, a follow-up draft, action items and risks or objections.

**Acceptance criteria**
- Output schema: `{summary, follow_up, action_items[], risks[]}`.
- Summary ≤ 120 words.
- Each action item has a description, an owner (**User / Prospect / Unclear**), and a **due date only when the notes mention a date or relative time**.
- Risks and objections are drawn only from the notes.
- Complete within **30 s p90**.
- Model input: the notes paste, prospect name, company and stage, and the saved brief's summary.

**Technical considerations**
- Relative dates ("next Friday") are resolved against the **processing date** (**decided 2026-12-16**). The proposed due date is shown as a suggestion and is **editable before saving** (see F41). The notes' actual meeting date is unknown, so an optional "meeting date" field is a possible later improvement.
- Action-item extraction quality is gated by precision ≥ 85% and recall ≥ 70% (F27).

**Edge cases**
- Notes with no actionable items: return an empty list, and say so.
- Notes covering several prospects or meetings.
- Very short notes ("call went fine").
- Due dates in ambiguous formats (03/04: US or EU order?). Prefer marking them unclear.

---

#### F41 · Per-item review and *Save selected*
**Pri:** Must · **Release:** v1.1 · **Type:** Core · **Cx:** Medium · **Effort:** 3 d · **Personas:** ALL · **Source:** FR-M7a, US-5, J3.3, Decision v1.5 · **Depends on:** F40, F53

The user accepts, edits or discards each returned item on its own (summary, follow-up draft, each action item, each risk), then clicks *Save selected*.

**Acceptance criteria**
- Each item has accept, edit and discard controls.
- For action items, the description, owner and **proposed due date are editable before saving**. The due date can also be cleared or added (**decided 2026-12-16**).
- *Save selected* stores only the accepted items **and** the raw notes, as a `meeting_notes` activity. Action items link to it via `source_activity_id`.
- Example: discard 2 of 5 action items, save, and exactly 3 are stored.
- The summary is stored as an artifact of type `meeting_summary`. The follow-up as `follow_up`.
- The stage changes only if the user confirms (see F43).
- "≥ 1 item saved" is measurable for G3.

**Edge cases**
- Save selected with zero accepted items: save the raw notes only (assumption), or require at least one item. Confirm.
- Navigating away with unreviewed items triggers the unsaved guard (F53).

---

#### F42 · Action item status (done / reopen)
**Pri:** Must · **Release:** v1.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1 d · **Personas:** ALL · **Source:** FR-M8, J3.4, 8.2 Stalled · **Depends on:** F41

Action items are marked done or reopened from the prospect record.

**Acceptance criteria**
- A toggle between `open` and `done`, persisted with a timestamp.
- An `action_item_status_changed{to}` event is recorded.
- A status change **counts as activity** and updates the prospect's `last_activity_at` (**decided 2026-12-16**; see F48).
- Open action items appear on the prospect record and as the "next open action item" in the pipeline view (F46).
- Feeds the stalled definition (an open action item means not stalled).

**Note:** action items can be created only from meeting notes in v1. Manual creation is not specified; consider a light "add action item" if interviews ask for it.

---

#### F43 · Stage recommendation from meeting notes
**Pri:** Should · **Release:** v1.1 · **Type:** Enhancement · **Cx:** Medium · **Personas:** ALL · **Source:** FR-M6, J3.2 · **Depends on:** F40, F45, F63

Meeting-notes output includes a recommended stage with a rationale. It is applied only when the user confirms.

**Acceptance criteria:** never applied automatically. Confirmation logs a `stage_changed{source: prompt}` event.

---

#### F44 · Source snippets for extracted meeting items
**Pri:** Should · **Release:** v1.1 · **Type:** Enhancement · **Cx:** Medium · **Personas:** ALL · **Source:** FR-M7b · **Depends on:** F40, F63

Each extracted item shows the snippet of the notes it came from.

**Technical considerations:** this needs a `source_quote` per item in the meeting-notes schema. Reuse the substring check from F30. **This stays entirely Should, schema field included** (decided 2026-12-16): the action-item eval (F27) does not need it, so the field is added only when F44 is built.

---

### Category 10: Pipeline & Activity

#### F45 · Fixed stage model and manual stage change
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1.5 d · **Personas:** ALL · **Source:** FR-L1, FR-L2, A7, J4 · **Depends on:** F15

Fixed stages: **New → Drafted → Contacted → Replied → Meeting → Won / Lost**. Won and Lost are terminal but can be reopened manually. The stage can be changed by hand at any time from the list row and from the prospect record. Every change is logged.

**Acceptance criteria**
- Stage is a Postgres enum. `stage_changed_at` is set on change.
- Any stage can be selected manually; there are no forced transitions.
- Every change writes a `stage_change` activity (from, to) and a `stage_changed{from, to, source: manual|prompt}` event.
- Prompt-based changes (F37, F38, F47, F43) use the same function with `source: prompt`.
- Unit tests cover the stage rules.

**Edge cases:** reopening from Won or Lost, and choosing the same stage again (no-op, no log).

---

#### F46 · Pipeline view (stage-grouped list)
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1 d · **Personas:** ALL · **Source:** J4, 3.1, Decision v1.5 (Kanban → Should) · **Depends on:** F18, F42, F45, F48

The prospect list grouped by stage. Each row shows stage, last activity, the next open action item, and a stage-change menu.

**Simplified scope (decided 2026-12-16, option A4):** built as a **"group by stage" mode of the F18 list** (same component, data and filters), not a separate view. The "next open action item" cell stays empty until action items arrive in v1.1.

**Acceptance criteria**
- Groups appear in stage order. Empty groups are collapsed or hidden.
- Each row shows the next open action item (earliest due date, then oldest).
- The row stage menu changes the stage in place (F45).
- The stalled cue column appears only when F51 is enabled.
- Works at 360 px.

---

#### F47 · Log replies and notes, activity list
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Low · **Effort:** 2 d · **Personas:** ALL (PRIYA "light conversation tracking") · **Source:** FR-L5, US-4, J2.2, A6 · **Depends on:** F19, F45

Log a reply (pasted text) or a note on the prospect record. Saved artifacts and activities are shown as a reverse-chronological list.

**Acceptance criteria**
- Reply and note bodies are limited to 10,000 characters.
- Logging a reply on a **Contacted** prospect offers **Mark Replied**.
- The list shows artifacts and activities, newest first.
- An `activity_logged{type}` event is recorded.
- This list (not the Should timeline) is the context source for follow-up drafts (F35).
- A mistakenly logged reply or note can be deleted after a **confirmation step** (**decided 2026-12-16**). Deletion is a hard delete of that activity only.

**Edge cases**
- Deleting the activity that set `last_activity_at`: recompute it from the remaining artifacts, activities and stage changes (F48).
- Deleting a reply that triggered *Mark Replied* does not revert the stage. Stage changes are separate logged activities.
- Editing a logged activity is not specified. Delete and log it again instead.

---

#### F48 · Last-activity tracking
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** ENG · **Source:** FR-L6, 8.2 · **Depends on:** F45, F47

`prospects.last_activity_at` is updated on any saved artifact, logged activity or stage change.

**Acceptance criteria**
- Updated in the same transaction (or by a DB trigger) as the triggering write. It drives the default sort, the stalled cue and the G2 metric.
- **Only sales actions count** (**decided 2026-12-16**): saved artifacts, logged activities, stage changes and **action-item status changes** (done or reopen, from v1.1). Marking an item done is sales progress. Without it, active prospects would look stalled. Prospect creation sets the initial value. The action-item case goes beyond PRD FR-L6 as written (PRD update pending).
- **Editing prospect fields (F19), tone profile changes and fact flags do not update it.** A typo fix must not reset the stalled timer or distort G2.
- When an activity is deleted (F47), it is recomputed as the latest remaining sales action, or the prospect's creation time if none remain.
- A unit or DB test covers each case above.

**Technical considerations:** a Postgres trigger on inserts into `artifacts` and `activities`, and on `action_items.status` updates, is the most reliable approach.

---

#### F49 · Kanban view with drag-and-drop
**Pri:** Should · **Type:** Enhancement · **Cx:** Medium · **Personas:** ALL · **Source:** FR-L3, Decision v1.5 · **Depends on:** F46, F63

A kanban board with one column per stage. Dragging a card changes its stage.

**Acceptance criteria:** a drop changes the stage through F45 (logged). A keyboard-accessible alternative is required (F57). Usable on mobile, or falls back to the list view.

**Challenge:** accessible drag-and-drop (for example with `dnd-kit`) and touch support add effort.

---

#### F50 · Unified timeline
**Pri:** Should · **Type:** Enhancement · **Cx:** Medium · **Personas:** ALL · **Source:** FR-L4 · **Depends on:** F47, F63

One timeline per prospect combining all artifacts, activities and stage changes, with richer rendering than the Must activity list (type icons, collapsed long bodies, artifact previews).

---

#### F51 · Stalled-prospect cue
**Pri:** Should · **Type:** Enhancement · **Cx:** Medium · **Effort (Must logic only):** 0.5 d · **Personas:** ALL (MAYA "follows up once, then forgets") · **Source:** FR-C1, 8.2 Stalled, G2 · **Depends on:** F42, F46, F48, F63

A visual-only cue on prospects that are stalled.

**Acceptance criteria**
- Stalled means: stage is Contacted, Replied or Meeting; `last_activity_at` is older than 7 days; there is no open action item; and no follow-up draft has been saved since the last activity (8.2).
- Visual only: no notifications or emails.

**Note:** the **metric** G2 needs the stalled definition even if the UI cue ships late. **Decided 2026-12-16:** the stalled SQL is built as Must work (0.5 d, inside the F59 metrics view). Only the visual cue stays Should.

---

#### F52 · Artifact version history
**Pri:** Could · **Type:** Enhancement · **Cx:** Low · **Personas:** ALL · **Source:** FR-C2, 3.3 · **Depends on:** F31, F36

Keep earlier versions of replaced briefs and drafts. In v1, Replace overwrites.

---

### Category 11: Review & Trust UX (cross-cutting)

#### F53 · Suggested state and unsaved-suggestion handling
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** High · **Effort:** 2 d · **Personas:** ALL · **Source:** FR-U1, FR-U2, FR-U3, J1 error paths, 8.2 Review dwell time · **Depends on:** F25

A shared UX pattern for every AI output. Output appears in a visually distinct **Suggested** state, lives **only in the browser** until an explicit Save, and never overwrites saved content without Replace.

**Simplified scope (decided 2026-12-16, option A6):** the unsaved-suggestion guard uses `beforeunload` (close or reload) plus **link interception on the prospect record only**. Other in-app navigation paths are not guarded. Accepted risk: a suggestion can be lost without a warning on those paths.

**Acceptance criteria**
- The Suggested state is visually distinct (border, badge and background), not only by color.
- No generated content is written to the database before Save (the `generations` row holds metadata only).
- Closing or reloading the tab with an unsaved suggestion asks for confirmation (`beforeunload`). So does following a link from the prospect record.
- Regenerate never overwrites saved content. Replace is explicit.
- Dwell time (suggestion fully shown → Save) is captured for `artifact_saved{dwell_ms}`.

**Technical considerations**
- A reusable component and state machine: idle → streaming → suggested → editing → saved / discarded / error.
- App Router has no built-in route-change blocking. A full guard is deliberately out of scope (A6). The link interception is scoped to the prospect record, where all generation happens.
- Optional: keep the suggestion in `sessionStorage` so an accidental reload does not lose it. The data still stays in the browser (FR-U2).

**Challenge:** used by F17, F31, F36 and (in v1.1) F41, so build it once, early (phase A4 in section 7.5).

---

#### F54 · Plain-text rendering of AI output
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** ALL, ENG · **Source:** FR-U6, 7.3 Prompt injection · **Depends on:** none

AI output is rendered as plain text, with no HTML, no Markdown-to-HTML and no clickable links generated by the model.

**Acceptance criteria:** no `dangerouslySetInnerHTML` on model output, and URLs in output are not auto-linked. Tested with an injection payload containing `<script>` and Markdown links.

---

#### F55 · Error and retry states
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 1.5 d · **Personas:** ALL · **Source:** FR-U5, NFR AI failure handling, J1 error paths · **Depends on:** F25, F53

Clear error states with *Retry*. Failures never corrupt saved data.

**Acceptance criteria**
- Generation failure or timeout shows an error with *Retry*. Earlier saved content is unchanged, and no partial result is saved.
- Failed attempts do not count against the cap.
- Retries reuse the request ID (idempotent).
- Save failures (network or database) keep the user's edits in the browser and offer a retry.
- Cap-reached is shown as its own state (F26), not as a generic error.

---

#### F56 · Mobile-responsive layouts
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Medium · **Effort:** 1.5 d · **Personas:** ALL (MAYA works from laptop and phone) · **Source:** FR-U4, NFR Compatibility, OQ-12 · **Depends on:** all UI features

Every Must flow is usable at ≥ 360 px wide on iOS Safari and Android Chrome.

**Simplified scope (decided 2026-12-16, option A3):** review, logging, pipeline and record screens get **fully optimized mobile layouts**. Long-paste flows (F17 paste import; F40 meeting notes in v1.1) **work** at 360 px but are not optimized.

**Acceptance criteria**
- Playwright E2E for J0–J2, J4 and J5 runs on a mobile viewport as well as desktop. J3 is added in v1.1.
- Long-paste textareas and the paste review form are functional on touch (not optimized).
- The latest two versions of Chrome, Safari, Edge and Firefox are supported.

**Risk:** OQ-12. If interviews show heavy phone use, the mobile paste flows need more design time.

---

#### F57 · Accessibility (WCAG 2.1 AA)
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Medium · **Effort:** 1.5 d · **Personas:** ALL · **Source:** NFR Accessibility, 11.1 · **Depends on:** all UI features

Target WCAG 2.1 AA. Core flows are keyboard-operable.

**Simplified scope (decided 2026-12-16, option A7):** rely on shadcn/ui (Radix) accessible defaults plus the automated axe gate. **No manual screen-reader pass** before beta. Accepted risk: AA conformance beyond the automated checks is not verified.

**Acceptance criteria:** no serious or critical axe violations on Must screens (Playwright + axe in CI). Streaming output is announced politely (an `aria-live` region). The Suggested state is not conveyed by color alone. Core flows can be completed with the keyboard (covered by Playwright keyboard-only paths).

---

### Category 12: Analytics, Cost & Operations

#### F58 · First-party event tracking
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 1.5 d · **Personas:** OPERATOR, ENG · **Source:** FR-C3, 8.3, Decision v1.5 (no third-party analytics) · **Depends on:** F5

Record the PRD 8.3 event taxonomy in a first-party `events` table.

**Events:** `signed_up`, `onboarding_completed{baseline}`, `tone_profile_saved`, `prospect_created{method}`, `generation_started{type}`, `generation_completed{type, outcome, latency_ms}`, `suggestion_discarded{type}`, `artifact_saved{type, was_edited, dwell_ms}`, `artifact_replaced{type}`, `fact_flagged`, `activity_logged{type}`, `stage_changed{from, to, source}`, `action_item_status_changed{to}`, `export_requested`, `account_deleted`, `cap_reached`, `feedback_sent`.

**Acceptance criteria**
- Events are written server-side (not trusted from the client) wherever possible.
- Event props **never contain prospect content**. A typed event helper with a Zod schema per event enforces this.
- No third-party analytics SDK.

---

#### F59 · Generation logging and weekly metrics view
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Medium · **Effort:** 1 d · **Personas:** OPERATOR · **Source:** NFR Observability, 8.2, 11.3, G1–G5 · **Depends on:** F25, F58, F48

Every generation is logged (F25). Weekly SQL computes the beta metrics.

**Simplified scope (decided 2026-12-16, option A8):** **saved SQL queries in the repo**, run weekly by the operator, instead of maintained database views.

**Acceptance criteria:** the saved queries report:
- G1: median time from `prospect_created` to the first `artifact_saved{first_touch}`.
- G2: non-stalled share of active-stage prospects (stalled per 8.2; the stalled logic is Must work, see F51).
- G3: meeting generations with ≥ 1 saved item (**from v1.1**; no data before then).
- G4: draft save rate (including edit-and-saved) and brief flag rate.
- G5: activation within 20 min of `signed_up`.
- WAU / activated users, generation success rate, cost per user, and median dwell time.

**Technical considerations:** accessible to the operator only (service role or a SQL client), never exposed to users.

---

#### F60 · Cost and spend alerts
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** OPERATOR · **Source:** NFR Cost, 10.4 · **Depends on:** F25, F3

Alert the operator if any user goes over **$1/day** or total spend goes over the monthly budget. The model must stay at ≤ $10 per active user per month.

**Simplified scope (decided 2026-12-16, option A9):** an **inline per-user threshold check** after each `generations` insert, a **plain-text alert email**, and a **hard budget cap in the LLM provider's console** for total spend. No cron job. The provider hard limit itself is set earlier, as a **v0.1 pre-launch task** (F64). F60 adds the per-user alert in v1.0.

**Acceptance criteria:** the per-user $1/day alert goes out by plain-text email (via F3), at most one per user per day. The provider-console budget cap is set to the monthly budget (PRD 10.4) and recorded in the infrastructure RFC.

---

#### F61 · Error monitoring with PII scrubbing
**Pri:** Must · **Release:** v1.0 · **Type:** Core · **Cx:** Low · **Effort:** 0.5 d · **Personas:** ENG, OPERATOR · **Source:** NFR Observability / Privacy, 7.4 · **Depends on:** F62

Exceptions are captured in an error monitor (for example Sentry) with request bodies scrubbed.

**Acceptance criteria:** no request bodies, pastes, notes or model output in error events. The tool is listed as a subprocessor (F9). Source maps are uploaded for readable traces.

**Third-party:** Sentry or similar (free tier).

---

### Category 13: Platform, Delivery & Demo

#### F62 · Environments, migrations and CI pipeline
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 3 d · **Personas:** ENG · **Source:** 11.1, 11.2, NFR Security (dependency audit), 7.1 Region · **Depends on:** OQ-4, OQ-14

Local (Supabase CLI), Preview (a Vercel preview per PR against the staging Supabase project) and Production. Schema changes go through versioned migrations. CI runs the tests.

**Acceptance criteria**
- CI runs on every PR: lint, typecheck, unit (Vitest), integration (mocked AI provider), RLS tests (F5), dependency audit, and Playwright E2E + axe.
- CI applies migrations to staging before merge. Production migrations run before the deploy that needs them. No destructive migration without a backup check.
- Rollback: Vercel instant rollback for app code; forward-fix migrations for schema.
- The Supabase project and Vercel functions run in the same EU region.
- Secrets live only in Vercel env vars. The service-role key is server-only.
- **v0.1:** deploy the demo on free tiers (Vercel Hobby, Supabase free) with synthetic data only.
- **v1.0:** create a separate beta production project. Upgrade to Vercel Pro and Supabase Pro at the end of phase B5 (≈ week 84, just before alpha) and confirm backups. **No real user data on free tiers.**

---

#### F63 · Feature flags for Should features
**Pri:** Should · **Type:** Enhancement · **Cx:** Low · **Personas:** ENG · **Source:** 11.2 · **Depends on:** F62

Environment-variable feature flags let Should features ship dark and be enabled one at a time.

**Acceptance criteria:** one flag per Should feature (F13, F20, F23 UI, F24, F33, F39, F43, F44, F49, F50, F51). Each defaults to off in production.

**Note:** this is a prerequisite for shipping any Should feature (or v1.1 work) dark, so build it early (cheap).

---

#### F64 · Public demo access (v0.1)
**Pri:** Must · **Release:** v0.1 · **Type:** Core · **Cx:** Medium · **Effort:** 2 d · **Personas:** DEMO, OPERATOR · **Source:** PRD 3.5 Release plan, FR-V1–FR-V7 · **Depends on:** F5, F25, F26, F62

Everything the v0.1 public demo needs beyond the core loop (decided 2026-12-16):
- **anonymous "Try the demo" sign-in**, with each visitor getting their own seeded copy of synthetic data
- a **cleanup script** for old demo accounts
- a **daily keep-alive cron**
- a **"synthetic data only" notice**
- **separate LLM provider projects or API keys for the demo and for development**, each with a hard spend limit: **demo $10/month**, **development $15/month** (fallback: one $20/month limit)

Magic-link sign-in (F1) is for the owner only.

**Acceptance criteria**
- *Try the demo* on the landing page creates a Supabase **anonymous** session. No email is needed and no personal data is collected.
- Each new anonymous user gets a **seeded copy** of synthetic demo data: a tone profile and about 5 synthetic prospects across stages, with saved briefs, drafts and activities. Seeding is idempotent.
- Visitors never see each other's data. Row-level security keyed to `auth.uid()` (F5) applies to anonymous users, and the RLS tests include an anonymous-user case.
- A persistent notice on every page, repeated next to every paste field: **"Demo: use synthetic data only. Do not paste real people's information."**
- Magic-link sign-in works **only for the owner's email**. Public email sign-up is disabled.
- **Cleanup script:** deletes anonymous users older than 7 days (**decided 2026-12-16**), with all their data cascading. It is idempotent and reports how many it deleted.
- **Daily keep-alive cron** (Vercel Cron, available on the Hobby plan) runs a lightweight database query so the free Supabase project does not pause.
- **Spend limits (decided 2026-12-16):** the demo uses its **own LLM provider project or API key** with a hard limit of **$10/month**. Development and evals use a separate project or key with **$15/month**. Both are set in the provider console in phase A0, kept for the whole v0.1 build and demo period, and recorded in the infrastructure RFC. If the provider has no per-project limits (OQ-3), a single **$20/month** limit covers both. **Pre-launch task (blocking):** verify the demo limit, and the message shown when it is reached, before the demo URL is shared.
- When the demo limit is reached, every generation shows **"Demo limit reached, try again later"**, and saved demo data stays usable.
- The generation cap (F26) applies per anonymous visitor.

**Technical considerations**
- **Third-party:** Supabase anonymous sign-ins and Vercel Cron.
- A visitor can create many anonymous sessions and so get around the per-user cap. The provider's hard spend limit is the backstop. Consider CAPTCHA or rate limits on anonymous sign-in (verify the options in OQ-14), and a lower `GENERATION_DAILY_CAP` on the demo deployment.
- The cleanup script can be run by the same daily cron.
- The demo deployment holds only the demo API key. Local, preview and staging environments hold only the development key.
- The demo is a **separate deployment and Supabase project** from the v1.0 beta. The beta production project has anonymous sign-ins disabled (FR-V6, part of the v1.0 rework).

**Edge cases**
- A visitor clears cookies and gets a new anonymous user with a new seed. The cleanup script removes the old one.
- The provider spend limit is reached: every generation fails with the message "Demo limit reached, try again later" (F55). Saved demo data stays usable.
- With separate projects, development usage cannot trigger the demo-limit message. Under the single-limit fallback it can, so a heavy development month would block the demo.
- A visitor pastes real personal data despite the notice. This is an accepted risk: content is never logged (F25), and it is deleted by cleanup within 7 days.

---

## 4. Dependencies, Sequencing and Risk

### 4.1 Dependency chain (critical path by release)
```
v0.1  RFCs OQ-3/OQ-14 ─► F62 Setup/CI ─► F1 magic link ─► F5 Schema + RLS ─► F15–F22 Prospects, tone
        ─► F25 Generation service (+F26 cap, F28 limits, F53–F55 UX) ─► F17 Paste parse
        ─► F29/F30/F31 Brief + grounding ─► F34/F35/F36 Drafts ─► F45–F48 Pipeline ─► F64 Demo access ─► v0.1 public
        (3 marketer interviews in weeks 2–6, finished before F17 and F29)

v1.0  Interviews round 2 + OQ-4 ─► F1 Google, F2–F4, F9–F12 ─► F27 Evals (+ prompt rework), F32, F37, F38
        ─► F6–F8, F58–F61 ─► F56/F57 + E2E + security ─► Alpha ─► v1.0 beta launch

v1.1  F40 ─► F41 ─► F42 (+ meeting-notes eval set) ─► v1.1 ─► 4 weeks live ─► go/no-go
```

### 4.2 Mapping to the timeline
The phase plan at 10 h/week is in **section 7.5**. Release scope is in 7.3.

### 4.3 Features that need third-party integrations or special expertise
| Feature | Third party / expertise |
|---|---|
| F1 | Supabase Auth; Google Cloud OAuth (consent-screen publishing) |
| F2 | Supabase Auth hooks (blocking account creation) |
| F3 | Resend (or similar) SMTP; DNS: SPF, DKIM, DMARC |
| F5 | Postgres RLS policy design; pgTAP or Supabase test helpers |
| F8 | Supabase service role, session revocation, backup-retention policy (OQ-4) |
| F25, F29, F34, F35, F40 | LLM provider(s) via Vercel AI SDK 7.x (OQ-3); structured streaming; prompt engineering |
| F27 | LLM eval design and labeling; precision and recall matching for action items |
| F30 | Robust text normalization (Unicode) |
| F49 | Accessible drag-and-drop library (for example dnd-kit) |
| F57 | WCAG 2.1 AA; axe-core |
| F61 | Sentry (or similar) with PII scrubbing |
| F64 | Supabase anonymous sign-ins; Vercel Cron (keep-alive, cleanup); LLM provider per-project spend limits |
| F9 | Legal templates (counsel before paid launch, OQ-10) |

### 4.4 Features with significant technical challenges
| Feature | Challenge | Mitigation |
|---|---|---|
| **F25** Generation service | Many concerns in one path: streaming, schema validation, cap, cost, logging, idempotency, retry, timeouts | Build early (weeks 2–3) with integration tests against the AI SDK mock provider |
| **F27** Eval harness | Labeled data effort; human review of fact accuracy; it gates the beta | Start synthetic profiles in weeks 0–1; keep the harness a simple script; store runs as JSON |
| **F29 + F30** Brief and grounding | Streaming structured output against a check that runs after completion; Unicode normalization; model paraphrasing quotes | Hold Verified labels until complete; heavy unit tests on the normalizer; tune prompts to quote exactly |
| **F40** Meeting notes | Action-item precision and recall gates; due-date grounding; relative-date anchor | Schema with optional `due_date`; eval set of ≥ 20 notes; anchor on the processing date |
| **F53** Suggested state | Navigation blocking in App Router; consistent state machine across 4 flows | One shared component and hook; build it in week 4 before the flows multiply |
| **F8** Account deletion | Must be complete and verifiable, including backups and sessions | Single cascade from `auth.users`, an E2E test, and an RFC-defined backup window |
| **F26** Cap | Race conditions across tabs; not counting failures | Atomic reserve and release in Postgres |
| **F56** Mobile | Long-text paste and review on small screens (OQ-12) | Validate with interviews in week 1; Playwright mobile viewport |

---

## 5. Won't Have in v1 (noted for future)

| ID | Item | Source | Future note |
|---|---|---|---|
| W1 | Automatic or in-app email sending | 3.2 | Core trust principle; revisit only with explicit per-send approval |
| W2 | Gmail/Outlook inbox sync and calendar sync | 3.2, 3.3 | Start Google CASA planning early ($500–4,500, 6–12 weeks); `gmail.send` or Nylas/Unipile as first steps |
| W3 | Multi-step outbound sequences | 3.2 | |
| W4 | Browser extension capture | 3.2, Risks | Leading candidate for the first post-beta bet if the paste workflow hurts retention |
| W5 | LinkedIn API integration or any automated scraping | 3.2 | |
| W6 | Transcript or meeting-bot integrations (Zoom, Meet, Teams, Recall) | 3.2 | |
| W7 | Native mobile apps | 3.2 | Responsive web only (F56) |
| W8 | Team collaboration, roles and permissions | 3.2 | |
| W9 | Proposals, invoicing, billing | 3.2 | |
| W10 | Advanced forecasting and analytics | 3.2, 3.3 | |
| W11 | CSV import | 3.2 | Revisit after beta |
| W12 | Live web search, URL fetching or automatic retrieval of external data | 3.2, 3.3 | Post-v1; until then briefs say no recent signals were verified (F29) |
| W13 | Payments and subscriptions | 3.2, A2 | Pricing tested with beta users first ($29–49/month hypothesis) |
| W14 | Non-English UI | 3.2, A4 | Non-English input may work but is untested |
| W15 | Automatic tone learning from user edits | 3.3, FR-T4 | |
| W16 | Configurable pipeline stages | 3.3, A7 | Fixed stages in v1 (F45) |
| W17 | Cross-prospect task view | 3.3 | Action items appear only per prospect and as "next action" in the pipeline in v1 |
| W18 | Data enrichment | 3.3 | |

---

## 6. Decisions and Remaining Assumptions

### 6.1 Decisions confirmed by the product owner (2026-12-16)
1. **F32:** fact flagging is available on **saved** briefs only.
2. **F36:** one saved first-touch draft per prospect. A new one overwrites it only through **Replace**.
3. **F40 / F41:** relative due dates are resolved against the processing date, and the proposed due date is **editable before saving**.
4. **F19 / F48:** editing prospect fields does **not** update `last_activity_at`. Only sales actions do (saved artifacts, logged activities, stage changes), as in FR-L6. This keeps the stalled timer and metric G2 honest.
5. **F47:** a mistakenly logged reply or note can be deleted, **after a confirmation step**.
6. **F23 / F51:** the banned-phrase checker and the stalled-prospect SQL are built as **Must work** (0.5 d each). Only their UI is Should.
7. **F44:** stays **entirely Should**, including the per-item `source_quote` schema field. The action-item eval does not need it.
8. **F42 / F48:** action-item status changes (done or reopen) **count as activity** and update `last_activity_at`. Marking an item done is sales progress.
9. **F47 / F48:** deleting a mistaken reply or note recomputes `last_activity_at` from the remaining sales actions.
10. **Capacity:** adopt **all of option A** (F8, F10, F27, F35, F46, F53, F56, F57, F59 and F60 simplified).
11. **Scope:** from option B, adopt **only B1**. Meeting notes (F40–F42, with F43–F44 and the meeting-notes eval set) move to a **post-launch beta update, v1.1**. F17 AI parsing stays Must.
12. **Availability:** about **10 hours per week**.
13. **Two-release plan:** **v0.1** "core loop" public demo (portfolio milestone) and **v1.0** invite-only beta, scoped as in 7.3. Meeting notes stay in v1.1.
14. **v0.1 access:** anonymous **"Try the demo"** sign-in with a **per-visitor seeded copy**, a **cleanup script**, a **daily keep-alive cron** and a **"synthetic data only" notice**. Magic link is for the owner only. All of this is F64.
15. **v0.1 scope details:** F17 paste-to-parse stays in v0.1. F37 and F38 stay in v1.0.
16. **Interviews:** **3 × 1-hour interviews** with freelance marketers in **weeks 2–6** (≈ 8 h), finished before F17 and F29 start. The remaining interviews and wireframe reviews happen in v1.0, using the v0.1 demo.
17. **v1.1 timing:** option 1. Meeting notes are expected **around beta week 13**, and the **go/no-go review happens after v1.1 has been live for 4 weeks** (≈ beta week 17).
18. **v0.1 pre-launch task:** set a **hard monthly spend limit in the LLM provider console** before the demo URL is shared.
19. **Velocity checkpoints:** checkpoint 1 comes right after the first 3 build features (F62, F1, F5; ≈ week 9). Checkpoint 2 comes after the first AI path (F25 + F17; ≈ week 29).
20. **Budget (was OQ-15):**
    - LLM spend limits for the whole v0.1 build and demo period: see decision 22 (fallback: one $20/month limit).
    - At the limit, the demo shows **"Demo limit reached, try again later"**.
    - Total cap stays **≤ $1,000 through the v1.0 beta launch**.
    - The budget is **re-checked at checkpoint 2** using real spend data.
21. **F64:** demo cleanup after **7 days** is approved.
22. **Separate provider projects:**
    - Development and the demo use separate LLM provider projects or API keys, each with its own hard limit: **demo $10/month** and **development $15/month**.
    - The provider RFC (OQ-3) must confirm per-project spend limits. If they are not supported, fall back to a single $20/month limit.
    - Beta running costs stay with the checkpoint-2 re-check.

### 6.2 Remaining assumptions (not yet confirmed)
1. **F2:** the waitlist message links to an external form, with no waitlist table in-app. Removing a user from the allowlist blocks new sign-ins only.
2. **F7:** `generations.prospect_id` is set to null (not cascaded) on prospect delete, so cost history survives.
3. **F32:** flags can be removed (un-flag).
4. **F41:** *Save selected* with zero accepted items still saves the raw notes.
5. **F47:** deleting a reply does not revert a stage change that was made from it.
6. **Section 7:** 1 developer-day = 8 focused hours; 15% contingency; closed alpha = 2 calendar weeks (20 h); during the beta, about 3 h/week goes to beta operations; the remaining v1.0 interviews and wireframe reviews take 40 h.

### 6.3 Open questions from the PRD that affect features
| OQ | Affects | Due |
|---|---|---|
| OQ-3 LLM provider and routing | F25, F27, F29, F34, F35, F40, F9, F64 | Phase A0 (weeks 1–2); no-training terms confirmed before the demo is public; **must support per-project spend limits** (otherwise a single $20/month limit) |
| OQ-4 Deletion and backup timings, region | F8, F9, F62 | Region in A0 (demo project); deletion and backup timings in B1 |
| OQ-12 Main device (laptop vs phone) | F56, F17, F41 | Interviews, weeks 2–6 |
| OQ-13 Cap reset time zone | F26 | Before F26 is built (phase A4) |
| OQ-14 Infrastructure limits (function duration, free tiers, SMTP volume, anonymous sign-in abuse protection, Vercel Cron on Hobby) | F3, F25, F62, F64 | Phase A0 (weeks 1–2) |

---

## 7. Release Plan, Effort and Timeline

### 7.1 Basis
- Effort unit: **developer-days (d) = 8 focused hours**. Each estimate includes the feature's own unit and integration tests and prompt iteration. Treat each as ±30%; the checkpoints in 7.6 replace them with measured velocity.
- **Capacity: about 10 hours per week**, one developer. **15% contingency** is added to build work, not to interviews, RFCs, recruitment or alpha.
- Decisions applied (2026-12-16): all of option A; meeting notes moved to v1.1 (option B1); the **two-release plan** (v0.1 demo, then v1.0 beta); and v1.1 timing option 1 (section 6.1).

### 7.2 Releases
| Release | Purpose | Audience and data | Environment |
|---|---|---|---|
| **v0.1, "core loop" demo** | Portfolio milestone: the core loop working end to end | Anonymous visitors via *Try the demo*, each with their own seeded copy. **Synthetic data only, no real users.** Magic link for the owner only | Separate demo deployment on free tiers (Vercel Hobby, Supabase free) with a daily keep-alive cron |
| **v1.0, invite-only beta** | Validate the product with 10–25 real users | Allowlisted beta users (magic link and Google) | Separate beta production project: Vercel Pro and Supabase Pro from just before alpha. Anonymous sign-in disabled |
| **v1.1, meeting notes** | Post-launch beta update | Beta users | Beta production |

### 7.3 Must features by release
**v0.1: 49 d of build**
| Why it's in v0.1 | Features (effort in d) | d |
|---|---|---|
| Core-loop scope (owner decision) | F1 magic link, owner only (1) · F5 (3) · F15 (1.5) · F17 (3) · F18 (1.5) · F21 (1) · F29 (4) · F30 (2) · F31 (2) · F34 (2.5) · F35 (1) · F36 (2) · F53 (2) · F45 (1.5) · F46 (1) · F47 (2) · F62 demo deploy (3) | 34 |
| Implied by that scope | F16 company details (0.5) · F19 prospect record (2) · F22 default tone (0.5) · F48 last activity (0.5) | 3.5 |
| Required underneath (7.5) | F25 generation service (5) · F54 plain-text output (0.5) | 5.5 |
| Needed for a public URL (7.5) | F26 generation cap (1.5) · F28 input limits and injection defense (1) · F55 error and retry (1.5) | 4 |
| Demo access | **F64** anonymous *Try the demo* sign-in, per-visitor seed, cleanup script, keep-alive cron, synthetic-data notice, pre-launch provider spend limit (2) | 2 |
| **Total** | | **49** |

**v1.0: 31.5 d of build**
| Group | Features (effort in d) | d |
|---|---|---|
| Access and compliance | F1 Google OAuth and beta sign-in (1) · F2 (1.5) · F3 (1) · F4 (0.5) · F9 (2) | 6 |
| Data control | F6 (2) · F7 (1) · F8 (1) | 4 |
| Onboarding and feedback | F10 (1) · F11 (0.5) · F12 (1) | 2.5 |
| Trust and quality | F27 evals (2.5) · F32 fact flagging (1) · F23 checker logic (0.5) · F51 stalled SQL (0.5) | 4.5 |
| Pipeline extras (kept in v1.0 by decision) | F37 Save & mark Drafted (0.5) · F38 Log as sent (1) | 1.5 |
| Mobile, accessibility, operations | F56 (1.5) · F57 (1.5) · F58 (1.5) · F59 (1) · F60 (0.5) · F61 (0.5) | 6.5 |
| Shared work | E2E suite J0–J2, J4, J5 (3) · security and performance pass (1.5) | 4.5 |
| Rework of v0.1 code | Re-tune brief and draft prompts once evals exist; add event tracking to v0.1 flows; separate the demo from the beta (beta project with anonymous sign-in disabled) | 2 |
| **Total** | | **31.5** |

**v1.1: 9.5 d of build.** F40 (4) · F41 (3) · F42 (1) · meeting-notes eval set and action-item gate (1.5). Plus the J3 E2E tests.

### 7.4 Hours and weeks (10 h/week)
| Release | Build (with 15% contingency) | Non-build | Total | Weeks | Calendar |
|---|---|---|---|---|---|
| **v0.1 demo** | 450.8 h | 24 h: RFCs for the AI provider and infrastructure (OQ-3, OQ-14) 16 h; 3 × 1-hour marketer interviews 8 h | **≈ 475 h** | **≈ 48** | Weeks 1–48; **public at the end of week 48** |
| **v1.0 beta** | 289.8 h | 92 h: remaining interviews and wireframe reviews using the demo 40 h; data RFC (OQ-4) 8 h; recruitment 24 h; closed alpha 20 h | **≈ 382 h** | **≈ 38** | Weeks 48–86; **beta launch in week 87** |
| **Through beta launch** | 740.6 h | 116 h | **≈ 857 h** | **≈ 86** | |
| **v1.1 meeting notes** | 87.4 h | About 3 h/week of beta operations runs alongside, leaving about 7 h/week | ≈ 87 h | ≈ 13 | **Around beta week 13** (≈ calendar week 99) |
| **Go/no-go review** | | | | | **After v1.1 has been live for 4 weeks: around beta week 17** (≈ calendar week 103) |

The two-release plan takes about 4 weeks longer through beta launch than the single-release plan (82 weeks). The extra time comes from the demo work (F64) and the v0.1 rework. In return, v0.1 is public around week 48.

**Sensitivity:** at 15 h/week, v0.1 takes ≈ 32 weeks and the beta launches around week 58. At 20 h/week, ≈ 24 weeks and around week 43.

### 7.5 Phase plan
| Phase | Weeks | Hours | Contents |
|---|---|---|---|
| **v0.1** | | | |
| A0 Decisions | 1–2 | 16 | RFCs OQ-3 (provider, no-training terms) and OQ-14 (infrastructure limits, anonymous sign-in, keep-alive); **set up separate development and demo provider projects with hard limits ($15/month and $10/month)** |
| A0.5 UI design | 2–3 (before A2 build work) | 16 | .pen designs for the v0.1 surfaces in `designs/nexus-v0.1.pen`, from the four plans in `docs/plans/ui/`. Note: added 2026-12-17; these hours are not yet in the 7.4 totals or the week ranges below, so re-plan at checkpoint 1 |
| A1 Interviews | **2–6** (interleaved with A2) | 8 | **3 × 1-hour interviews with freelance marketers.** Must finish before F17 and F29 start (≈ week 26 and ≈ week 29); in this plan they end by week 6 |
| A2 Setup | 2–9 | 64 | F62 (repo, CI, Supabase, Vercel, migrations), F1 magic link (owner), F5 schema and RLS with CI tests. **Checkpoint 1 at the end of A2 (≈ week 9)** |
| A3 Prospects and tone | 9–15 | 64 | F15, F16, F19, F18, F21, F22 |
| A4 AI platform and import | 15–29 | 133 | F25, F26, F28, F53, F54, F55, F17. **Checkpoint 2 at the end of A4 (≈ week 29)** |
| A5 Research brief | 29–36 | 74 | F29, F30, F31 |
| A6 Drafts | 36–41 | 51 | F34, F35, F36 |
| A7 Pipeline and activity | 41–46 | 46 | F45, F46, F47, F48 |
| A8 Demo and launch | 46–48 | 18 | F64. **Pre-launch task: verify the $10/month demo spend limit and the "Demo limit reached, try again later" message.** v0.1 readiness checklist (PRD 11.4); demo goes public |
| **v1.0** | | | |
| B1 Discovery round 2 | 48–53 | 56 | Remaining interviews and wireframe reviews of new screens, using the v0.1 demo; data RFC OQ-4; start of recruitment |
| B2 Access, compliance, onboarding | 53–61 | 78 | F1 Google OAuth, F2, F3, F4, F9, F10, F11, F12 |
| B3 Trust, quality, pipeline extras | 61–68 | 69 | F27 evals, F23 checker logic, F32, F37, F38, v0.1 rework |
| B4 Data control and operations | 68–75 | 74 | F6, F7, F8 and runbook, F58, F59, F51 stalled SQL, F60, F61 |
| B5 Hardening | 75–84 | 85 | F56, F57, E2E suite, security and performance pass, eval gates, recruitment run-up. **Upgrade to Vercel Pro and Supabase Pro at the end and confirm backups** |
| B6 Closed alpha | 84–86 | 20 | 3–5 users; fixes |
| **Beta launch (v1.0)** | **87** | | 10–25 users |
| **v1.1** | Beta weeks 1–13 | 87 | F40, F41, F42, meeting-notes eval set, J3 E2E |

Should features: no buffer is planned. They are built only if a checkpoint shows spare capacity, behind feature flags (F63).

### 7.6 Velocity checkpoints
| Checkpoint | When | What is measured | Action |
|---|---|---|---|
| **1** | **End of phase A2 (≈ week 9)**, right after the first 3 build features: F62, F1 magic link, F5 | (1) **Actual hours worked per week** against 10. (2) Actual against estimated hours for F62, F1 and F5 (7 d = 56 h before contingency) | Re-plan: remaining hours × (actual ÷ estimate) ÷ actual hours per week. Reconfirm the v0.1 and v1.0 weeks |
| **2** | **End of phase A4 (≈ week 29)**, after F25 and F17, the first AI path | Actual against estimate for F25, F26, F28, F53–F55 and F17 (14.5 d = 116 h before contingency) | Rescale the rest of the plan. AI work is the biggest uncertainty, and checkpoint 1 only measures setup work. **Also re-check the budget with real LLM spend** (PRD 10.4): the cap through launch, the beta-operation budget after launch, and whether v1.0 eval runs fit in the $15/month development limit |
| Ongoing | End of each phase | Cumulative hours against plan | Raise early if more than 10% behind |

**Part-time risk:** 10 hours a week in short sessions adds context-switching time that these estimates don't model. Checkpoint 1 is the first measurement.

### 7.7 Hidden dependencies of v0.1 on v1.0 features (resolved)
| v0.1 feature | Depends on | Severity | Resolution (decided 2026-12-16) |
|---|---|---|---|
| F1 sign-in for public visitors | F3 custom SMTP (v1.0) | Blocking | Visitors use **anonymous *Try the demo* sign-in** (F64). Magic link is for the owner only, so the built-in Supabase sender is enough. Verify its limits in OQ-14 |
| Seeded demo account | Isolation between visitors (F5) | Blocking | **A seeded copy per anonymous visitor**, isolated by row-level security, with a **cleanup script** (F64) |
| F17, F29, F34, F35 | F25 generation service | Blocking | F25 moved to v0.1 |
| AI on a public URL | F26 cap, F60 spend control | Cost | F26 moved to v0.1. **Separate hard spend limits in the provider console (demo $10/month, development $15/month)**, set in A0 and verified before launch (F64) |
| F17 paste on a public URL | F28 input limits; F9 data-flow and privacy | Privacy and abuse | F28 moved to v0.1. **"Synthetic data only" notice** (F64). The provider's no-training terms are confirmed in OQ-3 before the demo goes public |
| Visitor sign-in | F4 Terms, F9 Privacy | Compliance | Avoided: anonymous sign-in collects no personal data. F4 and F9 stay in v1.0 |
| F31, F36 | F55 error and retry | Quality | F55 moved to v0.1 |
| F18, F46, F47 | F48 last activity | Functional | F48 moved to v0.1 |
| F62 on free tiers | Supabase free-tier pausing | Availability | **Daily keep-alive cron** (F64) |
| F29, F30, F34 prompts | F27 evals (v1.0) | Rework | 2 d of rework is budgeted in v1.0 |
| F31, F36, F45, F47 | F58 events (v1.0) | Rework | Event tracking is added in v1.0 (within F58's estimate). No metrics come from v0.1 |
| F34, F35 | F37, F38 (v1.0) | Weaker demo | **Accepted:** F37 and F38 stay in v1.0. In v0.1 the first draft can only be saved plainly, Drafted comes from a manual stage change, and follow-ups have no "sent" history |
| F31 brief screen | F32 fact flagging (v1.0) | None | The brief screen leaves room for the flag control |

### 7.8 Other consequences
- **Budget (PRD 10.4, decided 2026-12-16):** separate LLM hard limits, development $15/month and demo $10/month from deployment (fallback: one $20/month limit). The total cap is ≤ $1,000 through the v1.0 beta launch. The ceiling through launch is ≈ $525 (≈ $290 development + ≈ $90 demo LLM + $30 domain + ≈ $115 for paid plans and alpha), leaving ≈ $475 of headroom.
  - **Not covered by the cap:** running the beta from launch to the go/no-go review (≈ 4 months) could cost up to ≈ $315/month, or ≈ $1,240 in total.
  - That budget, the beta production key's limit, and whether v1.0 eval runs fit in the $15/month development limit are decided at the checkpoint-2 re-check.
- **Validation risk:** only 3 interviews happen before v0.1 is built. Most user validation happens in B1, using the demo. Findings may force rework in v1.0 that this plan does not budget for.
- **Staleness:** by v1.0, the market evidence, competitors, model choice and pricing (OQ-3) and library versions (AI SDK) will need re-verification. That happens in B1.

---

## 8. PRD Requirement Coverage

### 8.1 Must requirements → features
All **55 Must FRs** in `PRD.md` v1.7 (48 original plus FR-V1–FR-V7 for the demo) are mapped to at least one Must feature. By release: **v0.1 = 34** (28 original + FR-V1–FR-V6), **v1.0 = 15** (14 original + FR-V7). FR-A1 is split across v0.1 and v1.0 and counted in both, **v1.1 = 7** (FR-M1–M5, FR-M7a, FR-M8).

| FR | Requirement (short) | Feature(s) | Release |
|---|---|---|---|
| FR-A1 | Magic link + Google OAuth, no passwords | F1 | v0.1 (magic link, owner) + v1.0 (Google, beta users) |
| FR-A2 | RLS on every table, CI-tested | F5 | v0.1 |
| FR-A3 | Export all data as ZIP (JSON + CSV) | F6 | v1.0 |
| FR-A4 | Delete prospect; delete account and data | F7, F8 | v1.0 |
| FR-A5 | Invite-only allowlist, waitlist message | F2 | v1.0 |
| FR-A6 | Custom SMTP provider with SPF/DKIM | F3 (also used by F12) | v1.0 |
| FR-A7 | Accept Terms and Privacy, record version | F4 (pages in F9) | v1.0 |
| FR-O1 | Baseline question at first sign-in | F10 | v1.0 |
| FR-O2 | Empty states on list and record | F11 | v1.0 |
| FR-O3 | In-app feedback form, emailed to operator | F12 | v1.0 |
| FR-P1 | Manual prospect creation | F15 | v0.1 |
| FR-P2 | Paste import with AI parse and review form | F17 | v0.1 |
| FR-P3 | Company website and details | F16 | v0.1 |
| FR-P4 | List with search, stage filter, sort | F18 (grouping in F46) | v0.1 |
| FR-P5 | Edit prospect fields; paste edits don't change briefs | F19 | v0.1 |
| FR-T1 | One tone profile per user | F21 | v0.1 |
| FR-T2 | Default tone and non-blocking prompt | F22 | v0.1 |
| FR-R1 | Brief from user input only | F29 | v0.1 |
| FR-R2 | Verified vs inferred, server-checked | F30 | v0.1 |
| FR-R3 | Fixed "no recent signals" line; "From your notes" label | F29 | v0.1 |
| FR-R4 | Edit, save, discard, regenerate, replace brief | F31 | v0.1 |
| FR-R5 | No outbound fetches or model tools | F29, F25 | v0.1 |
| FR-R6 | Flag a fact as wrong | F32 | v1.0 |
| FR-D1 | First-touch draft | F34 | v0.1 |
| FR-D3 | Follow-up draft from the activity list | F35 | v0.1 |
| FR-D4 | Edit, save, discard, regenerate, copy | F36 | v0.1 |
| FR-D5 | Log as sent, offer Contacted | F38 | v1.0 |
| FR-D6 | Save & mark Drafted / Save only | F37 | v1.0 |
| FR-M1 | Paste meeting notes (≤ 30,000 characters) | F40 (limit in F28) | v1.1 |
| FR-M2 | Summary ≤ 120 words | F40 | v1.1 |
| FR-M3 | Follow-up draft from notes | F40 | v1.1 |
| FR-M4 | Action items with owner and grounded due date | F40 (editable due date in F41) | v1.1 |
| FR-M5 | Risks and objections | F40 | v1.1 |
| FR-M7a | Per-item accept, edit, discard; *Save selected* | F41 | v1.1 |
| FR-M8 | Mark action items done or reopen | F42 | v1.1 |
| FR-L1 | Fixed stages; Won/Lost reopenable | F45 | v0.1 |
| FR-L2 | Manual stage change from row and record, logged | F45, F46 | v0.1 |
| FR-L5 | Log replies and notes; reverse-chronological list | F47 | v0.1 |
| FR-L6 | `last_activity_at` on sales actions | F48 | v0.1 |
| FR-U1 | Distinct "Suggested" state | F53 | v0.1 |
| FR-U2 | Nothing stored without explicit Save | F53 | v0.1 |
| FR-U3 | Regenerate never overwrites without Replace | F53, F31, F36 | v0.1 |
| FR-U4 | Mobile-responsive (≥ 360 px) | F56 | v1.0 |
| FR-U5 | Clear error and retry; no data corruption | F55 | v0.1 |
| FR-U6 | Plain-text AI output | F54 | v0.1 |
| FR-U7 | Remaining daily generations shown | F26 | v0.1 |
| FR-C3 | First-party `events` table | F58 | v1.0 |
| FR-C4 | Daily generation cap | F26 | v0.1 |
| FR-V1 | Anonymous *Try the demo* sign-in; magic link for the owner only | F64, F1 | v0.1 |
| FR-V2 | Per-visitor seeded copy of synthetic demo data | F64 | v0.1 |
| FR-V3 | "Synthetic data only" notice on every page and paste field | F64 | v0.1 |
| FR-V4 | Cleanup script for anonymous demo users older than 7 days | F64 | v0.1 |
| FR-V5 | Daily keep-alive cron for the free-tier demo project | F64 | v0.1 |
| FR-V6 | Separate hard LLM spend limits: demo $10/month and development $15/month (fallback: one $20/month limit); "Demo limit reached, try again later" when the demo limit is hit | F64 (and F60) | v0.1 |
| FR-V7 | Demo and beta run as separate deployments and projects; anonymous sign-in disabled in beta production | F62, F64 | v1.0 |

### 8.2 Should and Could requirements → features
| FR | Pri | Feature |
|---|---|---|
| FR-O4 | S | F13 |
| FR-P6 | S | F20 |
| FR-T3 | S | F23 (checker logic built as Must work) |
| FR-T4 | S | F24 |
| FR-R7 | S | F33 |
| FR-D2 | S | F39 |
| FR-M6 | S | F43 (v1.1) |
| FR-M7b | S | F44 (v1.1) |
| FR-L3 | S | F49 |
| FR-L4 | S | F50 |
| FR-C1 | S | F51 (stalled SQL built as Must work) |
| FR-C2 | C | F52 |

### 8.3 Must features not derived from a single FR
These come from NFRs, the technical requirements or the release plan. They do not appear in 8.1 as a primary mapping, but the beta gates (PRD 11.4) depend on them:

| Feature | PRD source |
|---|---|
| F9 Legal pages and data-flow document | NFR Compliance and Third-party data; Gate 5 |
| F25 Generation service | 7.1, 7.3; NFR AI failure handling and Reliability |
| F27 Eval harness | 11.1; NFR AI quality; Gate 3 |
| F28 Input limits and prompt-injection defenses | 7.3 |
| F57 Accessibility | NFR Accessibility |
| F59 Generation logging and metrics view | NFR Observability; 8.2 |
| F60 Cost and spend alerts | NFR Cost |
| F61 Error monitoring | NFR Observability and Privacy |
| F62 Environments, migrations and CI | 11.2; NFR Security |
