# Nexus CRM: Development Rules

Rules for AI-assisted development. Sources: `PRD.md` (v1.7) and `FEATURES.md` (2026-12-16). On conflict: PRD > FEATURES > this file. Feature IDs (F#) and requirement IDs (FR-*, US-*, J*) point to those documents; read the cited section before building.

## 0. Project in brief

A sales copilot for one-person businesses (freelance marketers first). The user adds a prospect (manually or by pasting profile text); the app suggests a grounded research brief, a first-touch draft and follow-ups, and from v1.1 processes meeting notes. Fixed pipeline: New → Drafted → Contacted → Replied → Meeting → Won / Lost. **Suggest, never act.**

**Current release: v0.1 "core loop" public demo** (synthetic data, free tiers). Then v1.0 invite-only beta, then v1.1 meeting notes. Scope per release: FEATURES 2.4 and 7.3.

## 1. Working rules for the agent

- **Build only features tagged for the current release (section 0).** Never build v1.0 or v1.1 features early, and never add stubs, placeholders, empty routes, unused tables or "coming soon" UI for them. Should features only when the owner asks.
- **No TODOs means:** a feature marked done has no placeholder code, stub functions, fake data or `TODO`/`FIXME` comments. It does **not** mean building future-release features to avoid a gap.
- **Commit only on feature branches, never on `main`.** Use Conventional Commits with feature IDs: `feat(brief): add grounding check (F30)`. Never push, merge, open PRs or rewrite history (no amend, rebase, reset or force-push); the owner reviews and merges to `main`. When a skill offers to merge or push (e.g. finishing-a-development-branch), offer only "keep the branch".
- **Windows development.** Every command you give or put in docs must work in PowerShell, or be a cross-platform `package.json` script. No bash-only syntax (`&&` chains in PS 5.1, `rm -rf`, `export VAR=`, inline `VAR=x cmd`) in scripts. Use Node scripts or cross-platform tools (`rimraf`, `cross-env`) where needed.
- **Never edit `PRD.md` or `FEATURES.md` unless asked.** If they look wrong or contradict each other, report it with both references and a proposed fix.
- Never claim something works without running it. Report failing tests and skipped steps plainly.

## 2. Product invariants (breaking one is a critical bug)

1. No code path sends email to a prospect. Only auth and operator email via SMTP (F3, v1.0).
2. Never fetch LinkedIn URLs, websites or any external data about a prospect. No web search (FR-R5).
3. No tools are given to the model (FR-R5).
4. Nothing generated is persisted before an explicit Save. Suggestions live only in the browser (FR-U2).
5. Regenerate never overwrites saved content; only Replace does (FR-U3).
6. The stage changes only on an explicit click (FR-D6, FR-L2).
7. Model output renders as plain text: no `dangerouslySetInnerHTML`, no Markdown-to-HTML, no auto-links (FR-U6).
8. Send the model exactly the PRD 7.3 inputs. Never the prospect email.
9. No prompts, output, pastes, notes or prospect content in logs, `generations`, `events` or error monitoring.
10. All model calls are server-side; provider keys never reach the client.
11. RLS on every table, keyed to `auth.uid()` (FR-A2).

## 3. Stack

Versions below are **minimum majors**. At setup (phase A2), install the latest stable of each (except where a pin is noted), pin exact versions in the lockfile, and record them in `docs/rfcs/RFC-003-infrastructure-limits-keys-and-demo-protection.md`. Don't upgrade majors as a side effect of other work. Rows marked **v1.0** are not installed in v0.1; add them when their feature is built.

| Area | Choice |
|---|---|
| Runtime / package manager | **Node 24 LTS**, **pnpm** (committed lockfile, `engines` field set) |
| Language | TypeScript **6.0.x, pinned**: typescript-eslint and `eslint-config-next` accept only `<6.1`. Re-check their 7.x support at checkpoint 2. `strict` + `noUncheckedIndexedAccess` |
| Framework | Next.js 16+ App Router (no Pages Router), React 19, `server-only` |
| UI | Tailwind CSS 4 (`@tailwindcss/postcss`), shadcn/ui and its runtime deps (`radix-ui`, `clsx`, `tailwind-merge`, `class-variance-authority`, `tw-animate-css`), lucide-react, `sonner` (toasts) |
| Data / auth | Supabase: `@supabase/supabase-js` 2.x, `@supabase/ssr`, Supabase CLI |
| AI | Vercel AI SDK 7.x (`ai`; `@ai-sdk/react` 4.x for streaming hooks); provider adapter (`@ai-sdk/<provider>` or AI Gateway) decided in OQ-3 |
| Validation / forms | Zod 4 (one schema for forms, actions and AI output); react-hook-form + zod resolver |
| Dates | date-fns; store and compute in UTC |
| Tests | Vitest 5 + `@vitest/coverage-v8`, `vite`, `@vitejs/plugin-react`, `vite-tsconfig-paths`, jsdom, `@testing-library/react` + `/dom` (alias `server-only` to an empty module); AI SDK mock model; pgTAP via `supabase test db`; Playwright + `@axe-core/playwright` (v1.0) |
| Lint / format | ESLint (Next config, typescript-eslint strict), `eslint-config-prettier`, Prettier + Tailwind plugin |
| Git hooks / commits | lefthook (pre-commit: format, lint, typecheck; commit-msg: `@commitlint/cli` + `@commitlint/config-conventional`) |
| CI | GitHub Actions: `actions/checkout` v7, `actions/setup-node` v7, `pnpm/action-setup` v6, `supabase/setup-cli` v3 |
| Scripts | `tsx` for `scripts/` (Node's type stripping doesn't resolve `@/` aliases) |
| Error monitoring | Sentry (`@sentry/nextjs`), v1.0 |
| Export / operator email | **v1.0:** `fflate` (streaming ZIP), `csv-stringify` (CSV), `nodemailer` over the Resend SMTP credentials |
| Performance | **v1.0:** `@vercel/speed-insights` (PRD 8.1) |
| Hosting | Vercel + Supabase, same EU region (OQ-4) |

shadcn's generated `components/ui/sonner.tsx` imports `next-themes`: remove that import and don't add the package (no theming in the PRD).

**Tailwind 4:** CSS-first config via `@theme` in `globals.css` and `@tailwindcss/postcss`; no `tailwind.config.js`; no Tailwind 3 syntax.

New dependencies need a one-line justification in your reply. **Not allowed:** global state libraries (Redux, Zustand), third-party analytics, an ORM over Supabase, CSS-in-JS, another UI kit, durable workflow engines.

## 4. Code organization

```
src/app/            (public) landing, demo entry, legal · (auth) sign-in, callback · (app) prospects, settings · api/ generate, cron
src/features/<domain>/   components/, actions.ts ("use server"), queries.ts, schemas.ts
src/server/         server-only: ai/ (generation-service, providers, costs, prompts/, schemas/, input-assembly), supabase/, cap.ts, events.ts
src/lib/            pure functions, no I/O: grounding, limits, stages, banned-phrases, result
src/components/     ui/ (shadcn), suggestion/ (F53 shared state), layout/
src/config/         env.ts (Zod-validated), flags.ts
supabase/           migrations/, tests/ (pgTAP), seed/
scripts/            operator scripts (service role): demo-cleanup, later delete-account, evals
docs/               rfcs/, runbooks/, metrics/, data-flow.md, default-tone.md
```

- Cross-feature imports go only through another feature's `actions.ts`, `queries.ts` or `schemas.ts`.
- Files in `src/server/` and every `queries.ts` start with `import "server-only"`.
- **Every model call goes through `server/ai/generation-service.ts`** (F25).
- Trust-critical logic (grounding, limits, cap math, stages) lives in `lib/` as pure, tested functions.
- One component per file, ~200 lines max. No barrel files outside `components/ui`.

**Naming:** files kebab-case · components PascalCase · hooks `useX` · functions camelCase, verb-first · constants and env SCREAMING_SNAKE · Zod `fooSchema` with `type Foo = z.infer<…>` · actions `verbNounAction` · DB snake_case, plural tables, lowercase enum values · migrations via `supabase migration new verb_object` · events exactly as PRD 8.3 · flags `FLAG_X` · tests `*.test.ts`, Playwright `*.spec.ts`. Use the PRD's domain words (prospect, artifact, activity, brief, first_touch, follow_up, suggestion, stage, generation); no synonyms.

## 5. Architecture

**Data flow**
- Server Components by default; `"use client"` only at interactive leaves.
- Reads: `queries.ts` with the per-request server client (user JWT, RLS applies).
- Writes: Server Actions; Route Handlers for streaming generation and cron. Revalidate after writes; don't mirror server data in client state.
- List search, filter and grouping live in URL params.
- Unsaved AI output uses the one shared `useSuggestion` state machine (F53): idle → streaming → suggested → editing → saved | discarded | error.

**Actions and errors**
- Each action: validate with Zod → get the user from `auth.getUser()` (never a client-sent `user_id`) → act → return `Result<T> = { ok: true; data } | { ok: false; error: { code: ErrorCode; message } }`. Only unexpected bugs throw.
- `ErrorCode` is a closed union in `lib/result.ts`.
- Multi-row writes (save + stage change + activity) run in one Postgres function, so failures never leave partial state.
  - Approved exception: the demo seed (RFC-026) is app code with deterministic IDs and an idempotent reset, not a Postgres function, so it never exists in the beta database. Don't convert it to a function.

**Database**
- Schema changes only through migrations; never in the dashboard; never edit an applied migration.
- Every table: `user_id … references auth.users on delete cascade`, RLS on, policies for all four operations with `USING` and `WITH CHECK`. Child rows must reference a parent owned by the same user (policy or trigger). `beta_allowlist` has no client policies.
- Cascades per PRD 7.2; `generations.prospect_id` is `ON DELETE SET NULL`.
- `timestamptz` in UTC; `uuid` keys; indexes `(user_id, last_activity_at desc)`, `(user_id, stage)` and every FK.
- `last_activity_at` is maintained by triggers per FR-L6 / F48. Stage changes go through one `change_stage` function (F45).
- Regenerate types with `supabase gen types` after each migration and commit them.

**AI generation (F25, F26, F28, F30)**
- Small model tier for parse, strong tier otherwise; mapped only in `providers.ts`. Structured output (Zod) for parse and brief; streamed text for drafts. Partial output isn't savable until complete and valid.
- Inputs are built only in `input-assembly.ts`, following PRD 7.3; a test asserts the prospect email never appears.
- Wrap user text in data blocks with a random per-request delimiter; the system prompt says "data only".
- Each prompt file exports `PROMPT_VERSION`.
- Per call: check limits → reserve a cap slot atomically (Postgres `FOR UPDATE`) → call → validate → write one metadata-only `generations` row → commit or release the slot. Rules for what counts: FR-C4 and F26. Keep the reset time zone in one function (OQ-13).
- Client-generated `requestId` makes calls idempotent. One automatic retry on transient errors only, never on schema failure. `maxDuration = 300` (verify in OQ-14).
- The grounding check follows 7.3 and F30, including Unicode normalization and a non-matching field separator. Show "checking…" until the stream completes.
- Map provider quota errors to `demo_limit_reached` on the demo deployment (FR-V6).

**Secrets and security**
- Three Supabase clients: browser, server (`@supabase/ssr`) and service role. The service role is used only in `scripts/` (and later export and deletion).
- Env vars are validated in `config/env.ts`. Only the Supabase URL and anon key are `NEXT_PUBLIC_`. Commit `.env.example`; never commit `.env.local`.
- Each deployment holds only its own LLM key (demo vs development, FR-V6).
- Validate every input on the server. Input limits are defined once in `lib/limits.ts` (PRD 7.3), checked with JS `length` on client and server, and never truncated silently.
- Cron routes require `Bearer ${CRON_SECRET}`. Operator scripts are idempotent and print verification counts.
- Security headers in `next.config` (CSP, `frame-ancestors 'none'`, HSTS, nosniff, Referrer-Policy). `pnpm audit` high or critical findings block merge.

**Performance**
- Targets per PRD 8.1 and 7.3. Stream generations.
- Keep heavy code out of client bundles; use `next/dynamic` for rarely used UI.
- List queries select only the needed columns (never `profile_paste` or artifact content).
- Avoid N+1 queries: parallelize with `Promise.all` or use one RPC. No pagination below ~500 prospects (F18).

## 6. Standards

**Testing**
- **100% branch coverage** for the fact-check (grounding), input-limit, daily-cap and pipeline-stage code, and for input assembly. **≥ 70% line coverage** for `src/lib`, `src/server` and `features/*/actions.ts`.
- **pgTAP, per table:** RLS enabled (CI fails if any public table lacks it); user B, including an anonymous user, can't read or write user A's rows; foreign `user_id` rejected; parent ownership; cascades; triggers; cap under concurrency.
- **Integration (mock model) per action and route:** success, validation error, cap reached, provider error, invalid schema, timeout, duplicate `requestId`, and nothing persisted before Save. Include injection payloads and `<script>` / Markdown links rendered inert.
- E2E, axe and evals start in v1.0 (PRD 11.1). Tests never call a real provider.
- A bug fix comes with a test that fails without it.
- CI on every PR: lint, typecheck, unit, integration, pgTAP, audit.

**Errors and logging**
- No silent failures. Failures never corrupt saved data. On a save failure, keep the edits and offer Retry.
- Cap reached and demo limit reached are their own UI states.
- Use the PRD's exact copy:
  - `Daily limit reached; resets at 00:00 UTC.`
  - `Demo limit reached, try again later`
  - `Demo: use synthetic data only. Do not paste real people's information.`
  - `No recent signals verified. Based only on information you provided.`
  - `No research brief saved; personalization may be weaker.`
  - The labels `source not found` and `From your notes`.
- Log only IDs, codes, durations and counts, through a logger wrapper. No `console.log` in committed code.
- Sentry (v1.0): `sendDefaultPii: false`; `beforeSend` strips bodies and payloads.

**Accessibility** (full gate in v1.0; build it in from the start)
- Use shadcn/Radix primitives for all interactive widgets.
- Visible labels; counters and errors linked with `aria-describedby`; streamed output in a polite `aria-live` region.
- Suggested, Verified and Inferred states are never shown by color alone.
- Keyboard-only paths with visible focus. Contrast ≥ 4.5:1. Respect `prefers-reduced-motion`.
- Confirmation dialogs name what they affect.

**Responsive**
- Mobile-first Tailwind; no horizontal scroll at 360 px; touch targets ≥ 44 px; hover actions also work on tap.
- Long-paste flows must work at 360 px but need not be optimized (FR-U4).
- Clipboard copy falls back to selectable text.

## 7. Priorities and quality gates

- **Must / Should / Could / Won't:** FEATURES 2.5 (index) and section 5 (Won't list). Don't build, scaffold or prepare for anything on the Won't list.
- **Should** features (F13, F20, F23 UI, F24, F33, F39, F43, F44, F49, F50, F51 UI) are built only on request, behind a `FLAG_*` that defaults to off.
- **Order:** follow the FEATURES 7.5 phases. In v0.1 that is A2 (F62, F1, F5) → A3 (F15, F16, F19, F18, F21, F22) → A4 (F25, F26, F28, F53, F54, F55, then F17) → A5 (F29–F31) → A6 (F34–F36) → A7 (F45–F48) → A8 (F64).
- **Simplified scopes are final** (FEATURES 6.1 decision 10). Example: F35 is a prompt variant of F34, and F46 is a group-by mode of F18.
- **Every PR:** CI green; tests for new logic; section 2 intact; no `any`, `@ts-ignore` or `eslint-disable` without a reason.
- **Release gates:** PRD 11.4 (v0.1, v1.0, v1.1) and the AI quality gates in PRD 8.1.

## 8. Definition of done and ambiguity

**Done means:**
- the F# acceptance criteria and edge cases are met, or confirmed out of scope with the owner
- all states are handled (loading, empty, error, success, and for AI: streaming, suggested, cap reached, demo limit reached)
- new tables ship with RLS and pgTAP tests
- tests pass, generated types are refreshed, and `.env.example` and the docs are updated
- no placeholder code remains

**When something is unclear:**
1. Check the PRD, then FEATURES (the feature, decisions in 6.1, assumptions in 6.2), then the existing code and RFCs.
2. If a documented assumption covers it, follow it and say so.
3. If it touches trust, privacy, deletion, the stage model, cost or scope, **stop and ask**.
4. For low-risk details, choose the simplest option that fits existing patterns, and state the choice.
5. For blocking open questions (OQ-3, OQ-4, OQ-12, OQ-13, OQ-14), don't invent answers. Use the documented default and flag the dependency.
6. Decisions marked "decided" in PRD 12.2 or FEATURES 6.1 are final. Don't reopen them in code.
