# RFC-003: Infrastructure limits, keys and demo protection (decision, OQ-14)

| | |
|---|---|
| **Type** | Decision RFC (this is "the infrastructure RFC" named in PRD 7.1, 7.4, FEATURES F3, F25, F60, F64, and CLAUDE.md §3) |
| **Resolves** | PRD 12.3 OQ-14; FEATURES 7.7 (built-in email for the owner, keep-alive) |
| **Phase** | A0 (weeks 1–2) |
| **Estimated effort** | 8 h |
| **Blocks** | RFC-004, RFC-005, RFC-011, RFC-012, RFC-014, RFC-026 |
| **Status** | **Decision:** pending owner approval |

## Questions

1. **Function duration:** what is the maximum function duration on Vercel Hobby (build and demo) and Pro (beta production from about week 84)? Does `maxDuration = 300` hold (PRD 12.2 "Long-running jobs")?
2. **Free-tier limits:** Supabase Free (pausing, backups, project count, database size); Vercel Hobby (cron, commercial use); Resend Free (v1.0).
3. **Supabase keys:** legacy `anon`/`service_role` keys, or the newer publishable/secret keys?
4. **Demo protection:** CAPTCHA on anonymous demo sign-in? The PRD's default answer is yes, unless another way protects the $10/month demo budget from bots.
5. **Owner-only magic link:** how do we make sure magic link works only for the owner while anonymous sign-in stays open (FR-V1)? What are the built-in email limits?
6. **Keep-alive and cleanup:** how do they run? (Owner decision C6, 2026-12-16: **the demo cleanup stays an operator script; the cron is keep-alive only.**)

## Facts gathered (2026-12-16)

| Fact | Source | Status |
|---|---|---|
| Vercel Hobby: function max duration **300 s** with Fluid compute. Pro: 300 s default, configurable to 800 s | Vercel Hobby plan docs; `claude-research.md` | Verified in docs |
| Vercel Hobby cron jobs: **at most once per day**; more frequent expressions fail deployment. Cron Jobs are being migrated to "Schedules" (beta), which may allow every 15 min | Vercel cron docs | Verified. The Schedules details are beta, so verify before relying on them |
| Vercel crons run only on **production** deployments | Vercel cron docs (not re-checked) | **Verify before deciding** |
| Vercel Hobby is for non-commercial use | PRD 7.4 | The demo is a portfolio project with no paying users. **Verify before deciding** against the current Hobby terms |
| Supabase Free: paused after **7 days of low activity**; **2 active projects** max; **no automatic backups**; 500 MB database per project | Supabase docs and pricing | Verified |
| Supabase: publishable key (`sb_publishable_…`) replaces `anon`; secret key (`sb_secret_…`) replaces `service_role`. Legacy keys are deprecated, with an end date given as "end of 2026" on one page and "early 2027" on another | Supabase API-keys docs and changelog | Verified that the keys exist. Cutoff date unconfirmed |
| Supabase anonymous sign-ins: rate-limited **30 per hour per IP** by default (configurable). CAPTCHA (hCaptcha or Cloudflare Turnstile) is built into Supabase Auth and also applies to anonymous sign-in | Supabase rate-limit and CAPTCHA docs | Verified in docs. A GitHub issue reports the rate-limit setting not being enforced, so test it on the project |
| Supabase "Allow new users to sign up" and the "Anonymous sign-ins" toggle are separate settings | Supabase general-configuration docs | Whether disabling sign-ups also blocks anonymous sign-ins is **not documented**. **Verify before deciding** with a test call |
| Supabase built-in email sender: low hourly limit, not for production | PRD FR-A6 | Exact number: **verify before deciding** (owner-only use, so even a few per hour is enough) |
| Resend Free: **100 emails/day, 3,000/month** (v1.0, F3) | Resend docs | Verified |

## Q1: Function duration

**Recommendation:** keep `export const maxDuration = 300` on the generation route (RFC-012) and on any Server Action that calls the model (RFC-016). 300 s is the Hobby cap and the Pro default, and our longest p90 target (brief, 60 s) leaves wide headroom. Per-attempt provider timeouts (RFC-001) stay well below 300 s, including one retry.

