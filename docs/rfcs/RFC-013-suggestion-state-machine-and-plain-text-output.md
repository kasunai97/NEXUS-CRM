# RFC-013: Suggestion state machine and plain-text output

## Summary
This RFC builds the one shared client-side pattern for every AI output (F53):
- a pure state machine (idle → streaming → suggested → editing → saved | discarded | error)
- the `useSuggestion` core hook, and two thin wrappers that drive it from the `@ai-sdk/react` hooks (`useObject` for the brief, `useCompletion` for drafts) plus the RFC-012 settle action
- a visually distinct **Suggested** panel
- the unsaved-suggestion guard (`beforeunload`, plus link interception on the prospect record only)

It also delivers plain-text rendering for all model output (F54). Paste parse (RFC-016), briefs (RFC-019, RFC-020) and drafts (RFC-021, RFC-023) all reuse it, so the rules "nothing stored before Save" and "Regenerate never overwrites" are enforced in one place.

## Features Addressed
- F53 — Suggested state and unsaved-suggestion handling (Must, v0.1)
- F54 — Plain-text rendering of AI output (Must, v0.1)

## Dependencies
- **Requires:** RFC-008 (record page, where the link guard is scoped), RFC-012 (route, headers, settle action)
- **Enables:** RFC-014 (counter in the controls), RFC-015, RFC-016, RFC-019 to RFC-023

## Estimated Effort
23.0 h: F53 (2 d → 18.4 h) + F54 (0.5 d → 4.6 h).

## Technical Design

### Data Model Changes
None. By design, suggestions never reach the database (CLAUDE.md §2.4).

### API Surface

```ts
// src/lib/suggestion-machine.ts: pure reducer, 100% branch coverage target
export type SuggestionStatus = "idle" | "streaming" | "suggested" | "editing" | "saved" | "discarded" | "error";

export type SuggestionState<T> = {
  status: SuggestionStatus;
  requestId: string | null;        // reused by Retry (F55)
  generationId: string | null;     // becomes artifacts.source_generation_id on save
  partial: unknown | null;         // streaming preview only; never savable
  original: T | null;              // the settle action's validated content
  value: T | null;                 // current (possibly edited) value
  wasEdited: boolean;
  saving: boolean;
  error: { code: ErrorCode; message: string; phase: "generate" | "save" } | null;
};

export type SuggestionAction<T> =
  | { type: "GENERATE"; requestId: string }
  | { type: "STARTED"; generationId: string }
  | { type: "PARTIAL"; data: unknown }          // the hook's partial object or completion text so far
  | { type: "SETTLING" }                        // stream closed; waiting for the settle action ("checking…")
  | { type: "FINAL"; generationId: string; data: T }
  | { type: "GENERATE_FAILED"; code: ErrorCode; message: string }
  | { type: "EDIT"; value: T }
  | { type: "SAVE_STARTED" }
  | { type: "SAVE_SUCCEEDED" }
  | { type: "SAVE_FAILED"; code: ErrorCode; message: string }
  | { type: "DISCARD" }
  | { type: "RETRY" }                 // same requestId (RFC-015)
  | { type: "RESET" };

export function suggestionReducer<T>(state: SuggestionState<T>, action: SuggestionAction<T>): SuggestionState<T>;
export const isUnsaved = (s: SuggestionState<unknown>) =>
  s.status === "streaming" || s.status === "suggested" || s.status === "editing";
```

Transition rules (selected):
- `GENERATE` is allowed from `idle`, `saved`, `discarded` and `error` (a generate failure only). It creates a new `requestId`.
- Regenerate from `suggested` or `editing` is a `DISCARD` followed by `GENERATE` (with confirmation in the UI).
- `SETTLING` keeps `streaming` (the status stays unsaved) and sets a `settling` flag. `FINAL` moves `streaming` to `suggested`.
- `EDIT` moves `suggested` to `editing` and sets `wasEdited` when the value differs from `original` (deep equality).
- `SAVE_*` is allowed only from `suggested` or `editing`. `SAVE_FAILED` keeps `value` and stays in the same status with `error.phase = "save"` (CLAUDE.md §6).
- Partial data can never become `value`, so it is never savable.

