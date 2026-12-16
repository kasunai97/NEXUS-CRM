# RFC-006: Core schema, RLS and isolation tests

## Summary
This RFC creates the v0.1 data model in one migration set: `prospects`, `tone_profiles`, `artifacts`, `activities` and `generations`. Every table gets Row Level Security keyed to `auth.uid()`, and every parent-child relationship is checked for ownership. A pgTAP suite runs in CI and fails if any public table lacks RLS or if another user (including an anonymous demo user) can read or write someone else's rows. It is F5, the last piece of phase A2, and **checkpoint 1** follows it. Every feature RFC from RFC-007 on reads and writes these tables.

Per owner decisions C1 and C2 (2026-12-16), **no future-release tables are created**: no `profiles`, `beta_allowlist`, `action_items`, `fact_flags`, `events` or `feedback`. Each arrives with its release, with its own RLS and pgTAP tests (CLAUDE.md §8).

## Features Addressed
- F5 — Per-user data isolation (RLS) with CI tests (Must, v0.1)

## Dependencies
- **Requires:** RFC-005 (Supabase CLI, migration pipeline, CI `db` job)
- **Enables:** RFC-007 to RFC-026 (all data features). The columns `stage` and `last_activity_at` exist from here, which lets RFC-009 (F18) and RFC-022 (F35) run ahead of RFC-024 and RFC-025 (phase-plan resolutions P4 and P5).

## Estimated Effort
27.6 h: F5 (3 d × 8 h × 1.15). This is above the 24 h band, as flagged at grouping. The schema and its isolation tests are one unit and can't be split usefully.

## Technical Design

### Data Model Changes
Migrations are created with `supabase migration new <verb_object>` (CLAUDE.md §4): `create_core_enums`, `create_core_tables`, `create_core_rls_policies`.

```sql
-- create_core_enums
create type public.prospect_stage as enum ('new','drafted','contacted','replied','meeting','won','lost');
create type public.artifact_type as enum ('brief','first_touch','follow_up');           -- meeting_summary: v1.1
create type public.activity_type as enum ('reply','note','stage_change');               -- sent: v1.0 (F38); meeting_notes: v1.1
create type public.generation_type as enum ('parse','brief','first_touch','follow_up');
create type public.generation_outcome as enum ('ok','error','timeout','cap_blocked');   -- PRD 7.2; NULL while in flight
```

Later releases add enum values with `alter type … add value` in new migrations.

