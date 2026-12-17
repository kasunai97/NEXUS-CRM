# UI Design Plan 1: Design System Foundation

> **For agentic workers:** Use Pencil.dev tools to execute this plan.
> Each task creates/updates .pen files that serve as the visual
> source of truth for implementation.

**Goal:** Create the Direction A "Quiet Ledger" tokens and the 11 shared v0.1 components (inventory #1–#11), with every shared state drawn once, in `designs/nexus-v0.1.pen`.
**Design Direction:** Quiet Ledger: a calm light-only editor on white and zinc neutrals, near-black ink buttons, one teal accent, Inter type. Colour is reserved for the three trust states (Suggested, Verified, Inferred), each also marked by border style, icon and text.
**Depends On:** None
**Tech Stack:** Pencil.dev, shadcn/ui, Lucide icons, Tailwind CSS 4
**Code Stack:** Next.js 16, React 19, TypeScript (for code generation reference)

---

## Global Constraints

These apply to every task in Plans 1–4.

- **One file:** `designs/nexus-v0.1.pen`, with the Pencil pages **Tokens**, **Components**, **Pages**, **Panels** (owner decision, option A). Pencil can't reference components across files, so nothing is split out.
- **Pencil MCP tools only** (`get_app_state`, `open_document`, `execute`, `save`, `read_skill`). Never use `Read` or `Grep` on `.pen` files, and never use the claude-artifacts tools.
- **Light theme only.** No dark mode (CLAUDE.md §3: no theming, no `next-themes`).
- **Release scope:** v0.1 only. No v1.0 or v1.1 surfaces, and no designed (illustrated) empty states: v0.1 empty states are plain one-line text (F11 is v1.0; owner decision for RFC-009).
- **Exact copy (word for word):**
  - `Daily limit reached; resets at 00:00 UTC.`
  - `Demo limit reached, try again later`
  - `Demo: use synthetic data only. Do not paste real people's information.`
  - `No recent signals verified. Based only on information you provided.`
  - `No research brief saved; personalization may be weaker.`
  - The labels `source not found` and `From your notes`.
- **Accessibility:** text contrast ≥ 4.5:1, control borders and focus rings ≥ 3:1. No state shown by colour alone. Every interactive element has a visible focus state. Touch targets: 40 px controls at ≥ 768 px, 44 px below.
- **Canvas size:** desktop first, frames 1280 px wide. No 360 px frames. Instead, each surface gets a `Notes — <surface>` annotation frame that says how it adapts at 360 px.
- **Data:** synthetic only. Fictional names (Lena Ortiz, Northwind Bakery and the cast in Plan 3). Never real people or companies.
- **Naming:** components are `#N Name/Variant` (for example `#3 Stage badge/Replied`). Screens and panels are `Screen/<Surface> — <state>` and `Panel/<Surface> — <state>`.
- **Shared states:** loading skeleton, error with Retry, toast, failure notices, counters and dialogs are drawn **once** here. Later plans point to them with a note such as "uses component #8" and don't redraw them.
- **Approval gate:** after each task's screenshots, stop and wait for the owner's review before the next task.
- **No commits.** The owner commits after each plan.

## Review Focus

Inputs and conditions no RFC acceptance criterion draws, but a person will meet them:

1. **Long text in tight spots:** a 60-character company name in the header, a 100-character banned phrase as a chip, a 7-word stage menu label. Expected: truncation with the full value still reachable, never overlap. Covered in Task 4 Step 5 and Task 3 Step 5.
2. **Two notices at once:** cap reached *and* a generation error, or the demo notice plus a paste notice on the same screen. Expected: a fixed stacking order with no duplicated copy. Covered in Task 6 Step 5.
3. **Focus visibility on tinted surfaces:** the teal focus ring on the indigo Suggested tint. Expected: ≥ 3:1 against the tint. Covered in Task 5 Step 4.
4. **Counter at exactly the limit** (10,000 / 10,000) vs one over. Expected: at the limit, the warning state but not an error; one over, the error state. Covered in Task 4 Step 5.
5. **A disabled generation button** still has to explain itself. Expected: the cap notice is visibly linked and the button's tooltip text is shown. Covered in Task 5 Step 5.

---

## Layout and token decisions (record for code)

There's no code yet. These values are the record for the later `globals.css` (Tailwind 4 `@theme`) sync. Task 1 enters them as Pencil variables with exactly these names.

| Variable | Value | Use | Contrast checked |
|---|---|---|---|
| `--background` | `#FFFFFF` | app background, cards | — |
| `--surface` | `#FAFAFA` | page surface behind cards | — |
| `--foreground` | `#18181B` | body text | 17.7:1 on white |
| `--muted` | `#F4F4F5` | muted fills, skeleton base | — |
| `--muted-foreground` | `#52525B` | secondary text | 7.7:1 on white, 7.0:1 on muted |
| `--primary` | `#18181B` | primary button fill | — |
| `--primary-foreground` | `#FAFAFA` | primary button text | 17.0:1 |
| `--secondary` | `#F4F4F5` | secondary button | — |
| `--secondary-foreground` | `#18181B` | — | 16.1:1 |
| `--accent` | `#F4F4F5` | hover fill | — |
| `--border` | `#E4E4E7` | decorative borders and dividers | decorative only |
| `--input` | `#8B8B94` | form control borders | 3.4:1 |
| `--ring` | `#0F766E` | focus ring (2 px, 2 px offset) | 5.5:1 |
| `--brand` | `#0F766E` | links, selected nav item, wordmark dot | 5.5:1 |
| `--destructive` | `#B91C1C` | errors, destructive actions | 6.5:1 |
| `--destructive-surface` | `#FEF2F2` | error alert fill | — |
| `--warning-foreground` | `#92400E` | `source not found` chip, cap notice text | 6.8:1 on warning surface |
| `--warning-surface` | `#FFFBEB` | chip and notice fill | — |
| `--suggested` | `#4F46E5` | Suggested dashed border (1.5 px) | 5.6:1 on its tint |
| `--suggested-surface` | `#EEF2FF` | Suggested panel tint | — |
| `--suggested-foreground` | `#3730A3` | Suggested badge text | 8.9:1 on tint |
| `--verified` | `#15803D` | Verified 3 px left bar | 5.0:1 |
| `--verified-surface` | `#F0FDF4` | quote block fill | — |
| `--verified-foreground` | `#166534` | Verified label and quote text | 6.8:1 |
| `--inferred-border` | `#8B8B94` | Inferred 1 px dotted border | 3.4:1 |

| Variable | Value |
|---|---|
| `--font-sans` | Inter (tabular numbers in counters) |
| `--font-display` | Inter Tight (landing page headline only) |
| `--radius-sm` | 4 (chips) |
| `--radius-md` | 6 (controls) |
| `--radius-lg` | 8 (cards, panels, dialogs) |
| `--radius-full` | 9999 (badges) |
| Spacing scale | 4, 8, 12, 16, 24, 32, 48, 64 |
| Control height | 40 (desktop), 44 (< 768 px) |
| Type scale (size/line) | 12/16 caption · 14/20 body · 16/24 lead · 18/28 h4 · 20/28 h3 · 24/32 h2 · 30/36 h1 · 56/64 landing display |
| App layout | screen 1280; header 64; content max 1152 centred (64 side padding); record page: main column **760**, side column **368**, gap **24** |

Plans 3 and 4 depend on the record-page column widths: Plan 4 draws every panel at 760 px.

---

### Task 1: Tokens page

**Surfaces:** design tokens (foundation for all 24 surfaces)
**Traces to:** CLAUDE.md §3 (Tailwind 4, shadcn), §6 (accessibility) → all v0.1 features
**File(s):** `designs/nexus-v0.1.pen`, page **Tokens**

**Design requirements:**
- Every variable in the token tables above exists as a Pencil document variable with that exact name and value.
- A specimen board shows each colour pair with its contrast ratio written next to it, so later reviewers can check AA without tools.
- The trust-state trio (Suggested, Verified, Inferred) is shown as one row, so the distinction can be checked at a glance.

- [ ] **Step 1: Open or create the design file.** Call `get_app_state`. Create `E:\NEXUS CRM\designs\nexus-v0.1.pen` with `open_document` and create the four pages: Tokens, Components, Pages, Panels. Read `read_skill` → `pen-schema.md`, `execute.md` and `guide/design-system.md` before the first `execute`.
- [ ] **Step 2: Check current canvas state.** List pages, variables and top-level frames. It should be empty apart from the four pages. If something already exists, stop and report.
- [ ] **Step 3: Design the primary state.**
  - Create all variables from the two token tables.
  - On page Tokens, create frame `Tokens/Colour` (1280 wide). Make one swatch card per colour variable: a 120 × 64 swatch, the variable name, the hex value and the contrast note from the table.
  - Create frame `Tokens/Type`: one line per type-scale step, using a real sample ("Lena Ortiz · Northwind Bakery").
  - Create frame `Tokens/Spacing & radius`: bars for the spacing scale and four squares for the radii.
  - Create frame `Tokens/Trust states`: three 360 × 120 samples. Suggested is a dashed `--suggested` 1.5 px border on `--suggested-surface`, with a `sparkles` icon and the "Suggested" badge. Verified is a 3 px `--verified` left bar, a `circle-check` icon, the "Verified" label and a quote block. Inferred is a dotted `--inferred-border`, a `circle-help` icon, the "Inferred" label and a `source not found` chip with a `triangle-alert` icon.
  - Create frame `Tokens/Layout`: the 1280 grid (64 side padding, 1152 content, 760 + 24 + 368 record columns, 64 header).
- [ ] **Step 4: Screenshot and review.** Screenshot every Tokens frame. Check the type renders as Inter and every value matches the tables.
- [ ] **Step 5: Design state variations.** Add the focus-ring specimen: a 2 px `--ring` ring with a 2 px offset, shown on white, on `--muted` and on `--suggested-surface`.
- [ ] **Step 6: Screenshot all variations** and present them for review.
- [ ] **Step 7: Refine based on feedback.** Save with `save`.

### Task 2: Shadcn kit check and base components

**Surfaces:** base primitives used by #1–#11 and every later plan
**Traces to:** CLAUDE.md §3 (shadcn/ui, Radix, Lucide, sonner), §6 → all v0.1 features
**File(s):** `designs/nexus-v0.1.pen`, page **Components**

**Design requirements:**
- Start from Pencil's built-in **Shadcn UI** kit and rebind it to the Tokens variables. Don't redraw a component the kit already has.
- Every interactive primitive shows default, hover, focus-visible and disabled states. Inputs also show an invalid state (`--destructive` border plus an error message).
- Buttons have no "loading" prop: the busy state is a spinner icon plus label plus disabled, as shadcn composes it.

- [ ] **Step 1: Open or create the design file.** Open `designs/nexus-v0.1.pen` and go to page Components.
- [ ] **Step 2: Check current canvas state.** Check whether the Shadcn UI kit is already in the document (`Get(n => n.reusable)`). If not, try to insert it with the MCP tools. **If the MCP tools can't insert it, stop and tell the owner**, who will add it from the Pencil app. Then continue.
- [ ] **Step 3: Design the primary state.** Rebind the kit's colours, radius and font to the Tokens variables, then keep and name these reusable components:
  - **Buttons:** `Button/Primary`, `/Secondary`, `/Outline`, `/Ghost`, `/Destructive`, `/Link`, `/Icon`, each 40 high with `--radius-md`.
  - **Form fields:**
    - `Field/Input`: label above, input, description and error lines.
    - `Field/Textarea`: textarea plus a slot for the #5 counter.
    - `Field/Select`.
  - **Choices:** `Tabs` (2 items); `Toggle group` (2 items, for Reply|Note and List|By stage).
  - **Containers:** `Card` (header, content and footer slots), `Badge/Outline`, `Badge/Secondary`, `Alert/Default`, `Alert/Destructive`, `Alert/Warning` (on `--warning-surface`).
  - **Overlays:** `Dropdown menu` (radio items), `Alert dialog` (title, description, Cancel and action).
  - **Feedback:** `Toast` (sonner style: icon, title, optional description), `Skeleton/Line`, `Skeleton/Block`, `Separator`, `Spinner` (`loader-circle`).
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.** For each Button and Field: hover, focus-visible (the Task 1 ring), disabled, and busy (Buttons only: spinner plus "Saving…"). For Field: invalid (`aria-invalid` look, with the error text "Name is required").
- [ ] **Step 6: Screenshot all variations** in one `Components/Base states` frame and present them for review.
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 3: App shell, header and demo notices (#1, #2)

**Surfaces:** #1 App shell and header (owner and demo versions, End demo dialog, skip link); #2 Demo notice and paste notice
**Traces to:** RFC-005 → F1; RFC-007, RFC-010 (nav links); RFC-026 → F64
**File(s):** `designs/nexus-v0.1.pen`, page **Components**

**Design requirements:**
- **Header (64 high, `--background`, bottom `--border`):**
  - "Nexus CRM" wordmark (a teal dot plus Inter 600 16/24)
  - nav: **Prospects**, **Tone profile**
  - a primary **Add prospect** button (`plus` icon)
  - right side: **Sign out** (ghost)
  - The selected nav item shows a teal 2 px underline **and** weight 600, so it isn't colour alone.
- **Demo version:** the right side shows a "Demo session" outline badge and an **End demo** ghost button (`log-out`) in place of Sign out.
- **End demo dialog:** `Alert dialog`, title "End this demo session?", description "Your demo data can't be recovered afterwards.", buttons **Cancel** / **End demo** (destructive). The dialog names what it affects.
- **#2 Demo notice:** a full-width strip above the header, `--warning-surface`, `info` icon, text exactly `Demo: use synthetic data only. Do not paste real people's information.`. Not dismissible. Annotated `role="note"`, read before the main content.
- **#2 Paste notice:** the same copy as a compact inline `Alert/Warning`, sized to sit directly above a paste or long-text field.
- **Skip link:** "Skip to content", shown in its focused state at the top left.

- [ ] **Step 1: Open or create the design file.** Page Components.
- [ ] **Step 2: Check current canvas state.** Confirm the Task 2 components exist. Build from them.
- [ ] **Step 3: Design the primary state.** Make reusable `#1 App header/Owner` and `#1 App header/Demo`. Make `#2 Demo notice/Page` and `#2 Demo notice/Paste`. Make `#1 App shell` (1280 frame: notice strip, header, a `--surface` content area with a 1152 container slot) in both versions.
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.** Make `#1 End demo dialog` over a dimmed shell; the skip link focused; the nav item hover and focus; and the long-name check: a header with "Tone profile" selected, at the narrowest width the nav still fits (1024).
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — #1/#2`: "At 360 px the nav collapses into a `menu` icon button that opens a Sheet with the same links. Add prospect stays visible as an icon button (44 px). The demo notice wraps onto 2–3 lines and stays first."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 4: Stage badge, stage menu and character counter (#3, #4, #5)

**Surfaces:** #3 Stage badge; #4 Stage menu; #5 Character counter
**Traces to:** RFC-009, RFC-024 → F18, F45; RFC-007 → F16, F28
**File(s):** `designs/nexus-v0.1.pen`, page **Components**

**Design requirements:**
- **#3:** 7 variants, an outline badge with icon plus text, all neutral (`--foreground` text, `--border` outline). The text and icon carry the meaning, not colour:
  - New `circle-dashed`
  - Drafted `pen-line`
  - Contacted `mail`
  - Replied `reply`
  - Meeting `calendar`
  - Won `trophy`
  - Lost `circle-x`
- **#4:** the trigger is the #3 badge plus `chevron-down`, a 40 px tall button. The accessible name "Change stage for {prospect name}" is written in a note. The open menu is a `Dropdown menu` with the 7 stages as radio items in pipeline order, the current one checked.
- **#4 states:** closed, open, keyboard focus on an item, pending (trigger disabled with a spinner in place of the chevron), and an error toast "Couldn't change the stage. Try again." with a **Retry** action.
- **#5:**
  - Format `1,234 / 10,000`, right-aligned under the field, caption size, `--muted-foreground`.
  - Near-limit state (within 10%): `--foreground` weight 600.
  - Over-limit state: `--destructive` text, `circle-alert` icon, and the text "2,104 characters over the limit", with the field border turning destructive.
  - Annotate: linked by `aria-describedby`; polite announcements only near or over the limit.

- [ ] **Step 1: Open or create the design file.** Page Components.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** Make `#3 Stage badge/<Stage>` ×7, `#4 Stage menu/Closed` (Contacted) and `#4 Stage menu/Open`. Make `#5 Character counter/Normal` attached to a `Field/Textarea` labelled "Company details" showing `1,234 / 10,000`.
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.**
  - #4: the focused item, pending, and the error toast (a `Toast` instance).
  - #5: near limit `9,412 / 10,000`; exactly at the limit `10,000 / 10,000` (near-limit style, not an error); over the limit `12,104 / 10,000` with "2,104 characters over the limit".
  - The long-text check: a #4 trigger in a 240 px list cell next to a 60-character company name; the name truncates, the badge never does.
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — #3/#4/#5`: "At 360 px the trigger stays at least 44 px tall and the menu opens as a full-width bottom-aligned dropdown. The counter sits under the field and wraps under the error text."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 5: Suggestion panel, generation button, remaining counter and copy (#6, #7, #10)

**Surfaces:** #6 Suggestion panel (with plain-text body); #7 Generation button and remaining counter; #10 Copy button and fallback
**Traces to:** RFC-013 → F53, F54; RFC-014 → F26; RFC-023 → F36
**File(s):** `designs/nexus-v0.1.pen`, page **Components**

**Design requirements:**
- **#6 Suggested container:**
  - 1.5 px dashed `--suggested` border, `--suggested-surface` fill, `--radius-lg`, 24 padding.
  - Header row: the "Suggested" badge (`sparkles` icon plus text, `--suggested-foreground`) and the status text.
  - Body: a content slot (plain text, Inter 14/20; annotate "plain text: no links, no Markdown").
  - Action bar slot: **Save** (primary), **Discard** (ghost), **Regenerate** (outline, `refresh-cw`); **Replace** is added by callers.
- **#6 status texts exactly:** "Generating…" (streaming), "Suggested: not saved yet" (suggested), "Saved" (saved).
- **#6 Saved look:** a solid `--border` 1 px, white, a "Saved" badge with `check`, no tint. Shown next to the Suggested one so the difference is checkable.
- **#7:** a `Button/Primary` with a `sparkles` icon and a label slot. Under it or beside it, the counter "12 generations left today" (caption, tabular numbers, `--muted-foreground`). Disabled state: `aria-disabled` look plus a note pointing to the #8 cap notice.
- **#10:** **Copy subject** and **Copy body** outline buttons (`copy` icon). After copying: a `check` icon and "Copied" for 2 s plus a toast. Fallback: a read-only selectable textarea with the hint "Copy isn't available here. Select the text and copy it."

- [ ] **Step 1: Open or create the design file.** Page Components.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** Make `#6 Suggestion panel/Suggested` at 760 wide, with sample body text from the Lena Ortiz first-touch draft (Plan 4 copy), and `#6 Suggestion panel/Saved`. Make `#7 Generation button/Idle` with the label "Generate research brief" and the counter. Make `#10 Copy button/Default`.
- [ ] **Step 4: Screenshot and review.** Check the focus ring on the Suggested tint (Review Focus 3).
- [ ] **Step 5: Design state variations.**
  - #6: Streaming (status "Generating…", body with a text cursor, actions disabled, annotate `aria-live="polite"` and `aria-busy`); Editing (body as a textarea); Saving (Save busy).
  - #7: Busy, and Disabled at the cap with "0 generations left today".
  - #10: Copied, and Fallback.
  - Annotate the reduced-motion rule: no shimmer, the spinner becomes static.
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — #6/#7/#10`: "At 360 px the action bar wraps onto two rows, buttons are 44 px, and copy buttons are full width."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 6: Failure notices, unsaved-suggestion dialog and page states (#8, #9, #11)

**Surfaces:** #8 Failure notices; #9 Unsaved-suggestion confirm dialog; #11 Page states (loading skeleton, error boundary, not found, toast)
**Traces to:** RFC-014 → F26; RFC-015 → F55, F64; RFC-013 → F53; RFC-008, RFC-009 → F19, F18
**File(s):** `designs/nexus-v0.1.pen`, page **Components**

**Design requirements:**
- **#8 Cap reached:** `Alert/Warning` with a `clock` icon, exactly `Daily limit reached; resets at 00:00 UTC.`. Its own state, not an error.
- **#8 Demo limit:** `Alert/Warning` with a `gauge` icon, exactly `Demo limit reached, try again later`.
- **#8 Generation error:** `Alert/Destructive`, `role="alert"`, `circle-alert` icon, "Couldn't generate this. Your saved work is unchanged." plus a **Retry** button; Retry also has a busy-disabled state. Annotate: focus moves to the alert.
- **#8 Save error:** an inline `Alert/Destructive` inside a panel, "Couldn't save. Your edits are still here." plus **Retry save**.
- **#9:** `Alert dialog` with the title "Leave without saving?" and the description "You have unsaved suggestions: Research brief, First-touch draft. They'll be lost." It lists each open suggestion by name. Buttons: **Stay** / **Leave and discard** (destructive). Annotate: focus is trapped and returns to the trigger.
- **#11 Loading:** skeletons for a list (5 rows of 56) and a record (header plus two columns). Annotate: static under reduced motion.
- **#11 Error boundary:** a centred card, "Something went wrong loading this page." plus **Retry**.
- **#11 Not found:** "This prospect doesn't exist or isn't yours." plus a link "Back to prospects".
- **#11 Toasts:** success ("Saved", `check`) and error.

- [ ] **Step 1: Open or create the design file.** Page Components.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** Make reusable `#8 Notice/Cap reached`, `#8 Notice/Demo limit`, `#8 Notice/Generation error`, `#8 Notice/Save error`, `#9 Unsaved suggestions dialog`, `#11 Skeleton/List`, `#11 Skeleton/Record`, `#11 Error boundary`, `#11 Not found`, `#11 Toast/Success`, `#11 Toast/Error`.
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.**
  - #8: Generation error with Retry busy.
  - Stacking order when two notices apply (Review Focus 2): show #6 with the #7 counter at 0, the #8 cap notice, and no generation error, because a capped call never runs. Separately, the page demo notice plus the paste notice on one screen, the page strip first.
  - #9 with a single item ("Research brief").
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — #8/#9/#11`: "At 360 px notices are full width with Retry under the text, and dialogs are full width with stacked buttons (action on top)."
- [ ] **Step 7: Refine based on feedback.** Save, then run the end-of-plan file check below.

---

## End-of-plan file check (owner safety rule)

Run in PowerShell:

```powershell
(Get-Item "E:\NEXUS CRM\designs\nexus-v0.1.pen").Length
```

Expected: a number greater than 0. Report the size in bytes to the owner so they can commit. If it is 0 or missing, stop: don't continue to another plan, and tell the owner.

## Coverage

| Inventory # | Task |
|---|---|
| 1, 2 | 3 |
| 3, 4, 5 | 4 |
| 6, 7, 10 | 5 |
| 8, 9, 11 | 6 |

---

## Code Generation Reference

**For pages:**
"Generate a Next.js 16, React 19, TypeScript page component from this design
using Tailwind CSS 4, shadcn/ui components, and Lucide icons. Follow the folder
structure in CLAUDE.md."

**For reusable components:**
"Generate a component from this design using Tailwind CSS 4 and shadcn/ui
primitives. Export from the project's component directory."
- #1, #2 → `src/components/layout/` (`app-header.tsx`, `demo-notice.tsx`, `demo-paste-notice.tsx`)
- #3 → `features/prospects/components/stage-badge.tsx`; #4 → `features/pipeline/components/stage-menu.tsx`
- #5 → `src/components/form/character-counter.tsx`
- #6–#10 → `src/components/suggestion/` (`suggestion-panel.tsx`, `suggestion-status.tsx`, `plain-text.tsx`, `generation-button.tsx`, `remaining-counter.tsx`, `cap-reached-notice.tsx`, `demo-limit-notice.tsx`, `generation-error.tsx`, `save-error.tsx`, `discard-confirm-dialog.tsx`, `copy-button.tsx`, `copy-fallback.tsx`)

**For forms:**
"Generate this form with react-hook-form, Zod validation, shadcn/ui form
components, and type safety. Include error states."

**For design tokens sync:**
"Update globals.css (Tailwind 4 @theme) with the current design variables."
Use the token tables in this plan as the source, and drop the shadcn `sonner.tsx` `next-themes` import (CLAUDE.md §3).
