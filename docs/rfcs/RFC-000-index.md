# RFC-000: Index, roadmap and decision dependencies

This index covers the **v0.1 "core loop" public demo**. Sources: PRD.md v1.7, FEATURES.md (2026-12-16), CLAUDE.md. On conflict: PRD > FEATURES > CLAUDE.md. Owner decisions from 2026-12-16 are recorded in the "Conflicts and decisions" section below.

**Status:**
- RFC-001 to RFC-003 are decision RFCs: **pending owner approval**.
- RFC-004 to RFC-026 are feature RFCs. They use the decision RFCs' recommendations as working assumptions, marked inline as `[Assumes RFC-00X recommendation]`.

## 1. Implementation roadmap

| # | RFC | Features | Phase | Hours | Requires |
|---|---|---|---|---|---|
| 001 | [AI provider and model routing](RFC-001-ai-provider-and-model-routing.md) | OQ-3 (decision) | A0 | 8.0 | — |
| 002 | [Data retention, deletion and hosting region](RFC-002-data-retention-deletion-and-hosting-region.md) | OQ-4 (decision) | A0 | 4.0 | — |
| 003 | [Infrastructure limits, keys and demo protection](RFC-003-infrastructure-limits-keys-and-demo-protection.md) | OQ-14 (decision) | A0 | 8.0 | — |
| — | UI design phase (`designs/nexus-v0.1.pen`; plans in `docs/plans/ui/`). Note: added 2026-12-17; not yet in the totals below | All v0.1 surfaces | A0.5 | 16.0 | — |
| 004 | [Repository scaffold and quality toolchain](RFC-004-repository-scaffold-and-quality-toolchain.md) | F62 (part 1) | A2 | 13.8 | 003 |
| 005 | [Environments, migrations and owner sign-in](RFC-005-environments-migrations-and-owner-sign-in.md) | F62 (part 2), F1 (magic link, owner only) | A2 | 23.0 | 002, 003, 004 |
| 006 | [Core schema, RLS and isolation tests](RFC-006-core-schema-rls-and-isolation-tests.md) | F5 | A2 | 27.6 | 005 |
| — | **Checkpoint 1** (FEATURES 7.6) | | end of A2 | | |
| 007 | [Manual prospect creation and input limits](RFC-007-manual-prospect-creation-and-input-limits.md) | F15, F16, F28 (limits) | A3 | 21.4 | 006 |
| 008 | [Prospect record, edit and last activity](RFC-008-prospect-record-edit-and-last-activity.md) | F19, F48 | A3 | 23.0 | 007 |
| 009 | [Prospect list: search, filter, sort](RFC-009-prospect-list-search-filter-sort.md) | F18 | A3 | 13.8 | 006, 008 |
| 010 | [Tone profile](RFC-010-tone-profile.md) | F21 | A3 | 9.2 | 006 |
| 011 | [Generation pipeline core](RFC-011-generation-pipeline-core.md) | F25 (part 1) | A4 | 23.0 | 001, 003, 006 |
| 012 | [Streaming generation route and idempotency](RFC-012-streaming-generation-route-and-idempotency.md) | F25 (part 2) | A4 | 23.0 | 011 |
| 013 | [Suggestion state machine and plain-text output](RFC-013-suggestion-state-machine-and-plain-text-output.md) | F53, F54 | A4 | 23.0 | 008, 012 |
| 014 | [Daily cap and prompt-injection defenses](RFC-014-daily-cap-and-prompt-injection-defenses.md) | F26, F28 (injection) | A4 | 20.0 | 011, 012, 013 |
| 015 | [Error and retry states](RFC-015-error-and-retry-states.md) | F55 | A4 | 13.8 | 012, 013, 014 |
| 016 | [Paste import with AI parse](RFC-016-paste-import-with-ai-parse.md) | F17 | A4 | 27.6 | 001, 007, 011–015 |
| — | **Checkpoint 2** (FEATURES 7.6; re-check budget with real LLM spend) | | end of A4 | | |
| 017 | [Grounding check](RFC-017-grounding-check.md) | F30 | A5 | 18.4 | 006, 011, 012 |
| 018 | [Research brief generation (server)](RFC-018-research-brief-generation-server.md) | F29 (part 1) | A5 | 18.4 | 001, 007, 010, 011, 012, 014, 016, 017 |
| 019 | [Research brief suggestion display](RFC-019-research-brief-suggestion-display.md) | F29 (part 2), F30 (UI) | A5 | 18.4 | 008, 013, 014, 015, 018 |
| 020 | [Brief review: edit, save, regenerate, replace](RFC-020-brief-review-save-regenerate-replace.md) | F31 | A5 | 18.4 | 008, 013, 015, 017, 018, 019 |
| 021 | [First-touch draft and default tone](RFC-021-first-touch-draft-and-default-tone.md) | F34, F22 | A6 | 27.6 | 001, 010, 012–015, 020 |
| 022 | [Follow-up draft generation](RFC-022-follow-up-draft-generation.md) | F35 | A6 | 9.2 | 001, 006, 021 |
| 023 | [Draft editing, copy, save, replace](RFC-023-draft-editing-copy-save-replace.md) | F36 | A6 | 18.4 | 008, 013, 015, 020, 021, 022 |
| 024 | [Stage model and pipeline grouping](RFC-024-stage-model-and-pipeline-grouping.md) | F45, F46 | A7 | 23.0 | 006, 008, 009 |
| 025 | [Activity logging and activity list](RFC-025-activity-logging-and-activity-list.md) | F47 | A7 | 18.4 | 007, 008, 022, 024 |
| 026 | [Public demo access](RFC-026-public-demo-access.md) | F64 | A8 | 18.4 | 001, 002, 003, 005, 006, 014, 016, 020, 023, 024, 025 |

