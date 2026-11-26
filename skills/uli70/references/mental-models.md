# ULI70 Mental Models Reference

Map modern developer UI patterns back to familiar physical-world workflows: **paper forms**, **accounting ledgers**, **numbered book pages**, and **single-row filing searches**. Older adults and senior decision-makers do not lack capability—they reject interfaces whose hidden rules contradict decades of real-world experience.

## Quick-Reference Mapping Table

| Modern Developer UI Pattern | ULI70 Familiar Mental Model | Core Principle Restored |
| :--- | :--- | :--- |
| Infinite scroll feed | Numbered book / ledger pages | Knowing where you are and how much remains |
| Multi-tag dropdown / query builder | Single-line table search & radio choices | Asking one clear question at a time |
| Hover-reveal actions & kebab (`⋮`) menus | Always-visible labeled buttons | Never hiding available actions |
| Modal-inside-modal / multi-tab drawers | Linear step-by-step paper packet | One clear sequence from start to finish |
| Empty state blank canvas | Pre-filled sample sheet + big start button | Never forcing a cold start with zero clues |
| Hamburger (`≡`) & icon-only sidebars | Fixed, labeled top bar or left folder tabs | Permanent landmarks that never vanish |
| Inline click-to-edit & silent auto-save | Explicit Edit -> Save / Cancel cycle | Clear commitment before anything changes |
| Drag-and-drop only interactions | Explicit Up/Down/Choose File buttons | Predictable, click-based control |
| Dense multi-widget KPI dashboards | Executive daily briefing sheet | Hierarchy: summary first, details on demand |
| Floating labels & placeholder-only inputs | Printed paper form fields | Persistent labels and format examples |
| Ambiguous toggle switches & sliders | Explicit On/Off radio buttons & steppers | Unambiguous state and exact numbers |
| Auto-dismissing toast notifications | Persistent inline confirmation banner | Proof of completion that stays readable |

---

## 1. Infinite Scroll -> Numbered Pages with Clear Previous/Next Buttons

- **Modern Pattern:** Continuous feeds or virtualized tables that silently load more rows when reaching the bottom.
- **Why a 70-Year-Old Hesitates:** Losing track of total size ("How long is this list?"), losing scroll position after opening an item, and never reaching a clear footer.
- **Familiar Mental Model:** Turning numbered pages in a printed ledger or catalog.
- **Concrete UI Specification:**
  - Display explicit counts and page bounds: `Showing 1–20 of 143 records`.
  - Render large, bordered navigation buttons (`48px` min height) at both the bottom and optionally top of long tables.
  - Include clear text with directional arrows: `[← Previous Page]  Page 1 of 8  [Next Page →]`.

```text
Showing 1–20 of 143 invoices
+-----------------------------------------------------------+
| Date       | Vendor           | Amount     | Action       |
| 2026-11-24 | Northstar Supply | $1,240.00  | [View File]  |
+-----------------------------------------------------------+
[ <- Previous Page ]      Page 1 of 8      [ Next Page -> ]
```

---

## 2. Multi-Tag Dropdown / Faceted Query Filters -> Single-Line Table Search & Simple Labeled Choices

- **Modern Pattern:** Pill-based multi-select dropdowns, boolean filter builders (`Status IS NOT Pending AND Owner IN [...]`), or popover filter drawers.
- **Why a 70-Year-Old Hesitates:** Unclear whether filters combine with AND or OR, hidden active filters making rows "disappear," and confusion over how to clear filters.
- **Familiar Mental Model:** Looking up a name in an index line plus checking one box on a clipboard.
- **Concrete UI Specification:**
  - Place one full-width, clearly labeled search box above the table (`Search by customer name, invoice number, or date`) paired with a `[🔍 Search]` button.
  - Limit quick filters to 2–4 visible radio buttons or standard labeled `<select>` boxes (e.g., `Status: [All | Waiting for Approval | Paid]`).
  - Whenever filters are active, display a prominent `[Show All Records]` button so the user is never trapped in an empty filtered view.

---

## 3. Hover-Reveal Actions & Kebab (`⋮`) Menus -> Always-Visible Labeled Buttons

