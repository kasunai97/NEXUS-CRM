# UI Design Plan 4: Record Panels (Brief, Drafts, Follow-ups, Activity)

> **For agentic workers:** Use Pencil.dev tools to execute this plan.
> Each task creates/updates .pen files that serve as the visual
> source of truth for implementation.

**Goal:** Design the prospect-record panels for the research brief, first-touch and follow-up drafts, and activity, with the states unique to each: streaming, Verified vs Inferred, editing, saved, regenerate next to saved, Replace, copy, Mark Replied and delete.
**Design Direction:** Quiet Ledger (Plan 1). Every panel is drawn at the record's 760 px main-column width. Suggested output always sits in the dashed indigo `#6` panel; saved content in a plain white card; Verified and Inferred are told apart by section, icon, label and border style.
**Depends On:** Plan 1
**Tech Stack:** Pencil.dev, shadcn/ui, Lucide icons, Tailwind CSS 4
**Code Stack:** Next.js 16, React 19, TypeScript (for code generation reference)

---

## Global Constraints

Plan 1's Global Constraints apply in full. Specific to this plan:
- Frames go on page **Panels** of `designs/nexus-v0.1.pen`, 760 wide, named `Panel/<Surface> — <state>`. Panels are drawn on their own (not inside the record page), so this plan doesn't depend on Plan 3.
- **Shared states aren't redrawn.**
  - Cap reached → "uses component #8 Cap reached"
  - Demo limit → "uses component #8 Demo limit"
  - Generation error → "uses component #8 Generation error"
  - Save error → "uses component #8 Save error"
  - Leave guard → "uses component #9"
  - Toast → "uses component #11 Toast"
  - Copy → "uses component #10"
- **Exact copy, from this plan's RFCs:**
  - "Facts (checking…)", "Checking…", "Verified from your input", "Inferred (not verified)", "Source:", "Based on: …"
  - "Replace the saved research brief for {prospect name}? The current saved brief will be overwritten."
  - "Replace the saved first-touch draft for {name}? The current saved draft will be overwritten."
  - "Discard this brief suggestion and generate a new one?"
  - "Using the default tone. Set up your tone profile to sound like you."
  - "Only your saved brief is used. Save the brief first to use it in this draft."
  - "{n} words", "Target is 100 words or fewer", "Over the 120-word limit"
  - "Mark {name} as Replied?", "Delete the reply logged on {date}? This can't be undone."
  - "No activity yet."
- **Pending approval:** the weaker-context notice "No earlier outreach or logged replies yet; this follow-up has less context." (RFC-022 open question) and the default tone text (RFC-021). Wherever these appear, add a visible annotation **"Copy pending owner approval (RFC-021/022)"**.
- **Not designed (v1.0/v1.1):** fact flagging, Save & mark Drafted, Log as sent, the banned-phrase post-check warning, the activity timeline, action items.

### Canonical synthetic content (Lena Ortiz, Northwind Bakery, Contacted)

Profile text (as pasted):
> Lena Ortiz, Owner, Northwind Bakery (Leeds). We're a three-person bakery in Leeds baking sourdough and seasonal pastries every morning. Since 2023 we also supply wholesale bread to six independent cafés around Headingley. I handle the ordering, the Instagram and most of the 5 a.m. shifts. Next spring we're launching a rye and spelt range for our wholesale customers.

Notes: "Met her at the Leeds Indie Food fair. She mentioned they're hiring a weekend shop assistant."

Brief:
- **Verified:**
  - "Runs a three-person bakery in Leeds". Source: "We're a three-person bakery in Leeds"
  - "Supplies wholesale bread to six independent cafés". Source: "supply wholesale bread to six independent cafés"
  - "Hiring a weekend shop assistant" (kind signal, tag **From your notes**). Source: "they're hiring a weekend shop assistant"
- **Inferred:**
  - "Recently won a regional baking award" (tag **source not found**)
  - "Likely short on time for marketing". Based on: "She handles ordering, Instagram and the early shifts herself."
