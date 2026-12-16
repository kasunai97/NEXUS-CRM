# RFC-007: Manual prospect creation and input limits

## Summary
This RFC delivers the first user-facing feature: creating a prospect by hand. That includes the optional company website and free-text company details used later as grounding input. It also delivers the single source of input limits (`src/lib/limits.ts`) with a shared character counter. Every free-text field from now on uses that module and counter, on the client and the server. After this RFC, the owner can add a prospect and land on its record. The full record, with editing, arrives in RFC-008; this RFC ships a read-only record view as the landing target.

## Features Addressed
- F15 — Manual prospect creation (Must, v0.1)
- F16 — Company website and details (Must, v0.1)
- F28 — Input limits and prompt-injection defenses (Must, v0.1). **Limits part only** (phase-plan resolution P1). The injection defenses are in RFC-014.

## Dependencies
- **Requires:** RFC-004, RFC-005 (authenticated shell), RFC-006 (`prospects` table)
- **Enables:** RFC-008, RFC-009, RFC-016 (the paste flow reuses the form and limits), RFC-018 (company details are grounding input), RFC-024, RFC-025

## Estimated Effort
21.4 h: F15 (1.5 d → 13.8 h) + F16 (0.5 d → 4.6 h) + the limits part of F28 (≈ 3 h of its 9.2 h).

## Technical Design

### Data Model Changes
None (`prospects` exists from RFC-006). Empty optional fields are stored as `NULL`, not `''`.

### API Surface

```ts
// src/lib/limits.ts: pure, 100% branch coverage (CLAUDE.md §4, §6)
export const LIMITS = {
  prospectName: 200,
  company: 200,
  role: 200,
  email: 320,
  url: 2_048,
  companyDetails: 10_000,   // FR-P3
  profilePaste: 20_000,     // FR-P2
  prospectNotes: 10_000,    // owner-approved 2026-12-16 (no PRD limit)
  activityBody: 10_000,     // reply or note, FR-L5
  toneField: 2_000,
  bannedPhrase: 100,
  bannedPhrasesCount: 50,
} as const;
export type LimitKey = keyof typeof LIMITS;

/** JS string length (UTF-16 code units), the same function on client and server (F28 edge case). */
export function measure(value: string): number;
export function checkLimit(
  value: string,
  key: LimitKey,
): { ok: true; length: number; max: number } | { ok: false; length: number; max: number; over: number };
```

Meeting notes (30,000) are a v1.1 input and are **not** added (CLAUDE.md §1).

```ts
// src/lib/soft-validation.ts: pure. Warnings, never errors (F15 technical considerations)
export type SoftWarning = { field: "email" | "website" | "linkedin_url"; message: string };
export function softWarnings(input: { email?: string; website?: string; linkedin_url?: string }): SoftWarning[];
```

```ts
// src/features/prospects/schemas.ts: one schema for form and action (CLAUDE.md §3 "Zod 4")
const optionalText = (max: number) =>
  z.string().trim().max(max).transform((v) => (v === "" ? null : v)).nullable().optional();

export const prospectFieldsSchema = z.object({
  name: z.string().trim().min(1, "Name is required").max(LIMITS.prospectName),
  company: optionalText(LIMITS.company),
  role: optionalText(LIMITS.role),
  email: optionalText(LIMITS.email),          // format is a soft warning only
  website: optionalText(LIMITS.url),          // stored only, never fetched (FR-P3)
  linkedin_url: optionalText(LIMITS.url),     // stored only, never fetched (FR-P2, FR-R5)
  company_details: optionalText(LIMITS.companyDetails),
  notes: optionalText(LIMITS.prospectNotes),
});
export type ProspectFields = z.infer<typeof prospectFieldsSchema>;

// src/features/prospects/actions.ts ("use server")
export async function createProspectAction(input: ProspectFields): Promise<Result<{ id: string }>>;
```

Zod's `.max()` uses JS `length`, which matches `measure()`. The action follows CLAUDE.md §5: validate, then `auth.getUser()`, then insert with the user client (RLS), then `revalidatePath("/prospects")`, then return the id. The client navigates to `/prospects/{id}`. Error codes: `validation_error`, `unauthorized`, `internal_error`.

```ts
// src/features/prospects/queries.ts
import "server-only";
export async function getProspect(id: string): Promise<ProspectRecord | null>; // RLS-scoped; null → notFound()
```

### Key Implementation Details
- **Over-limit input is rejected, never truncated:** the server returns `validation_error` with field messages. The client blocks submit and shows the counter in an error state (F28 AC).
- **Soft warnings:** email or URL format problems show an inline, non-blocking warning ("This doesn't look like an email address"). The LinkedIn URL never blocks (F15).
- **`last_activity_at` and `stage`:** database defaults set them (`now()`, `'new'`) (F15 AC).
- **Event `prospect_created`:** out of scope in v0.1 (owner decision C3; PRD 3.5). The v1.0 rework adds it.
- **Duplicate warning (F20)** is a Should feature and isn't built.

