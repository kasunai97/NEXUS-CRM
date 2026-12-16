# RFC-019: Research brief suggestion display

## Summary
This RFC is the user-facing half of brief generation (F29) and the visual separation of F30. On the prospect record, a **Research brief** panel lets the user generate a brief and watch it stream in, with facts marked "checking…" until the server's grounding result arrives. The finished suggestion shows separate **Verified** and **Inferred** sections, the "source not found" and "From your notes" labels, and the fixed no-recent-signals line. In this RFC the suggestion can be generated, regenerated and discarded. Saving, editing and Replace come in RFC-020.

## Features Addressed
- F29 — Research brief generation (Must, v0.1). **Part 2:** streamed rendering, "checking…" state, and the fixed line in the Suggested state.
- F30 (UI part) — Verified and Inferred sections, visually distinct.

## Dependencies
- **Requires:** RFC-008 (record page), RFC-013, RFC-014 (counter, cap state), RFC-015, RFC-018
- **Enables:** RFC-020

## Estimated Effort
18.4 h: the second half of F29 (36.8 h total). The F30 UI work is inside F30's estimate (RFC-017), which has slack because its pure function is small.

## Technical Design

### Data Model Changes
None.

### API Surface
No new server API. The client uses `POST /api/generate` with `type: "brief"` (RFC-012, RFC-018).

```ts
// src/features/briefs/components/use-brief-suggestion.ts (client)
export function useBriefSuggestion(prospectId: string): ReturnType<typeof useObjectSuggestion<RawBrief, BriefContent>>;
// = useObjectSuggestion({ prospectId, type: "brief", rawSchema: rawBriefSchema }) (RFC-013): useObject streams,
//   then settleGenerationAction returns the grounded BriefContent (RFC-012)

// src/lib/brief-copy.ts (pure constants: exact PRD copy, CLAUDE.md §6)
export const NO_RECENT_SIGNALS_LINE = "No recent signals verified. Based only on information you provided." as const;
export const SOURCE_NOT_FOUND_LABEL = "source not found" as const;
export const FROM_YOUR_NOTES_LABEL = "From your notes" as const;
```

### Key Implementation Details
- **Partial rendering:** while streaming, `useObject` provides a partial `RawBrief`. Facts render in a single **"Facts (checking…)"** list, each with a neutral "Checking…" badge, because Verified labels are final only after grounding (F29 technical consideration; CLAUDE.md §5). Inferences, fit rationale and angles render as they arrive. After the stream closes, the "Checking…" badges stay until the settle action returns. Partial data is never savable (RFC-013).
- **When the settle action returns:** the view switches to the grounded `BriefContent`:
  - **Verified from your input:** each fact with a check icon and the visible text "Verified". Its source quote is shown as a quotation (`<blockquote>` with the text "Source:"), so the user can see the grounding (J1.3).
  - **Inferred (not verified):** each item with an "Inferred" text badge. A demoted fact also shows "source not found". A model inference shows its basis ("Based on: …").
  - Items with `kind: "signal"` also carry the tag **"From your notes"**, in both sections.
  - **Fit rationale** and **Personalization angles** (a numbered list).
  - The **fixed line** at the top of every brief, suggested and saved (RFC-020): "No recent signals verified. Based only on information you provided."
- **All model text** renders through `PlainText` (F54).
- **Regenerate** while a suggestion is unsaved asks for confirmation ("Discard this brief suggestion and generate a new one?"), then a new `requestId`. Regenerate while a brief is **saved** is handled in RFC-020.
- **Panel placement:** in the record's generation area. The panel appears only when this RFC lands, so there is no empty placeholder before.
- **Visual distinctness of Verified vs Inferred** (F30, CLAUDE.md §6): separate headed sections, plus icon, plus text badge, plus background. Never colour alone; contrast ≥ 4.5:1.

