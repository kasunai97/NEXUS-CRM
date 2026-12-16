# RFC-024: Stage model, manual stage change and pipeline grouping

## Summary
This RFC makes the fixed pipeline usable: New → Drafted → Contacted → Replied → Meeting → Won / Lost. The user can change the stage manually at any time, from the record and from any list row, and every real change is logged atomically as a `stage_change` activity through one `change_stage` database function. The list gets a **"group by stage"** mode (F46, owner decision A4: a mode of the F18 list, not a separate view). These two are one RFC because the row stage menu *is* F45's "change from the list row".

## Features Addressed
- F45 — Fixed stage model and manual stage change (Must, v0.1)
- F46 — Pipeline view (stage-grouped list) (Must, v0.1)

## Dependencies
- **Requires:** RFC-006 (enum, `stage_changed_at`, `activities`), RFC-008 (record header, last-activity trigger), RFC-009 (list, `lib/stages.ts`)
- **Enables:** RFC-025 (*Mark Replied* uses `change_stage` with `source: prompt`), RFC-026 (seeded stage changes)

## Estimated Effort
23.0 h: F45 (1.5 d → 13.8 h) + F46 (1 d → 9.2 h).

## Technical Design

### Data Model Changes
Migration `create_change_stage_function`:

```sql
create or replace function public.change_stage(
  p_prospect_id uuid,
  p_to public.prospect_stage,
  p_source text                              -- 'manual' | 'prompt'
)
returns table (changed boolean, from_stage public.prospect_stage, to_stage public.prospect_stage)
language plpgsql security invoker set search_path = '' as $$
declare v_from public.prospect_stage;
begin
  if p_source not in ('manual', 'prompt') then
    raise exception 'invalid source' using errcode = '22023';
  end if;
  select stage into v_from from public.prospects where id = p_prospect_id for update;   -- RLS-scoped
  if not found then raise exception 'prospect not found' using errcode = 'P0002'; end if;

  if v_from = p_to then                     -- same stage: no-op, no log (F45 edge case)
    changed := false; from_stage := v_from; to_stage := p_to; return next; return;
  end if;

  update public.prospects set stage = p_to, stage_changed_at = now() where id = p_prospect_id;
  insert into public.activities (prospect_id, type, body, meta)
  values (p_prospect_id, 'stage_change', null,
          jsonb_build_object('from', v_from, 'to', p_to, 'source', p_source));
  -- last_activity_at rises through the RFC-008 activities trigger
  changed := true; from_stage := v_from; to_stage := p_to; return next;
end $$;
revoke execute on function public.change_stage(uuid, public.prospect_stage, text) from public, anon;
grant execute on function public.change_stage(uuid, public.prospect_stage, text) to authenticated;
```

- One function and one transaction: the update, the activity and the last-activity trigger succeed or fail together (CLAUDE.md §5 "Multi-row writes … in one Postgres function"; "Stage changes go through one `change_stage` function").
- `stage_change` activities can't be deleted by users (RFC-006 delete policy), so the stage history stays intact.

### API Surface

```ts
// src/lib/stages.ts (extends RFC-009): pure, 100% branch coverage
export const STAGES = ["new","drafted","contacted","replied","meeting","won","lost"] as const;
export type ProspectStage = (typeof STAGES)[number];
export const STAGE_LABELS: Record<ProspectStage, string>;
export const isTerminal = (s: ProspectStage) => s === "won" || s === "lost";
export function isStageChange(from: ProspectStage, to: ProspectStage): boolean;   // false when equal
export function groupByStage<T extends { stage: ProspectStage }>(rows: T[]): Array<{ stage: ProspectStage; rows: T[] }>;
// stage order; empty groups omitted; row order inside a group preserved (last_activity_at desc)

// src/features/pipeline/schemas.ts
export const changeStageSchema = z.object({
  prospectId: z.uuid(),
  to: z.enum(STAGES),
});
// src/features/pipeline/actions.ts
export async function changeStageAction(input: z.infer<typeof changeStageSchema>):
  Promise<Result<{ changed: boolean; from: ProspectStage; to: ProspectStage }>>;
// Always source = 'manual' from this action. 'prompt' is used only by server code paths (RFC-025),
// never taken from the client.

// src/features/prospects/schemas.ts (extends RFC-009)
// listParamsSchema gains: view: z.enum(["list", "pipeline"]).default("list").catch("list")
```

### Key Implementation Details
- **No forced transitions:** any stage can be chosen from any stage, including reopening from Won or Lost (FR-L1).
- **The stage never changes without an explicit click** (CLAUDE.md §2.6). There are no automatic changes anywhere. `source: 'prompt'` is reserved for prompt-confirmed changes (RFC-025 *Mark Replied*; F37, F38 and F43 in later releases).
- **Event `stage_changed{from, to, source}`:** deferred to v1.0 (owner decision C3). The `stage_change` activity, with `meta` `{from, to, source}`, is the v0.1 record (F45 AC).
- **Pipeline mode (F46):**
  - `?view=pipeline` on `/prospects`; the toggle is a segmented control "List | By stage"
  - Uses the same `search_prospects` data, so the search and stage filters still apply
  - The Server Component groups with `groupByStage`; groups in stage order; empty groups hidden
  - Each group heading shows the stage label and count
  - Rows show name, company, stage, last activity and the stage menu
