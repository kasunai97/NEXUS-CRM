# RFC-012: Streaming generation route and idempotency

## Summary
This RFC adds the streaming half of the generation service (F25):
- a single Route Handler, `POST /api/generate`, that streams model output to the browser as a **plain text stream**. The stream is consumed by the `@ai-sdk/react` hooks: `useObject` for the brief (JSON text) and `useCompletion` with `streamProtocol: "text"` for drafts (owner decision, 2026-12-16).
- a small **settle** Server Action the client calls when a stream ends. It confirms on the server that the generation completed and was valid, runs the type's server-side post-processing (grounding for the brief), and returns the final savable content or the exact error code.
- request-ID idempotency at the HTTP boundary, and handling of client disconnects.

The generation types register their specs in later RFCs: the brief in RFC-018, drafts in RFC-021 and RFC-022. Here the route and the settle action are verified with a test-only spec and the mock model.

## Features Addressed
- F25 — Generation service (Must, v0.1). **Part 2:** the streaming path, Route Handler, settle step, disconnects and `maxDuration`.

## Dependencies
- **Requires:** RFC-011
- **Enables:** RFC-013 (the hook wrappers), RFC-014, RFC-015, RFC-018, RFC-021, RFC-022

## Estimated Effort
23.0 h: the second half of F25 (46 h in total).

## Technical Design

### Data Model Changes
None.

### Why the hooks, and why a settle step (owner decision: hooks unless they can't support idempotency or grounding)
- **Request-ID idempotency: supported.** `useObject().submit(input)` sends `input` as the JSON body, and `useCompletion().complete(prompt, { body })` merges `body` into the request. Both carry `{ requestId, type, prospectId }`. Both hooks also accept a custom `fetch`. Per the AI SDK reference docs (ai-sdk.dev, read 2026-12-16), re-verify against the installed version.
- **Grounding: supported, with one extra step.** `useObject` parses a text stream of the model's JSON against a schema. That stream can carry only the model's own object, not a server-post-processed one. The grounded `BriefContent` therefore comes from the settle action after the stream ends, and the brief shows "checking…" until then (CLAUDE.md §5). The pass rate is computed on the server at the end of the stream, from the server's own copy of the output.
- **Closed error codes.** A text stream can't carry a typed error. Errors before any content are returned as JSON with an HTTP status and read by the custom `fetch`. Errors after content has started are recorded on the `generations` row, and the settle action returns them.
- **Result:** no custom NDJSON protocol is needed. The text-stream approach and the settle step are the documented reasons for the two additions.

### API Surface

```ts
// src/lib/generation-request.ts: pure Zod, shared by client and server
export const streamedGenerationTypeSchema = z.enum(["brief", "first_touch", "follow_up"]);
export const generateRequestSchema = z.object({
  requestId: z.uuid(),
  type: streamedGenerationTypeSchema,
  prospectId: z.uuid(),
  prompt: z.string().max(0).optional(),   // useCompletion always sends `prompt`; we send "" and ignore it
});
export type GenerateRequest = z.infer<typeof generateRequestSchema>;

export const GENERATION_ID_HEADER = "x-generation-id";
export const GENERATIONS_REMAINING_HEADER = "x-generations-remaining";   // added by RFC-014
```

```ts
// src/app/api/generate/route.ts
export const runtime = "nodejs";
export const maxDuration = 300;            // [Assumes RFC-003 recommendation]
export async function POST(req: Request): Promise<Response>;
```

| Situation | Response |
|---|---|
| Body fails `generateRequestSchema` | `400` JSON `{ ok: false, error: { code: "validation_error", message } }` |
| No user | `401` `unauthorized` |
| Prospect not found (RLS) | `404` `not_found` |
| Duplicate request ID (in flight or completed) | `409` `duplicate_request` |
| Cap reached (RFC-014) | `429` `cap_reached` |
| Provider error, demo limit or timeout **before the first chunk** (after the one automatic retry) | `502` `provider_error` / `503` `demo_limit_reached` / `504` `timeout` |
| Accepted | `200`, `Content-Type: text/plain; charset=utf-8`, header `x-generation-id`; body is the model's text (drafts) or JSON text (brief) |

