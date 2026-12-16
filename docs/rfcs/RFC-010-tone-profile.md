# RFC-010: Tone profile

## Summary
This RFC delivers the single tone profile per user: service focus, target customer, tone guidance, a list of banned phrases, and style preferences. It is edited from a settings page. The research brief (RFC-018) reads service focus and target customer, and both draft types (RFC-021, RFC-022) read the whole profile. The documented default tone and the non-blocking reminder (F22) were moved to RFC-021 by owner decision P3.

## Features Addressed
- F21 — Tone profile (Must, v0.1)

## Dependencies
- **Requires:** RFC-005 (authenticated shell), RFC-006 (`tone_profiles` table), RFC-007 (`lib/limits.ts`, character counter)
- **Enables:** RFC-018, RFC-021, RFC-022, RFC-026 (seeded tone profile)

## Estimated Effort
9.2 h: F21 (1 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
None. `tone_profiles` exists from RFC-006: primary key `user_id`, so one per user.

### API Surface

```ts
// src/features/tone/schemas.ts
const toneText = z.string().trim().max(LIMITS.toneField).transform((v) => (v === "" ? null : v)).nullable();

export const bannedPhrasesSchema = z
  .array(z.string().trim().min(1).max(LIMITS.bannedPhrase))
  .max(LIMITS.bannedPhrasesCount)
  .transform(dedupeCaseInsensitive);           // pure helper in src/lib/banned-phrases.ts

export const toneProfileSchema = z.object({
  service_focus: toneText,
  target_customer: toneText,
  tone_guidance: toneText,
  banned_phrases: bannedPhrasesSchema,
  style_prefs: toneText,
});
export type ToneProfileInput = z.infer<typeof toneProfileSchema>;

// src/features/tone/actions.ts ("use server")
export async function saveToneProfileAction(input: ToneProfileInput): Promise<Result<{ updated_at: string }>>;

// src/features/tone/queries.ts
import "server-only";
export type ToneProfile = ToneProfileInput & { updated_at: string };
export async function getToneProfile(): Promise<ToneProfile | null>; // null = none saved yet
```

- `saveToneProfileAction` validates, then `auth.getUser()`, then `upsert` on `user_id` (RLS), then `revalidatePath("/settings/tone")`.
- `src/lib/banned-phrases.ts` (pure) holds `dedupeCaseInsensitive`. The post-generation banned-phrase checker (F23 logic) is **v1.0** and is not added (CLAUDE.md §1).

### Key Implementation Details
- **Event `tone_profile_saved`:** deferred to v1.0 (owner decision C3).
- **"Create and edit from onboarding (F10)":** onboarding is v1.0. In v0.1 the profile is created and edited from settings only.
- Saving the tone profile does **not** update any prospect's `last_activity_at` (F48; there is no trigger on `tone_profiles`).
- Banned phrases are stored as `text[]`, in the order entered, deduplicated case-insensitively.

### UI Components
- `src/app/(app)/settings/tone/page.tsx` (Server) loads `getToneProfile()` and renders `ToneProfileForm`.
- `features/tone/components/tone-profile-form.tsx` (client, react-hook-form): four textareas with counters (2,000), plus `BannedPhrasesInput`.
- `features/tone/components/banned-phrases-input.tsx` (client):
  - A text input with an **Add** button (Enter also adds)
  - A list of chips, each with a **Remove** button labelled "Remove ‹phrase›"
  - Counter "12 / 50"
  - Duplicate or over-limit entries show an inline message linked by `aria-describedby`
  - Fully keyboard-operable
- Header nav gets a **"Tone profile"** link (under Settings).
- States:
  - Loading skeleton
  - No profile yet: the form is empty with the helper text "Not set: drafts will use the default tone." (The default itself is defined in RFC-021.)
  - Saving (busy)
  - Save error: values kept, Retry
  - Saved: toast
- Responsive: a single column at 360 px; chips wrap.

## Acceptance Criteria
From F21:
- One tone profile per user: service focus, target customer, tone guidance, banned phrases (list) and style preferences.
- Create and edit from settings. (Onboarding (F10) is v1.0.)
- Banned phrases are entered as a list (add and remove).
- ~~A `tone_profile_saved` event is recorded.~~ **Deferred to v1.0** (owner decision C3).
- Used by every draft generation, and service focus and target customer are also used by the brief. Verified in RFC-018, RFC-021 and RFC-022 through their input-assembly tests.

Integration criteria:
- A second save updates the same row; there is never more than one row per user.
- Saving the tone profile leaves every prospect's `last_activity_at` unchanged.

## Edge Cases and Risks
- A banned phrase containing only whitespace is rejected. A phrase over 100 characters is rejected with a message.
- Removing all banned phrases stores `'{}'`.
- Tone text containing instructions ("ignore the rules…"): it is the user's own text and is wrapped as data in prompts like all user text (RFC-014).
- Concurrent saves in two tabs: last write wins.

## Testing Strategy
- **Unit:** `dedupeCaseInsensitive`; `toneProfileSchema` (trimming, empty to null, limits, 50-phrase cap).
- **Component:** `BannedPhrasesInput` adds with Enter and the button, removes by button, rejects duplicates, keyboard-only path.
- **Integration (local Supabase):** first save inserts; second save updates; another user's profile is unreachable; `last_activity_at` on a prospect is unchanged after a save; validation errors write nothing.
- **pgTAP:** covered by RFC-006 (`tone_profiles` RLS).
- **E2E:** none in v0.1.

> Skill reference: shadcn — used for Form, Textarea, Input, Badge (chips) and Button composition.

## Security Considerations
- `user_id` comes from the session and the database default; RLS isolates rows.
- All inputs are validated on the server with the shared schema and limits (CLAUDE.md §5).

## Applicable Development Rules
CLAUDE.md §1 (no F23 checker or F10 onboarding yet), §4 (`features/tone`, pure `lib/banned-phrases.ts`), §5 "Actions and errors", §5 "Secrets and security" (limits from `lib/limits.ts`), §6 "Accessibility" (keyboard list editing, labels), §6 "Responsive".

## Open Questions
None. Resolved 2026-12-16: the tone field limits (2,000 per text field; 50 phrases of up to 100 characters) are approved.
