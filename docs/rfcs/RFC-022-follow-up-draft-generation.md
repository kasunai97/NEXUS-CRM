# RFC-022: Follow-up draft generation

## Summary
This RFC adds **Suggest follow-up** on the prospect record at any stage (F35). It is a prompt variant of the first-touch draft (owner decision A5): the same streaming pipeline, panel and content schema, with its own prompt and input assembly. The inputs are the stage, the prospect's name, company and role, the saved brief, the last saved draft, the last 10 logged replies and notes, and the tone profile. Per owner decision P4 it stays in A6. It reads the `activities` table that exists since RFC-006; the logging UI arrives in RFC-025, which also verifies the full-context follow-up end to end.

## Features Addressed
- F35 — Follow-up draft generation (Must, v0.1)

## Dependencies
- **Requires:** RFC-006 (`activities`), RFC-021 (draft panel, content schema, tone resolution); RFC-001 (data flow incl. C5)
- **Enables:** RFC-023 (save for follow-ups), RFC-025 (integration criterion with logged activities)

## Estimated Effort
9.2 h: F35 (1 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
None.

### API Surface

```ts
// src/features/activities/queries.ts (new feature folder; RFC-025 adds actions and components)
import "server-only";
export type GenerationActivity = { type: "reply" | "note"; body: string; occurred_at: string };
export async function getRecentActivitiesForGeneration(prospectId: string, limit: 10): Promise<GenerationActivity[]>;
// select type, body, occurred_at where prospect_id = $1 and type in ('reply','note') order by occurred_at desc limit 10

// src/features/drafts/queries.ts
export async function getLastSavedDraft(prospectId: string): Promise<DraftContent | null>;
// latest by saved_at among first_touch and follow_up artifacts (RFC-023 saves them)

// src/server/ai/input-assembly.ts (extends RFC-021)
export type FollowUpInput = {
  prospect: Pick<GenerationProspect, "id" | "stage" | "name" | "company" | "role">;   // C5
  savedBrief: BriefContent | null;
  lastSavedDraft: DraftContent | null;
  activities: GenerationActivity[];       // ≤ 10, newest first
  tone: ResolvedTone;
};
export function assembleFollowUpInput(input: FollowUpInput): { system: string; prompt: string };

// src/server/ai/prompts/follow-up.ts
export const PROMPT_VERSION = "follow-up@1";
// src/server/ai/specs.ts
export const followUpSpec: StreamingSpec<FollowUpInput, DraftContent, DraftContent>;  // mode "text", strong tier, timeout 45 s
```

`streamedGenerationTypeSchema` already includes `follow_up` (RFC-012). This RFC registers its spec.

### Key Implementation Details
- **Inputs** are exactly RFC-001's follow-up row, as amended by owner decision **C5** [Assumes RFC-001 recommendation]:
  - prospect `stage`, `name`, `company`, `role`
  - the saved brief
  - the last saved draft (`first_touch` or `follow_up`)
  - the last 10 `reply`/`note` activities with dates
  - tone or default

  Never the email, paste, company details, notes, URLs or `stage_change` activities. Each activity is its own data block, labelled with its type and ISO date.
- **Prompt rules:** reference the latest reply when there is one; fit the stage (for example Replied vs Contacted); ≤ 120 words; one clear ask; banned phrases avoided; never invent prior conversation; plain text in the same `Subject:` format.
- **Weaker-context notice** (F35 edge case): when there are no activities **and** no saved draft, the panel shows "No earlier outreach or logged replies yet; this follow-up has less context." Generation proceeds. (This copy isn't in the PRD. It is a low-risk choice, CLAUDE.md §8.4.)
- **Reuse:** `DraftPanel` with `kind: "follow_up"` and the button label "Suggest follow-up". The default-tone reminder and the saved-brief notices from RFC-021 apply here too.
- **Long pasted replies with quoted history:** bounded by the 10,000-character limit per activity (RFC-025). Worst-case cost ≈ $0.07 (RFC-001).

### UI Components
- The record page's generation area gets a **Suggest follow-up** button (J2.1), available at every stage, rendering a second `DraftPanel` (`kind: "follow_up"`) below the first-touch panel.
- States are the same as RFC-021. Save, copy and the accumulation of follow-ups come in RFC-023.

## Acceptance Criteria
From F35:
- Available from the prospect record at any stage.
- Uses at most the last 10 activities (replies and notes from the FR-L5 activity list, **not** the timeline).
- Saved as an artifact of type `follow_up`: the save is implemented in RFC-023 and accumulates.
- 15 s p90. Measured against the dev workspace [Assumes RFC-001 recommendation].
- Built as a prompt variant of F34, reusing its pipeline, streaming and draft UI (owner decision A5).
- No prior outreach or activities: still generate, with a weaker-context notice.

From C5 (owner decision, 2026-12-16): the inputs include stage and prospect name, company and role, and never the email.

Integration criteria (verified in RFC-025 once logging exists): after logging a reply via the UI, the next follow-up's assembled input contains that reply.

## Edge Cases and Risks
- **More than 10 activities:** only the 10 newest are sent (query `limit 10`).
- **`stage_change` activities are excluded** from the input, while the stage itself is included.
- **An activity body containing injection text:** a data block; RFC-014 fixtures.
- **Brief never saved, draft never saved, no activities:** still generates, with both notices.

## Testing Strategy
- **Unit:** `assembleFollowUpInput`:
  - Includes stage, name, company and role (C5)
  - Never the email, paste, details, notes, URLs or `stage_change`
  - At most 10 activities, newest first
  - Every activity wrapped
  - 100% branches (with and without brief, draft and activities)
- **Integration (mock model, local Supabase; activities inserted directly in test setup):**
  - Success
  - 12 activities in the database gives 10 in the input
  - `stage_change` rows excluded
  - Validation error
  - Cap reached
  - Provider error
  - Invalid output
  - Timeout
  - Duplicate `requestId`
  - Nothing persisted
- **Component:** the weaker-context notice appears with no activities and no saved draft.
- **E2E:** none in v0.1. J2.3 becomes testable in v1.0.

> Skill reference: ai-sdk — used for reusing the text-streaming spec with a different prompt.

## Security Considerations
- CLAUDE.md §2.8 (C5-amended inputs; no email), §2.3, §2.4, §2.7, §2.9.
- Activity queries run under RLS.

## Applicable Development Rules
CLAUDE.md §2.3, §2.4, §2.7–§2.9, §4 (prompt file with `PROMPT_VERSION`; inputs only in `input-assembly.ts`), §5 "AI generation", §7 ("Simplified scopes are final": F35 is a prompt variant of F34), §6 "Testing".

## Open Questions
1. Approve the weaker-context notice copy (not specified in the PRD).
