# RFC-011: Generation pipeline core

## Summary
This RFC builds the server-side core that every model call goes through (F25):
- the provider adapter and model tiers
- the cost table
- the generation lifecycle in Postgres: one metadata-only `generations` row per call, with idempotency on a client request ID
- the **non-streaming structured-output path** (used first by paste parse in RFC-016)
- per-attempt timeouts and one automatic retry on transient errors
- provider-error classification, including the demo-limit case

Streaming and the HTTP route are RFC-012. The daily cap and prompt-injection wrapping are RFC-014. Nothing here is visible in the UI; it is verified with integration tests against the AI SDK mock model and local Supabase.

## Features Addressed
- F25 — Generation service (Must, v0.1). **Part 1:** provider routing, tiers, costs, lifecycle and logging, structured output, retry, timeouts, error mapping. Part 2 is in RFC-012.

## Dependencies
- **Requires:** RFC-001 (provider, models, timeouts), RFC-003 (`maxDuration`, key per deployment), RFC-004, RFC-006 (`generations` table)
- **Enables:** RFC-012, RFC-014, RFC-016, RFC-018, RFC-021, RFC-022

## Estimated Effort
23.0 h: half of F25 (5 d × 8 h × 1.15 = 46 h), split evenly with RFC-012.

## Technical Design

### Data Model Changes
Migration `create_generation_lifecycle_functions`:

```sql
-- The single place the cap/reset time zone is defined (CLAUDE.md §5; OQ-13 default UTC)
create or replace function public.generation_cap_day(p_at timestamptz)
returns date language sql immutable set search_path = '' as $$
  select (p_at at time zone 'UTC')::date
$$;

-- Begin (or re-enter) a generation for a client request ID. SECURITY DEFINER because clients
-- have no DML grants on generations (RFC-006). Always scoped to auth.uid().
create or replace function public.begin_generation(
  p_request_id uuid, p_type public.generation_type, p_prospect_id uuid)
returns table (generation_id uuid, status text)   -- 'started' | 'retry' | 'duplicate_in_flight' | 'duplicate_completed'
language plpgsql security definer set search_path = '' as $$
declare v_uid uuid := auth.uid(); v_row public.generations;
begin
  if v_uid is null then raise exception 'not authenticated' using errcode = '42501'; end if;
  if p_prospect_id is not null and not exists (
       select 1 from public.prospects where id = p_prospect_id and user_id = v_uid) then
    raise exception 'prospect not found' using errcode = 'P0002';
  end if;

  select * into v_row from public.generations
   where user_id = v_uid and request_id = p_request_id for update;

  if not found then
    insert into public.generations (user_id, prospect_id, request_id, type, usage_day)
    values (v_uid, p_prospect_id, p_request_id, p_type, public.generation_cap_day(now()))
    returning id into generation_id;
    status := 'started'; return next; return;
  end if;

  generation_id := v_row.id;
  if v_row.outcome = 'ok' then
    status := 'duplicate_completed';
  elsif v_row.outcome is null and v_row.created_at > now() - interval '6 minutes' then
    status := 'duplicate_in_flight';
  else  -- error, timeout, cap_blocked, or a stale in-flight row: user Retry with the same request ID (F55)
    update public.generations
       set outcome = null, error_code = null, attempts = 1, finished_at = null,
           created_at = now(), usage_day = public.generation_cap_day(now())
     where id = v_row.id;
    status := 'retry';
  end if;
  return next;
end $$;

create or replace function public.finish_generation(
  p_generation_id uuid, p_outcome public.generation_outcome, p_model text,
  p_input_tokens int, p_output_tokens int, p_cost_usd numeric, p_latency_ms int,
  p_error_code text, p_attempts smallint)
returns void language plpgsql security definer set search_path = '' as $$
begin
  update public.generations
     set outcome = p_outcome, model = p_model, input_tokens = p_input_tokens,
         output_tokens = p_output_tokens, cost_usd = p_cost_usd, latency_ms = p_latency_ms,
         error_code = p_error_code, attempts = p_attempts, finished_at = now()
   where id = p_generation_id and user_id = auth.uid()
     and (outcome is null or (outcome <> 'ok' and p_outcome = 'ok'));  -- 'ok' is terminal
end $$;

revoke execute on function public.begin_generation(uuid, public.generation_type, uuid) from public, anon;
revoke execute on function public.finish_generation(uuid, public.generation_outcome, text, int, int, numeric, int, text, smallint) from public, anon;
grant execute on function public.begin_generation(uuid, public.generation_type, uuid) to authenticated;
grant execute on function public.finish_generation(uuid, public.generation_outcome, text, int, int, numeric, int, text, smallint) to authenticated;
```

