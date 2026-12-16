# RFC-026: Public demo access

## Summary
This RFC adds everything the v0.1 public demo needs on top of the core loop (F64):
- a public landing page with **Try the demo**, which creates a Supabase **anonymous** session behind a CAPTCHA
- a per-visitor **seeded copy** of synthetic data
- the **synthetic-data notice** on every page and next to every paste field
- a **daily keep-alive cron**
- the operator **cleanup script** for anonymous users older than 7 days (owner decision C6: a script, not a cron)
- demo configuration: its own LLM key with a $10/month hard limit, a lower daily cap, and `DEMO_MODE`

It ends with the pre-launch checks and the v0.1 readiness gates.

## Features Addressed
- F64 — Public demo access (anonymous, seeded, synthetic) (Must, v0.1)

## Dependencies
- **Requires:** RFC-001 (demo workspace and limit), RFC-002 (retention), RFC-003 (CAPTCHA, keys, cron, cleanup decision C6), RFC-005 (environments, owner-only magic link), RFC-006 (RLS incl. anonymous), RFC-014 (cap), RFC-016, RFC-020, RFC-023, RFC-025 (the flows and content the seed covers), RFC-024 (stages)
- **Enables:** v0.1 release

## Estimated Effort
18.4 h: F64 (2 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
None. **There is no seed function in the database** (owner decision, 2026-12-16). The seed must exist only in the demo environment, never in the beta database, and migrations are shared by every environment. So the seed lives in app code that runs only when `DEMO_MODE` is true. It writes through the visitor's own session, under the same RLS policies and grants as any user write.

**How seeding stays safe without a single Postgres function:**
- **Deterministic IDs.** Every seeded row gets a UUIDv5 derived from `(auth user id, seed key)`, for example `prospect:lena-ortiz` or `artifact:lena-ortiz:brief`. `src/lib/deterministic-uuid.ts` implements it with `node:crypto` SHA-1 (RFC 9562 §5.5), so there is no new dependency.
- **Completion marker.** The tone profile is written **last**. If it exists, the workspace is seeded.
- **Idempotent retry.** If the marker is missing, the seed first deletes any prospects with the seeded IDs (artifacts and activities cascade), then inserts again. Only rows with seed-derived IDs are ever deleted. Prospects the visitor created themselves are never touched.
- **On failure** part-way, the action deletes the rows of that attempt by their known IDs and returns an error with Retry.

This is a deliberate exception to CLAUDE.md §5 "Multi-row writes … run in one Postgres function". The alternative, a database function, would put a demo-only object into the beta schema. The deterministic-ID reset gives the same guarantee for this one-off write: no partial seed survives a retry.

- **Seeded relative timestamps:** the payload holds `days_ago` offsets. The seed computes the dates on the server with date-fns (UTC), so a fresh seed always looks recent. `last_activity_at` follows from the RFC-008 triggers, with the latest event per prospect inserted last.
- **Stages are inserted directly** on seeded prospects, with matching `stage_change` activities. This is historical state, not a stage change, so `change_stage` (RFC-024) isn't used. It needs no extra privilege: the same insert grants as RFC-006.

### API Surface

```ts
// src/features/demo/seed-data.ts: typed, 100% synthetic, validated against the real schemas in tests
export const DEMO_SEED: DemoSeedPayload;   // a tone profile and 5 prospects: New, Drafted, Contacted, Replied, Meeting

// src/lib/deterministic-uuid.ts: pure (node:crypto only), 100% branch coverage
export function uuidV5(name: string, namespace: string): string;

// src/features/demo/seed.ts: server-only; called only from startDemoAction and retrySeedAction
import "server-only";
export async function seedDemoWorkspace(supabase: ServerClient, userId: string, now: Date): Promise<Result<{ seeded: boolean }>>;
// 1) tone profile exists → { seeded: false }
// 2) delete prospects where id in (seeded prospect ids)   — cascade; only seed-derived ids
// 3) insert prospects → artifacts → activities (bulk, one request each), then the tone profile (marker)
// 4) any failure → delete prospects where id in (seeded ids), return { ok: false, code: "internal_error" }

// src/features/demo/schemas.ts
export const startDemoSchema = z.object({ captchaToken: z.string().min(1) });

// src/features/demo/actions.ts
export async function startDemoAction(input: z.infer<typeof startDemoSchema>): Promise<Result<{ redirectTo: "/prospects" }>>;
// 1) DEMO_MODE must be true, else not_found
// 2) supabase.auth.signInAnonymously({ options: { captchaToken } }) via the server client (sets cookies)
// 3) seedDemoWorkspace(supabase, user.id, new Date())
// 4) return; the client navigates

export async function retrySeedAction(): Promise<Result<{ redirectTo: "/prospects" }>>;
// DEMO_MODE only; the current user must be anonymous (is_anonymous claim); runs seedDemoWorkspace again

// src/app/api/cron/keep-alive/route.ts
export async function GET(req: Request): Promise<Response>;
// Authorization must equal `Bearer ${CRON_SECRET}` (constant-time compare) → 401 otherwise.
// Calls rpc keep_alive() (RFC-005) with the publishable-key client and no user session; returns 204.
```

```jsonc
// vercel.json (adds)
{ "crons": [{ "path": "/api/cron/keep-alive", "schedule": "0 6 * * *" }] }   // daily [Assumes RFC-003 recommendation]
```

```ts
// scripts/demo-cleanup.ts (run: pnpm demo:cleanup -- --dry-run | --yes; tsx; reads .env.demo.local)
// Uses SUPABASE_URL + SUPABASE_SECRET_KEY (operator machine only) [Assumes RFC-003 recommendation]
// 1) page through auth.admin.listUsers(); select users with is_anonymous && created_at < now - 7 days
// 2) print: total users, anonymous users, eligible
// 3) unless --dry-run: auth.admin.deleteUser(id) for each (cascade removes all rows); continue on failure, collect ids
// 4) verify: re-list → eligible remaining (expect 0); count rows in prospects/artifacts/activities/generations/
//    tone_profiles/generation_cap_locks for deleted ids (expect 0)
// 5) exit code 1 if any failure or non-zero verification count
```

`package.json` script: `"demo:cleanup": "tsx --env-file=.env.demo.local scripts/demo-cleanup.ts"`. This is cross-platform and works in PowerShell (CLAUDE.md §1).
- `.env.demo.local` (git-ignored, operator machine only) holds the **demo** project's URL and secret key. `.env.local` points at local development.
- The script prints the target project's host first, and a real run requires `--yes`.
- **Cadence (owner decision, 2026-12-16):** run manually **once a week**, so demo data lives at most about 14 days. The secret key is never stored in GitHub or Vercel.
- `--env-file` forwarding is a "Verify at implementation" item.

**Environment variables** (all in `env.ts`):

| Variable | Production (demo) | Preview | Local |
|---|---|---|---|
| `DEMO_MODE` | `true` | `true` (staging tests the demo) | `true` |
| `GENERATION_DAILY_CAP` | `10` [Assumes RFC-003 recommendation] | `50` | `50` |
| `CRON_SECRET` | random secret | not set (preview has no cron) | not set |
| `LLM_API_KEY` | demo workspace key only [Assumes RFC-001 recommendation] | dev key | dev key |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | set [Assumes RFC-003 recommendation] | set | Turnstile test key |

The Turnstile secret is configured in Supabase Auth settings, not in the app. Supabase verifies the token.

### Key Implementation Details
- **Landing page** (`src/app/(public)/page.tsx`, replacing RFC-005's redirect):
  - Product name and a short description of the core loop
  - The three principles (suggest, never act; never sends email; facts checked against your own input)
  - The notice
  - **Try the demo** with the Turnstile widget
  - A small "Owner sign-in" link to `/sign-in`
  - Signed-in users are redirected to `/prospects`
- **CAPTCHA** [Assumes RFC-003 recommendation]:
  - Turnstile is loaded by a small client component that injects Cloudflare's script. No new npm dependency.
  - The CSP (RFC-004) adds `https://challenges.cloudflare.com` to `script-src` and `frame-src`.
  - Because Supabase CAPTCHA applies to all sign-ins, the owner's `MagicLinkForm` (RFC-005) also renders the widget and sends `captchaToken`.
- **Synthetic-data notice:**
  - `DemoNotice` is rendered in the root layout on every page when `DEMO_MODE` is true: exactly "Demo: use synthetic data only. Do not paste real people's information." It is persistent (not dismissible) and has `role="note"`.
  - `DemoPasteNotice` repeats the same copy next to every paste field: profile paste (RFC-016), profile-paste edit (RFC-008), company details and notes (RFC-007, RFC-008), and the reply/note body (RFC-025).
- **Seed content** (`DEMO_SEED`): about 5 synthetic prospects across New, Drafted, Contacted, Replied and Meeting.
  - Invented names and companies (for example "Lena Ortiz, Northwind Bakery"). Real people and real companies are never used (CLAUDE.md §1 product rule; PRD 11.1 eval data rule applies in spirit).
  - Each has a synthetic `profile_paste`.
  - Briefs where **every verified quote appears verbatim in the seeded input**. A unit test runs `groundFacts` over the seed to guarantee it.
  - A saved first-touch draft on Drafted and later stages.
  - Follow-ups and replies on Replied and Meeting.
  - Stage-change activities consistent with the stages.
  - A tone profile.
  - The seed is validated in tests against `briefContentSchema`, `draftContentSchema`, `prospectFieldsSchema`, `toneProfileSchema` and `logActivitySchema`.
- **Anonymous users in the app:** they carry the `authenticated` role, so every screen works. Their header shows "Demo session" and a **End demo** button (sign-out) with a confirmation: "End this demo session? Your demo data can't be recovered afterwards."
- **Demo limit:** with `DEMO_MODE`, provider quota errors map to "Demo limit reached, try again later" (RFC-011, RFC-015). Saved demo data stays usable because saves don't call the model.
- **No events, no analytics** (PRD 3.5).

### UI Components
- `src/app/(public)/page.tsx`
- `features/demo/components/try-demo-button.tsx` (client; Turnstile and action)
- `components/layout/demo-notice.tsx`
- `components/layout/demo-paste-notice.tsx`
- `components/turnstile/turnstile-widget.tsx` (client)
- Header variant for anonymous sessions
- States:
  - Try demo: idle; verifying (CAPTCHA); starting ("Setting up your demo…"); error (CAPTCHA failed or rate-limited: "Couldn't start the demo. Try again in a minute.")
  - Seeding failure: the session exists but the seed failed, so show "Your demo data couldn't be created. Try again." with Retry, which calls the idempotent seed again
- Accessibility: the CAPTCHA widget's iframe has a title; there is a keyboard path; the notice is read before the main content.
- Mobile: notice and buttons at 360 px, without horizontal scroll.

## Acceptance Criteria
From F64:
- *Try the demo* on the landing page creates a Supabase **anonymous** session. No email is needed and no personal data is collected.
- Each new anonymous user gets a **seeded copy** of synthetic demo data: a tone profile and about 5 synthetic prospects across stages, with saved briefs, drafts and activities. Seeding is idempotent.
- Visitors never see each other's data. Row-level security keyed to `auth.uid()` (F5) applies to anonymous users, and the RLS tests include an anonymous-user case (RFC-006, plus the seed test here).
- A persistent notice on every page, repeated next to every paste field: **"Demo: use synthetic data only. Do not paste real people's information."**
- Magic-link sign-in works **only for the owner's email**. Public email sign-up is disabled (RFC-005).
- **Cleanup script:** deletes anonymous users older than 7 days, with all their data cascading. It is idempotent and reports how many it deleted. (Operator script, owner decision C6; 7-day demo retention [Assumes RFC-002 recommendation].)
- **Daily keep-alive cron** (Vercel Cron, Hobby plan) runs a lightweight database query so the free Supabase project doesn't pause [Assumes RFC-003 recommendation].
- **Spend limits:** the demo uses its **own LLM provider workspace or API key** with a hard limit of **$10/month**; development uses a separate one with **$15/month** [Assumes RFC-001 recommendation]. **Pre-launch task (blocking):** verify the demo limit, and the message shown when it is reached, before the demo URL is shared.
- When the demo limit is reached, every generation shows **"Demo limit reached, try again later"**, and saved demo data stays usable.
- The generation cap (F26) applies per anonymous visitor, with a lower cap on the demo deployment.
- The demo deployment holds only the demo API key; local, preview and staging hold only the development key.

From PRD 11.4, the **v0.1 release gates** (all required before the URL is shared):
1. All v0.1 Must requirements (PRD 3.5) meet their acceptance criteria. Checked against RFC-004 to RFC-026 and the deferrals approved in C1–C4.
2. RLS CI tests pass for every table, including for anonymous users.
3. Separate hard spend limits for the demo ($10/month) and development ($15/month) are set; the "Demo limit reached, try again later" message is verified (exhaust a test workspace with a $1 limit, record the error shape, confirm the mapping); the generation cap is active.
4. Synthetic-data notice, cleanup script and keep-alive cron are working. The cron ran at least once on production, visible in Vercel cron logs; the cleanup ran once with `--dry-run` and once for real on staging.
5. Provider no-training terms confirmed (RFC-001).
6. No open critical or high-severity bugs.

## Edge Cases and Risks
- **A visitor clears cookies:** they get a new anonymous user and a new seed. The old one is removed by the next cleanup run.
- **A bot creates many sessions:** CAPTCHA plus the rate limit plus the per-session cap of 10; the provider limit is the backstop [Assumes RFC-003 recommendation].
- **A visitor pastes real personal data despite the notice:** accepted risk. Content is never logged (CLAUDE.md §2.9) and is deleted by cleanup.
- **Development usage can't trigger the demo-limit message** with separate workspaces. Under the single $20/month fallback it could (FEATURES F64 edge case).
- **The seed runs twice concurrently** (double-click): the button is disabled while pending. If two runs still overlap, one fails on a primary-key conflict (deterministic IDs) and the other completes. Retry is safe either way, and duplicates are impossible.
- **The visitor creates a prospect between a failed seed and Retry:** it survives, because the reset deletes only seed-derived IDs.
- **The cron secret leaks:** the route only runs `select now()`. Rotate the secret.
- **Cleanup cadence:** weekly by hand, so data lives for 7 days plus up to 7 more until the next run [Assumes RFC-002 recommendation]. A missed week extends this; the runbook (`docs/runbooks/demo-cleanup.md`) lists the weekly check.

## Testing Strategy
- **Unit:**
  - `DEMO_SEED` validates against every content schema
  - Every seeded verified quote passes `groundFacts` against its prospect's fields
  - Seed prospects cover the 5 stages
  - The seed contains no `@` email addresses of real domains (synthetic `example.com` only)
- **Unit:** `uuidV5` against the RFC 9562 test vector; the same inputs always give the same output.
- **Integration (local Supabase, two anonymous users):**
  - `seedDemoWorkspace` inserts the expected counts for the caller only and returns `seeded: false` on the second call
  - A simulated failure after the artifacts insert leaves no seeded rows, and a retry then completes
  - A visitor-created prospect survives a reset
  - Two anonymous users get separate copies and can't see each other's
  - `last_activity_at` is set from the seeded events
- **Schema check:** the migrations contain no seed-related function (a test greps `supabase/migrations` for `seed_demo`).
- **Integration:**
  - `startDemoAction` returns `not_found` when `DEMO_MODE` is false
  - Validation error without a token
  - The keep-alive route returns 401 without the bearer, 401 with a wrong one, and 204 with the right one
- **Script test:** `demo-cleanup` against local Supabase with users backdated through the admin API in setup. Dry run deletes nothing; a real run deletes only eligible anonymous users (not the owner, not recent ones); a second run deletes 0; verification counts are 0.
- **Manual (pre-launch):** the gate checks above, in PowerShell.
- **E2E:** none in v0.1. J7 becomes testable if the owner wants it in v1.0.
- CLAUDE.md §6 "pgTAP … including an anonymous user"; §5 "Operator scripts are idempotent and print verification counts".

> Skill reference: supabase — used for anonymous sign-ins with a `captchaToken`, the Auth CAPTCHA configuration, `auth.admin.listUsers`/`deleteUser` with the secret key in scripts only, and checking current docs for anonymous sign-in limits.
> Skill reference: supabase-postgres-best-practices — used for cascade deletes by primary key and bulk inserts in the seed.
> Skill reference: vercel-react-best-practices — used for keeping the landing page a Server Component with a single client leaf.

## Security Considerations
- The secret key exists only on the operator's machine for `scripts/` (CLAUDE.md §5; RFC-003).
- The cron route requires `Bearer ${CRON_SECRET}` (CLAUDE.md §5).
- CAPTCHA on anonymous sign-in [Assumes RFC-003 recommendation].
- RLS isolates anonymous visitors (CLAUDE.md §2.11).
- One LLM key per deployment (CLAUDE.md §5).
- No content in logs (§2.9).
- The CSP is extended only for Turnstile origins.

## Applicable Development Rules
CLAUDE.md §1 (Windows-safe scripts; no stubs), §2.9–§2.11, §3 (`tsx` for scripts), §4 (`app/(public)`, `features/demo`, `scripts/demo-cleanup.ts`, `app/api/cron`), §5 "Secrets and security" (service role only in `scripts/`; cron bearer; operator scripts idempotent with verification counts; one LLM key per deployment; security headers), §5 "AI generation" (map provider quota errors to `demo_limit_reached`), §6 "Errors and logging" (exact demo copy), §7 "Release gates" (PRD 11.4 v0.1).

## Verify at Implementation
1. Does `tsx` pass `--env-file` through to Node on Windows (PowerShell)? If not, the script calls `process.loadEnvFile(".env.demo.local")` itself and the `package.json` script drops the flag.
2. RFC-006 grants and the RFC-008 triggers must accept explicit `stage`, `stage_changed_at`, `saved_at` and `occurred_at` values on insert. If a trigger overrides them, seeded items show "today" dates instead: acceptable, but update the seed tests.

## Open Questions
None. Resolved 2026-12-16: cleanup runs weekly as a manual script, with no secret key in GitHub; the seed exists only in the demo (app code gated by `DEMO_MODE`, no database function); crons run on demo production only.