```ts
// src/server/ai/generation-service.ts (extends RFC-011)
export type StreamingSpec<TInput, TRaw, TFinal> = GenerationSpec<TInput, TRaw> & {
  mode: "object" | "text";
  /** Loads and assembles inputs for a prospect via queries + input-assembly.ts (RLS). */
  loadInput: (prospectId: string) => Promise<Result<TInput>>;
  /** Text mode: turns the complete text into the raw output (e.g. parseDraftText). Pure. */
  parseText?: (text: string) => unknown;
  /** Pure post-processing of a valid raw output into savable content (e.g. grounding, RFC-017/018). */
  finalize: (raw: TRaw, input: TInput) => { data: TFinal; groundingPassRate?: number | null };
  finalSchema: z.ZodType<TFinal>;
};
export async function startStreamingGeneration(
  spec: StreamingSpec<unknown, unknown, unknown>, ctx: GenerationContext,
): Promise<Result<{ generationId: string; stream: ReadableStream<Uint8Array> }>>;
// Resolves only after the first chunk arrives (or fails), so pre-content failures keep their exact codes.

// src/server/ai/specs.ts: registry; each later RFC adds its entry
export const STREAMING_SPECS: Partial<Record<StreamedGenerationType, StreamingSpec<unknown, unknown, unknown>>>;
```

```ts
// src/features/generation/actions.ts
export const settleGenerationSchema = z.object({
  generationId: z.uuid(),
  prospectId: z.uuid(),
  type: streamedGenerationTypeSchema,
  output: z.unknown().nullable(),        // the hook's final object (brief) or completion text (drafts); null after a stream error
});
export async function settleGenerationAction(
  input: z.infer<typeof settleGenerationSchema>,
): Promise<Result<{ content: unknown; remaining: number }>>;
// 1) getUser; read the generations row (RLS; select only outcome, error_code, type, prospect_id)
// 2) outcome still null → wait up to 3 s (poll every 250 ms); still null → "provider_error"
// 3) outcome ≠ 'ok' → return its error_code (timeout, provider_error, invalid_output, demo_limit_reached, client_aborted…)
// 4) outcome 'ok' → validate `output` with the spec's raw schema (or parseText first); spec.finalize with
//    freshly loaded input; validate with finalSchema → { content }
// No model call, no write, no cap use. `content` is the only savable value (RFC-013).
```

The feature folder `src/features/generation/` is new. It holds only this action and its schema, because the settle step is shared by the brief and the drafts.

### Key Implementation Details
**Order of work in the route handler:**
1. Parse the body.
2. `auth.getUser()`.
3. `spec.loadInput` (RLS read).
4. `begin_generation` (RFC-011, RFC-014).
5. Start the AI SDK text stream (`streamText`, with structured `Output.object` for `object` mode; verify the API in the installed version) without tools.
6. **Await the first text chunk.** The automatic transient retry (RFC-011) happens only here, before anything is sent.
7. Return `200` with a `ReadableStream` that emits the first chunk and then pipes the rest.

Failures before step 7 finish the row and return JSON with a closed `ErrorCode`.

**End of stream (on the server, inside the wrapping stream):**
- Validate the accumulated text: `JSON.parse` plus the raw schema for `object` mode, or `parseText` plus the raw schema for `text` mode.
- Valid: run `finalize` for the pass rate only, then `finish_generation('ok', …, groundingPassRate)` (RFC-017), and **then** close the stream normally. The client's `onFinish` therefore always comes after the row says `ok`.
- Invalid: finish the row as `error` / `invalid_output` and **error** the stream (`controller.error`), so the hook reports an error rather than a quietly truncated result.
- Provider error or per-attempt timeout mid-stream: finish the row (`error` or `timeout`, with the code), then error the stream. There is **no retry after content has been sent**, because the user has already seen it.

**Client disconnect:** when `req.signal` aborts, the provider call is aborted and the row is finished as `error` / `client_aborted`. It doesn't count against the cap (RFC-014), and nothing is saved (F25 edge case).

**Other rules:**
- **The settle step is what makes the result final:** the hooks' own `object` or `completion` is shown while streaming but is never savable. Only the settle action's `content` is (RFC-013).
- **Response headers:** `Cache-Control: no-store`, `X-Accel-Buffering: no`, and `x-generation-id`.
- **Logging:** as in RFC-011 (IDs, codes, counts and durations only).

### UI Components
None (the hook wrappers are in RFC-013).

