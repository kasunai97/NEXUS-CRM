# RFC-001: AI provider and model routing (decision, OQ-3)

| | |
|---|---|
| **Type** | Decision RFC |
| **Resolves** | PRD 12.3 OQ-3; FEATURES 6.3 (OQ-3), decision 22 |
| **Phase** | A0 (weeks 1–2) |
| **Estimated effort** | 8 h (part of the 16 h A0 budget in FEATURES 7.4) |
| **Blocks** | RFC-011 to RFC-023, RFC-026 |
| **Status** | **Decision:** pending owner approval |

## Question

Which LLM provider(s) and models should Nexus CRM use for the five generation types in PRD 7.3? The choice must meet all of these:

1. **No training on API data**, and a DPA is available (PRD 7.4, NFR Privacy).
2. **Separate hard spend limits per project or API key**: demo $10/month, development $15/month. The fallback is one $20/month limit (FR-V6, PRD 10.4).
3. **Structured output** (Zod schema) for parse and brief, and **streamed text** for drafts, through Vercel AI SDK 7.x (PRD 7.1, CLAUDE.md §3).
4. **No tools** given to the model (FR-R5, CLAUDE.md §2.3).
5. **Latency targets at p90** (PRD 7.3): parse 10 s; brief 60 s with first content ≤ 5 s; drafts 15 s.
6. **Cost:** ≤ $10 per active user per month (NFR Cost).

It also fixes the **exact prospect data sent per generation**, which is the seed of the data-flow document (PRD 7.3, CLAUDE.md §2.8). This includes the C5 change the owner approved.

## Facts gathered (2026-12-16)

