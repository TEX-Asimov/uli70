[English](./README.md) | [한국어](./README.ko.md) | [日本語](./README.ja.md) | **简体中文**

# ULI70 — Usable Like I'm 70（像为70岁长辈设计一样安心）

> **"ELI5 像给5岁孩子讲明白，ULI70 像为70岁长辈设计一样安心顺手。"**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827.svg)](./skills/uli70/SKILL.md)
[![Languages](https://img.shields.io/badge/UX_Dictionary-EN_%7C_KO_%7C_JA_%7C_ZH--CN-047857.svg)](./skills/uli70/references/jargon-dictionary.md)

**ULI70** 是一个开源的 Agentic AI Skill（智能体技能），用来改变 AI 编程助手设计、评审和重构用户界面的方式。它不再默认生成只有程序员看得懂的极客后台，而是教会 AI 做出**70岁长辈与非技术决策者看一眼就懂、立刻敢用、不会点错焦虑**的**适老化清晰界面**。

![ULI70 改造前后对比](./assets/comparison-zh.png)

---

## 为什么需要 ULI70？

在 AI 时代，任何开发者一下午就能用 Vibe Coding 做出功能完整的系统。然而，把这些“AI 速成软件”交给**年长的公司老板、决策层、个体商户或长辈用户**时，往往不到 10 秒就会被直接关掉。

问题从来不只是“字体太小”。传统的无障碍检查表忽略了真正劝退用户的**心理门槛**：

- **害怕点错的本能恐惧：** *“我如果不小心点错这个按钮，会不会把所有账目都删掉，或者直接把钱转出去了？”*
- **首屏信息过载：** 一片空白的新建页、密密麻麻的 12 个数据图表、藏在角落里的 `≡` 汉堡菜单，让人完全不知道从哪里开始。
- **陌生的交互心智模型：** 无限滚动加载、鼠标悬停才出现的 `⋮` 小点、输入文字就消失的灰字提示，完全违背了几十年积累的**纸质表格、会计账本、页码翻页**经验。
- **技术黑话筑起的高墙：** `鉴权`、`同步`、`重置筛选`、`Prompt`、`403 无权限` 这些词，会让长辈立刻觉得*“这不是给我用的工具”*。

**ULI70 架起了“AI 极速开发”与“人人都敢用的适老化体验”之间的桥梁。**

---

## 四重心理防线（严格按优先级执行）

1. **消除首屏压迫感** — 坚持 *“一屏只做一件事（One Screen, One Goal）”*。告别空白页和多图表轰炸，用一句话说明重点并提供清晰入口。
2. **彻底打消“怕点错”的恐惧** — 每次操作都有明确提示（看得到的“正在保存…”与不会自动消失的成功横幅），并永远保留 `[← 返回上一页]` 和 `[↩️ 撤销刚才操作]`。
3. **保留熟悉的纸质/账本心智模型** — 把无限滚动改回清晰页码（`第 1 / 2 页`），把隐藏菜单改回带文字的大按钮（[`mental-models.md`](./skills/uli70/references/mental-models.md)）。
4. **打破技术黑话并严守视觉清晰度** — 根据界面语言自动将中/英/日/韩技术术语替换成日常动词（[`jargon-dictionary.md`](./skills/uli70/references/jargon-dictionary.md)）；禁止单独图标（必须写明 `🔍 查找`）；正文 `18px+`，对比度 `7:1+`，按钮至少 `48px × 48px`、间距 `12px+`。

---

## 改造前后对比：开发者默认界面 vs. ULI70 适老界面

| 对比维度 | 开发者默认界面 | ULI70 适老化清晰界面 |
| :--- | :--- | :--- |
| **首屏第一眼** | 12个复杂图表卡片 + 空白引导（`按 Cmd+K`） | 一句话今日摘要 + 1个最明确的主按钮 |
| **导航菜单** | 折叠的 `≡` 菜单或纯图标窄边栏 | 永远可见的“图标 + 大字”导航栏（`🏠 首页`、`📄 账单审核`） |
| **搜索与筛选** | 多标签弹窗组合 + `重置筛选` | 单行大框搜索（`🔍 查找`）+ `看全部` 按钮 |
| **表格与列表** | 无限滚动 + 悬停才显示的 `⋮` 菜单 | 清晰页码（`共 3 笔，第 1–2 笔`）+ 常驻可见的 `[看详情]` / `[同意确认]` |
| **表单与控件** | 无边框浮动提示 + 看不出开关方向的滑块 | 纸质表格风格（上方固定粗体标题 + 四边实线框 + 是/否单选） |
| **报错与反馈** | `错误 403：无权限` + 3秒消失的角落弹窗 | 留在页面顶部不消失的绿色/红色提示条 + 温和引导 + `[↩️ 撤销]` |
| **界面用词** | `提交`、`同步`、`鉴权`、`重置筛选`、`Prompt` | `确认并保存`、`刷新最新内容`、`身份验证`、`看全部`、`请输入您要办的事` |
| **视觉人体工学** | `12px` 浅灰小字（`#9CA3AF`）+ 极小文字链接 | `18px+` 高对比度深色字（`7:1+`）+ `48px × 48px` 带边框大按钮 |

---

## 两种工作模式

- **模式 1 — 设计与构建（Design & Build）：** 以 **灵活顾问（Flexible Advisor）** 身份工作。即使你要求实现“无限滚动 + 悬停菜单”，AI 也会先尊重并完成你的需求，随后在旁边给出 **ULI70 适老替代方案**，说明为什么 70 岁用户会在原方案上卡住。
- **模式 2 — 评审与重构（Audit & Refactor）：** 输入现有 HTML/React/Tailwind 代码或界面描述，直接输出五段式深度报告：
  1. **ULI70 直观度评分卡**（`XX / 100` 分 + 一针见血的一句话结论）
  2. **70岁用户第一视角心理独白**（标出 `[High]` / `[Medium]` 劝退卡点）
  3. **心智模型与结构改造方案**
  4. **技术黑话 → 日常白话对照表**（匹配当前界面语言）
  5. **可直接复制运行的完整重构代码**

---

## 仓库目录结构

```text
uli70/
├── README.md                         # 英文主文档
├── README.ko.md                      # 韩文文档
├── README.ja.md                      # 日文文档
├── README.zh-CN.md                   # 简体中文文档
├── LICENSE                           # MIT 开源协议 (2026)
├── assets/
│   ├── comparison-en.png             # 英文改造前后对比图
│   ├── comparison-ko.png             # 韩文改造前后对比图
│   ├── comparison-ja.png             # 日文改造前后对比图
│   └── comparison-zh.png             # 简体中文改造前后对比图
├── .github/
│   └── workflows/
│       └── validate-skill.yml        # GitHub Actions 自动校验脚本
└── skills/
    └── uli70/
        ├── SKILL.md                  # 核心 Agent Skill 指令文件
        └── references/
            ├── mental-models.md      # 12种纸质/账本心智模型对照表
            └── jargon-dictionary.md  # 中/英/日/韩 四语适老用词词典
```

---

## 安装方式

### 一键安装（推荐 — 通用支持 Claude Code、Cursor、Codex 与 Antigravity）

```bash
npx skills add TEX-Asimov/uli70
```

<details>
<summary>按工具手动安装（git clone 后复制目录）</summary>

```bash
git clone https://github.com/TEX-Asimov/uli70.git
```

#### Claude Code
```bash
# 当前项目 (macOS / Linux)
mkdir -p .claude/skills && cp -r uli70/skills/uli70 .claude/skills/uli70
# 全局安装 (macOS / Linux)
mkdir -p ~/.claude/skills && cp -r uli70/skills/uli70 ~/.claude/skills/uli70
```

#### Cursor
```bash
# 当前项目 (macOS / Linux)
mkdir -p .cursor/skills && cp -r uli70/skills/uli70 .cursor/skills/uli70
# 全局安装 (macOS / Linux)
mkdir -p ~/.cursor/skills && cp -r uli70/skills/uli70 ~/.cursor/skills/uli70
```

#### OpenAI Codex
```bash
# 当前项目 (macOS / Linux)
mkdir -p .agents/skills && cp -r uli70/skills/uli70 .agents/skills/uli70
# 全局安装 (macOS / Linux)
mkdir -p ~/.codex/skills && cp -r uli70/skills/uli70 ~/.codex/skills/uli70
```

#### Antigravity
```bash
# 当前项目 (macOS / Linux)
mkdir -p .agents/skills && cp -r uli70/skills/uli70 .agents/skills/uli70
# 全局安装 (macOS / Linux)
mkdir -p ~/.gemini/config/skills && cp -r uli70/skills/uli70 ~/.gemini/config/skills/uli70
```

</details>

---

## 示例提示词

- **简体中文（改造/评审）：** *“请按 ULI70 适老化标准审查这段管理后台代码，给它打分，写出 70 岁老人看这个界面时的心理困惑，去掉鉴权、同步、Prompt 等术语，并给出完整可运行的 React + Tailwind 重构代码。”*
- **简体中文（全新设计）：** *“用 ULI70 标准帮我做一个让家里长辈也能放心使用的医院挂号与账单查询页面，要求大字、高对比度、按钮带文字且每步都能返回。”*
- **English:** *"Run a ULI70 audit on our SaaS billing screen and rewrite it with numbered pages, visible labeled buttons, and plain English copy."*
- **한국어:** *"ULI70 기준으로 이 관리자 승인 화면 코드를 점검하고 70세 대표님도 바로 쓰실 수 있게 리팩토링해 줘."*
- **日本語:** *"ULI70の基準で、高齢のオーナーでも迷わず使える請求書確認画面をHTMLとTailwind CSSで作ってください。"*

---

## 参与贡献与开源协议

欢迎提交现实产品中的“劝退界面”案例、补充 [`mental-models.md`](./skills/uli70/references/mental-models.md) 的心智模型映射，或在 [`jargon-dictionary.md`](./skills/uli70/references/jargon-dictionary.md) 中补充更多语种和方言表达。

本项目基于 [MIT License](./LICENSE) 开源发布。Copyright (c) 2026 ULI70 Contributors.
