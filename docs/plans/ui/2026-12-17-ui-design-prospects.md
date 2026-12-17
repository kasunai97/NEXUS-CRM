# UI Design Plan 3: Prospects and Tone Profile

> **For agentic workers:** Use Pencil.dev tools to execute this plan.
> Each task creates/updates .pen files that serve as the visual
> source of truth for implementation.

**Goal:** Design the prospect list (with group-by-stage), the add-prospect page (manual and paste tabs), the prospect record with edit mode, and the tone profile settings page, with only the states unique to each surface.
**Design Direction:** Quiet Ledger (Plan 1). Dense but calm working screens: 56 px list rows, a two-column record (760 + 368), forms at 640 wide, white cards on the `--surface` page.
**Depends On:** Plan 1
**Tech Stack:** Pencil.dev, shadcn/ui, Lucide icons, Tailwind CSS 4
**Code Stack:** Next.js 16, React 19, TypeScript (for code generation reference)

---

## Global Constraints

Plan 1's Global Constraints apply in full. Specific to this plan:
- Screens go on page **Pages** of `designs/nexus-v0.1.pen`, inside an `#1 App shell` instance (owner version; the demo notice strip is shown because the public deployment is the demo).
- **Shared states aren't redrawn.** Loading → "uses component #11 Skeleton/List" (or `/Record`); route error → "uses component #11 Error boundary"; save error → "uses component #8 Save error"; toast → "uses component #11 Toast/Success". Put these notes in each surface's `Notes — <surface>` frame.
- **Empty states are plain text lines** (owner decision for RFC-009): "No prospects yet." and "No prospects match these filters.". No illustration and no "clear filters" button (F11, v1.0).
- **Field limits (RFC-007 `LIMITS`):** name, company and role 200; email 320; URLs 2,048; company details 10,000; profile paste 20,000; notes 10,000; tone fields 2,000; banned phrase 100; banned phrases 50.
- **Synthetic cast (used in every plan):**

| Name | Company | Role | Stage | Last activity |
|---|---|---|---|---|
| Aiko Tanaka | Brightwater Yoga | Studio owner | Meeting | 2 hours ago |
| Tomás Reyes | Copperline Cycles | Founder | Replied | Yesterday |
| Lena Ortiz | Northwind Bakery | Owner | Contacted | 2 days ago |
| Jonah Weller | Weller Joinery | Director | Drafted | 4 days ago |
| Marcus Hale | Hale & Finch Dental | Practice manager | New | 6 days ago |
| Sofia Brandt | Kettle & Crumb Café | Co-owner | Won | 12 Nov 2026 |
| Daniel Osei | Osei Accounting | Partner | Lost | 3 Nov 2026 |

## Review Focus

1. **A name or company at the 200-character limit** in a list row and in the record header. Expected: one-line truncation in the row, wrapping in the record header, never overlapping the stage menu. Covered in Task 1 Step 5 and Task 4 Step 5.
2. **Search text with `%` or `_`** ("50%"). Expected: treated literally; the no-match line shows if nothing matches. Covered by the Task 1 no-match frame's search value.
3. **An email typed without "@".** Expected: a soft warning that still allows Create (F15). Covered in Task 2 Step 5.
4. **A parsed value over a field limit.** Expected: the value is shown unchanged with a field error, and Save is blocked until it's shortened (owner decision for RFC-016). Covered in Task 3 Step 5.
5. **A 20,000-character paste on the record.** Expected: collapsed to about 12 lines with "Show all". Covered in Task 4 Step 3.

---

### Task 1: Prospect list, list and grouped views (#14)

**Surfaces:** #14 Prospect list: list view, group-by-stage view, "No prospects yet.", "No prospects match these filters."
**Traces to:** RFC-009 → F18; RFC-024 → F45, F46
**File(s):** `designs/nexus-v0.1.pen`, page **Pages**

**Design requirements:**
- Page title "Prospects" (h1 30/36), with the result count "7 prospects" next to it (annotate: polite announcement after filtering).
- **Toolbar:**
  - `Field/Input` labelled "Search prospects" (visible label, `search` icon, placeholder "Name or company")
  - `Field/Select` labelled "Stage" ("All stages" plus the 7 stages)
  - `Toggle group` "List | By stage"
  - Annotate the URL params `?q=`, `?stage=`, `?view=by-stage`.
