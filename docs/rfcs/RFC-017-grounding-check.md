# RFC-017: Grounding check

## Summary
This RFC builds the trust-critical check that decides whether a brief fact is **Verified**. A fact stays Verified only if its `source_quote` (3 or more words) appears in the user's own input after robust Unicode, whitespace and case normalization. Otherwise it moves to **Inferred** with the label "source not found". The check is a pure, fully tested function in `src/lib/grounding.ts`.

It is built **before** brief generation (phase-plan resolution P6), so RFC-018 uses a function that is already at 100% branch coverage. This RFC also adds the grounding pass rate to the `generations` row and the plumbing that lets a streaming spec's `finalize` step (RFC-012) report it.

## Features Addressed
- F30 — Grounding check (verified vs inferred) (Must, v0.1). The check, its normalization and the pass-rate logging. The visual separation is delivered in RFC-019, and storage as separate structures in RFC-018 and RFC-020.

## Dependencies
- **Requires:** RFC-006, RFC-011 (`finish_generation`), RFC-012 (`finalize` in the streaming spec, end-of-stream handling, settle action)
- **Enables:** RFC-018, RFC-019, RFC-020

## Estimated Effort
18.4 h: F30 (2 d × 8 h × 1.15).

## Technical Design

### Data Model Changes
Migration `add_grounding_pass_rate_to_generations`:

```sql
alter table public.generations
  add column grounding_pass_rate numeric(4,3) check (grounding_pass_rate between 0 and 1);
```

In the same migration, `finish_generation` is dropped and recreated with an extra trailing parameter, `p_grounding_pass_rate numeric default null`, and the same grants. The update rule (`ok` is terminal) is unchanged.

### API Surface

```ts
// src/lib/grounding.ts: pure; 100% branch coverage (CLAUDE.md §6)
export const MIN_QUOTE_WORDS = 3;
export const FIELD_SEPARATOR = "\u0000";  // normalizeForGrounding strips U+0000 from all text, so no
                                          // normalized quote can contain it → no cross-field matches

/** Unicode-robust normalization applied identically to quotes and to every input field. */
export function normalizeForGrounding(text: string): string;

export type GroundingField = { label: string; value: string | null };
export function buildGroundingCorpus(fields: GroundingField[]): string;   // normalize each, join with FIELD_SEPARATOR

export type CandidateFact = { text: string; source_quote: string; kind: "profile" | "signal" };
export type GroundingOutcome = {
  verified: CandidateFact[];
  demoted: Array<Omit<CandidateFact, "source_quote"> & { reason: "source_not_found" }>;
  passRate: number | null;                 // verified / candidates; null when there are no candidates
};
export function groundFacts(facts: CandidateFact[], corpus: string): GroundingOutcome;
```

**Normalization steps, in order:**
1. `String.prototype.normalize("NFKC")`. This folds compatibility forms (for example full-width characters and ligatures) and turns `…` (U+2026) into `...`.
2. Map quotes: `‘ ’ ‚ ‛ ′` → `'`; `“ ” „ ‟ ″ « »` → `"`.
3. Map dashes: `‐ ‑ ‒ – — ― −` → `-`.
4. Remove zero-width and soft-hyphen characters (`U+00AD`, `U+200B–U+200D`, `U+2060`, `U+FEFF`) and every C0/C1 control character except whitespace. This includes U+0000, which is what makes the separator safe.
5. Turn every Unicode whitespace (including NBSP `U+00A0`, `U+202F`, line and paragraph separators, `\r\n`, `\t`) into a single space.
6. `toLowerCase()`.
7. Trim.

**Verification rule:** a fact is verified iff `wordCount(q) >= 3` **and** `corpus.includes(q)`, where `q = normalizeForGrounding(source_quote)` and words are runs of non-space characters. Anything else is demoted with `reason: "source_not_found"` (F30 AC; quotes under 3 words are automatically Inferred).

```ts
// src/server/ai/generation-service.ts (extends RFC-012)
// StreamingSpec.finalize returns { data; groundingPassRate?: number | null } (RFC-012).
// At the end of the stream the route passes groundingPassRate to finish_generation (metadata only, CLAUDE.md §2.9).
// settleGenerationAction runs the same finalize to return the grounded content the user sees.
```