## Acceptance Criteria
From F25 (the parts this RFC owns):
- All model calls run on the server (Route Handler); the browser never contacts the provider.
- Streamed text for drafts; structured streaming for the brief.
- `maxDuration` 300 s [Assumes RFC-003 recommendation].
- The client disconnects mid-stream: log the outcome, don't count it against the cap, and save nothing.
- Duplicate submit (double-click or retry after a timeout): deduplicated on the request ID.
- The streamed partial structured output isn't savable until it is complete and validated: only the settle action's `content` is savable.

Integration criteria:
- Every failure reaches the client as a closed `ErrorCode`: through the JSON response before streaming, or through the settle action after.
- A stream that closes normally always means the row is `ok` and the output was valid; every other ending errors the stream.
- The latency targets of F25 are measured manually against the dev workspace per type (RFC-018, RFC-021, RFC-022). This RFC measures the time the route adds before the first chunk (< 100 ms beyond the provider's first token).

## Edge Cases and Risks
- **Proxies buffering the stream:** `X-Accel-Buffering: no`. Verify on a Vercel preview that the first chunk arrives promptly.
- **Two tabs, same request ID:** impossible in practice (random UUID per tab), but handled as a duplicate.
- **A late provider chunk after abort:** ignored; the row is already finished.
- **The settle action runs before the row is updated:** can't happen on a normal close (the row is written first). On an errored stream it can, which is why the action polls for up to 3 s.
- **The hooks' APIs change between versions:** the ai-sdk skill warns that UI hooks change often. The hook use is isolated in two wrappers (RFC-013).

## Testing Strategy
- **Unit:** `generateRequestSchema`, including the empty `prompt` from `useCompletion`.
- **Integration (mock model, local Supabase, test-only spec registered in the test):**
  - Text stream success (chunks, normal close, row `ok`)
  - Object stream success (row `ok`, `grounding_pass_rate` set by a test `finalize`)
  - Invalid complete output (stream errors, row `invalid_output`)
  - Transient error before the first chunk retries once
  - Transient error after the first chunk errors the stream with no retry
  - Pre-content timeout returns `504`
  - Client abort leaves the row `error` / `client_aborted`
  - `400`, `401`, `404`, `409`, `429` and `503` (demo mode) pre-stream responses
  - No tools passed
  - No content persisted anywhere
- **`settleGenerationAction`:**
  - `ok` returns finalized content
  - An error row returns its code
  - A pending row that becomes `ok` within 3 s
  - Another user's `generationId` gives `not_found`
  - A malformed `output` gives `invalid_output`
- **Hook compatibility (jsdom):** `useObject` and `useCompletion` (text protocol) consume a route `Response` built by the test. `submit` and `complete` send `requestId` in the body. The custom `fetch` sees the headers and turns a JSON error into a typed error (RFC-013).
- **E2E:** none.

> Skill reference: ai-sdk — used for `streamText` with structured output, the text stream, `useObject` and `useCompletion`, and mock streaming models. Verify every API in the installed version's bundled docs.
> Skill reference: vercel-react-best-practices — used for `async-api-routes` (start independent work early in the route handler).

## Security Considerations
- Auth checked server-side.
- Prospect access through RLS before any model call.
- The settle action reads only metadata from `generations` and re-runs pure post-processing on server-loaded input. A client can't obtain Verified labels it didn't earn, and the save step re-checks anyway (RFC-020).
- No content in logs (CLAUDE.md §2.9).
- Provider key server-only (§2.10).
- No tools (§2.3).

## Applicable Development Rules
CLAUDE.md §2.3, §2.4 (nothing persisted before Save), §2.9, §2.10, §3 (`@ai-sdk/react` 4.x for streaming hooks), §4 (`app/api/generate`), §5 "Data flow" (Route Handlers for streaming generation), §5 "AI generation" (partial output not savable; `requestId`; one retry on transient errors only; `maxDuration`), §5 "Performance" (stream generations), §6 "Testing".

## Verify at Implementation
1. The installed `@ai-sdk/react` exports `useObject` (not only `experimental_useObject`) and `useCompletion` with `fetch`, `body`, `streamProtocol: "text"`, `onFinish` and `onError` as described above. When the custom `fetch` throws, the hook must pass that error unchanged to `onError`.
2. With `streamText` plus `Output.object`, the text stream contains exactly the JSON that `useObject` expects, and the first chunk can be awaited before the response is returned.
3. When the server errors the stream (`controller.error`), both hooks call `onError` and not `onFinish`.

## Open Questions
None.