- The 6-minute staleness window is `maxDuration` 300 s plus a margin [Assumes RFC-003 recommendation].
- **Cap integrity:** a user can call these functions directly with their own JWT. They can only create in-flight rows or close their own rows. They can't delete rows or produce model output without our server, and a closing `ok` written by our server always wins over an earlier `error`. RFC-014 adds the cap check inside `begin_generation`.
- Run `supabase db advisors`. These two functions are deliberate `SECURITY DEFINER` exceptions with `auth.uid()` checks.

### API Surface

```ts
// src/server/ai/providers.ts [Assumes RFC-001 recommendation: Anthropic, Haiku 5.5 / Sonnet 5.5]
import "server-only";
export type ModelTier = "small" | "strong";
export const MODEL_TIER: Record<GenerationType, ModelTier>;   // parse → small; others → strong
export function getModel(type: GenerationType): { model: LanguageModel; modelId: string };

// src/server/ai/costs.ts
import "server-only";
export const MODEL_PRICES_USD_PER_MTOK: Record<string, { input: number; output: number }>;
export function computeCostUsd(modelId: string, usage: { inputTokens: number; outputTokens: number }): number;

// src/server/ai/generation-service.ts
import "server-only";
export type GenerationSpec<TInput, TOutput> = {
  type: GenerationType;
  promptVersion: string;                       // each prompt file exports PROMPT_VERSION
  timeoutMs: number;                           // per attempt [Assumes RFC-001 recommendation]
  build: (input: TInput) => { system: string; prompt: string };  // implemented via input-assembly.ts
  outputSchema: z.ZodType<TOutput>;            // structured output (parse, brief)
};
export type GenerationContext = { requestId: string; prospectId: string | null; signal?: AbortSignal };

export async function runStructuredGeneration<TInput, TOutput>(
  spec: GenerationSpec<TInput, TOutput>, input: TInput, ctx: GenerationContext,
): Promise<Result<{ generationId: string; output: TOutput }>>;
```

`ErrorCode` additions (`src/lib/result.ts`): `"provider_error" | "timeout" | "invalid_output" | "duplicate_request" | "demo_limit_reached"`.

```ts
// src/server/ai/provider-errors.ts: pure classification, unit-tested
export type ProviderErrorClass = "transient" | "quota_exhausted" | "invalid_request" | "unknown";
export function classifyProviderError(err: unknown): ProviderErrorClass;
export function toErrorCode(cls: ProviderErrorClass, opts: { demoMode: boolean }): ErrorCode;
// quota_exhausted → demo_limit_reached when DEMO_MODE, else provider_error (FR-V6, CLAUDE.md §5)
```

New environment variables in `env.ts`:
- `LLM_API_KEY`: server-only. The dev workspace key on local and preview; the demo key on production [Assumes RFC-001 recommendation]
- `DEMO_MODE`: boolean, default `false`; set to `true` only on the demo deployment by RFC-026