## Q2: Environments and free-tier fit

| Environment | Vercel | Supabase project | LLM key (RFC-001) | Anonymous sign-in | Magic link |
|---|---|---|---|---|---|
| Local | `pnpm dev` | Supabase CLI (`supabase start`) | Dev workspace key | On (to test the demo) | Owner, via Inbucket/Mailpit (local) |
| Preview (per PR) | Vercel preview deployment | **staging** (Free, `eu-central-1`) | Dev workspace key | On | Owner only |
| Demo (v0.1 "production") | Vercel production deployment | **demo** (Free, `eu-central-1`) | **Demo workspace key only** | On, with CAPTCHA | Owner only |

- **One Vercel project.** Production environment variables point at the demo Supabase project and the demo LLM key. Preview variables point at staging and the dev key. Each deployment holds only its own LLM key (CLAUDE.md §5, FR-V6).
- **Supabase Free allows 2 active projects:** staging and demo. The v1.0 beta project is created in B5 on Pro (FEATURES F62).
- **Pausing:** the demo stays awake through the keep-alive cron (Q6). Staging gets no keep-alive. If staging pauses, the owner restores it from the dashboard. A paused staging project fails the CI migration step loudly, so it can't fail silently.
- **Backups:** none on Free. Accepted, because both projects hold synthetic data only (PRD 10.4 rule).

## Q3: Supabase key type

| Option | Pros | Cons |
|---|---|---|
| **A. Publishable/secret keys** | The current model; legacy keys are being deprecated around the time v0.1 ships; the secret key can be rotated without rotating the JWT secret | Docs and examples are mixed while the migration runs |
| B. Legacy `anon`/`service_role` | Many examples use them | Forced migration within months; restored paused projects may lose legacy keys |

**Recommendation: A.**

| Variable | Exposure | Used by |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Client | Browser and server clients |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Client (replaces the anon key named in CLAUDE.md §5) | Browser and server clients |
| `SUPABASE_SECRET_KEY` | **Never deployed to Vercel in v0.1.** Present only on the operator's machine, in the git-ignored `.env.demo.local` (demo project), for `scripts/` | Demo cleanup script (CLAUDE.md §5: service role only in `scripts/`) |

## Q4: Demo protection against bots

Threat: a script creates many anonymous sessions, each with its own daily cap, and drains the $10 demo budget. RFC-001 estimates one session can spend up to ≈ $2–3.65 per day at the default cap of 50.

| Option | Protects budget | Cost | UX | Notes |
|---|---|---|---|---|
| **A. Cloudflare Turnstile CAPTCHA on anonymous sign-in** (Supabase built-in) | Strong against scripted sign-ups | Free (verify current Turnstile free terms) | Usually invisible | Applies to every Supabase Auth sign-in in the project, so the owner's magic-link form must also send a token. Adds Cloudflare as a third party; CSP must allow `challenges.cloudflare.com` |
| B. hCaptcha | Strong | Free tier (verify) | More visible challenges | Same integration |
| C. Rate limits only (anonymous sign-ins per IP) | Weak: IP rotation is cheap | Free | None | Keep as a second layer whatever is chosen |
| D. Lower demo cap only | Limits each session, not the number of sessions | Free | Fewer tries per visitor | Keep as a second layer |
| E. Provider hard limit only | Caps the loss at $10/month but lets a bot take the demo offline | Free | Demo shows "Demo limit reached" | Always on (FR-V6), as the backstop |