```ts
// src/components/suggestion/use-suggestion.ts (client): reducer + save/discard/edit, no transport
export function useSuggestion<T>(): {
  state: SuggestionState<T>;
  dispatch: React.Dispatch<SuggestionAction<T>>;
  edit(v: T): void; discard(): void;
  save(fn: (v: T, meta: { generationId: string; wasEdited: boolean }) => Promise<Result<unknown>>): Promise<void>;
};

// src/components/suggestion/generation-fetch.ts (client): the custom `fetch` given to both AI SDK hooks
export class GenerationHttpError extends Error { constructor(readonly code: ErrorCode, message: string); }
export function createGenerationFetch(onHeaders: (h: { generationId: string; remaining: number | null }) => void): typeof fetch;
// Non-2xx → parse the JSON Result error → throw GenerationHttpError(code). 2xx → report headers (RFC-012/014).

// src/components/suggestion/use-object-suggestion.ts (client): briefs
export function useObjectSuggestion<TRaw, T>(opts: {
  prospectId: string; type: "brief"; rawSchema: z.ZodType<TRaw>;
}): ReturnType<typeof useSuggestion<T>> & { generate(): void; retry(): void; stop(): void };
// useObject({ api: "/api/generate", schema: rawSchema, fetch: createGenerationFetch(...),
//   onFinish: ({ object }) → SETTLING → settleGenerationAction({ generationId, prospectId, type, output: object }) → FINAL | GENERATE_FAILED,
//   onError: (e) → GenerationHttpError ? GENERATE_FAILED(e.code) : settleGenerationAction(output: null) → its code })
// generate(): GENERATE (new requestId) → submit({ requestId, type, prospectId }); retry(): same requestId.
// A useEffect maps the hook's `object` to PARTIAL while streaming.

// src/components/suggestion/use-completion-suggestion.ts (client): drafts
export function useCompletionSuggestion<T>(opts: {
  prospectId: string; type: "first_touch" | "follow_up";
}): ReturnType<typeof useSuggestion<T>> & { generate(): void; retry(): void; stop(): void };
// useCompletion({ api: "/api/generate", streamProtocol: "text", fetch: createGenerationFetch(...), onFinish, onError })
// generate(): complete("", { body: { requestId, type, prospectId } }). Same settle flow as above.
```

Paste parse (RFC-016) isn't streamed: it calls its Server Action and dispatches `GENERATE`, `STARTED`, `FINAL` or `GENERATE_FAILED` on `useSuggestion` directly.

```tsx
// src/components/suggestion/plain-text.tsx (F54)
export function PlainText({ text, className }: { text: string; className?: string }): JSX.Element;
// Renders {text} as a React text child inside <p className="whitespace-pre-wrap break-words">. No HTML parsing,
// no Markdown, no linkify. URLs stay plain text (FR-U6).
```

### Key Implementation Details
- **Where the state lives:** only in React state in the browser (CLAUDE.md §5 "Data flow": the one shared state machine). `sessionStorage` persistence (optional in F53) is **not** built (owner decision, 2026-12-16): a reload loses an unsaved suggestion after the `beforeunload` prompt.
- **Unsaved guard (F53 simplified scope, decision A6):**
  - `UnsavedSuggestionsProvider` keeps a count of mounted suggestions where `isUnsaved` is true.
  - A `beforeunload` listener is active whenever the count is above 0 (browser-native prompt).
  - On the prospect record page, the provider also installs a capture-phase click listener on `document` for `a[href]` navigations (header nav included) and shows a Radix `AlertDialog`. The dialog names what will be lost, e.g. "Discard the unsaved research brief suggestion?" (CLAUDE.md §6: confirmation dialogs name what they affect).
  - Other in-app navigation (browser back, programmatic) isn't guarded: an accepted risk (A6).
- **Regenerate when something is saved:** the panel shows the new suggestion **alongside** the saved artifact. The saved one isn't touched (CLAUDE.md §2.5). Choosing Replace is implemented by each artifact RFC (RFC-020, RFC-023) on top of this state.
- **Dwell time:** `artifact_saved{dwell_ms}` is an event, deferred to v1.0 (owner decision C3). There is no sink in v0.1, so dwell time isn't captured (owner decision, 2026-12-16: deferred with the events).
- **New dependency:** `@ai-sdk/react` (4.x, listed in CLAUDE.md §3). Justification: the streaming hooks the owner chose for briefs and drafts.
- **Abort:** unmounting the panel or Discard while streaming calls the hook's `stop()`, which aborts the fetch. The server records `client_aborted` (RFC-012).

### UI Components
- `components/suggestion/suggestion-panel.tsx`: the visually distinct container:
  - dashed border, tinted background, and a **"Suggested"** badge with an icon and text (not colour alone, CLAUDE.md §6)
  - the streamed content sits in an `aria-live="polite"` region
  - an action bar slot (Save, Discard, Regenerate; Replace provided by callers)
