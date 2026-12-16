# RFC-004: Repository scaffold and quality toolchain

## Summary
This RFC creates the Next.js 16 app skeleton and every quality gate later RFCs depend on. That covers TypeScript 6.0.x strict mode, Tailwind 4 and shadcn/ui, ESLint and Prettier, git hooks with Conventional Commits, Vitest with coverage thresholds, Zod-validated environment config, the `Result` type, the logger wrapper, security headers, and a GitHub Actions CI pipeline. It is the first half of F62. It comes first because every later RFC assumes these tools exist and CI is enforcing them. No Supabase or Vercel wiring happens here (that is RFC-005).

## Features Addressed
- F62 — Environments, migrations and CI pipeline (Must, v0.1). **Part 1:** repository, toolchain, CI jobs for lint, typecheck, unit tests and the dependency audit. Part 2 is in RFC-005.

## Dependencies
- **Requires:** RFC-003 (Node and Vercel runtime limits; where installed versions are recorded)
- **Enables:** RFC-005, and indirectly every later RFC

## Estimated Effort
13.8 h: half of F62 (3 d × 8 h × 1.15 = 27.6 h). The setup work splits evenly between toolchain (this RFC) and environments (RFC-005).

## Technical Design

### Data Model Changes
None.

### API Surface
None. Shared types introduced:

```ts
// src/lib/result.ts: closed union; later RFCs add codes (CLAUDE.md §5 "Actions and errors")
export type ErrorCode =
  | "validation_error"
  | "unauthorized"
  | "not_found"
  | "conflict"
  | "internal_error";

export type Result<T> =
  | { ok: true; data: T }
  | { ok: false; error: { code: ErrorCode; message: string } };

export const ok = <T>(data: T): Result<T> => ({ ok: true, data });
export const fail = (code: ErrorCode, message: string): Result<never> => ({
  ok: false,
  error: { code, message },
});
```

```ts
// src/config/env.ts: Zod 4, validated once at import (server side)
import "server-only";
import { z } from "zod";

const serverEnvSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]),
});
export const env = serverEnvSchema.parse(process.env);
```

RFC-005 adds the Supabase variables, RFC-011 the LLM key, RFC-014 `GENERATION_DAILY_CAP`, and RFC-026 `DEMO_MODE` and `CRON_SECRET`. A client-safe `publicEnv` (only `NEXT_PUBLIC_*`) lives in `src/config/public-env.ts`.

```ts
// src/server/logger.ts: the only logging path (CLAUDE.md §6 "Errors and logging")
import "server-only";
type LogFields = Record<string, string | number | boolean | null>; // IDs, codes, durations, counts only
export const logger = {
  info: (event: string, fields?: LogFields) => {/* JSON line to stdout */},
  warn: (event: string, fields?: LogFields) => {/* ... */},
  error: (event: string, fields?: LogFields) => {/* ... */},
};
```

The `LogFields` type allows only flat primitives. A lint rule forbids `console.*` outside `logger.ts`.

### Key Implementation Details
- **Package manager and runtime:** pnpm with a committed lockfile; `"engines": { "node": ">=24 <25" }`; `packageManager` field set. Versions: latest stable of each CLAUDE.md §3 row, except TypeScript pinned to `~6.0`. Exact versions recorded in RFC-003 "Installed versions".
- **TypeScript:** `strict`, `noUncheckedIndexedAccess`, path alias `@/*` → `src/*`.
- **Folders:** create only the ones this RFC uses: `src/app`, `src/lib`, `src/config`, `src/server`, `src/components/ui`. Later RFCs create the rest (no empty scaffolding, CLAUDE.md §1).
- **Tailwind 4:** `@tailwindcss/postcss`; CSS-first `@theme` in `src/app/globals.css`; no `tailwind.config.js`.
- **shadcn/ui:** `pnpm dlx shadcn@latest init`. Add only `button` and `sonner` now. In the generated `components/ui/sonner.tsx`, **remove the `next-themes` import** and don't install it (CLAUDE.md §3).
- **ESLint (flat config):** `eslint-config-next`, typescript-eslint `strict`, `eslint-config-prettier`. Rules:
  - `no-console: error` except in `src/server/logger.ts`
  - `react/no-danger: error` (backs CLAUDE.md §2.7)
  - `@typescript-eslint/no-explicit-any: error`
  - `@typescript-eslint/ban-ts-comment` requiring a description
- **Prettier:** with `prettier-plugin-tailwindcss`.
- **lefthook:** pre-commit runs format (staged), lint and typecheck. commit-msg runs `@commitlint/cli` with `config-conventional`. Scopes are free-form; the feature ID goes in the subject, e.g. `(F30)`.
- **Vitest:**
  - `environment: "jsdom"` for `*.test.tsx`, `node` for the rest
  - `vite-tsconfig-paths`; alias `server-only` to an empty module
  - `@vitest/coverage-v8` with thresholds: **lines ≥ 70%** for `src/lib/**`, `src/server/**` and `src/features/*/actions.ts`. Per-file **100% branch** thresholds are added by the RFCs that create the trust-critical files (RFC-007 `lib/limits.ts`, RFC-014 cap, RFC-017 grounding, RFC-024 stages, RFC-011 and later `input-assembly.ts`)