- **Modern Pattern:** Row actions (`Edit`, `Archive`, `Delete`) that appear only on mouse hover, or hide behind `⋮` / `⋯` menus.
- **Why a 70-Year-Old Hesitates:** Touchscreens and cautious mouse users never trigger hover states; three vertical dots give zero clue that critical actions live inside.
- **Familiar Mental Model:** Physical stamps or labeled action buttons printed right next to each ledger line.
- **Concrete UI Specification:**
  - Keep primary row actions permanently visible in a dedicated right-hand column.
  - Pair every icon with an unmistakable verb label and button border: `[✏️ Edit]` `[🖨️ Print]` `[🗑️ Delete]`.
  - Maintain `12px+` spacing between `[Edit]` and destructive `[Delete]` buttons, and visually separate or style `[Delete]` cautiously with a confirmation step.

---

## 4. Modal-inside-Modal / Multi-Tab Drawer Settings -> Linear Step-by-Step Wizard

- **Modern Pattern:** Clicking an item opens a slide-over drawer, which opens a modal dialog, which has 4 inner tabs with independent save states.
- **Why a 70-Year-Old Hesitates:** Losing orientation ("Where am I? Did closing the small box cancel the big box?"), and fear of losing typed work when clicking outside a backdrop.
- **Familiar Mental Model:** A numbered multi-page paper application packet (`Page 1 of 3`).
- **Concrete UI Specification:**
  - Flatten nested overlays into full-screen or centered single-layer pages.
  - Show a top progress header: `Step 1 of 3: Enter Contact Details`.
  - Provide consistent bottom controls: `[← Back to Previous Step]` on the left, `[Save & Continue →]` on the right.
  - Disable accidental click-outside dismissal on forms with unsaved input; require an explicit `[Cancel & Go Back]` button.

---

## 5. Empty State Blank Canvas -> Pre-Filled Example / Guided Starting Card

- **Modern Pattern:** A blank screen with faint gray text (`No projects yet. Press Cmd+K to start.`).
- **Why a 70-Year-Old Hesitates:** A blank screen feels broken ("Did it fail to load?") or intimidating ("Where do I begin without ruining something?").
- **Familiar Mental Model:** A sample completed form or starter template on a desk with a clear "Start New Form" tray.
- **Concrete UI Specification:**
  - Explain in one plain sentence what this page does and reassure the user that nothing is broken.
  - Provide one prominent, high-contrast starting button (`[+ Create Your First Monthly Report]`).
  - Offer an optional safe preview (`[Load a Sample Example (Can Be Deleted Anytime)]`) so the user can see what a finished screen looks like before entering real data.

---

## 6. Hamburger (`≡`) & Icon-Only Collapsible Sidebars -> Always-Visible Labeled Navigation

- **Modern Pattern:** Top-left `≡` drawer toggle or narrow `56px` rail showing unlabelled icons (`🏠`, `📊`, `⚙️`, `⚡`) that expand on hover.
- **Why a 70-Year-Old Hesitates:** Three horizontal lines look like decoration, not a menu; abstract icons force memorization and cause anxiety when labels disappear.
- **Familiar Mental Model:** Labeled physical binder tabs or top-of-page newspaper section headers.
- **Concrete UI Specification:**
  - Render primary navigation directly visible at the top or left (4–6 items max) with both icon and full text label (`[🏠 Home]`, `[📄 Invoices]`, `[👥 Customers]`, `[❓ Help]`).
  - Highlight the active section with a solid fill, thick underline, and clear page title matching the clicked tab.

---

## 7. Inline Click-to-Edit & Silent Auto-Save -> Explicit Edit Mode with Save/Cancel & Receipt

- **Modern Pattern:** Clicking a table cell turns it into an invisible input that auto-saves on blur with no button.
- **Why a 70-Year-Old Hesitates:** Fear of accidentally typing over a record just by clicking to read it, and deep uncertainty about whether changes actually saved ("Where is the Save button?").
- **Familiar Mental Model:** Writing in a ledger, signing off, and receiving a stamped receipt.
- **Concrete UI Specification:**
  - Keep read views strictly read-only until the user clicks `[✏️ Edit Details]`.
  - During editing, show two clear buttons: `[✓ Save Changes]` (primary solid button) and `[← Cancel (Keep Original)]` (bordered secondary button).
  - After saving, display a clear persistent confirmation banner (`✓ Saved: Updated phone number at 10:42 AM`).