**Totals:**

| Item | Hours |
|---|---|
| Build RFCs 004–026 (FEATURES days × 8 h × 1.15) | **450.8** (matches FEATURES 7.4) |
| Decision RFCs 001–003 | 20.0 |
| A1 interviews (3 × 1 h, no RFC) | 8.0 |
| **v0.1 total** | **≈ 478.8** |

FEATURES 7.4 budgets ≈ 475 h: 16 h for the OQ-3 and OQ-14 RFCs plus 8 h for interviews. The +4 h is RFC-002, because the owner decided the region now. FEATURES places the OQ-4 data RFC (8 h) in v1.0 B1, where the retention timings are re-confirmed, so B1 can shrink by about 4 h.

**RFCs outside the 8–24 h band, accepted at grouping:**
- RFC-006: 27.6 h (F5 is one unit)
- RFC-016: 27.6 h (F17: parse, review and save are one flow)
- RFC-021: 27.6 h (F34 + F22)

**Build order:** follow the numbers. Work that can run in parallel for a single developer, if useful: RFC-010 any time after 006; RFC-017 any time after 012; RFC-024 any time after 009.

## 2. Dependency matrix

Rows depend on columns ("R" means requires, directly). Decision RFCs are columns 001–003.

| RFC | 001 | 002 | 003 | 004 | 005 | 006 | 007 | 008 | 009 | 010 | 011 | 012 | 013 | 014 | 015 | 016 | 017 | 018 | 019 | 020 | 021 | 022 | 023 | 024 | 025 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 004 | | | R | | | | | | | | | | | | | | | | | | | | | | |
| 005 | | R | R | R | | | | | | | | | | | | | | | | | | | | | |
| 006 | | | | | R | | | | | | | | | | | | | | | | | | | | |
| 007 | | | | | | R | | | | | | | | | | | | | | | | | | | |
| 008 | | | | | | | R | | | | | | | | | | | | | | | | | | |
| 009 | | | | | | R | | R | | | | | | | | | | | | | | | | | |
| 010 | | | | | | R | | | | | | | | | | | | | | | | | | | |
| 011 | R | | R | | | R | | | | | | | | | | | | | | | | | | | |
| 012 | | | | | | | | | | | R | | | | | | | | | | | | | | |
| 013 | | | | | | | | R | | | | R | | | | | | | | | | | | | |
| 014 | | | | | | | | | | | R | R | R | | | | | | | | | | | | |
| 015 | | | | | | | | | | | | R | R | R | | | | | | | | | | | |
| 016 | R | | | | | | R | | | | R | R | R | R | R | | | | | | | | | | |
| 017 | | | | | | R | | | | | R | R | | | | | | | | | | | | | |
| 018 | R | | | | | | R | | | R | R | R | | R | | R | R | | | | | | | | |
| 019 | | | | | | | | R | | | | | R | R | R | | | R | | | | | | | |
| 020 | | | | | | | | R | | | | | R | | R | | R | R | R | | | | | | |
| 021 | R | | | | | | | | | R | | R | R | R | R | | | | | R | | | | | |
| 022 | R | | | | | R | | | | | | | | | | | | | | | R | | | | |
| 023 | | | | | | | | R | | | | | R | | R | | | | | R | R | R | | | |
| 024 | | | | | | R | | R | R | | | | | | | | | | | | | | | | |
| 025 | | | | | | | R | R | | | | | | | | | | | | | | R | | R | |
| 026 | R | R | R | | R | R | | | | | | | | R | | R | | | | R | | | R | R | R |

