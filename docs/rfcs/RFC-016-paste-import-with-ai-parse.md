# RFC-016: Paste import with AI parse and review form

## Summary
This RFC delivers the first end-to-end AI flow. The user pastes profile text (and/or a LinkedIn URL) and clicks **Parse**. The small model fills a **review form** the user corrects, and only **Save** creates the prospect, with the raw paste stored as the grounding source for briefs. It exercises the whole AI platform from RFC-011 to RFC-015: structured output, cap, injection wrapping, the Suggested state, and errors. **Checkpoint 2** follows this RFC.

## Features Addressed
- F17 — Paste import with AI parse and review form (Must, v0.1)

## Dependencies
- **Requires:** RFC-007 (form fields, limits, create action), RFC-011, RFC-012 (shared generation types), RFC-013, RFC-014, RFC-015; RFC-001 (small model tier)
- **Enables:** RFC-018 (`profile_paste` as brief input), RFC-026 (demo visitors create prospects from synthetic pastes)

## Estimated Effort
27.6 h: F17 (3 d × 8 h × 1.15). This is above the 24 h band, as flagged at grouping: parse, review and save are one flow.

## Technical Design

### Data Model Changes
None. `prospects.profile_paste` exists (RFC-006).

### API Surface

```ts
// src/features/prospects/schemas.ts (extends RFC-007)
export const parseRequestSchema = z.object({
  requestId: z.uuid(),
  paste: z.string().max(LIMITS.profilePaste).refine((v) => v.trim().length > 0, "Paste the profile text"),
});

// The model's output schema (structured output, small tier) [Assumes RFC-001 recommendation].
// Deliberately WITHOUT field limits (owner decision 2026-12-16): an over-limit value is neither rejected nor
// truncated. It is shown in the review form with a field-level error, and prospectCreateSchema blocks Save until
// the user shortens it. Output size is bounded by the model call's max output tokens (set in parseProfileSpec).
export const parsedProfileSchema = z.object({
  name: z.string().nullable(),
  company: z.string().nullable(),
  role: z.string().nullable(),
  email: z.string().nullable(),
  website: z.string().nullable(),
  linkedin_url: z.string().nullable(),
  company_details: z.string().nullable(),
});
export type ParsedProfile = z.infer<typeof parsedProfileSchema>;

export const prospectCreateSchema = prospectFieldsSchema.extend({
  profile_paste: z.string().max(LIMITS.profilePaste).nullable().optional(),
});

// src/features/prospects/actions.ts
export async function parseProfilePasteAction(
  input: z.infer<typeof parseRequestSchema>,
): Promise<Result<{ generationId: string; parsed: ParsedProfile; remaining: number }>>;
// createProspectAction (RFC-007) now accepts prospectCreateSchema (optional profile_paste).
```

```ts
// src/server/ai/prompts/parse-profile.ts
export const PROMPT_VERSION = "parse-profile@1";
export const PARSE_PROFILE_SYSTEM: string; // DATA_ONLY_PREAMBLE + extraction rules: main subject only,
                                           // null when absent, never invent, copy text verbatim
// src/server/ai/input-assembly.ts (extends RFC-014)
export function assembleParseInput(paste: string): { system: string; prompt: string }; // paste only (RFC-001 data flow)
// src/server/ai/specs.ts
export const parseProfileSpec: GenerationSpec<string, ParsedProfile>; // type "parse", timeout 20 s [Assumes RFC-001 recommendation]
```

The `/prospects/new` page segment sets `export const maxDuration = 300` [Assumes RFC-003 recommendation], because the Server Action runs within it. Verify that segment config applies to Server Actions in the installed Next version.

### Key Implementation Details
- **Flow states** (the `kind: "parse"` suggestion via RFC-013, non-streaming `start`):
  1. **Paste step:** paste textarea (counter 20,000), optional LinkedIn URL field, **Parse** button (a `GenerationButton` with the remaining counter, RFC-014).
  2. **Parsing:** button busy; "Reading the profile…" in a polite live region.
  3. **Review form (Suggested state):** the RFC-007 form fields prefilled from `parsed`, inside a `SuggestionPanel` with the badge "Suggested: review before saving". The paste stays visible (collapsed) and editable. A URL the user typed is kept and takes precedence over a parsed one.
  4. **Save:** `createProspectAction({...fields, profile_paste})`, then navigate to the record.
  5. **Discard:** back to the paste step with the paste kept.
- **URL only (no paste):** no parse call. The URL is kept in the form state. A message shows: "We never open links. Paste the profile text to fill the form, or continue and fill it in by hand." **Continue manually** opens the review form with only `linkedin_url` filled. No network request is ever made to the URL (FR-P2).
- **Over-limit values from the model:** the review form loads `parsed` unchanged, then runs `form.trigger()` so every field over its `LIMITS` value shows its field-level error immediately (character counter in its over-limit state, message linked with `aria-describedby`, for example "Company is 212 characters; the limit is 200. Shorten it to save."). **Save** stays blocked by `prospectCreateSchema` on the client and the server until the user edits it. Nothing is truncated (CLAUDE.md §5 "never truncated silently").
- **Parse failure or empty result** (all fields null): the review form opens with empty fields and the paste kept (F17 AC). Failed parses don't count (RFC-014). Errors use RFC-015 treatments.
- **Email in the paste:** may appear in the parsed `email` field. The model sees the paste because the user supplied it. The prospect email is never sent in later generations (RFC-001 data flow; asserted in RFC-018, RFC-021 and RFC-022 tests).
- **Event `prospect_created{method: paste}`:** deferred to v1.0 (owner decision C3).
- **Guard:** while the review form holds an unsaved parse, `beforeunload` is armed (RFC-013). Link interception is scoped to the record page (A6), so header links here aren't intercepted.
- **The synthetic-data notice next to this paste field** is added by RFC-026 (F64).