- `components/suggestion/suggestion-status.tsx`: textual status ("Generating…", "Suggested: not saved yet", "Saved").
- `components/suggestion/unsaved-suggestions-provider.tsx` and `components/suggestion/discard-confirm-dialog.tsx`.
- `components/suggestion/plain-text.tsx` (F54).
- Motion: no animated shimmer when `prefers-reduced-motion: reduce` is set.
- Keyboard: every action is a button with a visible focus ring; the dialog traps focus and returns it.
- Mobile: the action bar wraps; targets are 44 px or more.

## Acceptance Criteria
From F53:
- The Suggested state is visually distinct (border, badge and background), not only by colour.
- No generated content is written to the database before Save (the `generations` row holds metadata only).
- Closing or reloading the tab with an unsaved suggestion asks for confirmation (`beforeunload`). So does following a link from the prospect record.
- Regenerate never overwrites saved content. Replace is explicit.
- ~~Dwell time (suggestion fully shown → Save) is captured for `artifact_saved{dwell_ms}`.~~ **Deferred to v1.0** with the event (owner decision C3).
- A reusable component and state machine: idle → streaming → suggested → editing → saved / discarded / error.

From F54:
- No `dangerouslySetInnerHTML` on model output, and URLs in output aren't auto-linked. Tested with an injection payload containing `<script>` and Markdown links.

Integration criteria:
- The reducer rejects (ignores) any attempt to save from `streaming`, `idle` or `error` (generate phase).
- `SAVE_FAILED` keeps every edit; Retry save is possible.

## Edge Cases and Risks
- **Two suggestions on one page** (brief and draft): the guard counts both; the dialog lists both.
- **The `beforeunload` text can't be customized** in modern browsers. Expected.
- **Capture-phase link interception** must ignore modified clicks (Ctrl or Cmd click, new tab) and `target="_blank"`. Those don't lose state.
- **React Strict Mode double effects:** listeners are installed idempotently.
- **A large settled payload:** fine at our sizes.

## Testing Strategy
- **Unit:** `suggestionReducer`, every transition and rejected transition, `wasEdited` detection, Retry reusing the `requestId`; `isUnsaved`.
- **Component (jsdom):**
  - `PlainText` renders `<script>alert(1)</script>` and `[x](https://evil.example)` as literal text, with no `<script>` or `<a>` elements in the DOM (F54 AC)
  - `SuggestionPanel` shows the badge text
  - The `aria-live` region exists
  - The guard dialog opens on a record-page link click with an unsaved suggestion and not on Ctrl-click
- **Integration:** `createGenerationFetch` (JSON error to `GenerationHttpError`; headers reported). `useObjectSuggestion` and `useCompletionSuggestion` against mocked route responses: chunks split at arbitrary boundaries, a normal close then settle `ok`, an errored stream then settle error code, and a pre-stream `429`.
- **E2E:** none in v0.1 (the J1 error paths become testable in v1.0).
- CLAUDE.md §6 "Integration … `<script>` / Markdown links rendered inert".

> Skill reference: ai-sdk — used for `useObject` and `useCompletion` options (`fetch`, `body`, `streamProtocol`, `onFinish`, `onError`, `stop`); verify against the installed `@ai-sdk/react`.
> Skill reference: vercel-react-best-practices — used for `rerender-*` rules (reducer state; stable callbacks) and keeping the hook in a client leaf.
> Skill reference: shadcn — used for AlertDialog, Badge and Card composition; semantic tokens for the Suggested styling.
> Skill reference: web-design-guidelines — used to review the panel for focus states, live regions and reduced motion.

## Security Considerations
- CLAUDE.md §2.4 (browser-only suggestions), §2.5 (no overwrite without Replace), §2.7 (plain text; lint already bans `dangerouslySetInnerHTML`).
- Model output is never parsed as HTML or Markdown.

## Applicable Development Rules
CLAUDE.md §2.4, §2.5, §2.7, §4 (`components/suggestion/`; pure reducer in `lib/`), §5 "Data flow" (the one `useSuggestion` state machine; no global state library), §6 "Accessibility" (Suggested not by colour alone; polite live region; dialogs name what they affect; reduced motion), §6 "Responsive".

## Verify at Implementation
1. The `@ai-sdk/react` hook behaviour listed in RFC-012 "Verify at Implementation", especially that `onError` receives the error thrown by the custom `fetch` unchanged.

## Open Questions
None. Resolved 2026-12-16: no `sessionStorage` persistence; dwell time deferred with the events.
