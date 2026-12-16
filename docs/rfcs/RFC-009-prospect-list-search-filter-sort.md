# RFC-009: Prospect list: search, filter, sort

## Summary
This RFC delivers the prospect list at `/prospects`: case-insensitive partial search on name and company, a stage filter, and a default sort by last activity, newest first. All state lives in URL parameters. It is the home screen after sign-in. RFC-024 later adds a "group by stage" mode (F46) and the row stage menu to the same component. Stage and last-activity values come from the RFC-006 columns and the RFC-008 triggers (phase-plan resolution P5).

## Features Addressed
- F18 — Prospect list with search, filter and sort (Must, v0.1)

## Dependencies
- **Requires:** RFC-006 (`stage`, `last_activity_at`, indexes), RFC-007, RFC-008 (last-activity semantics)
- **Enables:** RFC-024 (group-by-stage mode, row stage menu), RFC-026 (seeded list)

## Estimated Effort
13.8 h: F18 (1.5 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
Migration `create_search_prospects_function`. A function keeps user text out of PostgREST filter strings (no `.or()` string building) and needs no `LIKE` escaping:

```sql
create or replace function public.search_prospects(
  p_query text default null,
  p_stage public.prospect_stage default null
)
returns table (id uuid, name text, company text, role text, stage public.prospect_stage, last_activity_at timestamptz)
language sql stable security invoker set search_path = '' as $$
  select p.id, p.name, p.company, p.role, p.stage, p.last_activity_at
    from public.prospects p
   where p.user_id = (select auth.uid())
     and (p_stage is null or p.stage = p_stage)
     and (
       nullif(btrim(p_query), '') is null
       or strpos(lower(p.name), lower(btrim(p_query))) > 0
       or strpos(lower(coalesce(p.company, '')), lower(btrim(p_query))) > 0
     )
   order by p.last_activity_at desc, p.id
$$;
revoke execute on function public.search_prospects(text, public.prospect_stage) from public, anon;
grant execute on function public.search_prospects(text, public.prospect_stage) to authenticated;
```

- RLS applies (invoker). The explicit `user_id` predicate also lets the planner use `(user_id, last_activity_at desc)` and `(user_id, stage)`.
- The function returns only list columns, never `profile_paste` or artifact content (CLAUDE.md §5 "Performance").
- No pagination: under about 500 prospects per user (F18; CLAUDE.md §5).

### API Surface

```ts
// src/features/prospects/schemas.ts
export const PROSPECT_STAGES = ["new","drafted","contacted","replied","meeting","won","lost"] as const;
export const listParamsSchema = z.object({
  q: z.string().max(200).optional().catch(undefined),
  stage: z.enum(PROSPECT_STAGES).optional().catch(undefined),   // invalid values ignored, not an error
});
export type ListParams = z.infer<typeof listParamsSchema>;

// src/features/prospects/queries.ts
export type ProspectListItem = { id: string; name: string; company: string | null; role: string | null;
  stage: ProspectStage; last_activity_at: string };
export async function listProspects(params: ListParams): Promise<ProspectListItem[]>;
```

There are no actions; the list is read-only here.

### Key Implementation Details
- `src/app/(app)/prospects/page.tsx` (Server Component) parses `searchParams` with `listParamsSchema` and calls `listProspects`.
- **Search box** (client leaf): updates `?q=` with `router.replace` after a 300 ms debounce and keeps the other parameters. The **stage filter** is a single-select (shadcn `Select`) with "All stages" plus the 7 stages, updating `?stage=` (F18: single stage at least; multi-select is optional and not built).
- **Stage labels** come from one map in `src/lib/stages.ts` (`STAGE_LABELS`). RFC-024 extends this file with stage rules.
- **Default sort** is `last_activity_at DESC`. No other sorts (F18 doesn't require them).
- **Mobile (360 px):** rows render as a stacked card list (name, company and role, stage badge, last activity). From `md` up, a table. Each row is a full-width link with a target of 44 px or more.
- Nav: the header gets a **"Prospects"** link and becomes the post-sign-in landing page (already the redirect target in RFC-005).

### UI Components
- `features/prospects/components/prospect-list.tsx` (Server)
- `features/prospects/components/prospect-list-row.tsx`
- `features/prospects/components/prospect-search.tsx` (client)
- `features/prospects/components/stage-filter.tsx` (client)
- `features/prospects/components/stage-badge.tsx`: badge with a text label, not colour alone (CLAUDE.md §6)
- States:
  - Loading: `loading.tsx` skeleton rows
  - No prospects at all: a plain "No prospects yet." line next to the existing "Add prospect" header action
  - Search or filter with no matches: "No prospects match these filters." The richer designed empty states and the "clear filters" control are F11 (v1.0) and aren't built here (owner-approved 2026-12-16)
  - Error: `error.tsx` boundary with Retry
- Accessibility: the search input has a visible label "Search prospects" and the stage select a label "Stage". The result count is announced politely ("12 prospects") after filtering.

## Acceptance Criteria
From F18:
- Search matches name and company, case-insensitive and partial.
- The stage filter supports a single stage at least.
- The default sort is `last_activity_at DESC`.
- Usable at 360 px width.
- Uses the `(user_id, last_activity_at)` and `(user_id, stage)` indexes; server-side filtering without pagination.

Integration criteria:
- Search and filter state survive reload and can be shared as a URL (CLAUDE.md §5).
- After creating or editing a prospect, the list reflects it (revalidation from RFC-007 and RFC-008).
- The list query never selects `profile_paste`, `company_details` or `notes`.

## Edge Cases and Risks
- Query with `%`, `_`, commas or parentheses: treated literally (`strpos`; no filter-string building).
- Unicode case folding: `lower()` uses the database collation. Accented matches like "é" vs "e" don't match (not required).
- An invalid `?stage=foo` is ignored (`.catch(undefined)`), not an error page.
- Whitespace-only query: treated as no query.
- Two prospects with equal `last_activity_at`: the `id` tiebreak gives a stable order.

## Testing Strategy
- **pgTAP:** `search_prospects` returns only the caller's rows (user B and the anonymous user see none of A's); partial, case-insensitive matching on name and company; stage filter; ordering; literal `%` handling.
- **Unit:** `listParamsSchema` (valid, invalid and missing parameters).
- **Integration:** `listProspects` with local Supabase, for search plus filter combinations.
- **Component:** the search box writes `?q=` after the debounce and keeps `stage`.
- **E2E:** none in v0.1. J4 (part) becomes testable in v1.0.

> Skill reference: vercel-react-best-practices — used for the server-rendered list with client leaves for inputs only, and `async-parallel` where the page loads more than one query (later RFCs).
> Skill reference: supabase-postgres-best-practices — used for `query-composite-indexes` and `security-rls-performance` (explicit `user_id` predicate).
> Skill reference: shadcn — used for Table, Select, Input and Badge.

## Security Considerations
- Invoker function with RLS; no user input interpolated into filter strings.
- Only list columns are returned.

## Applicable Development Rules
CLAUDE.md §4 (pure `lib/stages.ts`), §5 "Data flow" (search and filter in URL params; Server Components), §5 "Performance" (only needed columns; no pagination below 500), §6 "Accessibility", §6 "Responsive" (360 px, 44 px targets), §1 (F11 empty-state UX not built early).

## Open Questions
None. Resolved 2026-12-16: one plain line each for the empty and no-results states is approved for v0.1.