| Fact | Source | Status |
|---|---|---|
| Anthropic API: per-workspace **monthly spend limits** in the Console. API keys are scoped to one workspace. Workspace and organization limits are evaluated on every request | Anthropic Console docs (Workspaces) | Verified in docs. **Verify before deciding:** whether the limit blocks requests at once or with a lag, and the exact error returned when it is reached |
| Anthropic API: prepaid credits with no free tier (minimum purchase $5) | platform.claude.com pricing FAQ | Verified |
| Anthropic prices per MTok (input/output): Haiku 5.5 $0.10/$0.50 (prompts ≤ 100k tokens); Sonnet 5.5 $2/$10; Opus 5.5 $4/$20 | platform.claude.com pricing page | Verified 2026-12-16 |
| Anthropic tokenizer: Claude 4.7 and later produce about 30% more tokens for the same text | Same page | Verified |
| Anthropic commercial terms: no training on customer content from paid services; DPA incorporated by reference | anthropic.com/legal/commercial-terms | Verified. **Verify before deciding:** current API data retention (30 days in Anthropic's policy text; one third-party source says 7 days) |
| Anthropic first-party API routes globally by default; `inference_geo: "us"` costs 1.1×. No EU-only inference option was found | platform.claude.com pricing (data residency) | **Verify before deciding:** whether any EU inference option exists |
| OpenAI API: project-level monthly spend limits with an **"Enforce a hard limit"** toggle; returns HTTP 429 `project_spend_limit_exceeded`. Per-key limits also exist. Enforcement can lag a little | developers.openai.com spend-limits guide | Docs describe it. Forum posts from early 2026 called project limits "notification only", so the hard-limit toggle is recent. **Verify before deciding** |
| Google Gemini API: project spend caps in AI Studio with **about 10 minutes of lag**, so overages are possible. The hard stop is a billing-account tier cap ($250 at Tier 1). Paid tier: prompts not used to improve products. Prepay of at least $10 | ai.google.dev billing docs, Google blog | Verified in docs |
| Vercel AI Gateway: one key, many providers | Vercel docs (not re-checked) | **Verify before deciding:** hard budget per key or project, no-training terms passed through, and whether Gateway counts as an extra subprocessor |
| Current OpenAI and Gemini model names and per-token prices | Not checked | **Verify before deciding** |
| Latency of each candidate model with our prompt sizes | Not measured | **Verify before deciding** with the latency spike below |

## Options

| | A. Anthropic API direct (`@ai-sdk/anthropic`) | B. OpenAI API direct (`@ai-sdk/openai`) | C. Google Gemini API direct (`@ai-sdk/google`) | D. Vercel AI Gateway |
|---|---|---|---|---|
| Small tier (parse) | Claude Haiku 5.5 | Small GPT model (verify name) | Gemini Flash-class model (verify name) | Any, via Gateway |
| Strong tier (brief, drafts) | Claude Sonnet 5.5 (Opus 5.5 as an upgrade path) | Mid or large GPT model (verify) | Gemini Pro-class model (verify) | Any |
| No training on API data | Yes, by commercial terms | Yes, by API terms (verify current text) | Paid tier only | Depends on the underlying provider and Gateway terms (verify) |
| Hard limit per project or key | **Yes**, per workspace (monthly). Prepaid credits are a second hard stop | Yes, per project with the hard-limit toggle (recent; verify) | **No true hard stop per project** (about 10 min lag); billing-account tier cap only | Verify |
| Meets FR-V6 without the $20 fallback | Yes: two workspaces (`nexus-dev` $15, `nexus-demo` $10) | Yes: two projects, if the toggle works as documented | No: overage risk on a public demo | Unknown |
| Structured output with AI SDK 7 | Supported by the provider package. **Verify before deciding** with Haiku 5.5 and Sonnet 5.5 against the Zod schemas in RFC-016 and RFC-018 | Supported (verify) | Supported (verify) | Same as underlying |
| Streaming text | Yes | Yes | Yes | Yes |
| Prices known now | Yes (above) | No (verify) | No (verify) | No |
| Extra subprocessor | Anthropic | OpenAI | Google | Vercel (already a subprocessor) plus the provider |
| Swap cost later | Low: `providers.ts` is the only mapping (CLAUDE.md §5) | Low | Low | Lowest |

### Estimated cost per generation (option A)

Assumptions: about 4 characters per token, plus 30% for the newer tokenizer (about 3 characters per token). System prompt about 800 tokens. Prices from the table above.

| Generation | Model | Typical input / output tokens | Typical cost | Worst case (inputs at their limits) |
|---|---|---|---|---|
| Parse | Haiku 5.5 | 3,000 / 400 | ≈ $0.0005 | 20k-char paste ≈ 7,500 in → ≈ $0.001 |
| Research brief | Sonnet 5.5 | 5,000 / 1,200 | ≈ $0.022 | paste 20k + details 10k + notes 10k ≈ 14,000 in → ≈ $0.040 |
| First-touch draft | Sonnet 5.5 | 3,000 / 250 | ≈ $0.009 | ≈ 5,000 in → ≈ $0.013 |
| Follow-up draft | Sonnet 5.5 | 5,000 / 250 | ≈ $0.013 | 10 activities × 10k chars ≈ 35,000 in → ≈ $0.073 |

**Per active user per month (illustration):** 20 prospects × (1 parse + 1.5 briefs + 1.5 first-touch drafts + 2 follow-ups) ≈ 20 × $0.073 ≈ **$1.50**. That is well under the $10 NFR.

**Demo budget:** at the typical brief cost, $10 is about 450 briefs. One visitor at the default cap of 50/day can spend at most ≈ $2/day (all worst-case follow-ups: ≈ $3.65). RFC-003 uses these numbers for demo protection.

## Recommendation

**Option A: Anthropic API direct**, through `@ai-sdk/anthropic`:

- **Small tier:** Claude Haiku 5.5 (parse).
- **Strong tier:** Claude Sonnet 5.5 (brief, first-touch, follow-up).
- **Two workspaces with monthly limits:** `nexus-dev` at $15 (local, preview and staging, and evals in v1.0) and `nexus-demo` at $10 (the demo deployment only). One API key per workspace.
- **Small prepaid credit balance** per organization as a second hard stop.

Reasons:
1. It is the only option where we have verified both no-training terms and per-workspace limits evaluated on every request, plus prepaid credits as a backstop. That covers FR-V6 without the $20 fallback.
2. Prices are verified. The modelled cost is about 15% of the $10/user NFR, which leaves room for evals in v1.0.
3. Gemini's per-project cap has a lag, so it can overshoot. On a public demo that is the risk FR-V6 exists to prevent.
4. The provider can be swapped later, because model names live only in `src/server/ai/providers.ts` (CLAUDE.md §5).

**Before approving**, run a 2-hour latency and structured-output spike in the `nexus-dev` workspace with synthetic inputs: 20 calls per generation type at typical and worst-case sizes. Record p90 total latency, time to first token, and whether Zod-schema output parses. If Sonnet 5.5 misses the brief's first-content target (≤ 5 s), re-check prompt size before changing models.

## Model routing (input to RFC-011)

```ts
// src/server/ai/providers.ts: the only place model IDs appear (CLAUDE.md §5)
export const MODEL_TIER = {
  parse: "small",
  brief: "strong",
  first_touch: "strong",
  follow_up: "strong",
} as const satisfies Record<GenerationType, "small" | "strong">;

// Recommendation A (pending approval). Confirm the IDs against the provider's model list at setup.
export const MODEL_ID = { small: "claude-haiku-5-5", strong: "claude-sonnet-5-5" } as const;
```

The cost table (`src/server/ai/costs.ts`) holds USD per MTok for input and output per model ID. It is updated whenever prices change and is checked at checkpoint 2.

## Data flow: exact inputs per generation (v0.1)

This table replaces PRD 7.3 rows as the implementation reference. It includes the **C5 change the owner approved on 2026-12-16**: the follow-up row adds stage and prospect name, company and role. **The PRD row needs the same edit**, which the owner makes.

| Generation | Sent to the model | Never sent |
|---|---|---|
| Parse profile | `profile_paste` (as pasted, inside a data block). Nothing else | Everything else |
| Research brief | Prospect `name`, `company`, `role`, `website` (string only), `linkedin_url` (string only), `company_details`, `profile_paste`, `notes`; tone profile `service_focus` and `target_customer` | Prospect `email`; tone guidance, banned phrases and style prefs (not needed); other prospects |
| First-touch draft | Saved brief (verified facts, inferences, fit rationale, angles); prospect `name`, `company`, `role`; tone profile (`service_focus`, `target_customer`, `tone_guidance`, `banned_phrases`, `style_prefs`) or the documented default (F22) | Prospect `email`, `profile_paste`, `company_details`, `notes`, URLs |
| Follow-up draft | Prospect `stage`, `name`, `company`, `role` (**C5**); saved brief; last saved draft (latest saved `first_touch` or `follow_up`); last 10 activities of type `reply` or `note` (body and date); tone profile or default | Prospect `email`, `profile_paste`, `company_details`, `notes`, URLs; `stage_change` activities |

Rules that apply to every row:
- URLs are sent as plain strings. They are **never fetched** (FR-R5, CLAUDE.md §2.2).
- All user-supplied text is wrapped in data blocks with a random delimiter for each request (F28, RFC-014).
- No tools are passed (CLAUDE.md §2.3).
- `input-assembly.ts` is the only place these inputs are built. A unit test asserts that the prospect email never appears in any assembled input (CLAUDE.md §5).

Meeting notes (v1.1) are left out on purpose. Their row is written when v1.1 starts.

## Latency targets and timeouts (input to RFC-011, RFC-012)

| Generation | p90 target | Proposed server timeout per attempt | Retry |
|---|---|---|---|
| Parse | 10 s | 20 s | 1 automatic retry on transient errors only |
| Brief | 60 s (first content ≤ 5 s) | 120 s | Same |
| Drafts | 15 s | 45 s | Same |

All timeouts stay under the function `maxDuration` of 300 s (RFC-003).

## Risks

| Risk | Mitigation |
|---|---|
| The workspace limit lags or returns an error we don't recognize, so the demo-limit message doesn't show | A8 pre-launch task (F64): exhaust a $1 test workspace, record the exact error, and map it in RFC-011 |
| Data leaves the EU (global routing) | List it in the Privacy Policy (v1.0, F9) with SCCs from the DPA. RFC-002 records it |
| Retention period differs from what the Privacy Policy says | Verify before deciding. RFC-002 quotes whatever is confirmed |
| Haiku 5.5 structured output is unreliable on long pastes | Spike above. The fallback is parse on Sonnet 5.5 (≈ 20× the cost per parse, still < $0.02) |
| Model IDs are retired before v1.0 | Re-verify in B1 (FEATURES 7.8). The swap is local to `providers.ts` |
| Prices change | `costs.ts` is the single table; check at checkpoint 2 |

## Open questions

1. Confirm the exact error type and HTTP status the Anthropic API returns when a workspace monthly limit or the credit balance is exhausted (needed for `demo_limit_reached`, FR-V6).
2. Confirm the current API data-retention period for the Privacy Policy.
3. Is a separate v1.0 beta-production workspace needed now? (Default: no. It is created at the checkpoint-2 budget re-check, FEATURES 7.8.)

**Decision:** pending owner approval