### UI Components
- `features/briefs/components/brief-panel.tsx` (client): owns `useBriefSuggestion` and composes `SuggestionPanel`, `GenerationButton`, `RemainingCounter`, `CapReachedNotice`, `GenerationError` and `DemoLimitNotice`.
- `features/briefs/components/brief-streaming-view.tsx`: partial rendering with "Checking…".
- `features/briefs/components/brief-view.tsx`: grounded rendering, read-only. RFC-020 adds the edit mode. Reused by the saved display.
- `features/briefs/components/fact-item.tsx` and `features/briefs/components/inference-item.tsx`.
- States:
  - Idle: a **Generate research brief** button with the counter
  - Streaming: "Generating research brief…" in a polite live region; the content area is `aria-busy`
  - Suggested
  - Error, cap reached, demo limit (RFC-014, RFC-015)
  - Discarded: back to idle
- Mobile at 360 px: sections stack; quotes wrap (`break-words`); the action bar wraps.
- Keyboard: every control is reachable; focus moves to the brief heading when the settled brief appears.
- Reduced motion: no skeleton shimmer.

## Acceptance Criteria
From F29 (the parts this RFC owns):
- Every brief shows the fixed line: **"No recent signals verified. Based only on information you provided."**
- News, funding, hiring or posts appear only if the user supplied them, labelled **"From your notes"**.
- Streams in, with first content in ≤ 5 s (p90): the first partial object is rendered as soon as it arrives.
- Shown in the Suggested state (F53) until saved.
- Structured streaming renders the facts list progressively, but the **Verified** labels are final only after the grounding check runs on the complete output: pending facts are shown as "checking…".

From F30 (UI part):
- Facts that fail move to "Inferred" with the label **"source not found."**
- Verified and Inferred sections are visually distinct.

From F53 and F55, as they apply to the brief: a distinct Suggested state; regenerate never overwrites saved content; errors with Retry; the cap and demo-limit states.

## Edge Cases and Risks
- **The stream fails after partial content:** the partial clears and the error shows with Retry (RFC-015); nothing is saved.
- **A brief with zero verified facts:** the Verified section shows "No facts could be verified from your input." (plain text), and the Inferred section shows the items.
- **Very long quotes:** wrap; no horizontal scroll at 360 px.
- **A partial object missing fields mid-stream:** guarded rendering (optional chaining); partial data is never validated as final.
- **The user navigates away mid-stream on the record page:** the guard asks (RFC-013); confirming aborts and the server records `client_aborted`.

## Testing Strategy
- **Unit:** the `brief-copy.ts` constants equal the PRD strings (a snapshot of the exact text).
- **Component (jsdom):**
  - The streaming view shows "Checking…" on every fact and no "Verified" text before the settle action returns
  - The final view separates the sections, shows "source not found" on demoted items and "From your notes" on signals, and always shows the fixed line
  - `<script>` and Markdown link payloads in fact text render inert (F54)
  - Verified and Inferred are distinguishable without colour: assert text badges exist
- **Integration:** `useBriefSuggestion` against a mocked route response and a mocked settle action: chunks, close and settled content; an errored stream after partial content and the settle error code.
- **E2E:** none in v0.1. J1.3 becomes testable in v1.0.

> Skill reference: ai-sdk — used for consuming partial objects from `useObject`; verify in the installed `@ai-sdk/react`.
> Skill reference: shadcn — used for Card, Badge, Separator and Button; semantic colour tokens for the Verified and Inferred backgrounds.
> Skill reference: web-design-guidelines — used to review the live region, `aria-busy`, focus on completion and contrast.
> Skill reference: vercel-react-best-practices — used for `rerender-*` (avoid re-rendering the whole brief per partial event; memoize item lists).

## Security Considerations
- CLAUDE.md §2.4 (suggestion only in the browser) and §2.7 (plain text, no auto-links).
- The Verified state comes from the server's grounding result only.

## Applicable Development Rules
CLAUDE.md §2.4, §2.5, §2.7, §5 "Data flow" (`useSuggestion`), §5 "AI generation" ("checking…" until the stream completes), §6 "Errors and logging" (exact copy: fixed line, `source not found`, `From your notes`), §6 "Accessibility" (Suggested, Verified and Inferred never by colour alone; polite live region; keyboard), §6 "Responsive".

## Open Questions
None.