```sql
-- create_core_tables
create or replace function public.set_updated_at() returns trigger
language plpgsql set search_path = '' as $$
begin new.updated_at := now(); return new; end $$;

create table public.prospects (
  id               uuid primary key default gen_random_uuid(),
  user_id          uuid not null default auth.uid() references auth.users (id) on delete cascade,
  name             text not null check (char_length(btrim(name)) between 1 and 200),
  company          text check (char_length(company) <= 200),
  role             text check (char_length(role) <= 200),
  email            text check (char_length(email) <= 320),
  website          text check (char_length(website) <= 2048),
  linkedin_url     text check (char_length(linkedin_url) <= 2048),
  company_details  text check (char_length(company_details) <= 10000),
  profile_paste    text check (char_length(profile_paste) <= 20000),
  notes            text check (char_length(notes) <= 10000),
  stage            public.prospect_stage not null default 'new',
  stage_changed_at timestamptz,
  last_activity_at timestamptz not null default now(),
  created_at       timestamptz not null default now(),
  updated_at       timestamptz not null default now(),
  unique (id, user_id)                       -- target of composite FKs (parent ownership)
);
create index prospects_user_last_activity_idx on public.prospects (user_id, last_activity_at desc);
create index prospects_user_stage_idx on public.prospects (user_id, stage);
create trigger prospects_set_updated_at before update on public.prospects
  for each row execute function public.set_updated_at();

create table public.tone_profiles (
  user_id          uuid primary key default auth.uid() references auth.users (id) on delete cascade,
  service_focus    text check (char_length(service_focus) <= 2000),
  target_customer  text check (char_length(target_customer) <= 2000),
  tone_guidance    text check (char_length(tone_guidance) <= 2000),
  banned_phrases   text[] not null default '{}' check (cardinality(banned_phrases) <= 50),
  style_prefs      text check (char_length(style_prefs) <= 2000),
  created_at       timestamptz not null default now(),
  updated_at       timestamptz not null default now()
);
create trigger tone_profiles_set_updated_at before update on public.tone_profiles
  for each row execute function public.set_updated_at();

create table public.generations (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid not null default auth.uid() references auth.users (id) on delete cascade,
  prospect_id   uuid,
  request_id    uuid not null,
  type          public.generation_type not null,
  model         text,
  input_tokens  integer check (input_tokens >= 0),
  output_tokens integer check (output_tokens >= 0),
  cost_usd      numeric(10,6) check (cost_usd >= 0),
  latency_ms    integer check (latency_ms >= 0),
  outcome       public.generation_outcome,          -- NULL = in flight
  error_code    text check (char_length(error_code) <= 64),
  usage_day     date not null,                      -- cap day; set by RFC-011/RFC-014 functions
  attempts      smallint not null default 1 check (attempts between 1 and 2),
  created_at    timestamptz not null default now(),
  finished_at   timestamptz,
  unique (user_id, request_id),                     -- idempotency (F25)
  unique (id, user_id),                             -- target of artifacts' composite FK
  foreign key (prospect_id, user_id) references public.prospects (id, user_id)
    on delete set null (prospect_id)                -- CLAUDE.md §5; FEATURES 6.2 assumption 2
);
create index generations_user_usage_day_idx on public.generations (user_id, usage_day);
create index generations_prospect_idx on public.generations (prospect_id);

create table public.artifacts (
  id                   uuid primary key default gen_random_uuid(),
  user_id              uuid not null default auth.uid() references auth.users (id) on delete cascade,
  prospect_id          uuid not null,
  type                 public.artifact_type not null,
  content              jsonb not null,
  source_generation_id uuid,
  was_edited           boolean not null default false,
  created_at           timestamptz not null default now(),
  saved_at             timestamptz not null default now(),   -- first save or last Replace (RFC-008 trigger)
  updated_at           timestamptz not null default now(),
  foreign key (prospect_id, user_id) references public.prospects (id, user_id) on delete cascade,
  foreign key (source_generation_id, user_id) references public.generations (id, user_id)
    on delete set null (source_generation_id)
);
create unique index artifacts_one_brief_one_first_touch_idx
  on public.artifacts (prospect_id, type) where type in ('brief','first_touch');  -- FR-R4, FR-D4
create index artifacts_user_idx on public.artifacts (user_id);
create index artifacts_prospect_saved_idx on public.artifacts (prospect_id, saved_at desc);
create index artifacts_source_generation_idx on public.artifacts (source_generation_id);
create trigger artifacts_set_updated_at before update on public.artifacts
  for each row execute function public.set_updated_at();

create table public.activities (
  id          uuid primary key default gen_random_uuid(),
  user_id     uuid not null default auth.uid() references auth.users (id) on delete cascade,
  prospect_id uuid not null,
  type        public.activity_type not null,
  body        text check (char_length(body) <= 10000),
  meta        jsonb not null default '{}'::jsonb,
  occurred_at timestamptz not null default now(),
  created_at  timestamptz not null default now(),
  check ((type in ('reply','note') and body is not null and char_length(btrim(body)) > 0)
      or (type = 'stage_change' and body is null)),
  foreign key (prospect_id, user_id) references public.prospects (id, user_id) on delete cascade
);
create index activities_user_idx on public.activities (user_id);
create index activities_prospect_occurred_idx on public.activities (prospect_id, occurred_at desc);
```

