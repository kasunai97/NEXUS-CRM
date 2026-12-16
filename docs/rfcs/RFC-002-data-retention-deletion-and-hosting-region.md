# RFC-002: Data retention, deletion and hosting region (decision, OQ-4)

| | |
|---|---|
| **Type** | Decision RFC |
| **Resolves** | PRD 12.3 OQ-4. The region is due in phase A0; deletion and backup timings in phase B1 (FEATURES 6.3) |
| **Phase** | A0 (region). Timings are a recommendation, **re-confirm in B1** (owner decision, 2026-12-16) |
| **Estimated effort** | 4 h now. The remaining 4 h of the 8 h OQ-4 budget stays in B1 for re-confirmation |
| **Blocks** | RFC-005 (region of the staging and demo projects), RFC-026 (demo retention). In v1.0: F8, F9 |
| **Status** | **Decision:** pending owner approval |

## Question

1. **Region:** which EU region hosts the Supabase projects and the Vercel functions? They must be in the same region (PRD 7.1, 12.2 "Hosting region: decided v1.5"; CLAUDE.md §3 "same EU region").
2. **Retention and deletion:** how long is each kind of data kept, how fast is it hard-deleted after a deletion request, and when does it leave backups? PRD 12.2 fixes "hard delete within 30 days of account deletion". US-6 says within 24 hours from the primary database. Backups "age out within the window set in the data RFC".
3. **Privacy Policy:** what must the Privacy Policy (F9, v1.0) say so that it matches 1 and 2?

## Facts gathered (2026-12-16)

| Fact | Status |
|---|---|
| Supabase Free plan: **no automatic backups**; Pro: daily backups with **7-day retention** | Verified in Supabase docs and pricing |
| Supabase Free plan: projects with low activity over 7 days are **paused**; at most 2 active free projects | Verified in Supabase docs. Restore window: one page says 90 days and another says 1 year, so verify before deciding |
| Supabase offers an EU (Frankfurt) region, `eu-central-1` | Generally known. **Verify before deciding** in the project-creation dialog |
| Vercel offers a Frankfurt function region (`fra1`) | Generally known. **Verify before deciding:** whether Hobby can pin the function region, or whether only Pro can |
| Anthropic API (RFC-001 recommendation) routes inference globally, with no EU-only option found | See RFC-001. **Verify before deciding** |
| Anthropic API data retention: 30 days per Anthropic's policy text (one third-party source says 7 days) | **Verify before deciding** |
| Vercel runtime-log retention on Hobby and Pro | **Verify before deciding** (CLAUDE.md §2.9 keeps content out of logs anyway) |

## Part 1: Hosting region

| Option | Supabase | Vercel functions | Pros | Cons |
|---|---|---|---|---|
| **A. Frankfurt** | `eu-central-1` | `fra1` | Central EU; lowest latency to most of the EU and UK; the example PRD 7.1 gives | None known |
| B. Ireland | `eu-west-1` | `dub1` | Close to UK users | Verify that both providers offer the pair |
| C. Paris or London | `eu-west-3` / `eu-west-2` | `cdg1` / `lhr1` | Close to FR or UK | London is not in the EU (UK GDPR adequacy applies) |

**Recommendation: A, Frankfurt (`eu-central-1` + `fra1`)** for the staging and demo projects now, and for the beta-production project in v1.0.
- Function region is set once in `vercel.json` (`"regions": ["fra1"]`). If Hobby can't set it, it is set when Pro arrives in B5. In that case the demo's functions run in the Hobby default region for v0.1. That is acceptable, because the demo holds synthetic data only, but it must be recorded in RFC-003.

## Part 2: Retention and deletion (recommendation, re-confirm in B1)

### v0.1 demo (decided by FR-V4 and FEATURES 6.1 decision 21; recorded here)

| Data | Retention | Deletion mechanism |
|---|---|---|
| Anonymous demo users and all their rows | Deleted when older than **7 days** | Operator cleanup script (owner decision C6, RFC-003, RFC-026). The cascade from `auth.users` removes every row |
| Owner account on the demo and staging projects | Kept | n/a |
| Backups | None (Free plan) | n/a |
| `generations` metadata | Deleted with the user (cascade) | Same |
| Provider-side copies of prompts and outputs | Provider retention period (verify before deciding) | Provider-controlled |

How often the script runs sets the real maximum age of demo data: a weekly run means up to 14 days. RFC-026 has the open question.

### v1.0 beta (re-confirm in B1)

| Data | Proposed retention | Rationale |
|---|---|---|
| Account data while the account is active | Kept until the user deletes it | PRD 12.2 "Kept while active" |
| Deleted prospect (F7) | Hard-deleted at once by cascade | FR-A4 |
| Account deletion (F8) | Sign-out and disable at once; operator script hard-deletes **within 24 hours** | US-6, FR-A4 |
| Backups containing deleted data | Age out within **7 days** (Supabase Pro daily backups, 7-day retention). Data is gone from all Supabase copies within **≤ 8 days** of the request | Well inside the 30-day maximum (FR-A4). No PITR add-on, which would lengthen this |
| `generations` and `events` (metadata, no content) | Deleted with the account (cascade). `account_deleted` is logged without a `user_id` foreign key (F8) | No content, no reason to keep |
| `feedback` | Deleted with the account | Has free text |
| LLM provider copies | Provider retention (verify; 30 days per the current text) | Out of our control. Stated in the policy |
| Error monitoring (Sentry, v1.0) | No bodies or payloads (CLAUDE.md §6). Provider default event retention (verify) | Scrubbed at source |
| Email provider logs (Resend, v1.0) | Provider default (verify) | Contains email addresses only |

## Part 3: What the Privacy Policy must say (input to F9, v1.0)

- **Controller and processor roles:** controller for account data, processor for prospect data the user enters (NFR Third-party data).
- **Subprocessors:** Supabase (EU, Frankfurt), Vercel (functions in Frankfurt; edge network global), the LLM provider (per RFC-001; global inference, transfer under SCCs in its DPA), the email provider (v1.0), and error monitoring (v1.0).
- **What is sent to the AI provider:** the RFC-001 data-flow table, in plain words. Prospect emails are never sent. Nothing is used for training.
- **Retention:** the Part 2 tables, including the 24-hour primary deletion, the 7-day backup age-out and the provider retention period.
- **No email is ever sent to prospects.** Users are responsible for CAN-SPAM and GDPR in their own outreach (NFR Compliance).
- **User rights:** export (F6) and deletion (F8), and how to contact the operator.

## Risks

| Risk | Mitigation |
|---|---|
| Hobby can't pin `fra1`, so demo functions run outside the EU | Synthetic data only (FR-V3). Pin it when moving to Pro (B5). Record in RFC-003 |
| The provider's retention text changes before v1.0 | Re-confirm in B1 (FEATURES 7.8 staleness) |
| The operator misses the 24-hour deletion window | FEATURES F8 accepts this risk at ≤ 25 users. Runbook in v1.0 |
| A PITR add-on is bought later and silently extends backup retention | The policy names the backup window. Any plan change triggers a policy review |

## Open questions

1. Can Vercel Hobby pin the function region to `fra1`?
2. Confirm the LLM provider's retention period (shared with RFC-001 open question 2).
3. Re-confirm all of Part 2 for v1.0 in B1, including Sentry and Resend retention defaults.

**Decision:** pending owner approval
