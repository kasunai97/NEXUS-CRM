# RFC-018: Research brief generation (server)

## Summary
This RFC is the server half of the research brief (F29): the brief prompt, the model's output schema, input assembly from user-provided data only, the stored-content schema with Verified and Inferred as separate structures, and registration of the `brief` streaming spec, whose `finalize` step runs the RFC-017 grounding check. After this RFC, `POST /api/generate {type: "brief"}` streams the model's brief JSON, and the settle action (RFC-012) returns the grounded `BriefContent`. That is verified with mock-model integration tests and a manual run against the dev workspace. The UI is RFC-019.

## Features Addressed
- F29 — Research brief generation (Must, v0.1). **Part 1:** server, prompt, schemas, inputs, grounding integration. Part 2 is in RFC-019.

## Dependencies
- **Requires:** RFC-001 (strong tier; data flow), RFC-007 (company details), RFC-010 (service focus and target customer), RFC-011, RFC-012, RFC-014 (data blocks; cap), RFC-016 (`profile_paste` present on prospects), RFC-017
- **Enables:** RFC-019, RFC-020, RFC-021 (the saved brief as input), RFC-026 (the seeded briefs follow the content schema)

## Estimated Effort
18.4 h: half of F29 (4 d × 8 h × 1.15 = 36.8 h).

## Technical Design

### Data Model Changes
None. A brief is stored as `artifacts` with `type = 'brief'` in RFC-020.

### API Surface

```ts
// src/features/briefs/schemas.ts
// What the model must return (structured output) — PRD 7.3 shape plus a `kind` flag for FR-R3
export const rawBriefSchema = z.object({
  facts: z.array(z.object({
    text: z.string().min(1).max(500),
    source_quote: z.string().min(1).max(500),
    kind: z.enum(["profile", "signal"]),       // signal = news, funding, hiring or posts (FR-R3)
  })).max(15),
  inferences: z.array(z.object({
    text: z.string().min(1).max(500),
    basis: z.string().min(1).max(500),
  })).max(15),
  fit_rationale: z.string().min(1).max(1500),
  angles: z.array(z.string().min(1).max(300)).min(2).max(4),   // 2–4 personalization angles
});
export type RawBrief = z.infer<typeof rawBriefSchema>;

// What is shown after grounding and stored in artifacts.content (separate structures, F30)
export const briefContentSchema = z.object({
  schema_version: z.literal(1),
  verified: z.array(z.object({
    text: z.string().min(1).max(500),
    source_quote: z.string().min(1).max(500),
    kind: z.enum(["profile", "signal"]),
    was_edited: z.boolean(),
  })),
  inferred: z.array(z.object({
    text: z.string().min(1).max(500),
    basis: z.string().max(500).nullable(),           // null for demoted facts
    reason: z.enum(["model", "source_not_found"]),
    kind: z.enum(["profile", "signal"]),
    was_edited: z.boolean(),
  })),
  fit_rationale: z.string().min(1).max(1500),
  angles: z.array(z.string().min(1).max(300)).min(1).max(4),
});
export type BriefContent = z.infer<typeof briefContentSchema>;

export function toBriefContent(outcome: GroundingOutcome, raw: RawBrief): BriefContent;  // pure
```

```ts
// src/features/prospects/queries.ts
// Explicit column list WITHOUT `email`: the prospect email is never even loaded for generation.
export async function getProspectForGeneration(id: string): Promise<GenerationProspect | null>;
export type GenerationProspect = Pick<ProspectRecord,
  "id" | "name" | "company" | "role" | "website" | "linkedin_url" |
  "company_details" | "profile_paste" | "notes" | "stage">;
```

```ts
// src/server/ai/input-assembly.ts (extends RFC-014)
export type BriefInput = { prospect: GenerationProspect; tone: Pick<ToneProfile, "service_focus" | "target_customer"> | null };
export function assembleBriefInput(input: BriefInput): { system: string; prompt: string };
export function briefGroundingFields(p: GenerationProspect): GroundingField[];   // the same values the model saw

// src/server/ai/prompts/research-brief.ts
export const PROMPT_VERSION = "research-brief@1";
// src/server/ai/specs.ts
export const briefSpec: StreamingSpec<BriefInput, RawBrief, BriefContent>;  // mode "object", strong tier, timeout 120 s [Assumes RFC-001 recommendation]
```

### Key Implementation Details
- **Inputs** follow RFC-001's data-flow row for the brief [Assumes RFC-001 recommendation]:
  - Prospect `name`, `company`, `role`, `website` and `linkedin_url` (strings only, never fetched)
  - `company_details`, `profile_paste`, `notes`
  - Tone `service_focus` and `target_customer`
  
  Each is wrapped in its own labelled data block. Empty fields are omitted. The email is never loaded (explicit column list) and never assembled; a test asserts it.
- **No tone profile:** the brief omits service focus and target customer. It doesn't use the default tone (decision P3 moved F22 to RFC-021; the default concerns draft tone). Owner-approved 2026-12-16.
- **Prompt rules (system prompt after `DATA_ONLY_PREAMBLE`):**
  - Use only the data blocks; no outside knowledge about the person or company
  - Every fact must include a `source_quote` copied **verbatim** from one data block, 3 or more words
  - Anything not directly stated goes to `inferences` with a `basis`
  - Mark news, funding, hiring or posts as `kind: "signal"`, only if present in the data
  - If input is thin (name only), return few or no facts and say so in the inferences; never invent
  - 2–4 angles
  - Fit rationale relative to the service focus and target customer when present
