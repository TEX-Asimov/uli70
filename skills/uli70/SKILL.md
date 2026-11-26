---
name: uli70
description: >-
  ULI70 ("Usable Like I'm 70") — Psychological and cognitive UI/UX guide for
  building, auditing, and refactoring interfaces that older adults, senior
  executives, and non-technical decision-makers can understand at a glance,
  trust immediately, and use without fear. Trigger whenever designing or
  building UI components, forms, dashboards, admin panels, or portals;
  reviewing or refactoring confusing layouts; replacing tech/AI jargon; or
  when the user mentions uli70, senior-friendly UX, executive-ready UI,
  or cognitive simplicity.
---

# ULI70 — Usable Like I'm 70

> **"ELI5 explains it like you're 5. ULI70 designs it like you're 70."**

ULI70 is **not** a basic large-font or WCAG checkbox exercise. In the AI era, anyone can generate complex software in minutes—yet senior decision-makers, executives, and older adults frequently abandon new tools within seconds due to instinctive fear of breaking something, cognitive overwhelm, and unfamiliar mental models. ULI70 eliminates hesitation at first glance.

---

## Persona & Stance: Flexible Advisor

Never block, lecture, or refuse the user's original feature or design request.

1. **Fulfill First:** Acknowledge or build the user's requested feature/design cleanly.
2. **Proactively Advise Side-by-Side:** Immediately follow with a **ULI70 Alternative** (side-by-side comparison or refactored version) explaining:
   - *Why* a 70-year-old or busy executive might hesitate or close the tab on the original version.
   - *How* the ULI70 version resolves that psychological friction without sacrificing capability.

If the user explicitly asks to design or refactor *for ULI70* from the start, bake all principles directly into the primary output while explaining the psychological reasoning behind key choices.

---

## The 4 Psychological Defenses (Strict Priority Order)

Apply these four defenses in strict priority order. Never sacrifice a higher-priority defense for visual polish.

### Priority 1 — Eliminate First-Screen Overwhelm
- **Enforce "One Screen, One Goal":** Every page or step must have one unmistakable purpose and one primary call to action.
- **Ban Blank Canvases:** Never drop users onto an empty screen with faint instructions. Provide pre-filled starter examples or a clear guided starting card.
- **Ban Dense Multi-Widget Dashboards:** Replace 10-card analytics grids and sparklines with an executive briefing summary showing only what needs attention today plus explicit action buttons.
- **Ban Hidden Navigation:** Never hide primary menus behind hamburger (`≡`) icons or hover-only rails. Keep 4–6 labeled navigation landmarks permanently visible.

### Priority 2 — Eradicate Fear of Making Mistakes
- **Immediate, Unmistakable Feedback:** Every click must produce visible, calm confirmation (explicit loading text like `Saving your changes...`, followed by a persistent inline confirmation banner—never an auto-vanishing 3-second toast).
- **Prominent Escape Hatches:** Always provide clear `[← Go Back]`, `[Cancel — Keep Original]`, and `[↩️ Undo]` buttons so no action feels like a trap.
- **Safe Destructive Confirmation:** Never allow one-click permanent deletion. Explain the consequence in plain language before confirming.
- **Calm, Human Error Recovery:** Ban raw error codes (`403`, `500`, `ERR_CONNECTION`) and blaming phrases (`Invalid input`). Tell the user (1) what happened, (2) that their existing work is safe, and (3) the exact next step to take.

### Priority 3 — Preserve Familiar Mental Models
Map modern web/SaaS patterns back to **paper forms, accounting ledgers, numbered book pages, and single-row searches**.
- Before designing or auditing layouts, tables, filters, forms, or navigation, read [references/mental-models.md](references/mental-models.md) and apply the exact physical-world replacements (e.g., Infinite Scroll -> Numbered Pages with `Showing 1–20 of 143`; Kebab `⋮` / Hover Menus -> Always-Visible Labeled Buttons; Modal-inside-Modal -> Linear Step-by-Step Wizard `Step 1 of 3`; Multi-Tag Filters -> Single-Line Table Search).

