# RFC-005: Environments, migrations and owner magic-link sign-in

## Summary
This RFC connects the scaffold to real infrastructure:
- local Supabase through the CLI, a staging Supabase project for previews, and a demo Supabase project behind the Vercel production deployment
- a migration pipeline in CI
- the three Supabase clients
- session handling in the App Router
- magic-link sign-in that works **only for the owner's email**, plus sign-out

It is the second half of F62 and the v0.1 part of F1. After it, the owner can sign in on every environment and land on an authenticated (empty) app shell, which every feature RFC builds into.

## Features Addressed
- F62 — Environments, migrations and CI pipeline (Must, v0.1). **Part 2:** environments, migrations and deployment.
- F1 — Passwordless sign-in (Must, v0.1 magic link, owner only. Google OAuth is v1.0 and not covered).

## Dependencies
- **Requires:** RFC-002 (region), RFC-003 (key type, owner-only mechanism, environment matrix), RFC-004
- **Enables:** RFC-006 and every RFC with authenticated screens (RFC-007 onwards)

## Estimated Effort
23.0 h: F62 part 2 (13.8 h) plus F1 magic link (1 d × 8 h × 1.15 = 9.2 h).

## Technical Design

### Data Model Changes
- `supabase init`, with `supabase/config.toml` committed. Auth settings in it: anonymous sign-ins enabled (local), email sign-ups disabled [Assumes RFC-003 recommendation], site URL and redirect URLs for local.
- One migration, `create_keep_alive_function`:

```sql
-- supabase/migrations/<ts>_create_keep_alive_function.sql
create or replace function public.keep_alive()
returns timestamptz
language sql
stable
security invoker
set search_path = ''
as $$ select now() $$;

revoke execute on function public.keep_alive() from public;
grant execute on function public.keep_alive() to anon, authenticated;
```

It is used by RFC-026's keep-alive cron and by this RFC's smoke test of the server client. It reads no table.

### API Surface

```ts
// src/features/auth/schemas.ts
export const magicLinkSchema = z.object({
  email: z.email().max(320),
  captchaToken: z.string().min(1).optional(), // required once RFC-026 turns on CAPTCHA [Assumes RFC-003 recommendation]
});
export type MagicLinkInput = z.infer<typeof magicLinkSchema>;

// src/features/auth/actions.ts ("use server")
export async function requestMagicLinkAction(input: MagicLinkInput): Promise<Result<{ sent: true }>>;
export async function signOutAction(): Promise<void>; // redirects to /sign-in
```

`requestMagicLinkAction` calls `supabase.auth.signInWithOtp({ email, options: { shouldCreateUser: false, emailRedirectTo } })`. A non-owner email gets the **same "check your email" response** as the owner, so the form doesn't reveal which accounts exist. Supabase refuses to create the user [Assumes RFC-003 recommendation].

- **Route Handler** `src/app/(auth)/auth/callback/route.ts`: exchanges the code or token hash for a session and redirects to `/prospects`. On failure it redirects to `/sign-in?error=link_expired`.
- **Supabase clients (`src/server/supabase/`):**
  - `server.ts`: `createServerClient` from `@supabase/ssr` with Next cookies; publishable key; user JWT; RLS applies
  - Browser client: not needed in this RFC, because every auth call is a Server Action. If RFC-026 needs one, it goes in `src/components/supabase/browser-client.ts` (`createBrowserClient`). It can't live in `src/server/` (server-only) or `src/lib/` (pure functions only)
  - The service-role/secret client is **not** created in `src/`. It exists only in `scripts/` (RFC-026) [Assumes RFC-003 recommendation]