Notes:
- **Parent ownership** uses composite foreign keys `(prospect_id, user_id) → prospects(id, user_id)` (and the same for `artifacts.source_generation_id → generations`). A child row can only point at a parent owned by the same `user_id`, and RLS `WITH CHECK` pins that `user_id` to `auth.uid()`. No trigger is needed (F5 edge case "foreign keys across users").
- `on delete set null (prospect_id)` (column list, Postgres 15+) keeps `user_id` when a prospect is deleted. Verify the Supabase Postgres version is 15 or later (it is the default for new projects).
- `char_length` counts code points, while `lib/limits.ts` (RFC-007) counts JS UTF-16 units. JS length is always ≥ `char_length`, so the database check is a looser backstop and never rejects what the client accepted.
- Limits on name, company, role, email, URL and tone fields aren't in the PRD. These are low-risk choices (CLAUDE.md §8.4), mirrored in `lib/limits.ts`. **Prospect `notes` at 10,000 characters** was approved by the owner on 2026-12-16 (the PRD gives no limit).

```sql
-- create_core_rls_policies (pattern repeated per table; shown for prospects)
alter table public.prospects enable row level security;
revoke all on public.prospects from anon;
grant select, insert, update, delete on public.prospects to authenticated;

create policy prospects_select on public.prospects for select to authenticated
  using ((select auth.uid()) = user_id);
create policy prospects_insert on public.prospects for insert to authenticated
  with check ((select auth.uid()) = user_id);
create policy prospects_update on public.prospects for update to authenticated
  using ((select auth.uid()) = user_id) with check ((select auth.uid()) = user_id);
create policy prospects_delete on public.prospects for delete to authenticated
  using ((select auth.uid()) = user_id);
```

| Table | Table grants to `authenticated` | Policies | Notes |
|---|---|---|---|
| `prospects` | select, insert, update, delete | All four, own rows | No delete UI in v0.1 (F7 is v1.0); the cascade is used by the demo cleanup |
| `tone_profiles` | select, insert, update, delete | All four, own row | |
| `artifacts` | select, insert, update, delete | All four, own rows | Writes go through RFC-020 and RFC-023 functions, which run as invoker, so RLS applies |
| `activities` | select, insert, delete | All four, own rows; the **delete** policy also requires `type in ('reply','note')` | No update grant: logged activities aren't edited (F47) |
| `generations` | **select only** | All four, own rows (defence in depth) | Insert and update only through the `SECURITY DEFINER` lifecycle functions in RFC-011 and RFC-014, so users can't delete or rewrite rows to reset their cap |

- The `anon` role (not signed in) has no grants on any table. Anonymous **demo** users carry the `authenticated` role and are isolated by `auth.uid()` like everyone else.
- Run `supabase db advisors` after the migration.
- Regenerate `database.types.ts` and commit it.

### API Surface
No actions. `src/server/supabase/database.types.ts` is regenerated. Domain types are re-exported per feature from `schemas.ts` in later RFCs.

### Key Implementation Details
- **pgTAP layout (`supabase/tests/`):**
  - `00_rls_enabled.test.sql`: fails if any table in `public` has `relrowsecurity = false`. The query covers future tables automatically.
  - `helpers/auth.sql`: functions to create test users (a normal user A, a normal user B, and an anonymous user C with the `is_anonymous` claim) and to switch role and JWT claims (`set local role authenticated; set local request.jwt.claims = …`). Included per file, because each test file runs in its own rolled-back transaction.
  - One file per table: `prospects.test.sql`, `tone_profiles.test.sql`, `artifacts.test.sql`, `activities.test.sql`, `generations.test.sql`.
  - `cascades.test.sql`.
- CI `db` job (RFC-005) adds `supabase test db`.
- Policies use `(select auth.uid())` so the value is evaluated once per statement (performance).

### UI Components
None.