- **Rows (56 high, white, `--border` dividers):**
  - name (14/20, 600) over "Company · Role" (`--muted-foreground`)
  - `#4 Stage menu/Closed`, with its accessible name "Change stage for {name}" in the notes
  - Last activity (right-aligned, `--muted-foreground`)
  - The whole row links to the record. The stage menu is its own target and doesn't trigger the link.
- Sorted by last activity, newest first. Use the synthetic cast in that order.
- **By stage:** one `<section>` per non-empty stage, in pipeline order. Each section heading is the stage badge plus its count ("Contacted · 1"). Empty groups are hidden. Rows are the same as in the list view.
- No pagination, no next-action column, no stalled column (C1; F51 not built).

- [ ] **Step 1: Open or create the design file.** Open `designs/nexus-v0.1.pen`, page Pages.
- [ ] **Step 2: Check current canvas state.** Confirm the Plan 1 components exist (`#1`, `#3`, `#4`, `#11`, Field, Toggle group). If they don't, stop.
- [ ] **Step 3: Design the primary state.** `Screen/Prospect list — list view` (1280), with the 7 rows.
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.**
  - `Screen/Prospect list — by stage` (7 groups, 1 row each; reuse the rows).
  - `Screen/Prospect list — no prospects` (toolbar plus the plain line "No prospects yet.").
  - `Screen/Prospect list — no matches` (search "50%", stage "Won", plus "No prospects match these filters.").
  - The long-name row (Review Focus 1) inside the list-view frame: replace Marcus Hale's company with a 200-character name; it truncates to one line.
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Prospect list`: "Loading uses #11 Skeleton/List; error uses #11 Error boundary; stage change pending and error use #4. At 360 px: the toolbar stacks (search, then stage and view on one row); rows become cards with name and company over a full-width 44 px stage menu and the last activity; groups stack."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 2: Add prospect, Enter manually tab (#15)

**Surfaces:** #15 Add prospect manual form
**Traces to:** RFC-007 → F15, F16, F28; RFC-026 (paste notices)
**File(s):** `designs/nexus-v0.1.pen`, page **Pages**

**Design requirements:**
- Page title "Add prospect". `Tabs`: **Paste profile** | **Enter manually**, with Enter manually selected in this task.
- A 640-wide `Card` form. Fields in this exact order:
  - **Name** with "(required)" as text
  - Company
  - Role
  - Email
  - Website, hint "Stored only. We never open links."
  - LinkedIn URL, hint "Stored only. We never open links."
  - **Company details**: `#2 Demo notice/Paste` above it, textarea, `#5` counter `0 / 10,000`
  - **Notes**: paste notice, textarea, counter `0 / 10,000`
- Actions: **Create prospect** (primary) and **Cancel** (ghost, back to the list).

- [ ] **Step 1: Open or create the design file.** Page Pages.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** `Screen/Add prospect — manual`, filled with Marcus Hale's data (company details: two short sentences; notes empty).
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.**
  - `— manual, field errors`: Name empty with "Name is required"; Email "marcus.halefinch" with a **warning** (not an error) "This doesn't look like an email address. You can still save.", using `Alert/Warning` styling on the field description; Create stays enabled.
  - `— manual, submitting`: Create busy, fields read-only.
  - Server error: note only, "uses component #8 Save error; values kept".
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Add prospect manual`: "Over-limit company details uses #5 over-limit. Success navigates to the record. At 360 px: single column, the tabs span the full width, buttons are full-width 44 px, Create on top."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 3: Add prospect, Paste profile tab (#16)

**Surfaces:** #16 Paste step, URL-only message, parsing, review form (Suggested), parse failure, over-limit parsed field
**Traces to:** RFC-016 → F17; RFC-013, RFC-014 (Suggested state, Parse as a generation); RFC-026 (paste notice)
**File(s):** `designs/nexus-v0.1.pen`, page **Pages**

**Design requirements:**
- **Paste step (default tab):**
  - `#2 Demo notice/Paste` above the textarea
  - `Field/Textarea` "Profile text" (about 12 rows, counter `0 / 20,000`)
  - `Field/Input` "LinkedIn URL (optional)" with the hint "Stored only. We never open links."
  - `#7 Generation button` labelled **Parse profile**, with "12 generations left today"