**Recommendation: A + C + D + E together.**
- Turnstile on anonymous sign-in (and therefore on the owner's magic link).
- Anonymous sign-in rate limit lowered from 30 to **10 per hour per IP**. Verify it is enforced (known issue).
- **`GENERATION_DAILY_CAP=10` on the demo deployment.** At most ≈ $0.40–0.75 per session per day. A visitor can still try the whole loop: parse, brief, draft, follow-up, a few regenerates.
- The provider workspace limit of $10/month as the backstop.

Third party to add: Cloudflare Turnstile. It goes in PRD 7.4 and the CSP (RFC-026). The PRD says a CAPTCHA provider "is then listed in 7.4", which is the owner's edit.

## Q5: Owner-only magic link on a project with anonymous sign-ins

| Option | How | Risk |
|---|---|---|
| **A. Disable "Allow new users to sign up"; keep the Anonymous provider on; pre-create the owner user; client calls `signInWithOtp` with `shouldCreateUser: false`** | Dashboard settings plus one-time owner invite | Must be verified that turning sign-ups off does not also block anonymous sign-in (not documented) |
| B. A "before user created" Auth hook that allows anonymous users and the owner's email only | Postgres hook function | More moving parts; the same mechanism F2 needs in v1.0 anyway |
| C. Server-side allowlist check before calling `signInWithOtp` | App code only | Doesn't stop direct calls to the Auth API, so email sign-up stays open. **Rejected** |

**Recommendation: A, with B as the fallback** if the verification test shows anonymous sign-in is blocked when sign-ups are disabled. Verification (pre-implementation check in RFC-005):
1. Turn sign-ups off.
2. Call `signInAnonymously()` and expect success.
3. Call `signInWithOtp` for a new email and expect refusal.

Built-in email limits are enough, because only the owner receives magic links (FEATURES 7.7).

## Q6: Keep-alive cron and cleanup (C6 decided)

- **Keep-alive (cron):** `vercel.json` cron, once a day, calls `GET /api/cron/keep-alive`. The route requires `Authorization: Bearer ${CRON_SECRET}` (CLAUDE.md §5) and runs one cheap query through the publishable-key server client (an RPC returning `now()`). It doesn't touch user data and doesn't use the secret key. Once a day fits Hobby, and the 7-day pause window leaves wide margin.
- **Cleanup (operator script, not cron), decided C6:** `scripts/demo-cleanup.ts`, run by the owner with `pnpm demo:cleanup`, using `SUPABASE_SECRET_KEY` from the git-ignored `.env.demo.local` on the operator's machine. It deletes anonymous users older than 7 days (cascade), is idempotent, and prints counts (RFC-026). **Decided 2026-12-16:** it runs manually **once a week**, and the secret key is never stored in GitHub or Vercel.
- **Crons (decided 2026-12-16):** run on **demo production only**. Previews and staging have no cron. Consequence: the free staging Supabase project can pause after 7 days without activity. The `staging-migrate` workflow (RFC-005) touches it on every merge, and the owner restores it from the dashboard if it has paused.

## Q7: Resend (v1.0, recorded for F3)

100/day and 3,000/month covers 25 beta users' magic links and operator emails by a wide margin (estimate: < 10/day). Re-check in B2 when F3 is built.

## Installed versions

CLAUDE.md §3 (as updated on 2026-12-16) says pinned versions are recorded in this RFC. RFC-004 adds the version table below this heading at setup (phase A2), and later major upgrades update it.

## Risks

| Risk | Mitigation |
|---|---|
| Sign-ups off also disables anonymous sign-in | Verification step in Q5; fallback B |
| The Turnstile requirement breaks the owner's magic-link form | The form includes the widget; tested in RFC-005 and RFC-026 |
| Vercel Cron behaviour changes (Schedules migration) | Daily frequency is the minimum we need; re-check at A8 |
| The legacy-key cutoff happens mid-build | Option A avoids it |
| Staging pauses during a long break | CI fails loudly; restore from the dashboard |
| Bots get past CAPTCHA | The provider hard limit caps the loss at $10/month; the demo shows "Demo limit reached, try again later" |

## Verify at implementation

1. Vercel runs crons only on the production deployment (owner decision, 2026-12-16: crons run on demo production only), so previews never call the keep-alive route.

## Open questions

1. Does disabling "Allow new users to sign up" block `signInAnonymously()`? (Decides Q5 A or B.)
2. Exact built-in email sender limit (owner magic links only).
3. Turnstile's current free-tier terms, and whether it counts as a subprocessor (it sees IP and browser signals, no account data).
4. Is the anonymous sign-in rate limit actually enforced at 10 per hour per IP? (Test on the demo project.)

**Decision:** pending owner approval
