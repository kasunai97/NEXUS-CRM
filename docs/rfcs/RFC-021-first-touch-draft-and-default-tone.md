# RFC-021: First-touch draft and default tone

## Summary
This RFC generates the personalized first-touch email: a subject and a short body with one clear ask. It is built from the **saved** brief (if any), the prospect's name, company and role, and the user's tone profile. When there is no tone profile, it uses a **documented default tone** with a dismissible reminder next to the draft controls (F22, moved here from A3 by owner decision P3). The draft streams as text into the shared Suggested panel. Saving, copying and Replace come in RFC-023; the follow-up variant in RFC-022 reuses this pipeline and panel.

## Features Addressed
- F34 — First-touch draft generation (Must, v0.1)
- F22 — Default tone and non-blocking reminder (Must, v0.1), moved from A3 to A6 (decision P3)

## Dependencies
- **Requires:** RFC-010 (tone profile), RFC-012, RFC-013, RFC-014, RFC-015, RFC-020 (saved brief); RFC-001 (strong tier; data flow)
- **Enables:** RFC-022, RFC-023, RFC-026 (seeded drafts follow the content schema)

## Estimated Effort
27.6 h: F34 (2.5 d → 23 h) + F22 (0.5 d → 4.6 h). This is above the 24 h band, as flagged at grouping.

## Technical Design

### Data Model Changes
None. Drafts are stored as `artifacts` in RFC-023.

### API Surface

```ts
// src/features/drafts/schemas.ts
export const draftContentSchema = z.object({
  schema_version: z.literal(1),
  subject: z.string().trim().min(1).max(200),
  body: z.string().trim().min(1).max(5000),
});
export type DraftContent = z.infer<typeof draftContentSchema>;

// src/lib/draft-format.ts: pure; parses the streamed text format
// Model format: first line "Subject: …", one blank line, then the body.
export function parseDraftText(text: string): { subject: string | null; body: string };  // tolerant while streaming
export function countWords(text: string): number;
export const DRAFT_TARGET_WORDS = 100;
export const DRAFT_MAX_WORDS = 120;

// src/lib/default-tone.ts (F22): the single source of the default; docs/default-tone.md mirrors it
export const DEFAULT_TONE: Readonly<{
  tone_guidance: string; style_prefs: string; banned_phrases: readonly string[];
}>;
export function resolveTone(profile: ToneProfile | null): { tone: ResolvedTone; isDefault: boolean };

// src/server/ai/input-assembly.ts (extends RFC-018)
export type FirstTouchInput = {
  prospect: Pick<GenerationProspect, "id" | "name" | "company" | "role">;
  savedBrief: BriefContent | null;
  tone: ResolvedTone;
};
export function assembleFirstTouchInput(input: FirstTouchInput): { system: string; prompt: string };

// src/server/ai/prompts/first-touch.ts
export const PROMPT_VERSION = "first-touch@1";
// src/server/ai/specs.ts
export const firstTouchSpec: StreamingSpec<FirstTouchInput, DraftContent, DraftContent>;
// mode "text", strong tier, timeout 45 s [Assumes RFC-001 recommendation];
// parseText = parseDraftText → draftContentSchema (failure → invalid_output); finalize = identity
```

`docs/default-tone.md` contains the default text verbatim. A unit test asserts the file contains `DEFAULT_TONE`'s strings, so the doc can't drift. F27 evals (v1.0) use the same constant.

**Proposed default** (the owner may edit it before merge):
- `tone_guidance`: "Warm, direct and plain. Write like a capable independent professional writing to one person. No hype."
- `style_prefs`: "Short sentences. First name greeting. No exclamation marks. Sign off with first name only."
- `banned_phrases`: "I hope this email finds you well", "just checking in", "touch base", "synergy", "game-changer".

### Key Implementation Details
- **Inputs** follow RFC-001's first-touch row [Assumes RFC-001 recommendation]:
  - the saved brief's verified facts (text), inferences (text), fit rationale and angles
  - prospect `name`, `company`, `role`
  - tone (`service_focus`, `target_customer`, `tone_guidance`, `banned_phrases`, `style_prefs`) or the default

  All are wrapped as data blocks. `loadInput` uses `getProspectForGeneration` (no email column), `getSavedBrief` and `getToneProfile`.
- **Only a saved brief is used** (F34 edge case). If the browser holds an unsaved brief suggestion, the draft panel shows: "Only your saved brief is used. Save the brief first to use it in this draft."
- **No saved brief:** generation proceeds, and the panel shows exactly "No research brief saved; personalization may be weaker." (PRD copy).
- **Prompt rules:**
  - Target ≤ 100 words, hard ceiling 120
  - Exactly one clear ask
  - Never use any banned phrase (the list is passed to the model)
  - Reference at most one or two verified facts
  - Never state inferences as facts
  - Plain text, no Markdown
  - Output format `Subject: …` then a blank line, then the body