### Key Implementation Details
- **Corpus fields** (F30 AC; PRD 7.3): prospect `name`, `company`, `role`, `website`, `linkedin_url`, `profile_paste`, `company_details`, `notes`. RFC-018 builds them in `input-assembly.ts` from the same rows sent to the model. The **email isn't in the corpus**, because it isn't sent to the model either (RFC-001 data flow) [Assumes RFC-001 recommendation].
- **The check runs on the server**, after the complete output passes schema validation: at the end of the stream (for the pass rate) and in the settle action (for the content shown), both through `finalize` (RFC-012). The client never decides Verified. RFC-020 re-runs `groundFacts` at save time against the current input, so a tampered client payload can't forge a Verified label.
- **Paraphrased quotes** are correctly demoted. This is accepted behaviour (F30 edge case).
- **Performance:** a 40k-character corpus and up to 15 facts means at most 15 `includes` calls, well under 1 ms.

### UI Components
None here. The visual separation is in RFC-019.

## Acceptance Criteria
From F30:
- After generation, the server normalizes whitespace and case, then checks that each `source_quote` (**≥ 3 words**) is a substring of the concatenated input (paste, company details, notes and prospect fields).
- Facts that fail move to "Inferred" with the label **"source not found."** (Label rendering is in RFC-019.)
- The pass rate is logged on the `generations` row as a quality signal.
- Verified and Inferred are stored as separate structures in `artifacts.content` (the schema in RFC-018; persisted in RFC-020). Visually distinct sections are in RFC-019.
- ~~Eval gate: 0 verified facts without a source quote in the input (F27).~~ The eval harness is v1.0. This RFC's unit tests enforce the same invariant on fixtures.
- Normalization also covers Unicode: smart vs straight quotes, en and em dashes, non-breaking spaces, ellipsis characters, and line breaks inside the paste.
- A quote that matches only across the boundary of two concatenated fields doesn't match (non-matching separator).
- Pure function with thorough unit tests (Vitest).

## Edge Cases and Risks
- Quotes under 3 words are Inferred.
- Cross-field boundary: prevented by `FIELD_SEPARATOR`, with a dedicated test (the last words of company details plus the first words of notes).
- **The user edits a saved brief's verified fact text:** the label refers to the generated quote; the label is kept and `was_edited` is stored (FEATURES assumption, implemented in RFC-020).
- **NFKC side effects:** NFKC can fold characters like `ﬁ` → `fi` and superscripts. That is acceptable because it is applied to both sides.
- **Turkish dotted I and other locale casing:** `toLowerCase` is locale-independent, and both sides get the same treatment.
- **Invisible characters inside words** (for example a soft hyphen, U+00AD, which web pages often contain): removed in step 4 together with the zero-width characters. A dedicated test covers it.
- **Quotes that are entire long paragraphs:** fine (substring).

## Testing Strategy
- **Unit (`grounding.test.ts`), 100% branch coverage:**
  - Each normalization rule individually (smart quotes, every dash, NBSP, narrow NBSP, ellipsis, CRLF, tabs, zero-width, soft hyphen, NFKC full-width, case)
  - Combined pastes copied from web pages with mixed characters
  - Exact 2-word and 3-word quotes
  - Quotes with leading or trailing punctuation differences: they fail, which is documented and accepted
  - The cross-field boundary test
  - Empty corpus
  - No facts gives a `passRate` of `null`
  - All pass gives 1; mixed gives the ratio
  - A quote containing U+0000 is stripped and so can't bridge fields
- **Property test (fast-check is not added; plain generated loops):** for random corpora and random substrings of 3+ words taken from them (after normalization), `groundFacts` always verifies.
- **Integration:** with RFC-018 (`grounding_pass_rate` written to the row).
- **pgTAP:** the column check constraint; `finish_generation` stores the rate.
- CLAUDE.md §6: 100% branch coverage for the fact-check (grounding) code.

> Skill reference: vitest — used for coverage thresholds per file (100% branches on `src/lib/grounding.ts`) and table-driven tests (`test.each`).

## Security Considerations
- The Verified label is computed only on the server and recomputed at save (RFC-020).
- The pass rate is metadata; no quote text is logged (CLAUDE.md §2.9).

## Applicable Development Rules
CLAUDE.md §4 ("Trust-critical logic … lives in `lib/` as pure, tested functions"), §5 "AI generation" (grounding per 7.3 and F30, Unicode normalization, non-matching separator; "checking…" until complete, in RFC-019), §6 "Testing" (100% branches), §6 "Errors and logging" (the exact label `source not found`).

## Open Questions
None.