### UI Components
- `src/app/(app)/prospects/new/page.tsx` gains tabs (shadcn `Tabs`): **Paste profile** (default) and **Enter manually** (RFC-007 form).
- `features/prospects/components/paste-import.tsx` (client; owns the flow)
- `features/prospects/components/paste-step.tsx`
- `features/prospects/components/review-form.tsx`: reuses the field components from `prospect-form.tsx`
- All model output appears only as input `value`s (plain text by nature) or via `PlainText` (F54).
- Mobile: works at 360 px but isn't optimized (FR-U4, decision A3). The textarea is full width, and the review form is a single column.
- Accessibility: the tabs are keyboard-navigable; focus moves to the review form heading after parse; field errors are linked with `aria-describedby`.

## Acceptance Criteria
From F17:
- *Parse* returns a filled review form (name, company, role and other fields) within **10 s at p90**. Nothing is persisted at this point (except the metadata-only `generations` row).
- *Save* stores the prospect with `profile_paste` and opens the prospect record.
- URL only: the URL is stored (kept in the form and saved with the prospect), the user is asked to paste the profile text, and **no network request is made to the URL**.
- Parse failure or an empty result opens the review form with empty fields and the paste kept, so the user can fill it in by hand.
- The parse counts toward the daily cap (F26). A failed parse doesn't.
- ~~A `prospect_created{method: paste}` event is recorded on save.~~ **Deferred to v1.0** (owner decision C3).
- AI SDK structured output with a Zod schema; the paste is wrapped as delimited data (F28).

From US-1:
- Given a paste of ≤ 20,000 characters, when I click *Parse*, a review form shows within 10 s (p90) and nothing is saved.

Integration criteria:
- Exactly one `generations` row per parse attempt (type `parse`, outcome set; no content).
- The parse call's assembled input contains the paste and nothing else from the database.
- A parsed value longer than its field limit reaches the review form unchanged, with a visible field-level error, and can't be saved until the user shortens it (owner decision, 2026-12-16).

## Edge Cases and Risks
- **A paste in another language:** may work but is untested (A4).
- **A paste with several people's profiles:** the prompt says to parse the main subject; the user corrects the rest.
- **A paste with prompt-injection text:** wrapped as data; output schema-validated; fixtures from RFC-014 run against the parse integration test.
- **The user edits the paste after save:** saved briefs don't change (FR-P5; tested in RFC-020).
- **A parsed value over a field limit:** shown with a field-level error; the user shortens it before saving (owner decision, 2026-12-16). The prompt still asks for values within the limits to make this rare.
- **Latency on a 20k paste:** measure the p90 against the dev workspace with 20 synthetic pastes; record it in this RFC's PR.

## Testing Strategy
- **Unit:** `parsedProfileSchema`; `assembleParseInput` (only the paste; wrapped; preamble present; no other fields).
- **Integration (mock model, local Supabase):**
  - Success
  - Validation error (empty or over-limit paste)
  - Cap reached (mock not called)
  - Provider error
  - Invalid schema
  - Timeout
  - Duplicate `requestId`
  - **Nothing persisted before Save** (no `prospects` row after parse)
  - Save with paste creates one row with `profile_paste`
  - URL-only path makes no fetch (global `fetch` spy)
  - Injection payloads stay inside data blocks
- **Component:** review form prefill; an over-limit parsed value shows its field error on load and blocks Save until edited, with nothing truncated; discard keeps the paste; URL-only message and continue-manually path.
- **Integration (over-limit):** the mock model returns a 250-character `company`, so the parse succeeds with the value intact, and `createProspectAction` rejects it with `validation_error` until it is shortened.
- **Manual:** latency spike (p90 ≤ 10 s) [Assumes RFC-001 recommendation].
- **E2E:** none in v0.1. J1.1–J1.2 become testable in v1.0.

> Skill reference: ai-sdk — used for structured output with a Zod schema and the mock model in tests; verify the API in the installed version.
> Skill reference: shadcn — used for Tabs, Form, Textarea and Card.

## Security Considerations
- CLAUDE.md §2.2 (the URL is never fetched), §2.3, §2.4, §2.7, §2.8 (parse input is only the paste), §2.9 (no paste in logs or the `generations` row).
- Server-side validation and limits.

## Applicable Development Rules
CLAUDE.md §2.2–§2.4, §2.7–§2.10, §4 (prompt file exports `PROMPT_VERSION`; inputs only in `input-assembly.ts`), §5 "AI generation" (small tier for parse; structured output; per-call sequence), §5 "Secrets and security" (limits, never truncated silently), §6 "Testing" (integration matrix incl. nothing persisted before Save and injection payloads), §6 "Responsive" (long-paste flows work at 360 px).

## Verify at Implementation
1. Does `maxDuration` set on the page segment apply to Server Actions invoked from it in the installed Next 16 version? If not, parse moves to a dedicated non-streaming Route Handler (`/api/parse`, same pipeline as RFC-011) with `maxDuration` set there.

## Open Questions
None. Resolved 2026-12-16: over-limit parsed fields are shown with a field-level error and the user edits them before saving.