- **Word count:** the UI shows "{n} words". Above 100 it shows a hint ("Target is 100 words or fewer"); above 120 a warning ("Over the 120-word limit"). Saving is still allowed (F34 edge case). The banned-phrase **post-check** (F23 logic) is v1.0 and isn't built.
- **Reminder (F22):** when `resolveTone` returns `isDefault`, the draft controls show a non-blocking notice: "Using the default tone. Set up your tone profile to sound like you." It links to `/settings/tone` and has a **Dismiss** button. Dismissal is remembered in `localStorage` (`nexus.toneReminderDismissed`), a UI preference that is not user data. It never blocks generation.

### UI Components
- `features/drafts/components/draft-panel.tsx` (client, generic over `kind: "first_touch" | "follow_up"`; RFC-022 reuses it):
  - `SuggestionPanel`, `GenerationButton` "Generate first-touch draft", `RemainingCounter`
  - Notices
  - Streams through `useCompletionSuggestion` (RFC-013: `useCompletion` with the text protocol, then the settle action). The completion so far renders through `PlainText` in a polite live region, parsed live with `parseDraftText` into **Subject** and **Body**
  - Word count
- `features/drafts/components/tone-reminder.tsx` (client).
- `features/drafts/components/brief-dependency-notice.tsx`: the "No research brief saved…" or "Only your saved brief is used…" notice.
- States: idle; streaming; suggested; error, cap and demo-limit (RFC-014, RFC-015); discarded. Save comes in RFC-023.
- Placement: the record's generation area, below the brief panel.
- Mobile: subject and body stack; the action bar wraps. Keyboard and focus as in RFC-019.

## Acceptance Criteria
From F34:
- Built from the saved brief (if one exists), the prospect's name, company and role, and the tone profile. It has a subject line and a body.
- Target ≤ 100 words, hard ceiling ≤ 120 words, with **one clear ask**. These are prompt rules. Compliance is measured by evals in v1.0 (F27); the UI shows the count.
- Streams in within 15 s (p90). Measured against the dev workspace [Assumes RFC-001 recommendation].
- Without a saved brief it still generates, and shows **"No research brief saved; personalization may be weaker."**
- Banned phrases are passed to the model.
- Output is plain text (F54).
- Edge cases: only a **saved** brief is used, and the user is told; a draft over 120 words is allowed in the UI.

From F22:
- Generation never blocks because the tone profile is missing.
- The reminder appears near the draft generation controls and can be dismissed.
- The default tone text is documented in the repo (`docs/default-tone.md`) and used by evals (v1.0, from the same constant).

Integration criteria:
- The prospect email is never in the assembled input (test).
- An unsaved brief suggestion never reaches the draft input (the server reads only `artifacts`).

## Edge Cases and Risks
- **The model omits the `Subject:` line:** end-of-stream validation fails with `invalid_output` (the stream errors and the settle action returns the code); Retry (RFC-015).
- **A subject over 200 characters:** schema failure. Expected to be rare.
- **The default tone conflicts with the user's market:** the reminder nudges them to set a profile.
- **`localStorage` unavailable** (private mode): the reminder simply shows again; harmless.

## Testing Strategy
- **Unit:**
  - `parseDraftText` (complete, partial mid-subject, missing subject, CRLF, extra blank lines)
  - `countWords`
  - `resolveTone`: no profile gives the full default with `isDefault: true`; a full profile is used as is; a partial profile with empty `tone_guidance` or `style_prefs` falls back to the default for those fields only, while the user's banned-phrase list is used as is (even if empty), with `isDefault: false`
  - `docs/default-tone.md` contains `DEFAULT_TONE`
  - `assembleFirstTouchInput`: email absent; no paste, company details or notes (not in this row); banned phrases present; saved brief included only when provided
- **Integration (mock model, local Supabase):**
  - Success: text chunks, a normal close, and the settle action returning `DraftContent`
  - Without a saved brief: success
  - Validation error
  - Cap reached
  - Provider error
  - Invalid output (no subject)
  - Timeout
  - Duplicate `requestId`
  - Nothing persisted
  - Injection fixtures in the brief text stay inside data blocks
- **Component:** reminder shows with default tone, dismisses and stays dismissed; the "No research brief saved" notice; the word-count hint and warning thresholds.
- **E2E:** none in v0.1. J1.4 becomes testable in v1.0.
- CLAUDE.md §6: input-assembly 100% branches (first-touch part).

> Skill reference: ai-sdk — used for text streaming and mock streaming models; verify APIs in the installed version.
> Skill reference: shadcn — used for Alert (reminder, notices), Button and Card.

## Security Considerations
- CLAUDE.md §2.1 (nothing sends email: the draft is text only), §2.3, §2.4, §2.7, §2.8 (exact inputs; no email), §2.9, §2.10.

## Applicable Development Rules
CLAUDE.md §2.1, §2.3, §2.4, §2.7–§2.10, §4 (`features/drafts`, pure `lib/draft-format.ts` and `lib/default-tone.ts`, `docs/default-tone.md`), §5 "AI generation" (strong tier; streamed text; partial not savable), §6 "Errors and logging" (exact copy "No research brief saved; personalization may be weaker."), §6 "Accessibility", §1 (no F23 post-check or F39 "why this angle").

## Open Questions
1. Approve or edit the proposed default tone text before merge (it becomes `docs/default-tone.md`).

Resolved 2026-12-16: the partial-profile behaviour is approved. The owner reviews the default tone text personally (question 1).