### UI Components
- `src/components/form/character-counter.tsx` (client leaf), used by every limited field:
  - Shows `1,234 / 10,000`
  - `id` linked from the field's `aria-describedby` (CLAUDE.md §6)
  - Polite live region announcing only when within 10% of the limit or over it
  - Over-limit state uses text ("2,104 characters over the limit") plus an icon and colour, so it isn't colour alone
- `src/features/prospects/components/prospect-form.tsx` (client leaf, react-hook-form + zod resolver):
  - Fields in order: name*, company, role, email, website, LinkedIn URL, company details (textarea with counter), notes (textarea with counter)
  - Visible labels; "required" marked in text
  - Submit is disabled while submitting
  - On a server error the entered values are kept and a Retry is offered (CLAUDE.md §6 "keep the edits and offer Retry")
- `src/app/(app)/prospects/new/page.tsx`: hosts the form. RFC-016 adds a "Paste profile" tab here.
- `src/app/(app)/prospects/[id]/page.tsx`: **read-only record view** used as the landing target: name, company, role, stage, last activity, and the stored fields as plain text. RFC-008 extends this page with editing and the record layout.
- App header gets an **"Add prospect"** link (44 px target).
- States: submitting, field errors, server error with Retry, success (navigate to the record).
- Responsive: single column at 360 px, no horizontal scroll (CLAUDE.md §6).

## Acceptance Criteria
From F15:
- The form cannot be submitted without a name.
- A new prospect starts in stage **New** with `last_activity_at` set.
- ~~A `prospect_created{method: manual}` event is recorded.~~ **Deferred to v1.0** (owner decision C3: PRD wins, no events in v0.1).
- The user lands on the new prospect record.
- Email and URL formats are validated softly: a warning, never a block over the LinkedIn URL format.
- Character limits are enforced on client and server (F28).
- A LinkedIn URL is stored as a reference only and **never fetched** (FR-P2, FR-R5).

From F16:
- Inputs over 10,000 characters are rejected with a visible counter.
- The website URL is stored only and never fetched.
- Company details are included in the brief's grounding corpus (F30). This is verified in RFC-017 and RFC-018; this RFC stores the field.

From F28 (limits part):
- Limits are enforced on **both client and server**: paste 20,000; company details 10,000; reply or note 10,000 characters. Meeting notes (30,000) are v1.1.
- Over-limit input is rejected with a clear message and a character counter. It is never silently truncated.
- Multi-byte and emoji characters: the limit is a JavaScript string-length check applied the same way on client and server.

Integration criteria:
- `limits.ts` has 100% branch coverage.
- No `fetch` or other network call is made with `website` or `linkedin_url`. A test asserts the action makes no outbound request (global `fetch` spy).

## Edge Cases and Risks
- Emoji and astral characters: JS length counts 2 per emoji. The database `char_length` counts 1, so the database never rejects what the client accepted (RFC-006 note).
- A name of whitespace only is rejected (`trim().min(1)`).
- Pasting 50,000 characters into company details: the counter shows the overage and nothing is truncated.
- Double-submit: the button is disabled while pending. A duplicate prospect is possible on a network retry, which is acceptable (F20 is Should).
- `[id]` for a prospect the user doesn't own: RLS returns null, then `notFound()`. No leak.

## Testing Strategy
- **Unit (Vitest):**
  - `limits.ts`: boundaries at max−1, max, max+1; emoji counting; every key; 100% branches
  - `soft-validation.ts`: valid and invalid email, URL and LinkedIn URL
  - `prospectFieldsSchema`: required name, trimming, empty to null, over-limit
- **Component (Testing Library):** the counter's `aria-describedby` wiring and over-limit text; the form blocks submit without a name.
- **Integration (local Supabase):**
  - `createProspectAction` success: row exists with `stage = 'new'` and `last_activity_at` set
  - Validation error on an over-limit field: nothing inserted
  - Unauthenticated call returns `unauthorized`
  - No outbound fetch
- **E2E:** none in v0.1. J1.1 (manual create) becomes testable for the v1.0 suite.
- CLAUDE.md §6: 100% branch coverage for the input-limit code.

> Skill reference: shadcn — used for Form, Input, Textarea and Button composition, and the form-field accessibility patterns.
> Skill reference: vercel-react-best-practices — used for keeping the form a client leaf under a Server Component page.

## Security Considerations
- Server-side validation of every input with the shared schema (CLAUDE.md §5 "Secrets and security").
- `user_id` comes from `auth.getUser()` and the database default, never from the client.
- URLs are never fetched (CLAUDE.md §2.2).
- Stored text is later rendered as plain text only (CLAUDE.md §2.7 applies to model output; user text is also rendered without HTML).

## Applicable Development Rules
CLAUDE.md §2.2, §4 (`features/prospects/{components,actions.ts,queries.ts,schemas.ts}`; `lib/limits.ts` pure; one component per file), §5 "Actions and errors" (Result), §5 "Secrets and security" (limits defined once, JS length, never truncated), §6 "Testing" (100% branches for limits), §6 "Accessibility" (labels, `aria-describedby`, not colour alone), §6 "Responsive".

## Open Questions
None. Resolved 2026-12-16: the 10,000-character notes limit and the proposed field limits are approved.