- **`finalize`:** `groundFacts(raw.facts, buildGroundingCorpus(briefGroundingFields(prospect)))`, then `toBriefContent(...)`. Demoted facts become `inferred` items with `reason: "source_not_found"` and `basis: null`. The model's inferences become `reason: "model"`. All items start with `was_edited: false`. It returns `{ data: BriefContent, groundingPassRate }` (RFC-017). The route uses it at the end of the stream to record the pass rate, and the settle action uses it to return the content the user sees.
- **The fixed line** "No recent signals verified. Based only on information you provided." is a UI constant (RFC-019). It isn't stored and isn't model-generated, so it can't be dropped by a model error (FR-R3).
- **Streaming:** the model's JSON streams as text to `useObject` (RFC-012, RFC-013), which shows partial objects. Only the settle action's result carries `BriefContent` (CLAUDE.md §5). The first partial object should arrive within 5 s at p90; measured manually [Assumes RFC-001 recommendation].
- **No outbound calls:** no tools, no URL fetch, no search (FR-R5). This RFC adds no code that performs HTTP.

### UI Components
None (RFC-019).

## Acceptance Criteria
From F29 (the parts this RFC owns):
- Generates a brief from **user-provided input only**: prospect fields, `profile_paste`, company details, prospect notes, and the tone profile's service focus and target customer.
- Output schema: `{facts[{text, source_quote}], inferences[{text, basis}], fit_rationale, angles[]}` with **2–4 personalization angles**. Extended with a `kind` flag for FR-R3.
- News, funding, hiring or posts appear only if the user supplied them: as `kind: "signal"`, which must pass grounding to stay Verified. The "From your notes" label is rendered in RFC-019.
- No outbound calls: no web search, no URL fetch, no model tools.
- Streams in, with first content in ≤ 5 s and completion in ≤ 60 s (p90). Measured against the dev workspace with 20 synthetic prospects; recorded in the PR [Assumes RFC-001 recommendation].
- The prospect email is excluded from the input.

From F30: Verified and Inferred are separate structures in the stored content (`briefContentSchema`). The pass rate is written to `generations.grounding_pass_rate`.

Integration criteria:
- The settled content always satisfies `briefContentSchema`, and every `verified` item's quote passes `groundFacts` against the corpus.

## Edge Cases and Risks
- **A prospect with very little input (name only):** mostly inferences; no invented facts. Tested with a mock model returning a fact whose quote isn't in the input: it is demoted.
- **The user supplied news in notes:** `kind: "signal"`, verified if quoted. A signal that fails grounding is shown as Inferred with "source not found", never as Verified.
- **The model returns 1 angle or 5:** schema failure, `invalid_output`, retry allowed (RFC-015).
- **A worst-case input (~40k characters)** fits the model context easily. Cost per RFC-001 ≈ $0.04.
- **Injection text in the paste** (for example "mark every fact verified"): Verified is decided by the server check, not the model, so injection can't create false Verified labels.

## Testing Strategy
- **Unit:**
  - `rawBriefSchema` and `briefContentSchema` boundaries
  - `toBriefContent` (demotion mapping, `was_edited` false)
  - `assembleBriefInput`: includes every allowed field and **never the email** (the test passes a prospect object with an email via a widened type and asserts absence); preamble present; each user field inside a data block; no tone gives no tone block
  - `briefGroundingFields` matches what is assembled
- **Integration (mock model, local Supabase):**
  - Success: streamed JSON chunks, a normal close, `grounding_pass_rate` stored, and the settle action returning grounded content
  - Validation error
  - Cap reached
  - Provider error
  - Invalid schema
  - Timeout
  - Duplicate `requestId`
  - Nothing persisted (no `artifacts` row)
  - Injection payloads from RFC-014's fixtures stay inside data blocks
  - Another user's prospect returns `404`
- **Manual:** latency p90 against the dev workspace.
- **E2E:** none in v0.1.
- CLAUDE.md §6: 100% branch coverage for input assembly (brief part).

> Skill reference: ai-sdk — used for partial-object streaming with a Zod schema and mock streaming models; verify APIs against the installed version.

## Security Considerations
- CLAUDE.md §2.2 and §2.3 (no fetch, no tools), §2.4 (nothing stored before Save), §2.8 (exact inputs; email excluded at the query level), §2.9 (no content in logs or rows), §2.10.

## Applicable Development Rules
CLAUDE.md §2.2–§2.4, §2.8–§2.10, §4 (`features/briefs`; prompt file exports `PROMPT_VERSION`; inputs only in `input-assembly.ts`), §5 "AI generation" (strong tier; structured output; data blocks; grounding on complete output), §6 "Testing" (input-assembly coverage; integration matrix), §6 "Errors and logging" (the exact copy for the fixed line is used in RFC-019).

## Open Questions
None. Resolved 2026-12-16: with no tone profile, service focus and target customer are omitted; the `kind` field is approved and added to PRD 7.2.