## 3. Phase mapping (FEATURES 7.5)

| Phase | Weeks (FEATURES) | RFCs | Notes |
|---|---|---|---|
| A0 Decisions | 1–2 | 001, 002, 003 | Owner approval needed; see section 7 |
| A1 Interviews | 2–6 | — | 3 × 1 h, done before RFC-016 and RFC-018 start |
| A2 Setup | 2–9 | 004, 005, 006 | Checkpoint 1 at the end |
| A3 Prospects | 9–15 | 007, 008, 009, 010 | **F48 moved here from A7** (decision P2); **F22 moved to A6** (decision P3) |
| A4 AI platform and import | 15–29 | 011–016 | Checkpoint 2 at the end |
| A5 Brief | 29–36 | 017, 018, 019, 020 | F30 built first as a pure function (P6) |
| A6 Drafts | 36–41 | 021, 022, 023 | F22 with F34 (P3); **F35 stays in A6** (decision P4); full follow-up context is verified in RFC-025 |
| A7 Pipeline | 41–46 | 024, 025 | F46 is a group-by mode of F18 |
| A8 Demo | 46–48 | 026 | Pre-launch checks and the PRD 11.4 v0.1 gates |

## 4. Feature coverage (all 27 v0.1 Must features)

| Feature | RFC(s) | | Feature | RFC(s) |
|---|---|---|---|---|
| F1 Magic-link sign-in (owner only in v0.1) | 005 | | F29 Research brief | 018, 019 |
| F5 Schema and RLS | 006 | | F30 Grounding check | 017 (+ UI in 019, storage in 018/020) |
| F15 Manual prospect creation | 007 | | F31 Brief review | 020 |
| F16 Company details | 007 | | F34 First-touch draft | 021 |
| F17 Paste import | 016 | | F35 Follow-up draft | 022 |
| F18 Prospect list | 009 | | F36 Draft edit, copy, save | 023 |
| F19 Prospect record and edit | 008 | | F45 Stage model | 024 |
| F21 Tone profile | 010 | | F46 Pipeline grouping | 024 |
| F22 Default tone | 021 | | F47 Activities | 025 |
| F25 Generation service | 011, 012 | | F48 Last activity | 008 |
| F26 Daily cap | 014 | | F53 Suggested state | 013 |
| F28 Limits and injection | 007 (limits), 014 (injection) | | F54 Plain text | 013 |
| F55 Error and retry | 015 | | F62 Repo, CI, environments | 004, 005 |
| F64 Public demo | 026 | | | |