- **"Next open action item" cell:** **not rendered** in v0.1 (owner decision C1). The stalled cue (F51) is Should and isn't built.
- **Pending state:** after a menu choice the row shows a busy indicator (`useTransition`) until revalidation. There is no optimistic mirror of server state (CLAUDE.md §5). A failure shows a toast "Stage not changed. Try again." and the stage stays as it was.

### UI Components
- `features/pipeline/components/stage-menu.tsx` (client):
  - shadcn `DropdownMenu` with radio items for the 7 stages
  - The trigger shows the current stage badge with its text label
  - The accessible name is "Change stage for {prospect name}" (CLAUDE.md §6)
  - Used in the record header (replacing the read-only badge from RFC-008) and in each list row
  - Works by tap and keyboard (no hover-only affordance)
- `features/pipeline/components/view-toggle.tsx` (client; writes `?view=`).
- `features/pipeline/components/stage-group.tsx` (Server): `<section aria-labelledby>` per group.
- States: pending row; error toast; empty (filters exclude every prospect: same text as RFC-009); loading skeleton per group.
- Mobile at 360 px: groups stack; rows are cards; the menu trigger is 44 px or more.

## Acceptance Criteria
From F45:
- Stage is a Postgres enum. `stage_changed_at` is set on change.
- Any stage can be selected manually; there are no forced transitions.
- Every change writes a `stage_change` activity (from, to). ~~And a `stage_changed{from, to, source: manual|prompt}` event.~~ **The event is deferred to v1.0** (owner decision C3); `source` is recorded in the activity `meta`.
- Prompt-based changes use the same function with `source: prompt` (in v0.1: RFC-025's *Mark Replied*).
- Unit tests cover the stage rules.
- The stage can be changed by hand at any time from the list row and from the prospect record (FR-L2).
- Edge cases: reopening from Won or Lost works; choosing the same stage again is a no-op with no log.

From F46:
- Groups appear in stage order. Empty groups are hidden.
- ~~Each row shows the next open action item (earliest due date, then oldest).~~ **Not in v0.1** (owner decision C1; v1.1).
- The row stage menu changes the stage in place (F45).
- The stalled cue column appears only when F51 is enabled. F51 isn't built, so there is no column.
- Works at 360 px.

Integration criteria:
- A stage change raises `last_activity_at` (RFC-008 trigger) and moves the prospect to the top of the default sort.
- A failed stage change leaves stage, activity and `last_activity_at` all unchanged (atomicity).

## Edge Cases and Risks
- **Two tabs changing the stage at once:** `FOR UPDATE` serializes them. The second logs `from` as the first's result, which is correct.
- **Rapid repeated clicks:** the menu is disabled while pending.
- **A stage change on another user's prospect:** RLS makes it look like "not found".
- **Deleting a reply that triggered *Mark Replied*** doesn't revert the stage (FEATURES 6.2 assumption 5; RFC-025).

## Testing Strategy
- **Unit (100% branches, `lib/stages.ts`):** `isStageChange`, `isTerminal`, `groupByStage` (order, empty groups omitted, stable row order), labels complete.
- **pgTAP:**
  - `change_stage` updates stage and `stage_changed_at`, inserts one `stage_change` activity with the right meta, and raises `last_activity_at`
  - Same stage: no-op with no activity
  - Reopen from Won
  - Invalid source rejected
  - User B and the anonymous user can't change A's prospect
  - `stage_change` activities can't be deleted by the user
- **Integration:** `changeStageAction` success; validation error; `not_found`; the client can't pass `source`.
- **Component:** the stage menu's accessible name, keyboard selection and pending state; the view toggle writes `?view=pipeline` and keeps `q` and `stage`.
- **E2E:** none in v0.1. J4 becomes testable in v1.0.
- CLAUDE.md §6: 100% branch coverage for pipeline-stage code; pgTAP for the function.

> Skill reference: supabase-postgres-best-practices — used for `lock-short-transactions` (row lock, then two writes) and an invoker function under RLS.
> Skill reference: shadcn — used for DropdownMenu (radio group), ToggleGroup and Badge.

## Security Considerations
- `source` is never taken from the client.
- Invoker function under RLS.
- No automatic stage changes (CLAUDE.md §2.6).

## Applicable Development Rules
CLAUDE.md §2.6, §4 (`features/pipeline`; pure `lib/stages.ts`), §5 "Data flow" (URL params for view, search and filter; revalidate after writes), §5 "Actions and errors" (one Postgres function for multi-row writes), §5 "Database" (`change_stage`), §6 "Testing" (100% branches for stages), §7 ("F46 is a group-by mode of F18"), §1 (no v1.1 action-item cell; no F51 or F49).

## Open Questions
None.
