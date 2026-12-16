# RFC-025: Activity logging and activity list

## Summary
This RFC lets the user log a **reply** (pasted text) or a **note** on the prospect record, and shows saved artifacts and activities as one reverse-chronological list. Logging a reply on a **Contacted** prospect offers **Mark Replied**, which changes the stage only on that click. A mistakenly logged reply or note can be deleted after a confirmation, and `last_activity_at` is then recalculated (RFC-008 trigger). This list is the context source for follow-up drafts (RFC-022). The integration check deferred by decision P4 (a follow-up that uses logged replies) is verified here.

## Features Addressed
- F47 — Log replies and notes, activity list (Must, v0.1)

## Dependencies
- **Requires:** RFC-007 (limits, counter), RFC-008 (record, last-activity trigger), RFC-022 (follow-up uses activities), RFC-024 (`change_stage`)
- **Enables:** RFC-026 (seeded activities; demo notice next to the reply field)

## Estimated Effort
18.4 h: F47 (2 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
None. `activities` (RFC-006), the delete policy limited to `reply` and `note` (RFC-006), and the recompute-on-delete trigger (RFC-008) already exist.

### API Surface

```ts
// src/features/activities/schemas.ts
export const logActivitySchema = z.object({
  prospectId: z.uuid(),
  type: z.enum(["reply", "note"]),
  body: z.string().max(LIMITS.activityBody).refine((v) => v.trim().length > 0, "Enter some text"),
});
export const deleteActivitySchema = z.object({ activityId: z.uuid() });
export const markRepliedSchema = z.object({ prospectId: z.uuid() });

// src/features/activities/actions.ts
export async function logActivityAction(input: z.infer<typeof logActivitySchema>):
  Promise<Result<{ activityId: string; offerMarkReplied: boolean }>>;
// offerMarkReplied = type === "reply" && prospect.stage === "contacted" (read in the same request, after insert)

export async function markRepliedAction(input: z.infer<typeof markRepliedSchema>):
  Promise<Result<{ changed: boolean }>>;
// calls change_stage(prospectId, 'replied', 'prompt'), server-side only. Only offered after a reply on Contacted.

export async function deleteActivityAction(input: z.infer<typeof deleteActivitySchema>): Promise<Result<{ deleted: true }>>;
// RLS + policy allow only reply/note; 0 rows → not_found

// src/features/activities/queries.ts (extends RFC-022)
export type ActivityListItem =
  | { kind: "activity"; id: string; type: "reply" | "note"; body: string; at: string }
  | { kind: "stage_change"; id: string; from: ProspectStage; to: ProspectStage; source: "manual" | "prompt"; at: string }
  | { kind: "artifact"; id: string; type: "brief" | "first_touch" | "follow_up"; subject: string | null; at: string };
export async function getActivityList(prospectId: string): Promise<ActivityListItem[]>;
```

`getActivityList` runs two RLS-scoped queries in parallel (`Promise.all`, CLAUDE.md §5 "Performance"):
- activities: `id`, `type`, `body`, `meta`, `occurred_at`
- artifacts: `id`, `type`, `content->>subject`, `saved_at` (no full artifact content)

They are merged in a pure `mergeActivityList` in `src/lib/activity-list.ts`, sorted newest first with a stable tie-break.

### Key Implementation Details
- **Mark Replied:** after a successful reply log on a Contacted prospect, an inline prompt shows: "Mark {name} as Replied?" with **Mark Replied** and **Not now**. Declining leaves the stage unchanged. The stage changes only on the click (CLAUDE.md §2.6), and the function logs it with `source: prompt` (F45).
- **Delete:** a confirmation `AlertDialog` naming the item: "Delete the reply logged on {date}? This can't be undone." Hard delete of that activity only.
  - Recompute of `last_activity_at` is by trigger (RFC-008)
  - The stage isn't reverted when the deleted reply led to *Mark Replied* (FEATURES 6.2 assumption 5)
  - Stage-change entries and artifacts have no delete control in v0.1 (artifact deletion isn't a feature)
- **Editing a logged activity** isn't specified: delete and log again (F47 edge case).
- **List content:**
  - Reply and note bodies collapse after about 6 lines with "Show all"
  - Stage changes read "Stage changed: Contacted → Replied"
  - Artifacts read "Saved research brief", "Saved first-touch draft: {subject}", "Saved follow-up: {subject}"
  - Every entry has an absolute UTC `<time>` plus relative text
  
  This is the Must activity list, not the Should timeline (F50): no type icons beyond simple text labels and no artifact previews.
- **Event `activity_logged{type}`:** deferred to v1.0 (owner decision C3).
- **Follow-up context (P4 integration):** after this RFC, the follow-up input (RFC-022) picks up logged replies and notes. The integration test below covers it.

### UI Components
- `features/activities/components/log-activity-form.tsx` (client):
  - Type toggle (Reply | Note)
  - Textarea with a 10,000 counter; labelled "Paste the reply" or "Note"
  - **Log** button
  - Errors keep the text and offer Retry (CLAUDE.md §6)
- `features/activities/components/mark-replied-prompt.tsx` (client).
- `features/activities/components/activity-list.tsx` (Server) and `features/activities/components/activity-list-item.tsx`; delete button labelled "Delete reply from {date}".
- `features/activities/components/delete-activity-dialog.tsx`.
- Placement: on the record page below the generation area ("Activity").
- States:
  - Empty list (no artifacts or activities): the plain line "No activity yet." (F11 designed empty states are v1.0)
  - Logging (busy), logged (toast; the form clears)
  - Error with Retry
  - Deleting, deleted (toast)
- Mobile at 360 px: the form is full width; the list is a single column; 44 px targets.

## Acceptance Criteria
From F47:
- Reply and note bodies are limited to 10,000 characters (client and server).
- Logging a reply on a **Contacted** prospect offers **Mark Replied**.
- The list shows artifacts and activities, newest first.
- ~~An `activity_logged{type}` event is recorded.~~ **Deferred to v1.0** (owner decision C3).
- This list (not the Should timeline) is the context source for follow-up drafts (F35).
- A mistakenly logged reply or note can be deleted after a **confirmation step**. Deletion is a hard delete of that activity only.
- Edge cases:
  - Deleting the activity that set `last_activity_at` recomputes it (F48)
  - Deleting a reply that triggered *Mark Replied* doesn't revert the stage
  - Editing a logged activity isn't supported: delete and log again

From US-4 (v0.1 part): when I log a reply on a Contacted prospect, I'm offered *Mark Replied*. (*Log as sent* is v1.0.)

Integration criteria:
- **P4:** logging a reply through `logActivityAction`, then requesting a follow-up, puts that reply in the follow-up's assembled input (mock model captures the prompt).
- Logging an activity raises `last_activity_at`; deleting it recomputes it.

## Edge Cases and Risks
- **A pasted reply containing quoted email history:** bounded by the 10,000-character limit. The counter shows the overage, and nothing is truncated.
- **A reply logged on a prospect that is not Contacted:** no prompt.
- **Mark Replied clicked twice:** the second call is a no-op (same stage).
- **Deleting in one tab while the list is open in another:** the other tab's delete returns `not_found`, and the UI refreshes.
- **A malicious client tries to delete a `stage_change` activity:** the RLS delete policy rejects it (0 rows, so `not_found`).

## Testing Strategy
- **Unit:** `mergeActivityList` (ordering, ties, mapping of `stage_change` meta); `logActivitySchema` (limits, blank body).
- **pgTAP:** covered by RFC-006 and RFC-008 (delete policy; recompute). Adds: the anonymous user can't delete A's activity.
- **Integration (local Supabase, mock model for P4):**
  - Log success
  - Validation error
  - `offerMarkReplied` true only for a reply on Contacted
  - `markRepliedAction` logs `source: prompt`
  - Delete success with recompute
  - Delete of `stage_change` refused
  - P4 follow-up context includes the logged reply
  - `last_activity_at` behaviour
- **Component:** the delete dialog names the date; the Mark Replied prompt dismisses without a stage change; the form keeps text on error.
- **E2E:** none in v0.1. J2.2 becomes testable in v1.0.

> Skill reference: vercel-react-best-practices — used for `async-parallel` (two list queries with `Promise.all`).
> Skill reference: shadcn — used for ToggleGroup, Textarea, AlertDialog and Collapsible.

## Security Considerations
- `source: 'prompt'` only via server actions.
- Delete limited by an RLS policy to reply and note.
- Activity bodies are rendered as plain text.
- Bodies are never logged (CLAUDE.md §2.9).

## Applicable Development Rules
CLAUDE.md §2.6 (Mark Replied only on click), §2.7 (plain text), §2.9, §4 (`features/activities`; pure `lib/activity-list.ts`), §5 "Performance" (`Promise.all`, select only needed columns), §5 "Database" (`last_activity_at` triggers), §6 "Errors and logging", §6 "Accessibility" (dialogs name what they affect), §1 (no F50 timeline or F38 *Log as sent*).

## Open Questions
None.