- **Parsing:** button busy; "Reading the profile…" (exact) in a polite live region.
- **Review form:**
  - The Task 2 field set inside `#6 Suggestion panel`, with the badge text **"Suggested: review before saving"** (exact).
  - Heading "Review the details" (annotate: focus moves here after the parse).
  - The paste is shown collapsed above the panel, editable ("Profile text · 1,482 characters · Show").
  - Actions: **Save prospect** (primary), **Discard** (ghost; back to the paste step with the paste kept).
- **URL only:** an `Alert/Default` with `link-2-off`: "We never open links. Paste the profile text to fill the form, or continue and fill it in by hand." (exact), plus **Continue manually** (outline).
- **Parse failure or empty result:** the review form with empty fields, the paste kept, and the inline line "Couldn't fill the form from this text. Fill in the details below." (proposed, low-risk) above the fields. For a provider error, "uses component #8 Generation error".
- **Over-limit parsed field:** Company prefilled with 212 characters; field error "Company is 212 characters; the limit is 200. Shorten it to save." (exact, RFC-016); counter `212 / 200` over-limit; Save prospect disabled, with a note.

- [ ] **Step 1: Open or create the design file.** Page Pages.
- [ ] **Step 2: Check current canvas state.** Find `Screen/Add prospect — manual` and reuse its field set.
- [ ] **Step 3: Design the primary state.** `Screen/Add prospect — paste step` with this exact synthetic paste, which is the canonical text shared with Plan 4 so brief quotes match: "Lena Ortiz, Owner, Northwind Bakery (Leeds). We're a three-person bakery in Leeds baking sourdough and seasonal pastries every morning. Since 2023 we also supply wholesale bread to six independent cafés around Headingley. I handle the ordering, the Instagram and most of the 5 a.m. shifts. Next spring we're launching a rye and spelt range for our wholesale customers."
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.** `Screen/Add prospect — parsing`, `— review` (Lena Ortiz fields filled), `— URL only`, `— parse failed`, `— over-limit field`.
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Paste import`: "Cap reached uses #8 Cap reached on the Parse button (disabled); the demo limit uses #8 Demo limit; leaving with an unsaved review arms `beforeunload` only (#9 isn't shown on this page). At 360 px the paste flow works but isn't optimized (FR-U4): full-width textarea, single-column review form."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 4: Prospect record and edit mode (#17)

**Surfaces:** #17 Prospect record: view, edit mode, expandable long text, not found
**Traces to:** RFC-008 → F19, F48; RFC-024 → F45 (header stage menu); RFC-007
**File(s):** `designs/nexus-v0.1.pen`, page **Pages**

**Design requirements:**
- **Header:** a breadcrumb link "Prospects"; name (h1); "Company · Role"; `#4 Stage menu` (Contacted); "Last activity 2 days ago" (annotate: raised only by saves, logged activities and stage changes, never by field edits).
- **Two columns (760 + 368):**
  - **Main column**, in RFC order:
    1. "Research brief" section in its idle state: an h2 plus `#7 Generation button` "Generate research brief" and counter
    2. "First-touch draft" in its idle state: `#7` "Generate first-touch draft"
    3. "Follow-ups" in its idle state: an outline **Suggest follow-up** button
    4. "Activity": the plain line "No activity yet."
    - Annotate each section with the Plan 4 panel that replaces it there.
  - **Side column:** `Card` "Details", with an **Edit** button (outline, `pencil`). It shows Email, Website and LinkedIn URL as plain text (not links; annotate "stored only, never fetched"), then Company details, Notes and Profile text, each through expandable text.
- **Expandable text:** collapsed to 12 lines with a **Show all** button (`aria-expanded`); expanded with **Show less**.
- **Edit mode:** the side card becomes the Task 2 field set plus a Profile text textarea (counter 20,000, paste notice), with **Save** and **Cancel**. Annotate: focus moves to the first field on entering edit mode and back to Edit on exit.