### Key Implementation Details
**Pipeline for `runStructuredGeneration`:**
1. Get the user (`auth.getUser()`).
2. `begin_generation` with the request ID:
   - `duplicate_in_flight` or `duplicate_completed` → `duplicate_request` (nothing is stored, so a completed result can't be replayed; the client keeps its copy)
   - `started` or `retry` → continue
3. `getModel(type)`.
4. Call the model through the AI SDK structured-output API with `AbortSignal.any([ctx.signal, AbortSignal.timeout(spec.timeoutMs)])`, **no `tools`**, and the spec's Zod schema. The exact AI SDK 7 call shape is verified against the installed `node_modules/ai` docs (ai-sdk skill).
5. Validate the output with `outputSchema.safeParse`. On failure the outcome is `error` with `invalid_output`. Schema failures are **not** retried (CLAUDE.md §5).
6. On a transient error (rate limit, 5xx, overloaded, network), retry **once** inside the same reservation, with `attempts = 2`. Never retry after a timeout of the whole budget, or on schema failure.
7. `finish_generation` with the outcome (`ok`, `error` or `timeout`), model ID, token usage, `computeCostUsd`, latency and error code.
8. Log `generation_finished` with `generationId`, `type`, `outcome`, `errorCode`, `latencyMs`, `inputTokens` and `outputTokens`. **No prompt or output text** (CLAUDE.md §2.9).

Other rules:
- **No tools, no fetch:** the model call options never include `tools`. A test inspects the mock model's call options. The service imports nothing that does outbound HTTP except the provider SDK.
- **Events** `generation_started` and `generation_completed` are deferred to v1.0 (owner decision C3). The `generations` row is the v0.1 record.
- **Provider-agnostic:** feature code never imports `@ai-sdk/anthropic`; only `providers.ts` does (CLAUDE.md §5). New dependency: `@ai-sdk/anthropic` [Assumes RFC-001 recommendation]. Justification: the provider adapter for the chosen LLM.
- **Model IDs** appear only in `providers.ts` and `costs.ts`.
- **`input-assembly.ts`** is created in RFC-014 (data-block wrapping) and grows per generation type (RFC-016, RFC-018, RFC-021, RFC-022). This RFC's tests use a test-only spec.

### UI Components
None.

## Acceptance Criteria
From F25 (the parts this RFC owns):
- All model calls run on the server. The browser never contacts the provider.
- Structured output with Zod for parse and brief. (Streamed text for drafts is RFC-012.)
- **No tools** are given to the model. There are no outbound fetches (FR-R5).
- Model tiers follow 7.3: a small model for parse, a strong model for the rest [Assumes RFC-001 recommendation].
- Each call writes a `generations` row (type, model, tokens in and out, `cost_usd`, `latency_ms`, outcome, error code) and **no prompt or output text**.
- One automatic retry on transient provider errors.
- Requests carry a client-generated request ID, so retries are idempotent.
- ~~Emits `generation_started{type}` and `generation_completed{…}`.~~ **Deferred to v1.0** (owner decision C3).
- The provider returns output that fails schema validation: treated as an error and retry is allowed (a user retry, not an automatic one).
- Duplicate submit: deduplicated on the request ID.
- The streamed partial structured output must not be savable until it is complete and validated. Here: `runStructuredGeneration` only ever returns validated output.

Integration criteria:
- With `DEMO_MODE=true`, a provider quota or spend-limit error yields `demo_limit_reached`. With `DEMO_MODE=false` it yields `provider_error`.
- The automatic transient retry doesn't create a second `generations` row and doesn't count twice (verified with the cap in RFC-014).
- A thrown bug (not a provider error) closes the row as `error` with `internal_error` and is re-thrown (CLAUDE.md §5: only unexpected bugs throw).

## Edge Cases and Risks
- **The real spend-limit error shape is unknown** until the A8 pre-launch test (RFC-001 open question 1). `classifyProviderError` is table-driven, so adding the observed shape is a one-line change plus a test.
- **The server crashes between begin and finish:** the row stays in flight and is treated as stale after 6 minutes. A user Retry re-enters it.
- **Clock skew:** only database `now()` is used.
- **The AI SDK API changes** between the installed version and these notes: the skill requires checking the bundled docs. The spec interface isolates call sites.

## Testing Strategy
- **Unit:**
  - `classifyProviderError` and `toErrorCode` (every class, demo on and off)
  - `computeCostUsd` (rounding, unknown model throws)
  - `MODEL_TIER` mapping
- **Integration (Vitest, AI SDK mock model, local Supabase), per CLAUDE.md §6:**
  - Success
  - Validation error (bad input)
  - Provider error
  - Invalid schema output (no auto-retry; outcome `error`/`invalid_output`)
  - Timeout (outcome `timeout`)
  - Transient error, then success (`attempts = 2`, one row)
  - Duplicate request ID while in flight (`duplicate_request`)
  - Duplicate after `ok`
  - Retry after `error` with the same request ID (status `retry`)
  - No tools passed
  - No prompt or output text in the row or in log calls (logger spy)
  - Nothing written to any content table
- **pgTAP:**
  - `begin_generation` and `finish_generation` reject other users' prospects and rows
  - `ok` is terminal
  - Stale in-flight rows re-enter
  - `generation_cap_day` returns the UTC date around midnight boundaries
- **E2E:** none.

> Skill reference: ai-sdk — used for structured output with Zod, the mock model from `ai/test`, abort signals, and the rule to verify every API against the installed version's bundled docs instead of memory.
> Skill reference: supabase — used for the `SECURITY DEFINER` checklist (`auth.uid()` check, revoke from `PUBLIC`/`anon`, `db advisors`).

## Security Considerations
- CLAUDE.md §2.3 (no tools), §2.9 (no content in logs or `generations`), §2.10 (server-side calls; `LLM_API_KEY` is never `NEXT_PUBLIC_`).
- §5 "Secrets and security": one LLM key per deployment.
- `SECURITY DEFINER` functions check `auth.uid()` and expose only the lifecycle transitions.

## Applicable Development Rules
CLAUDE.md §2.3, §2.8 (inputs only via `input-assembly.ts`, from RFC-014 on), §2.9, §2.10, §4 (`server/ai/*`, `import "server-only"`, every model call through `generation-service.ts`), §5 "AI generation" (tiers in `providers.ts`; structured output; per-call sequence; `requestId`; one retry on transient only; `maxDuration`; demo-limit mapping), §5 "Actions and errors", §6 "Testing" (integration list), §6 "Errors and logging".

## Open Questions
1. The exact error the provider returns at the workspace spend limit or when credit is exhausted (RFC-001 open question 1). Until then, `quota_exhausted` matches the documented rate-limit or billing error types only.

Resolved 2026-12-16: the 6-minute staleness window is approved.
