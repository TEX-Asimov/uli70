**English** | [한국어](./README.ko.md) | [日本語](./README.ja.md) | [简体中文](./README.zh-CN.md)

# ULI70 — Usable Like I'm 70

> **"ELI5 explains it like you're 5. ULI70 designs it like you're 70."**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827.svg)](./skills/uli70/SKILL.md)
[![Languages](https://img.shields.io/badge/UX_Dictionary-EN_%7C_KO_%7C_JA_%7C_ZH--CN-047857.svg)](./skills/uli70/references/jargon-dictionary.md)

**ULI70** is an open-source Agentic AI Skill that transforms how coding agents design, audit, and refactor user interfaces. Instead of generating trendy, developer-centric SaaS screens that non-technical users abandon in seconds, ULI70 teaches your AI coding assistant to build interfaces a 70-year-old can **understand at a glance, trust immediately, and use without hesitation**.

![ULI70 Before vs After Comparison](./assets/comparison-en.png)

---

## Why ULI70 Exists

In the AI era, anyone can ship a working web app in an afternoon. Yet software built at AI speed routinely fails in the real world when handed to **senior decision-makers, board executives, small business owners, and older adults**.

The problem is rarely font size alone. Standard accessibility checklists miss the **psychological barriers** that make people close a tab within 10 seconds:

- **Instinctive Fear:** *"If I press the wrong button, will I erase everyone's work or send an invoice by mistake?"*
- **Cognitive Overwhelm:** Blank canvases, 12-widget KPI dashboards, and hidden hamburger (`≡`) menus force users to guess where to start.
- **Alien Mental Models:** Infinite scroll, hover-only kebab (`⋮`) menus, and floating placeholder inputs break decades of familiarity with paper forms, printed ledgers, and numbered book pages.
- **Jargon Walls:** Terms like `Sync`, `Deploy`, `Auth`, `컨펌`, `サブミット`, or `鉴权` signal *"This tool wasn't built for me."*

**ULI70 bridges the gap between AI-speed engineering and human-first clarity.**

---

## The 4 Psychological Defenses (Strict Priority Order)

1. **Eliminate First-Screen Overwhelm** — Enforce *"One Screen, One Goal"*. Replace blank canvases and dense dashboards with clear entry points and guided flows.
2. **Eradicate Fear of Making Mistakes** — Guarantee unmistakable feedback (visible loading states + persistent confirmation banners), prominent `[← Go Back]` / `[↩️ Undo]` escape hatches, and calm human error recovery.
3. **Preserve Familiar Mental Models** — Map modern web patterns back to paper forms, accounting ledgers, numbered pagination, and single-row searches ([`mental-models.md`](./skills/uli70/references/mental-models.md)).
4. **Break the Jargon Barrier & Enforce Visual Clarity** — Auto-adapt copy into everyday action verbs in English, Korean, Japanese, Simplified Chinese, and more ([`jargon-dictionary.md`](./skills/uli70/references/jargon-dictionary.md)); pair every icon with text (`[🔍 Search]`); enforce `18px+` body text, `7:1` contrast, and `48px × 48px` clickable buttons.

---

## Before vs. After: Developer-Default UI vs. ULI70 UI

| Dimension | Developer-Default UI | ULI70 UI |
| :--- | :--- | :--- |
| **First Screen** | 12-card analytics grid + empty state (`Press Cmd+K`) | Focused executive briefing with 1 primary action button |
| **Navigation** | Collapsed `≡` hamburger or icon-only `56px` sidebar | Always-visible labeled tabs (`[🏠 Home]`, `[📄 Invoices]`) |
| **Search & Filtering** | Multi-tag popover query builder + `Reset Filter` | Single-line search bar (`[🔍 Search]`) + `[Show All]` |
| **Tables & Lists** | Infinite scroll + hover-only `⋮` action menus | Numbered pages (`Page 1 of 4`) + visible `[View]` / `[Approve]` buttons |
| **Forms & Controls** | Borderless floating-label inputs + unlabeled toggles | Printed paper-form boxes with static labels above + Yes/No radios |
| **Errors & Feedback** | `Error 403 Forbidden` + 3-second corner toast | Persistent inline banner + calm explanation + `[↩️ Undo]` button |
| **UX Copy** | `Submit`, `Sync`, `동기화`, `サブミット`, `鉴权` | `Save & Finish`, `Update Latest Data`, `최신 내용 불러오기`, `この内容で保存する`, `身份验证` |
| **Visual Ergonomics** | `12px` light-gray text (`#9CA3AF`) + tiny `28px` icon links | `18px+` high-contrast (`7:1`) text + `48px × 48px` bordered buttons |

---

## Two Operating Modes

- **Mode 1 — Design & Build:** Acts as a **Flexible Advisor**. When you ask for a new component or UI, ULI70 builds it cleanly with psychological clarity baked in—or delivers your requested pattern alongside a side-by-side **ULI70 Alternative** explaining why a senior user might abandon the original.
- **Mode 2 — Audit & Refactor:** Evaluates existing HTML/React/Tailwind code, wireframes, or UI descriptions and outputs a structured 5-part report:
  1. **ULI70 Intuitiveness Scorecard** (`XX / 100` + candid 1-line verdict)
  2. **70-Year-Old First-Person Walkthrough** (`[High]` / `[Medium]` friction monologue)
  3. **Mental Model & Structural Fixes**
  4. **Jargon-to-Plain-Language Translation Table** (native to your UI's language)
  5. **Complete Refactored Production Code**

---

## Repository Structure

```text
uli70/
├── README.md                         # English guide (default)
├── README.ko.md                      # Korean guide (한국어)
├── README.ja.md                      # Japanese guide (日本語)
├── README.zh-CN.md                   # Simplified Chinese guide (简体中文)
├── LICENSE                           # MIT License (2026)
├── assets/
│   ├── comparison-en.png             # EN Before vs After screenshot
│   ├── comparison-ko.png             # KO Before vs After screenshot
│   ├── comparison-ja.png             # JA Before vs After screenshot
│   └── comparison-zh.png             # ZH-CN Before vs After screenshot
├── .github/
│   └── workflows/
│       └── validate-skill.yml        # Automated CI check for skill & links
└── skills/
    └── uli70/
        ├── SKILL.md                  # Main Agent Skill instructions
        └── references/
            ├── mental-models.md      # 12 physical-world UI pattern mappings
            └── jargon-dictionary.md  # EN / KO / JA / ZH-CN plain-copy dictionary
```

---

## Installation

### Quick Install (Recommended — Works with Claude Code, Cursor, Codex & Antigravity)

```bash
npx skills add TEX-Asimov/uli70
```

<details>
<summary>Manual installation by tool (git clone &amp; copy)</summary>

Clone the repository once, then copy `skills/uli70` into your AI coding tool's skills directory:

```bash
git clone https://github.com/TEX-Asimov/uli70.git
```

#### Claude Code
```bash
# Project-level (macOS / Linux)
mkdir -p .claude/skills && cp -r uli70/skills/uli70 .claude/skills/uli70

# Global (macOS / Linux)
mkdir -p ~/.claude/skills && cp -r uli70/skills/uli70 ~/.claude/skills/uli70
```
```powershell
# Project-level (Windows PowerShell)
New-Item -ItemType Directory -Force -Path .claude\skills | Out-Null
Copy-Item -Recurse -Force uli70\skills\uli70 .claude\skills\uli70
```

#### Cursor
```bash
# Project-level (macOS / Linux)
mkdir -p .cursor/skills && cp -r uli70/skills/uli70 .cursor/skills/uli70

# Global (macOS / Linux)
mkdir -p ~/.cursor/skills && cp -r uli70/skills/uli70 ~/.cursor/skills/uli70
```
```powershell
# Project-level (Windows PowerShell)
New-Item -ItemType Directory -Force -Path .cursor\skills | Out-Null
Copy-Item -Recurse -Force uli70\skills\uli70 .cursor\skills\uli70
```

#### OpenAI Codex
```bash
# Project-level (macOS / Linux)
mkdir -p .agents/skills && cp -r uli70/skills/uli70 .agents/skills/uli70

# Global (macOS / Linux)
mkdir -p ~/.codex/skills && cp -r uli70/skills/uli70 ~/.codex/skills/uli70
```
```powershell
# Project-level (Windows PowerShell)
New-Item -ItemType Directory -Force -Path .agents\skills | Out-Null
Copy-Item -Recurse -Force uli70\skills\uli70 .agents\skills\uli70
```

#### Antigravity
```bash
# Project-level (macOS / Linux)
mkdir -p .agents/skills && cp -r uli70/skills/uli70 .agents/skills/uli70

# Global (macOS / Linux)
mkdir -p ~/.gemini/config/skills && cp -r uli70/skills/uli70 ~/.gemini/config/skills/uli70
```
```powershell
# Project-level (Windows PowerShell)
New-Item -ItemType Directory -Force -Path .agents\skills | Out-Null
Copy-Item -Recurse -Force uli70\skills\uli70 .agents\skills\uli70

# Global (Windows PowerShell)
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force uli70\skills\uli70 "$env:USERPROFILE\.gemini\config\skills\uli70"
```

</details>

---

## Example Prompts

### Design & Build (English)
> *"Using ULI70, build an invoice approval screen for our finance director using React and Tailwind. Include search, numbered pages, and an unmistakable confirmation banner."*

### Audit & Refactor (English)
> *"Run a ULI70 audit on `src/components/AdminDashboard.tsx`. Score it out of 100, walk through what would confuse a 70-year-old executive, and rewrite the component."*

### Korean (한국어)
> *"ULI70 기준으로 이 관리자 승인 화면 코드를 점검해 줘. 70세 대표님도 망설이지 않고 바로 쓰실 수 있도록 용어를 다듬고 React 코드로 다시 작성해 줘."*

### Japanese (日本語)
> *"ULI70の基準で、高齢のオーナーでも迷わず使える請求書確認画面をHTMLとTailwind CSSで作ってください。専門用語やアイコンだけのボタンは使わないでください。"*

### Simplified Chinese (简体中文)
> *"请用 ULI70 适老化标准帮我改造这个后台管理界面，去掉鉴权、同步、Prompt 等技术术语，并保留返回和撤销按钮。"*

---

## Contributing

Contributions are welcome—especially real-world UX friction reports, additional mental-model mappings in [`mental-models.md`](./skills/uli70/references/mental-models.md), and everyday plain-language dictionaries for more languages in [`jargon-dictionary.md`](./skills/uli70/references/jargon-dictionary.md).

## License

Released under the [MIT License](./LICENSE). Copyright (c) 2026 ULI70 Contributors.