- [ ] **Step 1: Open or create the design file.** Page Pages.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** `Screen/Prospect record — view` for Lena Ortiz, with a long synthetic profile text collapsed (Review Focus 5).
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.**
  - `Screen/Prospect record — edit mode`.
  - `— long name`: a 200-character company wrapping in the header with the stage menu unmoved (Review Focus 1).
  - `— expanded text`.
  - Not found: note only, "uses component #11 Not found".
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Prospect record`: "Loading uses #11 Skeleton/Record; save error uses #8 Save error with edits kept; Saved toast uses #11. At 360 px: a single column with the header, then Details (collapsed card), then the main sections in the same order; the stage menu is full width."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 5: Tone profile settings (#18)

**Surfaces:** #18 Tone profile: filled, not set, banned-phrase messages
**Traces to:** RFC-010 → F21
**File(s):** `designs/nexus-v0.1.pen`, page **Pages**

**Design requirements:**
- Title "Tone profile". Description "Used in every draft. Service focus and target customer also shape research briefs."
- A 640-wide `Card` form with four `Field/Textarea`s, each with a `#5` counter `/ 2,000`: **Service focus**, **Target customer**, **Tone guidance**, **Style preferences**.
- **Banned phrases (`FieldSet` with the legend "Banned phrases"):**
  - `Field/Input` "Add a phrase" plus an **Add** button (annotate: Enter also adds)
  - chips (`Badge/Secondary` with an `x` button labelled "Remove ‹phrase›"), wrapping
  - counter "4 / 50"
- **Save** (primary).
- Sample data (synthetic):
  - service focus "Email and social campaigns for independent food and wellness businesses"
  - target customer "Owner-run cafés, bakeries and studios with 1–10 staff"
  - tone guidance "Warm, plain, specific. No hype."
  - style preferences "Short paragraphs; sign off with first name"
  - banned phrases: "circle back", "synergy", "game-changer", "hope this finds you well"

- [ ] **Step 1: Open or create the design file.** Page Pages.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** `Screen/Tone profile — filled`.
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.**
  - `— not set`: empty fields plus the helper "Not set: drafts will use the default tone." (exact).
  - `— phrase messages`: "Already in your list." (duplicate) and "Phrases can be up to 100 characters." (over-limit), both linked by `aria-describedby`; plus a 100-character chip wrapping inside the field width.
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Tone profile`: "Loading uses #11; save error uses #8 Save error; Saved toast uses #11. At 360 px: single column; chips wrap; Add sits under the input, full width."
- [ ] **Step 7: Refine based on feedback.** Save, then run the end-of-plan file check below.

---

## End-of-plan file check (owner safety rule)

```powershell
(Get-Item "E:\NEXUS CRM\designs\nexus-v0.1.pen").Length
```

Expected: greater than 0. Report the size in bytes so the owner can commit. If it is 0 or missing, stop and tell the owner.

## Coverage

| Inventory # | Task |
|---|---|
| 14 | 1 |
| 15 | 2 |
| 16 | 3 |
| 17 | 4 |
| 18 | 5 |

---

## Code Generation Reference

**For pages:**
"Generate a Next.js 16, React 19, TypeScript page component from this design
using Tailwind CSS 4, shadcn/ui components, and Lucide icons. Follow the folder
structure in CLAUDE.md."
- List → `src/app/(app)/prospects/page.tsx`; add → `prospects/new/page.tsx`; record → `prospects/[id]/page.tsx`; tone → `settings/tone/page.tsx`.

**For reusable components:**
"Generate a component from this design using Tailwind CSS 4 and shadcn/ui
primitives. Export from the project's component directory."
- `features/prospects/components/` (`prospect-list.tsx`, `prospect-list-row.tsx`, `prospect-search.tsx`, `stage-filter.tsx`, `prospect-header.tsx`, `prospect-details-card.tsx`, `paste-import.tsx`, `paste-step.tsx`, `review-form.tsx`); `features/pipeline/components/` (`view-toggle.tsx`, `stage-group.tsx`); `components/layout/expandable-text.tsx`.

**For forms:**
"Generate this form with react-hook-form, Zod validation, shadcn/ui form
components, and type safety. Include error states."
- `prospect-form.tsx`, `prospect-edit-form.tsx`, `tone-profile-form.tsx`, `banned-phrases-input.tsx`. Limits come from `src/lib/limits.ts` only.

**For design tokens sync:**
"Update globals.css (Tailwind 4 @theme) with the current design variables."
No new tokens in this plan.