## Acceptance Criteria
From F5 (adjusted for v0.1 tables per owner decisions C1 and C2):
- RLS is enabled on every table in the `public` schema.
- A CI test **fails** if any public table lacks RLS.
- For every table, a CI test shows that user B cannot read, insert, update or delete user A's rows.
- Cascade deletes are tested: deleting a prospect removes its artifacts and activities (action items are v1.1, decision C1), and deleting a user removes all of their rows.
- The service-role key appears only in server code paths for export and account deletion. In v0.1 it appears only in `scripts/` (CLAUDE.md §5; RFC-003).

From F5 technical considerations and the edge cases:
- Indexes on `(user_id, last_activity_at)` and `(user_id, stage)`.
- An insert that sets `user_id` to another user's ID is rejected (`WITH CHECK`).
- An insert pointing at another user's `prospect_id` is rejected (parent ownership).

From F64 and PRD 11.4 v0.1 gate 2:
- The RLS tests include an anonymous-user case: anonymous user C can't see or change A's rows, and A can't see C's.

Integration criteria:
- Deleting a prospect sets `generations.prospect_id` to null and keeps the row (CLAUDE.md §5).
- A second `brief` or `first_touch` artifact for the same prospect is rejected by the unique index.
- `authenticated` can't insert, update or delete `generations` rows directly.
- The not-signed-in `anon` role can't select from any table.

## Edge Cases and Risks
- **Supabase Data API exposure:** new tables may or may not be exposed automatically, depending on project settings. Explicit grants above make behaviour the same on local, staging and demo.
- **Anonymous users share the `authenticated` role:** fine for isolation. Policies must never test `auth.role()` (deprecated and wrong with anonymous sign-ins).
- **Designing `artifacts.content` early:** content is `jsonb`; each artifact type's shape is a Zod schema owned by its RFC (RFC-018, RFC-021), and saves validate against it.
- **Postgres version** for `set null (column)`: verify.

## Testing Strategy
- **Database (pgTAP via `supabase test db`):** everything in the acceptance criteria. Concurrency tests for the cap are in RFC-014.
- **Unit and integration (Vitest):** none.
- **E2E:** none in v0.1.
- CLAUDE.md §6 "pgTAP, per table": RLS enabled; user B and the anonymous user can't read or write; foreign `user_id` rejected; parent ownership; cascades. Triggers are tested in RFC-008.

> Skill reference: supabase-postgres-best-practices — used for `security-rls-basics` and `security-rls-performance` (`(select auth.uid())`, `TO authenticated`), `schema-foreign-key-indexes` (an index on every FK), `schema-primary-keys` (uuid), `schema-constraints` (check constraints), `security-privileges` (explicit grants and revokes).
> Skill reference: supabase — used for the security checklist (no `auth.role()`, no `user_metadata` in policies, anonymous users carry `authenticated`), `supabase test db` and `db advisors`.

## Security Considerations
- CLAUDE.md §2.11 (RLS on every table).
- §5 "Database": `user_id … on delete cascade`, all four policies with `USING` and `WITH CHECK`, parent ownership, `generations.prospect_id` set null.
- `generations` can't be written by clients, which protects cap integrity (RFC-014).
- No content columns on `generations` (CLAUDE.md §2.9).

## Applicable Development Rules
CLAUDE.md §1 (no future-release tables), §2.4 (nothing generated stored before Save: no content column on `generations`), §2.9, §2.11, §4 (DB naming: snake_case, plural tables, lowercase enums; `supabase migration new verb_object`), §5 "Database" (migrations only, `timestamptz`, uuid keys, indexes on every FK, regenerated types), §6 "Testing" (pgTAP per table), §8 (new tables ship with RLS and pgTAP).

## Verify at Implementation
1. Do pg_prove and `supabase test db` support `\ir` includes for shared helpers? If not, each test file defines the helpers in its own transaction (duplicated but self-contained).

## Open Questions
None. Resolved 2026-12-16: the prospect `notes` limit is 10,000 characters.
