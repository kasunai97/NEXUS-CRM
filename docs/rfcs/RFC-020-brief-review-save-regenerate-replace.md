# RFC-020: Brief review: edit, save, regenerate, replace

## Summary
This RFC completes the brief loop (F31):
- editing the suggestion
- **Save**, which creates the one saved brief per prospect
- **Discard**
- **Regenerate** next to a saved brief without touching it
- an explicit **Replace** that overwrites the saved brief only on the user's click

The save path re-checks grounding on the server, stores Verified and Inferred as separate structures with `was_edited` and `source_generation_id`, and updates `last_activity_at` through the RFC-008 trigger. It also introduces the `save_artifact` database function that RFC-023 reuses for drafts.

## Features Addressed
- F31 — Brief review: edit, save, regenerate, replace (Must, v0.1)

## Dependencies
- **Requires:** RFC-008 (last-activity trigger), RFC-013, RFC-015, RFC-017 (save-time recheck), RFC-018 (content schema), RFC-019
- **Enables:** RFC-021 (the saved brief as draft input), RFC-022, RFC-023 (`save_artifact`), RFC-026 (seeded saved briefs)

## Estimated Effort
18.4 h: F31 (2 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
Migration `create_save_artifact_function`:

```sql
create or replace function public.save_artifact(
  p_prospect_id uuid,
  p_type public.artifact_type,
  p_content jsonb,
  p_source_generation_id uuid,
  p_was_edited boolean,
  p_mode text                 -- 'create' | 'replace' | 'update_saved'
)
returns public.artifacts
language plpgsql security invoker set search_path = '' as $$
declare v_row public.artifacts;
begin
  if p_mode = 'create' then
    insert into public.artifacts (prospect_id, type, content, source_generation_id, was_edited)
    values (p_prospect_id, p_type, p_content, p_source_generation_id, p_was_edited)
    returning * into v_row;               -- unique_violation (23505) for a 2nd brief/first_touch → replace_required
  elsif p_mode in ('replace', 'update_saved') and p_type in ('brief', 'first_touch') then
    update public.artifacts
       set content = p_content,
           was_edited = p_was_edited,
           source_generation_id = case when p_mode = 'replace' then p_source_generation_id else source_generation_id end,
           saved_at = case when p_mode = 'replace' then now() else saved_at end
     where prospect_id = p_prospect_id and type = p_type
    returning * into v_row;
    if not found then raise exception 'nothing to replace' using errcode = 'P0002'; end if;
  else
    raise exception 'invalid mode' using errcode = '22023';
  end if;
  return v_row;
end $$;
revoke execute on function public.save_artifact(uuid, public.artifact_type, jsonb, uuid, boolean, text) from public, anon;
grant execute on function public.save_artifact(uuid, public.artifact_type, jsonb, uuid, boolean, text) to authenticated;
```

- **Invoker:** RLS and the composite foreign keys enforce ownership (RFC-006).
- **`replace`** bumps `saved_at`, which raises `last_activity_at` (RFC-008 trigger; owner-confirmed 2026-12-16).
- **`update_saved`** (editing an already saved brief) doesn't bump `saved_at`: editing isn't a new sales action, like field edits (F48). Owner-confirmed 2026-12-16.
- One statement per call, so it is atomic. The stage isn't changed here (*Save & mark Drafted* is v1.0, F37).

### API Surface

```ts
// src/lib/result.ts: ErrorCode adds "replace_required" (RFC-015 copy: "A brief is already saved. Replace it?")

// src/features/briefs/schemas.ts
export const saveBriefSchema = z.object({
  prospectId: z.uuid(),
  generationId: z.uuid().nullable(),        // null for update_saved
  content: briefContentSchema,
  wasEdited: z.boolean(),
  mode: z.enum(["create", "replace", "update_saved"]),
});

// src/features/briefs/actions.ts
export async function saveBriefAction(input: z.infer<typeof saveBriefSchema>): Promise<Result<{ artifactId: string; savedAt: string }>>;

// src/features/briefs/queries.ts
export async function getSavedBrief(prospectId: string): Promise<SavedBrief | null>;
export type SavedBrief = { id: string; content: BriefContent; was_edited: boolean; saved_at: string; updated_at: string };
```

**`saveBriefAction` steps:**
1. Zod validation.
2. `auth.getUser()`.
3. Load the prospect via `getProspectForGeneration` (RLS) and rebuild the corpus with `briefGroundingFields`.
4. **Re-verify:** every `verified` item whose `source_quote` no longer passes `groundFacts` moves to `inferred` with `reason: "source_not_found"`. The client can't forge Verified, and an input edited since generation is respected.
5. `save_artifact` RPC.
6. Map `23505` to `replace_required`.
7. `revalidatePath` for the record.

Events `artifact_saved` and `artifact_replaced` are deferred to v1.0 (owner decision C3).

### Key Implementation Details
- **What the user can edit** (suggestion and saved brief): the text of each verified fact, inference text, basis, fit rationale and angles. Items can be removed. `source_quote`, `kind` and `reason` aren't editable. Editing a verified fact's text keeps the Verified label and sets that item's `was_edited: true` (FEATURES F30 assumption). The artifact-level `was_edited` is true if any item changed from the `final` original (RFC-013 deep compare).
- **No brief saved yet:** the suggestion shows **Save**, which calls `create`.
- **A brief is already saved and the user regenerates:** the saved brief stays visible in a normal card labelled "Saved {relative date}". The new suggestion shows **above** it in the Suggested panel with **Replace saved brief** and **Discard** (FR-U3; "alongside" option of F31). Replace opens a confirmation dialog: "Replace the saved research brief for {prospect name}? The current saved brief will be overwritten." (CLAUDE.md §6: dialogs name what they affect; version history is Could, F52.)
- **Editing the saved brief** (no regeneration): **Edit**, then the same editor, then **Save changes** (`update_saved`). Cancel restores it.
- **Save failure:** edits are kept and Retry save is offered (RFC-015). A database error leaves the existing brief unchanged (single statement).
- **Unsaved brief suggestion and drafts:** only a saved brief feeds drafts (RFC-021).
- **Flag control (F32):** v1.0. The layout leaves room for it (FEATURES 7.7), with no placeholder control.

### UI Components
- `features/briefs/components/brief-editor.tsx` (client): editable lists with labelled textareas per item (counters at 500), remove buttons labelled "Remove fact: {first words}", fit rationale (1,500) and angles (300 each).
- `features/briefs/components/saved-brief-card.tsx` (Server for display, with a client Edit island): uses `brief-view.tsx` from RFC-019 plus the fixed line, "Saved {date}" and an "Edited" badge when `was_edited`.
- **Per-item "Edited by you" marker** (owner decision 2026-12-22): any brief item (Verified or Inferred) with item-level `was_edited: true` shows "Edited by you" (`pencil` icon plus text, muted) next to its Verified or Inferred label. It appears in the editor as soon as the item's text differs from the generated original, and on the saved card. It is text plus icon, never colour alone. UI only: the per-item flag already exists. The artifact-level "Edited" badge stays.
- `features/briefs/components/replace-brief-dialog.tsx` (AlertDialog).
- `BriefPanel` (RFC-019) now composes the saved card, the suggestion and the actions.
- States: saving (busy); saved (toast "Brief saved"; the panel resets to idle with the saved card); replace pending; save error with Retry; validation error (an empty edited item shows a field message).

## Acceptance Criteria
From F31:
- Saving stores an `artifacts` row of type `brief` with `was_edited` and `source_generation_id`.
- Regenerating while a brief is saved shows the new suggestion alongside it, without overwriting. The saved brief changes only when the user clicks **Replace**. (The `artifact_replaced{type}` event is deferred to v1.0, owner decision C3.)
- Discard removes the suggestion. (The `suggestion_discarded{type}` event is deferred to v1.0.)
- ~~Events: `artifact_saved{type, was_edited, dwell_ms}`.~~ **Deferred to v1.0** (owner decision C3).
- Saving updates `last_activity_at`.
- Each prospect has **one** saved brief (FR-R4).

From F30: the user edits a saved brief and changes a verified fact's text, so the Verified label is kept and `was_edited` is stored.

From F19: editing `profile_paste` doesn't change saved briefs (verified here).

Integration criteria:
- A forged client payload marking a non-matching quote as verified is stored as Inferred with "source not found".
- A failed save leaves the previously saved brief byte-for-byte unchanged.

## Edge Cases and Risks
- **Two tabs both saving a first brief:** the second gets `replace_required`, and the UI offers Replace with the dialog.
- **The prospect is deleted while saving:** impossible in v0.1 (no delete UI). The foreign key would raise and map to `not_found`.
- **A save after the profile paste changed:** the re-verification may demote facts. The UI shows the stored result after save (revalidated). This is expected.
- **A large edited brief:** bounded by schema limits.

## Testing Strategy
- **Unit:** the re-verification helper (pure: content plus corpus gives content); item-level `was_edited` marking.
- **pgTAP:**
  - `save_artifact` create and second create (23505)
  - `replace` updates content and `saved_at`
  - `update_saved` doesn't change `saved_at`
  - RLS: user B can't save to A's prospect, including the anonymous user
  - `last_activity_at` rises on create and replace, not on `update_saved`
- **Integration (local Supabase):**
  - Success
  - Validation error
  - `replace_required`
  - Replace
  - Forged verified item demoted
  - A simulated database failure leaves the saved brief unchanged
  - Editing `profile_paste` after save leaves `content` unchanged
  - Nothing persisted before Save: after generation and discard, no artifact rows
- **Component:** an item with `was_edited: true` shows "Edited by you" in the editor and on the saved card, and an unedited item doesn't; the Replace dialog names the prospect; the editor keeps edits on save failure; keyboard-only edit and save path.
- **E2E:** none in v0.1. J1.3 becomes testable in v1.0.

> Skill reference: supabase-postgres-best-practices — used for the single-statement function, unique-violation handling and the invoker security model.
> Skill reference: shadcn — used for AlertDialog, Textarea, Badge and Card.

## Security Considerations
- CLAUDE.md §2.4 (persisted only on an explicit Save), §2.5 (only Replace overwrites), §2.7 (rendering).
- The server re-verifies grounding.
- Invoker function under RLS; no `SECURITY DEFINER`.

## Applicable Development Rules
CLAUDE.md §2.4, §2.5, §2.6 (no stage change on save), §5 "Actions and errors" (Result; multi-row semantics in one Postgres function), §5 "Database" (`last_activity_at` via trigger), §6 "Errors and logging" (save failure keeps edits plus Retry), §6 "Accessibility" (dialogs name what they affect; labelled editors), §1 (no F32 flag placeholder).

## Open Questions
None. Resolved 2026-12-16: editing a saved brief (`update_saved`) doesn't update `last_activity_at`; only Save (`create`) and Replace do.

Decided 2026-12-22 (owner, UI design review): an edited Verified fact keeps its label, but the re-check on save tests the source quote, not the edited text. To make the edit visible, every item with `was_edited: true` shows a per-item "Edited by you" marker in the editor and on the saved card (see UI Components).