**Parts of v0.1 Must features deferred by owner decision** (not missing):
- All PRD 8.3 **events**: `prospect_created`, `generation_*`, `artifact_*`, `suggestion_discarded`, `stage_changed`, `activity_logged`, `cap_reached`, and the `dwell_ms` capture (C3). The `generations` row and activities are the v0.1 record.
- **Playwright E2E and axe** (C4; PRD 11.1 starts them in v1.0).
- The **"next open action item"** cell in F46, and any future-release tables (C1, C2).

## 5. Future RFCs (not written now)

**v1.0 invite-only beta. Written when that release starts:**
- F1 (Google sign-in and beta allowlist)
- F2, F3, F4, F6, F7, F8, F9, F10, F11, F12
- F27 evals
- F32 brief flag
- F37 Save & mark Drafted
- F38 Log as sent
- F56, F57, F58, F59, F60, F61
- the logic parts of F23 (banned-phrase post-check) and F51
- the PRD 8.3 events deferred under C3
- Playwright, axe and Sentry
- the B1 re-confirmation of RFC-002's retention and backup timings

**v1.1 meeting notes. Written when that release starts:** F40, F41, F42.

## 6. Should features and out of scope

**Should features: no RFCs.** They are built only if a checkpoint shows spare capacity, behind `FLAG_*` that default to off:
- F13
- F20
- F23 (UI)
- F24
- F33
- F39
- F43
- F44
- F49
- F50
- F51 (UI)
- F63

**Out of scope (never built, scaffolded or prepared):**
- FEATURES section 5, the Won't list W1–W18. This includes sending email to prospects, fetching or enriching external prospect data, web search, and giving the model tools.
- The Could features F14 and F52, which are excluded from v0.1 and v1.0 planning.

## 7. Decision dependencies

If the owner picks a different option in a decision RFC, re-check these feature RFCs. Search for the exact marker text to find each affected place.

### RFC-001: AI provider and model routing (recommended: Anthropic direct; Haiku 5.5 for parse, Sonnet 5.5 otherwise; separate dev and demo workspaces with $15 and $10 monthly limits)

| RFC | What depends on it |
|---|---|
| 011 | `@ai-sdk/anthropic` adapter, `providers.ts` tiers and model IDs, `costs.ts` prices, per-type timeouts, spend-limit error classification (`quota_exhausted` → `demo_limit_reached`), `LLM_API_KEY` per workspace |
| 012 | Per-attempt timeouts that end streams |
| 014 | Per-type input rows assembled from RFC-001's data-flow table; provider limit as the money backstop |
| 016 | Small tier for parse, 20 s timeout, ≤ 10 s p90 measurement |
| 017 | Corpus excludes email, because RFC-001's data flow excludes it |
| 018 | Strong tier, 120 s timeout, brief inputs per the data-flow row, latency targets |
| 021 | Strong tier, 45 s timeout, first-touch inputs |
| 022 | Follow-up inputs, including the C5 amendment |
| 026 | Demo workspace key and $10 limit; the pre-launch spend-limit test |

**If a gateway or another provider is chosen:** only `providers.ts`, `costs.ts`, `provider-errors.ts` and the env key change in code. Re-measure the latency targets and the cost estimates (≈ $1.50 per user per month), and re-check the checkpoint-2 budget.

### RFC-002: Data retention, deletion and hosting region (recommended: Frankfurt `eu-central-1` + Vercel `fra1`; 7-day demo cleanup; no backups in v0.1)

| RFC | What depends on it |
|---|---|
| 005 | Supabase project region and the Vercel function region in project config |
| 026 | 7-day cleanup threshold and its cadence |