---

## 8. Drag-and-Drop Only Interfaces -> Explicit Button Alternatives

- **Modern Pattern:** Kanban boards, file upload dropzones, and sortable lists that rely solely on dragging with a mouse.
- **Why a 70-Year-Old Hesitates:** Dragging requires sustained fine-motor pressure; drop zones are often invisible until dragging begins.
- **Familiar Mental Model:** Pressing a file-picker button or clicking Up/Down arrows on a checklist.
- **Concrete UI Specification:**
  - Always pair dropzones with a large labeled button: `[📁 Choose File from This Computer]`.
  - Pair sortable rows with `[Move Up ↑]` and `[Move Down ↓]` buttons.
  - Pair status columns with an explicit `[Change Status...]` dropdown or button.

---

## 9. Dense Multi-Widget KPI Dashboards -> Executive Daily Briefing Sheet

- **Modern Pattern:** A 12-card grid with sparklines, donut charts, live activity tickers, and tiny percentage deltas all competing for attention.
- **Why a 70-Year-Old Hesitates:** Visual noise triggers immediate overwhelm; unclear what requires action right now versus what is passive information.
- **Familiar Mental Model:** A one-page morning briefing memo on an executive's desk.
- **Concrete UI Specification:**
  - Enforce **One Screen, One Goal**: lead with 2–3 plain-English summary cards answering "What needs my attention today?"
  - Replace cryptic sparklines with plain numbers and context (`3 Invoices Waiting for Your Approval — Total $4,820`).
  - Attach a clear action button to each summary (`[Review 3 Invoices →]`) instead of forcing users to decode charts.

---

## 10. Floating Labels & Placeholder-Only Inputs -> Static Printed Paper Form Layout

- **Modern Pattern:** Borderless bottom-line inputs where placeholder text disappears the moment the user types, or tiny floating labels that shrink to `11px`.
- **Why a 70-Year-Old Hesitates:** Once typing starts, the prompt vanishes ("Was this box for billing zip or shipping zip?"), and faint borders make it hard to tell where to click.
- **Familiar Mental Model:** A crisp printed paper form with dark ink boxes and clear headings above each line.
- **Concrete UI Specification:**
  - Place a static, high-contrast label (`18px+`, bold) permanently **above** every field.
  - Draw full 4-sided borders (`2px solid`, clear contrast) with generous internal padding (`12px–16px`).
  - Put formatting hints **outside** the box directly below the label (`Example: 11/26/2026`), never relying solely on placeholder text inside the input.

---

## 11. Ambiguous Toggle Switches & Sliders -> Explicit On/Off Radio Choices & Steppers

- **Modern Pattern:** Tiny pill-shaped switches with no text (`On` vs `Off` distinguished only by color/dot position) or continuous range sliders.
- **Why a 70-Year-Old Hesitates:** Unclear whether a blue pill on the right means "Currently On" or "Click to turn On"; sliders jump unpredictably under unsteady mouse clicks.
- **Familiar Mental Model:** Checking "Yes / No" on a paper form or pressing `+` / `-` buttons on a thermostat.
- **Concrete UI Specification:**
  - Replace standalone toggles with labeled radio buttons or explicit state labels:
    `Email Reminders: (●) Yes, send reminders   ( ) No, do not send`
  - Replace fine-grained sliders with numeric steppers plus direct input: `[- Decrease]  [ 5 ]  [+ Increase]`.

---

## 12. Auto-Dismissing Toast Notifications -> Persistent Inline Confirmation Banner

- **Modern Pattern:** Small floating corner toast that slides in at bottom-right and disappears after 3 seconds.
- **Why a 70-Year-Old Hesitates:** By the time their eyes move from the button to the corner of the screen, the message has vanished—leaving doubt about whether the action succeeded or failed.
- **Familiar Mental Model:** A stamped receipt or confirmation slip placed right where the user is looking.
- **Concrete UI Specification:**
  - Render confirmations and errors inline near the top of the active workspace or directly beside the action taken.
  - Keep banners visible until the user moves on or clicks `[Dismiss]`.
  - Include an explicit recovery option when relevant: `✓ Invoice #1042 moved to Trash. [↩️ Undo This Action]`.