- **Session refresh:** Next 16 request interception (`proxy.ts` or `middleware.ts`, whichever the installed Next version uses) refreshes the session cookie. Route protection is not decided there: `(app)/layout.tsx` calls `supabase.auth.getUser()` and redirects to `/sign-in` when there is no user (CLAUDE.md §5: `getUser()`, never a client-sent id).
- **Environment variables** (added to `env.ts` and `public-env.ts`): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` [Assumes RFC-003 recommendation], `NEXT_PUBLIC_SITE_URL`.

### Key Implementation Details
- **Projects** [Assumes RFC-002 recommendation: `eu-central-1`; RFC-003 environment matrix]:
  - `nexus-staging` (Free): previews
  - `nexus-demo` (Free): Vercel production
  - Both have email sign-ups disabled, and the owner user is created once by invite from the dashboard
  - Anonymous sign-ins are enabled on both (used from RFC-026)
- **Owner-only check before building:** run the RFC-003 Q5 verification on staging (sign-ups off → `signInAnonymously()` still works; new-email OTP refused). If anonymous sign-in is blocked, implement RFC-003 fallback B (a "before user created" hook) in this RFC instead.
- **Vercel:**
  - One project; production branch `main`
  - Preview environment variables point at staging; production variables point at the demo project
  - `vercel.json` sets `"regions": ["fra1"]` [Assumes RFC-002 recommendation]
  - Auto-deploy of production on push is **disabled**; the CI workflow deploys after migrating (below)
- **Migration pipeline (`.github/workflows/`):**
  - `ci.yml` (extends RFC-004): a `db` job runs `supabase/setup-cli@v3`, `supabase start` and `supabase db reset` (applies all migrations locally). RFC-006 adds `supabase test db`. A job checks that `supabase gen types typescript --local` matches the committed `src/server/supabase/database.types.ts`.
  - `staging-migrate.yml` on `pull_request` (same-repo branches only, so secrets are never exposed to forks): after `ci` passes, `supabase db push` to staging (F62: "CI applies migrations to staging before merge").
  - `deploy-demo.yml` on `push` to `main`: `supabase db push` to the demo project, **then** `vercel deploy --prod` (F62: production migrations run before the deploy that needs them). Destructive-migration guard: the job fails if a pending migration contains `drop table`, `drop column` or `truncate` unless the PR label `destructive-approved` exists. On the Free plan there is no backup, so the owner confirms data loss is acceptable (synthetic data only).
  - Secrets: `SUPABASE_ACCESS_TOKEN`, project refs and database passwords for staging and demo, `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`.
- **Rollback:** Vercel instant rollback for app code; forward-fix migrations for schema (never edit an applied migration, CLAUDE.md §5 "Database").
- **Local email:** `supabase start` provides a local inbox (Inbucket/Mailpit) for magic links.

### UI Components
- `src/app/(auth)/sign-in/page.tsx` with `MagicLinkForm` (client leaf):
  - shadcn `Form`, `Input`, `Label`, `Button`
  - States: idle; submitting (button disabled, "Sending…"); sent ("Check your email for a sign-in link"); error (generic retry message)
  - `?error=link_expired` shows "This link has expired or was already used. Request a new one." (F1 edge case)
- `src/app/(app)/layout.tsx`: authenticated shell with a header (product name, Sign out button). Nav links are added by the RFCs that create their pages. Skip-to-content link; visible focus.
- `src/app/page.tsx`: redirects signed-in users to `/prospects` and others to `/sign-in`. RFC-026 replaces it with the public landing page.
- Accessibility: the email field has a visible label; errors are linked with `aria-describedby`; touch targets are 44 px or more (CLAUDE.md §6).

## Acceptance Criteria
From F1 (v0.1 scope):
- A user can request a magic link, receive it, and land signed in. In v0.1 this works only for the owner's email (F64 AC: "Magic-link sign-in works only for the owner's email. Public email sign-up is disabled").
- No password field or password-reset flow exists anywhere.
- Sign-out ends the session on that device.
- Auth endpoints are rate-limited (Supabase defaults; custom SMTP limits are v1.0).

From F62 (parts this RFC owns):
- CI applies migrations to staging before merge. Production (demo) migrations run before the deploy that needs them. No destructive migration without a backup check.
- Rollback: Vercel instant rollback for app code; forward-fix migrations for schema.
- The Supabase project and Vercel functions run in the same EU region [Assumes RFC-002 recommendation].
- Secrets live only in Vercel environment variables. The service-role key is server-only (here: not deployed at all).
- v0.1: deploy the demo on free tiers (Vercel Hobby, Supabase Free) with synthetic data only.

Integration criteria:
- A non-owner email submitted on the sign-in form creates no `auth.users` row (checked on staging).
- Generated database types are committed and CI fails when they are stale.
- `keep_alive()` returns a timestamp through the server client in an integration test against local Supabase.

## Edge Cases and Risks
- **Expired or reused link:** clear "request a new one" state (F1).
- **Link opened in a different browser or device:** with the PKCE flow the code exchange fails. Show the same expired-link state with a hint to open it in the browser that requested it. Verify against the installed `@supabase/ssr` defaults.
- **Email scanners pre-clicking the link:** owner-only in v0.1, so accepted. Revisit for beta (F1 edge case, v1.0).
- **Owner email typo in the invite:** fix from the dashboard; no app impact.
- **Staging paused** [Assumes RFC-003 recommendation]: `staging-migrate` fails visibly; restore from the dashboard.
- **Forked PRs** don't run staging migrations (no secrets), by design.
- Google identity linking is v1.0 and not handled here.

## Testing Strategy
- **Unit:** `magicLinkSchema` (valid, invalid, over-long emails).
- **Integration (Vitest, local Supabase):** `requestMagicLinkAction` returns the same `ok` for owner and non-owner emails, and no user is created for the non-owner (checked through the local Auth admin API in the test setup only); `signOutAction` clears cookies; the `(app)` layout redirects when there is no session.
- **Database:** the migration applies cleanly with `supabase db reset` in CI.
- **E2E:** none in v0.1. Journey J0's sign-in step becomes testable for the v1.0 suite.
- **Manual:** full magic-link round trip on local, staging and demo; PowerShell commands documented in README.

> Skill reference: supabase — used for `@supabase/ssr` server and browser clients in Next.js, `getUser()` over `getSession()`, CLI `init`/`start`/`db push`/`gen types`, publishable/secret keys, and verifying against the current changelog before implementing.

## Security Considerations
- No secret key in the app or on Vercel in v0.1 (CLAUDE.md §5).
- Only the URL and publishable key are `NEXT_PUBLIC_` (CLAUDE.md §5; the publishable key replaces the anon key).
- Route protection is based on `auth.getUser()` server-side.
- No account enumeration through the sign-in form.
- Staging-migration secrets are not available to fork PRs.

## Applicable Development Rules
CLAUDE.md §1 (Windows commands; never push or merge; the owner merges to `main`), §2.1 (no prospect email; auth email only), §3 (Supabase packages, CI actions and versions), §4 (`src/server/supabase/`, `(auth)` and `(app)` route groups), §5 "Database" (migrations only, regenerate types), §5 "Secrets and security" (three clients, env validation, one LLM key per deployment), §6 "Accessibility" and "Responsive".

## Verify at Implementation
1. Next 16: is session refresh done in `proxy.ts` or `middleware.ts` for the installed version? Follow the current `@supabase/ssr` guide.

## Open Questions
1. Does disabling sign-ups block anonymous sign-in on the current Supabase version? (RFC-003 open question 1.) This decides between dashboard settings and the before-user-created hook here.
2. Can Vercel Hobby pin `fra1`? (RFC-002 open question 1.)
