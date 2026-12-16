# RFC-015: Error and retry states

## Summary
This RFC gives every generation and every save one consistent failure experience:
- a clear message
- a **Retry** that reuses the request ID, so it stays idempotent
- separate states for "Daily limit reached" and "Demo limit reached"
- a guarantee that failures never touch saved data or lose the user's edits

It finishes the shared AI-platform UX before the first real generation flow (paste parse, RFC-016) is built on it.

## Features Addressed
- F55 — Error and retry states (Must, v0.1)

## Dependencies
- **Requires:** RFC-012 (pre-stream error responses and the settle action), RFC-013 (state machine `RETRY` and `SAVE_FAILED`), RFC-014 (cap state)
- **Enables:** RFC-016, RFC-019, RFC-020, RFC-021, RFC-023

## Estimated Effort
13.8 h: F55 (1.5 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
None.

### API Surface

```ts
// src/lib/error-messages.ts: pure; every ErrorCode maps to user copy and a UI treatment
export type ErrorTreatment = "retry" | "cap_reached" | "demo_limit" | "in_progress" | "fix_input" | "sign_in";
export function describeError(code: ErrorCode): { message: string; treatment: ErrorTreatment };
```

| ErrorCode | Message (user-facing) | Treatment |
|---|---|---|
| `provider_error`, `invalid_output`, `internal_error` | "Generation failed. Your saved content is unchanged." | `retry` |
| `timeout` | "This took too long and was stopped. Your saved content is unchanged." | `retry` |
| `cap_reached` | "Daily limit reached; resets at 00:00 UTC." (exact PRD copy) | `cap_reached` |
| `demo_limit_reached` | "Demo limit reached, try again later" (exact PRD copy) | `demo_limit` |
| `duplicate_request` | "Still working on your last request…" | `in_progress` |
| `validation_error` | Field-specific message | `fix_input` |
| `unauthorized` | "Your session ended. Sign in again." | `sign_in` |
| `not_found` | "This prospect no longer exists." | `retry` hidden; link to the list |
| `conflict` | "This was changed elsewhere. Reload to see the latest version." | `retry` |
| network failure (fetch throws, no code) | Treated as `provider_error` | `retry` |

`describeError` is exhaustive over the closed union, so the compiler fails when a code is added without copy. Later RFCs that add codes (`replace_required` in RFC-020) add rows.

### Key Implementation Details
- **Retry semantics:** `RETRY` in the reducer (RFC-013) re-runs `start` with the **same** `requestId`.
  - After `error` or `timeout`, the server's `begin_generation` returns `retry` and re-reserves (RFC-011, RFC-014). The failed attempt never counted.
  - If the earlier attempt is still running (for example the connection dropped but the server continues), the server answers `409 duplicate_request`. The UI shows the `in_progress` message and offers Retry again after a short delay (5 s).
- **Saved content is never touched by a failure:** generation failures change only the browser state; nothing is written (CLAUDE.md §2.4). Save failures (network or database) keep `value` and `wasEdited`, show an inline alert in the panel with **Retry save**, and leave the existing saved artifact as it was. The save functions in RFC-020 and RFC-023 are single transactions.
- **Demo limit:** the generate buttons stay enabled, because the limit may lift. Each attempt shows the message and doesn't use the user's cap: the failed call is finished as `error` with `demo_limit_reached`. Saved demo data stays usable (FR-V6).
- **Page-level errors:** `error.tsx` boundaries in `(app)/prospects` and `(app)/prospects/[id]` with a Retry (`reset()`) and no technical details. `not-found.tsx` for missing prospects.
- **Logging:** failures are logged by the server with codes only (RFC-011). The client doesn't log content anywhere.
- **Where codes come from:** errors before any content arrive as JSON and are read by the custom `fetch` (`GenerationHttpError`). Errors after content has started are taken from the settle action, which reads the `generations` row (RFC-012). Either way the user sees the exact treatment below, for example the timeout message.
- **Partial results are never saved:** when a stream fails after partial content, the panel clears the partial preview, shows the error and offers Retry. The partial is never promoted to `value` (RFC-013).

### UI Components
- `components/suggestion/generation-error.tsx`:
  - `role="alert"`, message, **Retry** button
  - Focus moves to the alert when it appears
- `components/suggestion/save-error.tsx`: inline alert inside the panel with **Retry save**; the edits stay in place.
- `components/suggestion/demo-limit-notice.tsx`: shows exactly "Demo limit reached, try again later".
- Cap-reached reuses RFC-014's notice.
- All of these are text plus an icon, never colour alone, and keyboard-reachable.

## Acceptance Criteria
From F55:
- Generation failure or timeout shows an error with *Retry*. Earlier saved content is unchanged, and no partial result is saved.
- Failed attempts don't count against the cap.
- Retries reuse the request ID (idempotent).
- Save failures (network or database) keep the user's edits in the browser and offer a retry.
- Cap-reached is shown as its own state (F26), not as a generic error.

From FR-V6 and F64 (UI part):
- When the demo limit is reached, every generation shows "Demo limit reached, try again later", and saved demo data stays usable.

Integration criteria:
- Every `ErrorCode` has user copy (compile-time exhaustiveness).
- A retry after a timeout produces exactly one `generations` row with the final outcome, not two.

## Edge Cases and Risks
- **Retry spam:** the Retry button is disabled while a retry is in flight.
- **Offline device:** a fetch failure becomes a generic retryable error; the browser's own offline signals aren't used.
- **Session expired mid-flow:** `unauthorized` shows the sign-in prompt. The unsaved suggestion is lost on navigation to sign-in; the guard (RFC-013) still asks first.
- **Demo limit during a save:** saves don't call the model, so they still work (FR-V6).

## Testing Strategy
- **Unit:** `describeError` for every code (exhaustive table test).
- **Component:**
  - The error alert receives focus and calls `retry` with the same `requestId`
  - `SaveError` keeps the edited value after Retry fails again
  - The demo and cap notices show exact copy
- **Integration (mock model, local Supabase):**
  - Timeout, then Retry with the same request ID, then success: one row with `ok`; remaining drops by 1, not 2
  - Provider error, then retry
  - `duplicate_request` while in flight
  - Simulated save database error leaves the existing artifact unchanged (with RFC-020 and RFC-023 when they exist; here with a test save function)
- **E2E:** none in v0.1. The J1 error paths become testable in v1.0.

> Skill reference: web-design-guidelines — used to review the alert focus management, the `role="alert"` usage and the button states.
> Skill reference: shadcn — used for the Alert and Button components.

## Security Considerations
- Error messages never echo model output, inputs or internal details.
- Codes only in logs (CLAUDE.md §2.9, §6).

## Applicable Development Rules
CLAUDE.md §2.4, §2.5, §5 "Actions and errors" (closed `ErrorCode`; only bugs throw), §5 "AI generation" (`requestId` idempotency; demo-limit mapping), §6 "Errors and logging" (no silent failures; save failure keeps edits plus Retry; cap and demo limit as their own states; exact copy), §6 "Accessibility".

## Open Questions
None.
