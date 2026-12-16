# RFC-008: Prospect record, edit and last-activity tracking

## Summary
This RFC turns the read-only record from RFC-007 into the full prospect record: every field editable at any time, including the profile paste, plus the record layout that later RFCs add panels to (brief, drafts, stage control, activity list). It also installs **last-activity tracking (F48)** as database triggers. F48 was moved here from phase A7 by owner decision P2, because the brief save in RFC-020 must already update `last_activity_at`. Field edits never update it.

## Features Addressed
- F19 — Prospect record view and edit (Must, v0.1)
- F48 — Last-activity tracking (Must, v0.1), moved from A7 to A3 (decision P2)

## Dependencies
- **Requires:** RFC-006, RFC-007
- **Enables:** RFC-009 (sort by `last_activity_at`), RFC-013 (record-scoped navigation guard), RFC-019 to RFC-025 (record panels; save-time activity tracking)

## Estimated Effort
23.0 h: F19 (2 d → 18.4 h) + F48 (0.5 d → 4.6 h).

## Technical Design

### Data Model Changes
Migration `create_last_activity_triggers`:

```sql
create or replace function public.recompute_last_activity(p_prospect_id uuid)
returns void language sql security invoker set search_path = '' as $$
  update public.prospects p
     set last_activity_at = greatest(
           p.created_at,
           coalesce((select max(a.saved_at)    from public.artifacts  a where a.prospect_id = p.id), p.created_at),
           coalesce((select max(v.occurred_at) from public.activities v where v.prospect_id = p.id), p.created_at))
   where p.id = p_prospect_id;
$$;

create or replace function public.touch_last_activity_from_artifact()
returns trigger language plpgsql security invoker set search_path = '' as $$
begin
  update public.prospects
     set last_activity_at = greatest(last_activity_at, new.saved_at)
   where id = new.prospect_id;
  return null;
end $$;

create or replace function public.touch_last_activity_from_activity()
returns trigger language plpgsql security invoker set search_path = '' as $$
begin
  if tg_op = 'INSERT' then
    update public.prospects
       set last_activity_at = greatest(last_activity_at, new.occurred_at)
     where id = new.prospect_id;
  else -- DELETE (F47): recompute from what remains
    perform public.recompute_last_activity(old.prospect_id);
  end if;
  return null;
end $$;

create trigger artifacts_touch_last_activity
  after insert or update of saved_at on public.artifacts
  for each row execute function public.touch_last_activity_from_artifact();

create trigger activities_touch_last_activity
  after insert or delete on public.activities
  for each row execute function public.touch_last_activity_from_activity();

revoke execute on function public.recompute_last_activity(uuid) from public, anon;
```

- **Stage changes count** because `change_stage` (RFC-024) writes a `stage_change` activity, which fires the activity trigger. No separate trigger is needed.
- **Replace counts** as a sales action: `saved_at` changes on Replace (RFC-020, RFC-023). This reading of "saved artifact" (FR-L6) was confirmed by the owner on 2026-12-16.
- There is **no trigger on `prospects` field updates**, so edits (F19), tone-profile changes (`tone_profiles`) and fact flags (v1.0) never touch it.
- During a cascade delete of the prospect, the update finds no row, which is harmless.

### API Surface

```ts
// src/features/prospects/schemas.ts (extends RFC-007)
export const prospectUpdateSchema = prospectFieldsSchema.partial().extend({
  id: z.uuid(),
  profile_paste: z.string().max(LIMITS.profilePaste).transform((v) => (v.trim() === "" ? null : v)).nullable().optional(),
});
export type ProspectUpdate = z.infer<typeof prospectUpdateSchema>;

// src/features/prospects/actions.ts
export async function updateProspectAction(input: ProspectUpdate): Promise<Result<{ id: string; updated_at: string }>>;
```

The update writes only the submitted fields; `stage` and `last_activity_at` aren't accepted. It then calls `revalidatePath` for the record and the list. Error codes: `validation_error`, `unauthorized`, `not_found` (0 rows updated under RLS), `internal_error`.

```ts
// src/features/prospects/queries.ts (extends RFC-007)
export type ProspectRecord = {
  id: string; name: string; company: string | null; role: string | null; email: string | null;
  website: string | null; linkedin_url: string | null; company_details: string | null;
  profile_paste: string | null; notes: string | null; stage: ProspectStage;
  stage_changed_at: string | null; last_activity_at: string; created_at: string; updated_at: string;
};
export async function getProspectRecord(id: string): Promise<ProspectRecord | null>;
```

### Key Implementation Details
- **Record layout (`src/app/(app)/prospects/[id]/page.tsx`, Server Component).** Sections in order:
  1. Header: name, company and role, stage badge (read-only until RFC-024 adds the control), last activity
  2. Generation area: empty in this RFC. RFC-019 and RFC-021 add panels in later RFCs; no placeholder section is rendered before then (CLAUDE.md §1)
  3. Details: all fields
  4. Activity list (added by RFC-025)