- **Fit rationale:** "An owner-run food business that already sells to cafés matches your target customer. The spring wholesale range gives a clear reason for a campaign."
- **Angles:** 1. The spring rye and spelt launch for wholesale customers. 2. Taking Instagram off her plate during early shifts. 3. Turning café partners into a referral channel.

First-touch draft (62 words):
- Subject: "Rye and spelt launch for your café customers"
- Body: "Hi Lena, six cafés already serve your bread, so the spring rye and spelt range has a ready audience. I help owner-run bakeries plan short email and Instagram campaigns around launches like this, so the work doesn't land on the 5 a.m. shift. Would a 20-minute call next week be useful to sketch a launch plan for your wholesale customers? Best, Sam"

Follow-up draft:
- Subject: "Re: Rye and spelt launch for your café customers"
- Body: "Hi Lena, thanks for getting back to me. As you asked, here's the short version: two launch emails to your wholesale cafés and four Instagram posts you could approve in one sitting. If that looks useful, I can send a one-page outline this week. Best, Sam"

Logged reply (15 Dec 2026): "Thanks Sam, spring is busy but this could help. Can you send something short first?"

## Review Focus

1. **A brief with zero verified facts** (name-only prospect). Expected: the Verified section shows "No facts could be verified from your input." and Inferred shows the items (RFC-019). Covered in Task 1 Step 5.
2. **A stream that fails after partial content.** Expected: the partial clears and #8 Generation error shows; nothing saved. Covered in Task 1 Step 5 note.
3. **A 300-character source quote** at 760 px and at 360 px. Expected: it wraps (`break-words`), never scrolls sideways. Covered in Task 1 Step 5.
4. **Draft over 120 words.** Expected: a warning, but Save stays enabled (F34 edge case). Covered in Task 3 Step 5.
5. **Two unsaved suggestions on one record** (brief and first-touch). Expected: both stay visible, and the leave guard lists both (#9). Covered in Task 3 Step 6 note.

---

### Task 1: Research brief, streaming and Suggested (#19)

**Surfaces:** #19 Research brief panel: idle, streaming with checking, Suggested with Verified and Inferred, zero verified, regenerate confirm
**Traces to:** RFC-019 → F29, F30; RFC-017 → F30 (labels); RFC-013 → F53, F54
**File(s):** `designs/nexus-v0.1.pen`, page **Panels**

**Design requirements:**
- Panel heading "Research brief" (h2 20/28).
- **Idle:** `#7 Generation button` "Generate research brief" plus "12 generations left today".
- **Streaming:**
  - `#6` in streaming status "Generating research brief…" (polite live region, content `aria-busy`)
  - The fixed line on top (muted, `info` icon): `No recent signals verified. Based only on information you provided.`
  - One list "Facts (checking…)", each fact with a neutral "Checking…" badge (`loader-circle`, static under reduced motion)
  - Inferences, fit rationale and angles appear as they arrive
  - No save actions
- **Suggested** (`#6`, badge "Suggested", status "Suggested: not saved yet"), top to bottom:
  1. The fixed line.
  2. **"Verified from your input"** section: each item has a 3 px `--verified` left bar, `circle-check` and the text "Verified", the fact text, and a quote block "Source: '…'" on `--verified-surface`. The signal item also carries the outline tag **From your notes** (`notebook-pen` icon).
  3. **"Inferred (not verified)"** section: each item in a 1 px dotted `--inferred-border` box, `circle-help` and an "Inferred" badge. A demoted fact carries the `source not found` chip (`triangle-alert`, `--warning-*`). A model inference shows "Based on: …" in `--muted-foreground`.
  4. "Fit rationale" (paragraph).
  5. "Personalization angles" (numbered list).
  6. Action bar: **Save brief**, **Discard**, **Regenerate**.
- Annotate: focus moves to the brief heading when the settled brief appears; all model text is plain text.

- [ ] **Step 1: Open or create the design file.** Open `designs/nexus-v0.1.pen`, page Panels.
- [ ] **Step 2: Check current canvas state.** Confirm the Plan 1 components `#6`, `#7`, `#8`, `#9` and the trust-state variables exist. If they don't, stop.
- [ ] **Step 3: Design the primary state.** `Panel/Research brief — suggested` with the canonical brief.
- [ ] **Step 4: Screenshot and review.** Check that Verified and Inferred are distinguishable in a greyscale screenshot (`TakeScreenshot`, then judge without colour).
- [ ] **Step 5: Design state variations.**
  - `— idle`.
  - `— streaming`: two facts checking, one inference arrived, no angles yet.
  - `— zero verified`: the Verified section reads "No facts could be verified from your input."
  - `— long quote`: a 300-character source quote wrapping.
  - `— regenerate confirm`: an `Alert dialog` "Discard this brief suggestion and generate a new one?" with **Cancel** / **Discard and regenerate**.
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Brief`: "Errors, cap and demo limit use #8; a stream failing mid-way clears the partial and shows #8 Generation error (Review Focus 2); Discard returns to idle. At 360 px sections stack, quotes wrap, and the action bar wraps with 44 px targets."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 2: Brief review: edit, save, regenerate next to saved, Replace (#20)

**Surfaces:** #20 Brief editor, saved brief card, a new suggestion above the saved brief, Replace brief dialog
**Traces to:** RFC-020 → F31, F30 (edited verified facts keep their label)
**File(s):** `designs/nexus-v0.1.pen`, page **Panels**

**Design requirements:**
- **Editor** (the `#6` editing status): each fact, inference and angle is a labelled `Field/Textarea` with a `#5` counter (500 per item, fit rationale 1,500, angles 300), each with a remove `Button/Icon` labelled "Remove fact: {first words}". Verified items keep their bar, label and source quote above the textarea; the quote isn't editable. Actions: **Save brief**, **Cancel**.
- **Saved card** (`#6 Suggestion panel/Saved`): heading "Research brief", "Saved 2 days ago", an "Edited" `Badge/Outline` when `was_edited`, the same content layout as Task 1 (fixed line, Verified, Inferred, rationale, angles) on white, plus **Edit** (outline) and **Regenerate** (outline).
- **Regenerate while saved:** the new suggestion `#6` sits **above** the saved card, with **Replace saved brief** (primary) and **Discard**. The saved card stays unchanged below, labelled "Saved 2 days ago".
- **Replace dialog** (`Alert dialog`): "Replace the saved research brief for Lena Ortiz? The current saved brief will be overwritten." with **Cancel** / **Replace brief**.
- **Validation:** an edited item left empty shows "This item can't be empty. Remove it or add text." (proposed, low-risk).

- [ ] **Step 1: Open or create the design file.** Page Panels.
- [ ] **Step 2: Check current canvas state.** Find the Task 1 frames and copy their content blocks.
- [ ] **Step 3: Design the primary state.** `Panel/Research brief — saved` (Edited badge shown).
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.** `— editing` (one fact edited, one empty item with the validation message), `— suggestion above saved`, `— replace dialog`, `— saving` (Save brief busy).
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Brief review`: "Save error uses #8 Save error, edits kept; Brief saved uses #11 toast; a second tab saving first gets the Replace dialog. At 360 px the suggestion and saved card stack full width and the dialog buttons stack."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 3: First-touch draft panel (#21)

**Surfaces:** #21 First-touch draft: idle with notices, streaming, Suggested with word count
**Traces to:** RFC-021 → F34, F22
**File(s):** `designs/nexus-v0.1.pen`, page **Panels**

**Design requirements:**
- Heading "First-touch draft". **Idle:** `#7` "Generate first-touch draft" plus the counter.
- **Notices** above the controls, both `Alert/Default` and compact:
  - **Tone reminder:** "Using the default tone. Set up your tone profile to sound like you." with the link "Set up tone profile" and a **Dismiss** ghost button. It never blocks generation. Annotate **"Copy pending owner approval (RFC-021/022)"** for the default tone text it refers to.
  - **Brief dependency:** either `No research brief saved; personalization may be weaker.` or "Only your saved brief is used. Save the brief first to use it in this draft."
- **Streaming:** `#6` streaming, with **Subject** and **Body** labelled blocks filling in (plain text, polite live region).
- **Suggested:** Subject and Body blocks, a word count "62 words" (caption), and actions **Save draft**, **Discard**, **Regenerate**, plus `#10` **Copy subject** / **Copy body** (copying an unsaved draft is allowed).

- [ ] **Step 1: Open or create the design file.** Page Panels.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** `Panel/First-touch — suggested` with the canonical draft.
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.**
  - `— idle, no brief, default tone`: both notices.
  - `— idle, unsaved brief`: the "Only your saved brief…" notice.
  - `— streaming`.
  - `— word count hint` (108 words, "Target is 100 words or fewer").
  - `— word count warning` (126 words, "Over the 120-word limit", `triangle-alert` plus text). Save stays enabled (Review Focus 4).
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — First-touch`: "Cap, demo limit and errors use #8; a missing Subject line from the model shows #8 Generation error with Retry. With a brief and a draft both unsaved, the leave guard uses #9 listing both (Review Focus 5). At 360 px subject and body stack, and copy buttons are full width."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 4: First-touch save, copy, Replace, and follow-ups (#22, #23)

**Surfaces:** #22 Draft editor, saved first-touch card, Replace draft dialog; #23 Suggest follow-up, follow-up panel, weaker-context notice, saved follow-ups list
**Traces to:** RFC-023 → F36; RFC-022 → F35
**File(s):** `designs/nexus-v0.1.pen`, page **Panels**

**Design requirements:**
- **Draft editor:** `Field/Input` "Subject" (limit 200) and `Field/Textarea` "Body" with the live word count. Actions **Save draft** / **Cancel**.
- **Saved first-touch card:** "Saved 3 days ago", an "Edited" badge when edited, Subject and Body as plain text, `#10` **Copy subject** / **Copy body**, **Edit**, **Regenerate**.
- **Regenerate while saved:** a new `#6` suggestion above the saved card, with **Replace saved draft** and **Discard**.
- **Replace dialog:** "Replace the saved first-touch draft for Lena Ortiz? The current saved draft will be overwritten." with **Cancel** / **Replace draft**.
- **Follow-ups section:** heading "Follow-ups" plus an outline **Suggest follow-up** button (`reply` icon), available at every stage.
  - The follow-up `#6` panel reuses the Task 3 draft layout (Subject, Body, word count, copy) with **Save follow-up**, **Discard**, **Regenerate**. There's no Replace: follow-ups accumulate.
  - **Weaker-context notice** (no activities and no saved draft): "No earlier outreach or logged replies yet; this follow-up has less context." annotated **"Copy pending owner approval (RFC-021/022)"**.
- **Saved follow-ups list:** newest first. Each item is a collapsible row (`chevron-down`, `aria-expanded`): "Follow-up · Saved 1 hour ago" plus the subject. Expanded, it shows the body plus the `#10` copy buttons. Saved follow-ups are read-only in v0.1 (owner decision for RFC-023): no Edit button.

- [ ] **Step 1: Open or create the design file.** Page Panels.
- [ ] **Step 2: Check current canvas state.** Find the Task 3 frames to copy from.
- [ ] **Step 3: Design the primary state.** `Panel/First-touch — saved` and `Panel/Follow-ups — suggested with saved list` (the canonical follow-up suggested, above a list of two saved follow-ups, the first expanded).
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.**
  - `Panel/First-touch — editing`, `— suggestion above saved`, `— replace dialog`, `— copied` (#10 confirmation), `— copy fallback` (#10).
  - `Panel/Follow-ups — idle weak context`: Marcus Hale, New, no draft or activities; the notice plus the Suggest follow-up button.
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Drafts save and follow-ups`: "Save error uses #8 Save error with edits kept; Draft saved uses the #11 toast. At 360 px copy buttons are full width (44 px), follow-up rows are full width, and no hover-only actions."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 5: Activity: log, Mark Replied, list, delete (#24)

**Surfaces:** #24 Log activity form, Mark Replied prompt, activity list, empty line, Delete activity dialog
**Traces to:** RFC-025 → F47; RFC-024 → F45 (Mark Replied goes through `change_stage`)
**File(s):** `designs/nexus-v0.1.pen`, page **Panels**

**Design requirements:**
- Heading "Activity".
- **Log form:**
  - `Toggle group` **Reply | Note**
  - `#2 Demo notice/Paste`
  - `Field/Textarea` labelled "Paste the reply" (Reply) or "Note" (Note), with a `#5` counter `/ 10,000`
  - a **Log** button (primary)
- **Mark Replied prompt** (after logging a reply on a Contacted prospect): an inline `Alert/Default` "Mark Lena Ortiz as Replied?" with **Mark Replied** (primary) and **Not now** (ghost). Annotate: the stage changes only on this click.
- **List** (newest first, one column). Each row has an icon, a type label, a date and a body excerpt (plain text, 3 lines):
  - Reply logged (`message-square`)
  - Note (`notebook-pen`)
  - Stage change "Contacted → Replied" (`arrow-right-left`), no delete
  - Saved brief (`file-text`), Saved first-touch draft (`mail`), Saved follow-up (`reply`): each links to its panel, no delete
- Reply and note rows have a `Button/Icon` `trash-2` labelled "Delete reply from 15 Dec 2026", always visible (no hover-only).
- **Delete dialog:** "Delete the reply logged on 15 Dec 2026? This can't be undone." with **Cancel** / **Delete reply** (destructive).

- [ ] **Step 1: Open or create the design file.** Page Panels.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** `Panel/Activity — list` (the state after Mark Replied was clicked, so Lena is now Replied): the log form (Reply selected, empty), then 6 rows (the canonical reply; stage change Contacted → Replied; a saved follow-up; a note "Met her at the Leeds Indie Food fair…"; a saved first-touch; a saved brief).
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.** `— mark replied prompt` (right after logging the canonical reply), `— empty` (form plus "No activity yet."), `— delete dialog`, `— logging` (Log busy).
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Activity`: "Log error keeps the text and uses #8 Save error with Retry; Logged and Deleted use #11 toasts; the stage pending and error states use #4. At 360 px the form is full width, rows are single column, and delete is a 44 px target."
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
| 19 | 1 |
| 20 | 2 |
| 21 | 3 |
| 22, 23 | 4 |
| 24 | 5 |

---

## Code Generation Reference

**For pages:**
"Generate a Next.js 16, React 19, TypeScript page component from this design
using Tailwind CSS 4, shadcn/ui components, and Lucide icons. Follow the folder
structure in CLAUDE.md."
- No new pages. These panels compose into `src/app/(app)/prospects/[id]/page.tsx`.

**For reusable components:**
"Generate a component from this design using Tailwind CSS 4 and shadcn/ui
primitives. Export from the project's component directory."
- `features/briefs/components/` (`brief-panel.tsx`, `brief-streaming-view.tsx`, `brief-view.tsx`, `fact-item.tsx`, `inference-item.tsx`, `brief-editor.tsx`, `saved-brief-card.tsx`, `replace-brief-dialog.tsx`)
- `features/drafts/components/` (`draft-panel.tsx`, `tone-reminder.tsx`, `brief-dependency-notice.tsx`, `draft-editor.tsx`, `saved-first-touch-card.tsx`, `saved-follow-ups-list.tsx`, `replace-draft-dialog.tsx`)
- `features/activities/components/` (`log-activity-form.tsx`, `mark-replied-prompt.tsx`, `activity-list.tsx`, `activity-list-item.tsx`, `delete-activity-dialog.tsx`)
- All model text goes through `components/suggestion/plain-text.tsx`.

**For forms:**
"Generate this form with react-hook-form, Zod validation, shadcn/ui form
components, and type safety. Include error states."
- `brief-editor.tsx`, `draft-editor.tsx`, `log-activity-form.tsx`.

**For design tokens sync:**
"Update globals.css (Tailwind 4 @theme) with the current design variables."
No new tokens in this plan.