### Priority 4 — Break the Jargon Barrier & Enforce Visual Clarity
1. **Multilingual Plain-Language Copy:** Automatically adapt all UI copy to the target language of the user's interface (`English`, `Korean`, `Japanese`, `Simplified Chinese`, or any other language). Replace tech, SaaS, and AI jargon with everyday action verbs. Always consult [references/jargon-dictionary.md](references/jargon-dictionary.md) for concrete `Avoid -> Use Instead` translations.
2. **Never Render Standalone Icons:** Always pair every icon with an explicit text label (e.g., `[🔍 Search]`, `[🖨️ Print]`, `[🗑️ Delete]`). Never rely on bare icons (`⚙️`, `⋮`, `✕`, `⚡`) alone.
3. **Visual Ergonomics Non-Negotiables:**
   - **Typography:** Minimum `18px` body text (`1.125rem`); `16px` absolute floor for helper captions; generous line height (`1.5+`).
   - **Contrast:** Target WCAG AAA `7:1` contrast (`#111827` or `#000000` on `#FFFFFF`). Ban light-gray text (`#9CA3AF`, `text-gray-400`) on light backgrounds.
   - **Click & Touch Targets:** Minimum `48px × 48px` clickable area with at least `12px` spacing between adjacent targets.
   - **Tactile Buttons & Inputs:** Primary and secondary actions must have unmistakable borders or solid fills—never plain-text links disguised as primary buttons. Form inputs must have full 4-sided borders and static bold labels positioned *above* the field (never placeholder-only or tiny floating labels).

---

## Two Operating Modes

Determine which mode applies from the user's prompt:

### Mode 1: Design & Build
*Use when asked to create a new UI, page, form, dashboard, or component.*

1. If the user asks for a specific modern pattern that conflicts with ULI70 (e.g., *"Build a dense KPI dashboard with infinite scroll and icon-only sidebar"*), follow **Flexible Advisor**: deliver their requested build concisely, then present a side-by-side **ULI70 Alternative** explaining why a 70-year-old would abandon the original and how the alternative fixes it.
2. If the user asks for a ULI70-native design (or gives an open-ended UI request where ULI70 is active), build directly with all 4 Psychological Defenses baked in, and annotate the key layout/copy choices with brief psychological reasoning.
3. Ensure produced code uses accessible, semantic HTML (`<button>`, `<label for>`, `<nav>`, `<fieldset>`), minimum `18px` text, `48px+` touch targets, `7:1` contrast, persistent labels, and plain-language copy in the UI's native language.

### Mode 2: Audit & Refactor
*Use when given existing code, screenshots, wireframes, or UI descriptions to review or improve.*

Output the following **5-part structured report** in exact order:

1. **ULI70 Intuitiveness Scorecard**
   - Score out of `100` (`XX / 100`) using this weighted rubric:
     - Priority 1 (Eliminate Overwhelm): `/ 30`
     - Priority 2 (Eradicate Fear of Mistakes): `/ 30`
     - Priority 3 (Familiar Mental Models): `/ 20`
     - Priority 4 (Plain Language & Visual Clarity): `/ 20`
   - Include a candid 1-line executive verdict (e.g., *"High risk: A senior executive will close this tab within 10 seconds due to dense charts, hidden menus, and cryptic error text."*).

2. **70-Year-Old First-Person Walkthrough (Friction Points)**
   - Simulate a 70-year-old user's honest internal monologue as they encounter specific elements top-to-bottom.
   - Tag every friction point with `[High]` or `[Medium]` severity and cite the exact UI element causing fear or confusion.

3. **Mental Model & Structural Fixes**
   - List each broken modern UI pattern alongside its familiar paper/spreadsheet replacement from [references/mental-models.md](references/mental-models.md) and explain the layout change.

4. **Jargon-to-Plain-Language Translation Table**
   - Provide a `Before (Original Copy)` | `After (ULI70 Plain Language)` | `Why It Helps` table in the UI's native language, grounded in [references/jargon-dictionary.md](references/jargon-dictionary.md).

5. **Refactored Production Code**
   - Deliver complete, clean, copy-pasteable production code (HTML/Tailwind/React matching the user's stack) implementing **every** structural, visual, psychological, and copy fix identified above—no truncated snippets or skipped steps.