- **Open action items** (F19 AC) are **out of scope** in v0.1 (owner decision C1; PRD J2.1 "from v1.1"). *Suggest follow-up* is added by RFC-022.
- **Editing:** a "Details" card with an **Edit** button switches to `ProspectEditForm` (client leaf, same field components and counters as RFC-007, plus the profile-paste textarea at 20,000 characters).
  - Save keeps the form open with the user's values on failure and offers Retry (CLAUDE.md §6)
  - Cancel discards local edits
  - Concurrency: last write wins. With one user and few tabs the risk is low (see edge cases)
- **Dates:** `last_activity_at` shows as relative time ("3 days ago") with the absolute UTC timestamp in a `<time dateTime>` element and title, using `date-fns` (CLAUDE.md §3 "store and compute in UTC").
- **Long text** (paste, details, notes) renders as plain text with `whitespace-pre-wrap` and `break-words`, collapsed to about 12 lines with a "Show all" toggle (a button with `aria-expanded`).

### UI Components
- `features/prospects/components/prospect-header.tsx`
- `features/prospects/components/prospect-details-card.tsx` (Server)
- `features/prospects/components/prospect-edit-form.tsx` (client)
- `components/layout/expandable-text.tsx` (client)
- States:
  - Loading: `loading.tsx` skeleton
  - Not found: `notFound()` with a link back to the list
  - Saving: button busy
  - Save error: inline alert plus Retry, edits kept
  - Success: toast "Saved" (sonner), plus updated values
- Accessibility: Edit and Cancel are buttons with clear names. Focus moves to the first field on entering edit mode and back to the Edit button on exit.
- Responsive: single column at 360 px; the long-paste textarea works but isn't optimized (FR-U4).

## Acceptance Criteria
From F19:
- Every field is editable at any time.
- Editing a field persists it and does **not** update `last_activity_at` (decided 2026-12-16, per FR-L6).
- Editing `profile_paste` does **not** change saved briefs. (Verified in RFC-020 once briefs exist: a saved brief's `content` is unchanged after a paste edit.)
- The record shows stage, last activity and *Suggest follow-up* (J2.1). *Suggest follow-up* is added by RFC-022. Open action items are deferred to v1.1 (owner decision C1).

From F48:
- `last_activity_at` is updated in the same transaction (database trigger) as the triggering write.
- Only sales actions count: saved artifacts, logged activities, stage changes. Action-item status changes are v1.1. Prospect creation sets the initial value.
- Editing prospect fields (F19) and tone-profile changes do not update it. (Fact flags are v1.0.)
- When an activity is deleted (F47), it is recomputed as the latest remaining sales action, or the prospect's creation time if none remain.
- A unit or database test covers each case above.

## Edge Cases and Risks
- **The user edits the record in two tabs:** last write wins. Accepted for v0.1, single user.
- **Clearing a field:** the empty string is stored as null. Clearing `name` is rejected.
- **Deleting the activity that set `last_activity_at`:** recomputed (pgTAP).
- **Replace on an older artifact:** `greatest()` on insert/update, but `recompute` uses the max over all rows. Both are correct because Replace sets `saved_at = now()`.
- **Clock:** all timestamps come from the database `now()` (UTC). The client never sends timestamps.
- **Trigger cost:** one extra row update per save. Negligible at this scale.

## Testing Strategy
- **pgTAP (`last_activity.test.sql`):**
  - Artifact insert raises it
  - Replace (`saved_at` update) raises it
  - Activity insert raises it
  - Stage-change activity insert raises it
  - A prospect field update leaves it unchanged
  - A tone-profile update leaves it unchanged
  - Deleting the latest activity recomputes it to the previous one; deleting all activities falls back to the latest artifact or `created_at`
  - RLS: user B's insert can't touch user A's prospect (composite FK)
- **Integration:** `updateProspectAction` success; `not_found` for another user's id; `validation_error` on an over-limit paste with no partial write; `last_activity_at` unchanged after an edit.
- **Component:** edit-mode focus management; error state keeps the values.
- **E2E:** none in v0.1. J2.1 becomes testable for the v1.0 suite.
- CLAUDE.md §6 "pgTAP": triggers tested.

> Skill reference: supabase-postgres-best-practices — used for trigger and function authoring (`security invoker`, empty `search_path`), and the `lock-short-transactions` guidance (a trigger does one indexed update).
> Skill reference: shadcn — used for the Card, Form and Button composition and the toast (sonner).

## Security Considerations
- Updates go through RLS with the user's JWT. `stage` and `last_activity_at` aren't client-writable through the action (not in the schema).
- Trigger functions are `security invoker`, so RLS still applies (no `SECURITY DEFINER`).
- Plain-text rendering of user text (no HTML).

## Applicable Development Rules
CLAUDE.md §1 (no v1.1 action-item slots, decision C1), §2.6 (the stage isn't changed by editing), §4, §5 "Data flow" (Server Components, revalidate after writes, no mirrored client state), §5 "Database" (`last_activity_at` by triggers per F48), §6 "Errors and logging" (save failure keeps the edits), §6 "Accessibility", §6 "Responsive".

## Open Questions
None. Resolved 2026-12-16: Replace counts as a sales action and raises `last_activity_at`. Editing a saved artifact without Replace doesn't (RFC-020).
