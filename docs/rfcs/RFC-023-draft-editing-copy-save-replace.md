# RFC-023: Draft editing, copy, save, regenerate, replace

## Summary
This RFC completes both draft flows (F36):
- inline editing of subject and body
- **Copy subject** and **Copy body** with a visible confirmation and a selectable-text fallback
- **Save**, with **one saved first-touch draft per prospect**, overwritten only through an explicit **Replace**, while **follow-up drafts accumulate**
- **Discard**
- **Regenerate** that never touches saved drafts

It reuses `save_artifact` from RFC-020. After this RFC, the core loop works end to end: create or paste, then brief, then first touch, then follow-up, then copy.

## Features Addressed
- F36 — Draft editing, copy, save, regenerate, replace (Must, v0.1)

## Dependencies
- **Requires:** RFC-008 (last-activity trigger), RFC-013, RFC-015, RFC-020 (`save_artifact`, `replace_required`), RFC-021, RFC-022
- **Enables:** RFC-025 (saved drafts in the activity list), RFC-026 (seeded drafts)

## Estimated Effort
18.4 h: F36 (2 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
None. The unique index from RFC-006 enforces one saved `first_touch`. `follow_up` has no uniqueness, so drafts accumulate.

### API Surface

```ts
// src/features/drafts/schemas.ts
export const saveDraftSchema = z.object({
  prospectId: z.uuid(),
  kind: z.enum(["first_touch", "follow_up"]),
  generationId: z.uuid().nullable(),
  content: draftContentSchema,
  wasEdited: z.boolean(),
  mode: z.enum(["create", "replace", "update_saved"]),
}).refine((v) => v.kind === "first_touch" || v.mode === "create",
          { message: "Follow-up drafts can only be created" });

// src/features/drafts/actions.ts
export async function saveDraftAction(input: z.infer<typeof saveDraftSchema>): Promise<Result<{ artifactId: string; savedAt: string }>>;
// validate → getUser → save_artifact RPC → 23505 → replace_required → revalidatePath(record)

// src/features/drafts/queries.ts (extends RFC-022)
export async function getSavedDrafts(prospectId: string): Promise<{
  firstTouch: SavedDraft | null;
  followUps: SavedDraft[];             // newest first
}>;
export type SavedDraft = { id: string; content: DraftContent; was_edited: boolean; saved_at: string };

// src/components/suggestion/copy-button.tsx (client)
export function CopyButton(props: { text: string; label: "Copy subject" | "Copy body" }): JSX.Element;
```

### Key Implementation Details
- **Editing:** the suggestion's subject and body are editable textareas (subject 200, body 5,000, with counters and a live word count from RFC-021). `wasEdited` comes from the reducer (RFC-013).
- **Save rules:**
  - First touch, none saved: **Save** (`create`).
  - First touch, one already saved: the suggestion shows **Replace saved draft**, with a confirmation naming the prospect: "Replace the saved first-touch draft for {name}? The current saved draft will be overwritten." (`replace`; F36 edge case decided 2026-12-16).
  - Follow-up: **Save** always creates a new `follow_up` artifact.
  - Editing a saved first-touch draft: **Edit** → **Save changes** (`update_saved`, no `saved_at` bump, consistent with RFC-020). Saved follow-ups are read-only with copy buttons, because FR-D4 requires editing before save only (owner-confirmed 2026-12-16).
- *Save & mark Drafted* and *Save only* (F37) are **v1.0**. In v0.1 the first draft is saved with plain **Save**, and the stage changes only through the manual stage control (RFC-024; PRD 3.5 "How v0.1 differs").
- **Copy:** `navigator.clipboard.writeText`. On success, a toast "Subject copied" or "Body copied" plus a polite live announcement. On failure (permission denied or no API), an inline read-only textarea with the text pre-selected and the hint "Press Ctrl+C (or long-press) to copy". The copy buttons are available on the suggestion and on saved drafts (CLAUDE.md §6 "Clipboard copy falls back to selectable text").
- **Regenerate after saving:** a new suggestion appears **above** the saved draft, and the saved draft is untouched until Replace (FR-U3).
- **Events** (`artifact_saved`, `artifact_replaced`, `suggestion_discarded`) and **dwell time** are deferred to v1.0 (owner decision C3).
- **Saving updates `last_activity_at`** (RFC-008 trigger, on `create` and `replace`).

### UI Components
- `features/drafts/components/draft-editor.tsx` (client).
- `features/drafts/components/saved-first-touch-card.tsx`: subject and body via `PlainText`, copy buttons, Edit, an "Edited" badge, "Saved {date}".
- `features/drafts/components/saved-follow-ups-list.tsx`: newest first, each collapsible with copy buttons.
- `features/drafts/components/replace-draft-dialog.tsx`.
- `components/suggestion/copy-button.tsx` and `components/suggestion/copy-fallback.tsx`.
- `DraftPanel` (RFC-021) composes these.
- States: saving; saved (toast; the panel resets with the saved card); replace pending; save error with Retry and edits kept (RFC-015); copy success; copy fallback.
- Mobile: copy buttons are full-width at 360 px, with 44 px targets. Hover-only affordances aren't used.

## Acceptance Criteria
From F36:
- Separate *Copy subject* and *Copy body* buttons using the Clipboard API, with visible confirmation.
- Regenerating after saving leaves the saved draft intact until the user chooses **Replace**.
- `was_edited` is set when the user changed the suggestion before saving. ~~`dwell_ms` is captured.~~ **Deferred to v1.0** with the events (owner decision C3).
- ~~Events: `artifact_saved`, `artifact_replaced`, `suggestion_discarded`.~~ **Deferred to v1.0** (owner decision C3).
- Clipboard permission is denied: fall back to a selectable text area.
- One saved first-touch draft per prospect; saving a new one when one exists requires **Replace**, as with briefs. Follow-up drafts can accumulate.

From FR-D4 and US-3 (v0.1 parts): edit inline, save, discard, regenerate; when I regenerate after saving, the saved draft stays until I choose Replace.

Integration criteria:
- The core loop works with real components: paste or create, then generate and save a brief, then generate and save a first touch, then generate and save two follow-ups, then copy. The record shows one first touch and two follow-ups.
- A failed save leaves any saved draft unchanged and keeps the edits.

## Edge Cases and Risks
- **Two tabs saving a first touch:** the second gets `replace_required`, so the Replace dialog.
- **Clipboard API needs a secure context:** HTTPS on Vercel; `localhost` counts as secure in development.
- **A very long body (> 120 words):** allowed (F34 edge case).
- **Copying an unsaved, edited suggestion** copies the current edited text, which is the intended behaviour.

## Testing Strategy
- **Unit:** `saveDraftSchema` (a follow-up with `replace` or `update_saved` is rejected).
- **pgTAP:** a second `first_touch` raises 23505; `follow_up` accumulates; RLS for another user and the anonymous user (reuses RFC-020's function tests plus the draft types).
- **Integration (local Supabase):**
  - Save success for both kinds
  - Validation error
  - `replace_required`
  - Replace
  - `update_saved`
  - A database failure leaves the saved draft unchanged
  - Nothing persisted before Save
  - `last_activity_at` rises on save and replace
- **Component:**
  - Copy success toast and announcement
  - Clipboard rejection shows the fallback with the text selected
  - The Replace dialog names the prospect
  - Edits survive a failed save
- **E2E:** none in v0.1. J1.4 and J2.3 become testable in v1.0.

> Skill reference: shadcn — used for AlertDialog, Textarea, Button, Collapsible and toast (sonner).
> Skill reference: web-design-guidelines — used to review copy confirmations (live region), the fallback's focus and selection, and target sizes.

## Security Considerations
- CLAUDE.md §2.1 (copy only; nothing sends email), §2.4, §2.5, §2.7.
- Invoker save function under RLS.

## Applicable Development Rules
CLAUDE.md §2.1, §2.4, §2.5, §2.6 (no stage change on save in v0.1), §5 "Actions and errors", §6 "Errors and logging" (save failure keeps edits plus Retry), §6 "Responsive" (clipboard fallback; hover actions also work on tap), §6 "Accessibility" (dialogs name what they affect), §1 (no F37 or F38 in v0.1).

## Open Questions
None. Resolved 2026-12-16: saved follow-up drafts are read-only (copy only) in v0.1.
