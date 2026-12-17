# UI Design Plan 2: Public Entry (Landing and Sign-in)

> **For agentic workers:** Use Pencil.dev tools to execute this plan.
> Each task creates/updates .pen files that serve as the visual
> source of truth for implementation.

**Goal:** Design the public landing page (the demo's first impression for recruiters, at the highest polish of any page) and the owner magic-link sign-in, with their own states.
**Design Direction:** Quiet Ledger (Plan 1). On the landing page the product itself is the hero: a working prospect record with a Suggested brief showing Verified and Inferred facts, so the trust idea is visible before any text is read.
**Depends On:** Plan 1
**Tech Stack:** Pencil.dev, shadcn/ui, Lucide icons, Tailwind CSS 4
**Code Stack:** Next.js 16, React 19, TypeScript (for code generation reference)

---

## Global Constraints

Plan 1's Global Constraints apply in full: one file, page names, exact copy, accessibility, light only, notes instead of 360 px frames, synthetic data, approval gate after each task, no commits.

Specific to this plan:
- Screens go on page **Pages** of `designs/nexus-v0.1.pen`, at 1280 wide.
- **CAPTCHA:** every Turnstile widget carries the visible annotation **"[Assumes RFC-003 recommendation]"** (owner instruction, 2026-12-17).
- **7-day demo retention** copy carries the annotation **"[Assumes RFC-002 recommendation]"**.
- Landing headline and body copy aren't specified by the PRD or RFC-026. The copy below is a **proposal** the owner reviews at the Task 1 screenshot gate. RFC-026 fixes only the contents: product name, a short core-loop description, the three principles, the notice, **Try the demo** with CAPTCHA, a small **Owner sign-in** link.
- Claims stay within the product: no "AI sends", no "finds leads", no web research. The three principles are word for word from RFC-026: *suggest, never act*; *never sends email*; *facts checked against your own input*.

## Review Focus

1. **A recruiter on a phone:** the hero must still lead with the product at 360 px. Expected: the headline and Try the demo come first, with the product visual cropped beneath. Covered in Task 1 Step 6 notes.
2. **CAPTCHA that never loads** (blocked script). Expected: Try the demo stays disabled and a text explains why. Covered in Task 2 Step 5.
3. **A double click on Try the demo.** Expected: the button is busy and disabled during verifying and starting. Covered in Task 2 Step 5.
4. **A non-owner email on sign-in.** Expected: the same "Check your email" state, so the page doesn't reveal who the owner is. Covered in Task 3 Step 5.
5. **A magic link opened in another browser.** Expected: the expired state with the same-browser hint. Covered in Task 3 Step 5.

---

### Task 1: Landing page, primary state (#12)

**Surfaces:** #12 Landing page, primary state
**Traces to:** RFC-026 → F64; PRD §2 (trust by design)
**File(s):** `designs/nexus-v0.1.pen`, page **Pages**, frame `Screen/Landing — primary`

**Design requirements:**
- `#2 Demo notice/Page` strip first, then a public header: wordmark on the left; a small **Owner sign-in** link (`--brand`, 14/20) on the right.
- **Hero** (two columns, about 520 / 608, on `--background`):
  - Display headline (Inter Tight 56/64, 600), proposed: **"Outreach grounded in what you actually know."**
  - Supporting line (16/24, `--muted-foreground`), proposed: "Nexus CRM is a sales copilot for freelance marketers. Paste a prospect's profile and get a research brief checked against your own notes, a first-touch email and follow-ups. You edit everything, and you send it yourself."
  - **Try the demo** (`Button/Primary`, large 48 high, `arrow-right`) with the Turnstile widget beside or below it, annotated **[Assumes RFC-003 recommendation]**.
  - Proof line under the button (caption): "No sign-up. Your own copy of synthetic demo data, deleted within 14 days." (RFC-026: 7 days, plus up to 7 more until the weekly cleanup run) annotated **[Assumes RFC-002 recommendation]**.
- **Hero visual (right column):** a cropped, slightly scaled (0.8) prospect-record composition built from Plan 1 instances:
  - header "Lena Ortiz · Northwind Bakery · Owner" with `#4 Stage menu/Closed` (Contacted)
  - below it, `#6 Suggestion panel/Suggested` showing a brief: one Verified fact with its quote block, one Inferred fact with the `source not found` chip, and the fixed line `No recent signals verified. Based only on information you provided.`
  - The fact text is identical to Plan 4 Task 1, so the landing page shows the real product.
  - Two small callouts with hairline connectors: "Quote found in your input" pointing to Verified, and "Not in your input, so marked Inferred" pointing to Inferred.
- **How it works:** four numbered steps in a row:
  1. "Add a prospect: paste their profile or type it in"
  2. "Get a research brief: facts quoted from your input, guesses marked"
  3. "Draft the first email: short, one clear ask, in your tone"
  4. "Follow up and track: log replies, move the stage when you decide"
- **Three principles:** three cards, each with a Lucide icon:
  - `hand` "Suggests, never acts": "Nothing is saved or changed until you click."
  - `mail-x` "Never sends email": "You copy the draft and send it from your own inbox."
  - `quote` "Facts checked against your own input": "A fact counts as Verified only if its quote is in what you gave it."
- **Closing band:** a repeat of **Try the demo** plus the Owner sign-in link; footer "Nexus CRM · v0.1 demo".
- Semantic order annotated: notice, header, `main` (h1 → sections with h2), footer.

- [ ] **Step 1: Open or create the design file.** Open `designs/nexus-v0.1.pen`, page Pages. Read `read_skill` → `guide/landing-page.md` and `new-design.md` before building.
- [ ] **Step 2: Check current canvas state.** Confirm the Plan 1 components (#1–#11) and variables exist. If they don't, stop: this plan depends on Plan 1.
- [ ] **Step 3: Design the primary state.** Build `Screen/Landing — primary` (1280 wide, `clip: true`) section by section in the order above. Use Plan 1 instances for the notice, buttons, badge, stage menu and suggestion panel, and override the text through `descendants`.
- [ ] **Step 4: Screenshot and review.** Check that the hero visual is the first thing the eye reaches after the headline. Check type rhythm, spacing on the 8-px scale, and that no copy repeats between sections.
- [ ] **Step 5: Design state variations.** Hover and focus-visible on Try the demo and on Owner sign-in; the Turnstile widget in its "verified" tick state.
- [ ] **Step 6: Screenshot all variations** and present them for review, including the proposed copy for approval. Add `Notes — Landing`: "At 360 px: single column. Notice, header, headline (36/40), supporting line, full-width Try the demo, the widget, the proof line, then the hero visual cropped to the brief panel only. Steps stack 1–4; principle cards stack. No horizontal scroll."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 2: Landing page states (#12)

**Surfaces:** #12 Landing page: verifying, starting, start error, seed failure, CAPTCHA unavailable
**Traces to:** RFC-026 → F64
**File(s):** `designs/nexus-v0.1.pen`, page **Pages**

**Design requirements:**
- **Verifying:** the widget is checking; Try the demo is disabled and labelled "Verifying…" with the spinner.
- **Starting:** "Setting up your demo…" (exact, RFC-026), button busy. Annotate a polite live region.
- **Start error:** `Alert/Destructive` under the button, exactly "Couldn't start the demo. Try again in a minute.", with the button enabled again.
- **Seed failure:** the session exists. This is a full-width card on the app shell (`#1 App shell` demo version), exactly "Your demo data couldn't be created. Try again." with a **Retry** button (and its busy state).
- **CAPTCHA unavailable:** the widget area shows "The verification check didn't load. Disable blockers for this page or try again later." Try the demo stays disabled. Proposed copy, low-risk (CLAUDE.md §8.4).
- Only the hero region changes. Draw each state as a cropped 1280 × 720 hero frame, not a full page.

- [ ] **Step 1: Open or create the design file.** Page Pages.
- [ ] **Step 2: Check current canvas state.** Find `Screen/Landing — primary`.
- [ ] **Step 3: Design the primary state.** Copy the hero region into `Screen/Landing — verifying` and `Screen/Landing — starting`.
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.** `Screen/Landing — start error`, `Screen/Landing — captcha unavailable`, and `Screen/Demo — seed failure` (on the demo app shell), each with the copy above. Annotate Review Focus 3: the button stays disabled from the click until success or error.
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Landing states`: "Uses #8 for the alert styling, #11 for the toast, #1 for the demo shell. At 360 px the alerts are full width under the button."
- [ ] **Step 7: Refine based on feedback.** Save.

### Task 3: Owner sign-in (#13)

**Surfaces:** #13 Sign-in (magic link): idle, sending, sent, error, expired link, CAPTCHA
**Traces to:** RFC-005 → F1; RFC-026 (CAPTCHA on the owner form)
**File(s):** `designs/nexus-v0.1.pen`, page **Pages**

**Design requirements:**
- Centred 400-wide `Card` on `--surface`, with the demo notice strip on top and the wordmark above the card.
- Title "Owner sign-in". Description "We'll email you a sign-in link. No password."
- `Field/Input` "Email" (visible label, `type=email`); the Turnstile widget annotated **[Assumes RFC-003 recommendation]**; **Send sign-in link** (primary, full width).
- Below the card: "Visiting? **Try the demo** instead." linking to the landing page.
- No password field and no reset link anywhere (F1).
- **States:**
  - **Sending:** button busy, "Sending…" (exact).
  - **Sent:** the card body is replaced by `mail-check`, "Check your email for a sign-in link" (exact), and a ghost button "Use a different email".
  - **Error:** `Alert/Destructive` "Couldn't send the link. Try again." linked by `aria-describedby`, with the email kept.
  - **Expired link:** `?error=link_expired`. An `Alert/Warning` with "This link has expired or was already used. Request a new one." (exact) and the hint "Open the link in the same browser you requested it from." above the form.

- [ ] **Step 1: Open or create the design file.** Page Pages.
- [ ] **Step 2: Check current canvas state.**
- [ ] **Step 3: Design the primary state.** `Screen/Sign-in — idle` (1280 wide).
- [ ] **Step 4: Screenshot and review.**
- [ ] **Step 5: Design state variations.** `Screen/Sign-in — sending`, `— sent`, `— error`, `— expired link`, each as a card crop (1280 × 720). On the sent frame, annotate Review Focus 4: "Shown for every submitted email; never reveals whether it's the owner's."
- [ ] **Step 6: Screenshot all variations** and present them for review. Add `Notes — Sign-in`: "At 360 px the card is full width with 16 px margins, the button is 44 px, and the widget fits 300 px."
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
| 12 | 1, 2 |
| 13 | 3 |

---

## Code Generation Reference

**For pages:**
"Generate a Next.js 16, React 19, TypeScript page component from this design
using Tailwind CSS 4, shadcn/ui components, and Lucide icons. Follow the folder
structure in CLAUDE.md."
- Landing → `src/app/(public)/page.tsx` (Server Component) with one client leaf, `features/demo/components/try-demo-button.tsx`, and `components/turnstile/turnstile-widget.tsx`.
- Sign-in → `src/app/(auth)/sign-in/page.tsx` with the `MagicLinkForm` client leaf.

**For reusable components:**
"Generate a component from this design using Tailwind CSS 4 and shadcn/ui
primitives. Export from the project's component directory."

**For forms:**
"Generate this form with react-hook-form, Zod validation, shadcn/ui form
components, and type safety. Include error states."
- `MagicLinkForm`: one email field, a CAPTCHA token, and the states above.

**For design tokens sync:**
"Update globals.css (Tailwind 4 @theme) with the current design variables."
Adds `--font-display` (Inter Tight), used only on the landing page.