- **Security headers (`next.config.ts`):**
  - CSP: `default-src 'self'`; `script-src 'self'` with Next.js nonce support; `connect-src 'self' <supabase-url>`; `frame-ancestors 'none'`
  - `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - RFC-026 adds the Turnstile origins [Assumes RFC-003 recommendation]
- **Scripts (`package.json`, cross-platform, CLAUDE.md §1 Windows rule):** `dev`, `build`, `lint`, `typecheck` (`tsc --noEmit`), `format`, `test`, `test:coverage`, `audit` (`pnpm audit --audit-level high`). No `&&` chains, no `rm -rf`; use `rimraf` if a clean step is needed.
- **CI (`.github/workflows/ci.yml`)** on `pull_request`:
  - `actions/checkout@v7`, `pnpm/action-setup@v6`, `actions/setup-node@v7` (Node 24, pnpm cache)
  - `pnpm install --frozen-lockfile`, then `lint`, `typecheck`, `test:coverage`, `audit`
  - The pgTAP and migration jobs come in RFC-005 and RFC-006. Playwright is **not** included in v0.1 (owner decision C4; PRD 11.1)
- **`.env.example`:** committed with every variable name and a comment. `.env.local` stays in `.gitignore`.
- **`README.md`:** only setup commands that work in PowerShell.

### UI Components
- `src/app/layout.tsx`: root layout, `<html lang="en">`, `globals.css`, `<Toaster />`.
- `src/app/page.tsx`: shows the product name only, until RFC-005 adds the redirect logic. It is the scaffold's working page, not a "coming soon" placeholder.

## Acceptance Criteria
From F62 (the parts this RFC owns):
- CI runs on every PR: lint, typecheck, unit tests (Vitest) and the dependency audit. Integration and RLS jobs are added in RFC-005, RFC-006 and RFC-011. Playwright E2E and axe are **out of scope for v0.1** (owner decision C4).
- Secrets live only in environment variables; `.env.example` is committed and `.env.local` is not.

Integration criteria:
- `pnpm lint`, `pnpm typecheck`, `pnpm test` and `pnpm audit` all pass locally in PowerShell and in CI on a clean clone.
- A commit message that isn't a Conventional Commit is rejected by the commit-msg hook.
- `console.log` and `dangerouslySetInnerHTML` in `src/` fail lint.
- Response headers on `/` include the CSP, HSTS, nosniff, Referrer-Policy and `frame-ancestors 'none'`.
- RFC-003 contains the installed-versions table.

## Edge Cases and Risks
- eslint-config-next or typescript-eslint may not accept TypeScript 6.0.x at install time. The pin exists for this; re-check at checkpoint 2 (CLAUDE.md §3).
- A strict CSP can break Next.js inline scripts. Use the documented nonce approach; verify the dev server and production build both render.
- lefthook on Windows: the hooks must call `pnpm` scripts, not shell syntax.

## Testing Strategy
- **Unit:** `result.ts` helpers; `env.ts` rejects missing or invalid variables; the logger outputs JSON and its types reject non-primitive fields (type test).
- **Integration:** none yet.
- **E2E:** none (PRD 11.1: E2E starts in v1.0).
- **Manual:** run each `package.json` script in PowerShell 5.1; check headers with `curl -I` from PowerShell (`curl.exe`).
- CLAUDE.md §6 "Testing": coverage thresholds configured now so later RFCs inherit them.

> Skill reference: vitest — used for coverage-v8 thresholds per glob, jsdom/node environment split and module aliasing.
> Skill reference: shadcn — used for `init`, adding `button` and `sonner`, and the styling rules (semantic tokens, `gap-*`, no `space-*`).
> Skill reference: vercel-react-best-practices — used for `bundle-barrel-imports` (no barrel files) and server-first layout.

## Security Considerations
- Security headers (CLAUDE.md §5 "Secrets and security").
- `pnpm audit` high or critical findings fail CI.
- No secret is placed in a `NEXT_PUBLIC_` variable.
- Lint guards for CLAUDE.md §2.7 (no `dangerouslySetInnerHTML`) and §2.9 (no `console.*`).

## Applicable Development Rules
CLAUDE.md §1 (Windows commands; feature branches; no stubs), §3 (stack, TS pin, Tailwind 4, the shadcn `next-themes` removal, dependency justification), §4 (folder layout, naming, no barrels), §5 "Actions and errors" (`Result`, closed `ErrorCode`), §5 "Secrets and security" (env validation, headers, audit), §6 "Testing" (coverage), §6 "Errors and logging" (logger wrapper, no `console.log`), §7 "Every PR".

## Verify at Implementation
1. CSP nonce versus `strict-dynamic` with Next.js 16: confirm the approach that works with the installed Next version before writing the CSP. Choose the documented one.

## Open Questions
None.