**If another region is chosen:** change the project-creation runbook in RFC-005 and the Vercel region setting. No schema or code changes. **If a different retention is chosen:** change one constant in `scripts/demo-cleanup.ts` and the related copy in the RFC.

### RFC-003: Infrastructure limits, keys and demo protection (recommended: `maxDuration` 300 on Hobby; publishable/secret keys; Turnstile CAPTCHA; anonymous rate limit; demo cap 10; daily keep-alive cron; owner-only magic link)

| RFC | What depends on it |
|---|---|
| 004 | Installed-version record location; CSP baseline |
| 005 | Environment matrix (local, preview → staging, production → demo); key names; disabling sign-ups with `shouldCreateUser: false`; deploy workflows |
| 011 | Stale-reservation window derived from `maxDuration` |
| 012 | `maxDuration = 300` on `/api/generate` |
| 014 | `GENERATION_DAILY_CAP=10` on the demo |
| 016 | `maxDuration` on the parse page segment |
| 026 | Turnstile (CSP origins; widget on both demo and owner sign-in), rate limit, keep-alive cron schedule, secret key only in local `scripts/` |

**If Vercel Pro or another host is chosen:** re-check `maxDuration`, the cron frequency and the stale-reservation window. **If CAPTCHA is dropped:** remove the widget and the CSP origins from RFC-026 and RFC-005, and rely on the rate limit and caps.

## 8. Conflicts and decisions (2026-12-16)

| ID | Issue | Decision | Where recorded |
|---|---|---|---|
| P1 | F28 spans limits (A3) and injection (A4) | Split across RFC-007 and RFC-014 | 007, 014 |
| P2 | F48 triggers were needed before A7 for list sorting | F48 moved to A3 | 008 |
| P3 | F22 is used only by drafts | F22 moved to A6 | 021 |
| P4 | F35 needs activities, which are logged in A7 | Keep F35 in A6; it reads the `activities` table (exists since 006); full check in RFC-025 | 022, 025 |
| P5 | F18 needs `last_activity_at` | Uses the schema columns from RFC-006 and the F48 triggers from RFC-008 | 009 |
| P6 | F29 depends on F30 | F30 built first as a pure function | 017 |
| C1 | F46 "next open action item" cell needs v1.1 action items | Not rendered in v0.1 | 024 |
| C2 | Future-release tables (profiles, action_items, fact_flags, events, feedback, beta_allowlist) | Not created in v0.1 | 006 |
| C3 | FEATURES v0.1 ACs name events; PRD 3.5 says no analytics in v0.1 | PRD wins: no events in v0.1 | 007, 011–016, 020, 023–025 |
| C4 | Playwright mentioned for v0.1 | PRD wins: E2E and axe start in v1.0 | 004, all feature RFCs |
| C5 | Follow-up input row lacked stage and prospect identity | Add stage, name, company, role (never email) | 001 data flow, 022 |
| C6 | Demo cleanup: cron vs script | Operator script; cron is keep-alive only | 003, 026 |
| C7 | CLAUDE.md §3 pointed at `docs/rfcs/infrastructure.md` | CLAUDE.md §3 now points to RFC-003 (the only CLAUDE.md change) | CLAUDE.md |

**Open-question decisions (2026-12-16):**

| RFC | Decision |
|---|---|
| 006, 007 | Prospect notes limit 10,000 characters; the other proposed field limits approved |
| 008 | Replace counts as activity (raises `last_activity_at`) |
| 009 | Minimal empty and no-results states approved for v0.1 |
| 010 | Tone field limits approved |
| 011 | 6-minute stale-generation window approved |
| 012 | Use the `@ai-sdk/react` hooks (`useObject`, `useCompletion`), not a custom NDJSON protocol. The hooks support request-ID idempotency (request body) and grounding through a post-stream settle action; the reasons are documented in RFC-012 |
| 013 | No `sessionStorage` persistence; dwell time deferred with the events |
| 014 | `generation_cap_locks` approved; **added to PRD 7.2** |
| 016 | An over-limit parsed field is neither rejected nor truncated: it appears in the review form with a field-level error and must be edited before Save |
| 018 | No tone profile: omit service focus and target customer. The brief fact `kind` field is approved and **added to PRD 7.2** |
| 020 | Editing a saved brief does not update last activity; only Save and Replace do |
| 021 | Partial-profile behaviour approved; the owner reviews the default tone text |
| 023 | Saved follow-ups are read-only in v0.1 |
| 026 | Cleanup runs weekly as a manual script, with no secret key in GitHub. The seed exists only in the demo: app code gated by `DEMO_MODE`, **no database function** (see below) |
| 003 | Crons run on demo production only |

**UI design review decisions (2026-12-22):**

| RFC | Decision |
|---|---|
| 020 | Brief items with item-level `was_edited: true` show an "Edited by you" marker (pencil icon plus text) next to their Verified or Inferred label, in the editor and on the saved card. UI only; the artifact-level "Edited" badge stays |

**Follow-up decisions (2026-12-16):**
- **RFC-026 seed exception approved.** The seed is app code with deterministic IDs and an idempotent reset, not a Postgres function. CLAUDE.md §5 now notes this exception next to the multi-row write rule.
- **PRD 7.3:** the brief output schema now includes `kind` (`facts[{text, source_quote, kind}]`), consistent with PRD 7.2.
- **PRD 7.3 follow-up inputs (C5):** the follow-up draft row now lists "prospect stage and name/company/role (never email)", consistent with RFC-001's data flow and RFC-022.
- **Staging pause accepted:** with crons on demo production only, the free staging project may pause; the owner restores it by hand (RFC-003).
- **Cleanup env file:** the script reads the git-ignored `.env.demo.local` (demo project URL and secret key), prints the target host, and needs `--yes` for a real run (RFC-003, RFC-026).

## 9. Verify at implementation

These are technical facts to check against the installed versions when the RFC is built, not owner decisions. Each RFC lists them in its own "Verify at Implementation" subsection.

| RFC | Item |
|---|---|
| 003 | Vercel runs crons only on the production deployment, so previews never call the keep-alive route |
| 004 | CSP nonces vs `strict-dynamic` with the installed Next 16 |
| 005 | Session refresh in `proxy.ts` vs `middleware.ts` for the installed Next 16 and `@supabase/ssr` |
| 006 | `pg_prove` / `supabase test db` support for `\ir` includes (fallback: helpers in each test file) |
| 012, 013 | `@ai-sdk/react` exports `useObject` and `useCompletion` with `fetch`, `body`, `streamProtocol: "text"`, `onFinish` and `onError`; a custom-`fetch` error reaches `onError` unchanged; an errored stream calls `onError`, not `onFinish` |
| 012 | `streamText` with `Output.object` produces the JSON text `useObject` expects, and the first chunk can be awaited before the response is returned |
| 016 | `maxDuration` on a page segment applies to Server Actions in Next 16 (fallback: a non-streaming `/api/parse` Route Handler) |
| 026 | `tsx --env-file` works on Windows (fallback: `process.loadEnvFile`); inserts can set explicit `stage`, `stage_changed_at`, `saved_at` and `occurred_at` for the seed |

## 10. Remaining open questions

| RFC | Question |
|---|---|
| 001 | Error shape at the Anthropic workspace spend limit (A8 pre-launch test; RFC-011 depends on it); provider retention period; beta workspace |
| 002 | Can Vercel Hobby pin `fra1`; provider retention; B1 re-confirmation of deletion and backup timings |
| 003 | Does disabling sign-ups block anonymous sign-in (RFC-005 depends on it); built-in email limit; Turnstile terms and subprocessor status; real anonymous rate limit |
| 021 | Owner review of the default tone text before merge |
| 022 | Wording of the weaker-context notice (not in the PRD) |
