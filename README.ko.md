[English](./README.md) | **한국어** | [日本語](./README.ja.md) | [简体中文](./README.zh-CN.md)

# ULI70 — Usable Like I'm 70

> **"ELI5가 5살에게 설명하듯 풀어서 말한다면, ULI70은 70세도 망설임 없이 쓰도록 설계합니다."**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827.svg)](./skills/uli70/SKILL.md)
[![Languages](https://img.shields.io/badge/UX_Dictionary-EN_%7C_KO_%7C_JA_%7C_ZH--CN-047857.svg)](./skills/uli70/references/jargon-dictionary.md)

**ULI70**은 AI 코딩 에이전트가 UI를 설계·감사·리팩토링하는 방식을 바꾸는 오픈소스 Agentic AI Skill입니다. 개발자 취향의 복잡한 SaaS 대시보드 대신, 70세 어르신과 비개발자 의사결정권자도 **첫눈에 이해하고, 안심하고 믿고, 망설임 없이 누를 수 있는 화면**을 만들도록 가르칩니다.

![ULI70 적용 전후 비교](./assets/comparison-ko.png)

---

## 왜 ULI70이 필요한가요?

AI 시대에는 누구나 반나절 만에 웹 앱이나 사내 관리 도구를 만들어 낼 수 있습니다. 하지만 그렇게 빠르게 만든 소프트웨어를 **70대 대표님, 임원, 소상공인, 시니어 사용자**에게 건네면 10초 만에 탭을 닫아 버리는 일이 반복됩니다.

원인은 단순히 글씨가 작아서가 아닙니다. 기존 접근성(WCAG) 체크리스트가 놓치는 **심리적 장벽** 때문입니다.

- **실수에 대한 본능적 공포:** *"이 버튼을 잘못 누르면 회사 데이터가 다 지워지거나 결제가 바로 넘어가는 건 아닐까?"*
- **첫 화면 인지 과부하:** 텅 빈 화면, 12개짜리 KPI 그래프 카드, 숨겨진 햄버거(`≡`) 메뉴 앞에서 어디부터 눌러야 할지 막막해집니다.
- **낯선 멘탈 모델:** 무한 스크롤, 마우스를 올려야만 나타나는 `⋮` 메뉴, 글씨를 치면 사라지는 입력 안내문은 종이 서류와 장부에 익숙한 사용자에게 낯설기만 합니다.
- **전문 용어와 콩글리시의 벽:** `컨펌`, `동기화`, `필터 초기화`, `Auth`, `403 Forbidden` 같은 문구는 *"이 프로그램은 전문가용이라 내 것이 아니다"*라는 신호로 읽힙니다.

**ULI70은 AI의 빠른 구현 속도와 '사람이 진짜 쓸 수 있는 명확함' 사이의 간극을 메웁니다.**

---

## 4가지 심리적 방어선 (엄격한 우선순위)

1. **첫 화면 압도감 제거** — *"한 화면, 한 목표(One Screen, One Goal)"* 원칙을 지킵니다. 빈 화면과 복잡한 대시보드 대신 명확한 첫 안내와 한 가지 핵심 행동을 제시합니다.
2. **실수 공포 완전 해소** — 모든 클릭에 즉각적이고 분명한 피드백(진행 표시 + 사라지지 않는 상단 확인 배너)을 주고, `[← 이전 화면으로]`, `[↩️ 되돌리기]` 탈출구를 반드시 제공합니다.
3. **익숙한 멘탈 모델 보존** — 무한 스크롤은 번호가 매겨진 장부 페이지(`1 / 2 쪽`)로, 숨겨진 메뉴는 항상 보이는 버튼으로 되돌립니다 ([`mental-models.md`](./skills/uli70/references/mental-models.md)).
4. **용어 장벽 제거 및 시각적 명료함** — UI 언어(한국어·영어·일본어·중국어 등)에 맞춰 콩글리시·개발 용어를 일상 행동 동사로 자동 순화합니다 ([`jargon-dictionary.md`](./skills/uli70/references/jargon-dictionary.md)). 단독 아이콘을 금지하고(`🔍 찾기`), 본문 `18px+`, 대비 `7:1+`, 버튼 최소 `48px × 48px`·간격 `12px+`를 강제합니다.

---

## 적용 전후 비교: 개발자 기본 UI vs. ULI70 UI

| 항목 | 개발자 기본 UI | ULI70 UI |
| :--- | :--- | :--- |
| **첫 화면** | 12개 위젯 대시보드 + 빈 화면(`Cmd+K`) | 오늘 확인이 필요한 핵심 요약 + 명확한 버튼 1개 |
| **메뉴 탐색** | 접힌 `≡` 햄버거 / 아이콘만 있는 사이드바 | 아이콘과 글자가 함께 있는 상시 노출 탭 (`🏠 첫 화면`, `📄 청구서 확인`) |
| **검색 및 필터** | 다중 태그 팝오버 + `필터 초기화` | 한 줄 검색창 (`🔍 찾기`) + `전체 보기` 버튼 |
| **표와 목록** | 무한 스크롤 + 마우스 호버 시 뜨는 `⋮` 메뉴 | 쪽 번호(`전체 3건 중 1~2번째`) + 항상 보이는 `[내용 보기]` / `[승인하기]` 버튼 |
| **입력 폼** | 테두리 없는 플로팅 라벨 + 모호한 토글 | 종이 서류 스타일(위에 고정된 굵은 제목 + 뚜렷한 4면 테두리 + 예/아니오 선택) |
| **오류와 알림** | `오류 403: 권한 없음` + 3초 뒤 사라지는 토스트 | 사라지지 않는 안내 배너 + 데이터 안전 안심 문구 + `[↩️ 되돌리기]` |
| **화면 문구** | `서브밋`, `컨펌`, `동기화`, `필터 초기화` | `이대로 저장 완료`, `확인 부탁드리기`, `최신 내용 불러오기`, `전체 보기` |
| **시각 인체공학** | `12px` 연회색 글씨(`#9CA3AF`) + 작은 링크 버튼 | `18px+` 고대비(`7:1+`) 글씨 + `48px × 48px` 테두리 버튼 |

---

## 두 가지 작동 모드

- **모드 1 — 설계 및 구현 (Design & Build):** **유연한 조언자(Flexible Advisor)**로 동작합니다. 사용자가 특정 현대적 패턴(예: 무한 스크롤·아이콘 사이드바)을 요청해도 거절하지 않고 먼저 구현해 드린 뒤, 바로 옆에 **ULI70 대안**을 함께 제시해 왜 시니어 사용자가 이탈하는지 설명합니다.
- **모드 2 — 감사 및 리팩토링 (Audit & Refactor):** 기존 HTML/React/Tailwind 코드나 화면 설명을 입력하면 아래 5단계 리포트를 출력합니다.
  1. **ULI70 직관성 점수표** (`XX / 100` + 한 줄 핵심 총평)
  2. **70세 사용자 1인칭 시뮬레이션** (`[High]` / `[Medium]` 이탈 지점 독백)
  3. **멘탈 모델 및 구조 개선안**
  4. **전문용어 → 일상어 치환표** (해당 UI 언어 기준)
  5. **즉시 복사 가능한 완성 리팩토링 코드**

---

## 레포지토리 구조

```text
uli70/
├── README.md                         # 영문 기본 문서
├── README.ko.md                      # 한국어 문서
├── README.ja.md                      # 일본어 문서
├── README.zh-CN.md                   # 중국어 간체 문서
├── LICENSE                           # MIT 라이선스 (2026)
├── assets/
│   ├── comparison-en.png             # 영어 Before vs After 비교 이미지
│   ├── comparison-ko.png             # 한국어 Before vs After 비교 이미지
│   ├── comparison-ja.png             # 일본어 Before vs After 비교 이미지
│   └── comparison-zh.png             # 중국어 Before vs After 비교 이미지
├── .github/
│   └── workflows/
│       └── validate-skill.yml        # 스킬 포맷·링크·오탈자 자동 검증 CI
└── skills/
    └── uli70/
        ├── SKILL.md                  # 메인 Agent Skill 지침서
        └── references/
            ├── mental-models.md      # 12가지 종이/장부 기반 멘탈 모델 매핑
            └── jargon-dictionary.md  # 한·영·일·중 4개 국어 UX 일상어 사전
```

---

## 설치 방법

### 1줄 빠른 설치 (추천 — Claude Code, Cursor, Codex, Antigravity 공용)

```bash
npx skills add TEX-Asimov/uli70
```

<details>
<summary>도구별 수동 설치 (git clone 후 복사)</summary>

```bash
git clone https://github.com/TEX-Asimov/uli70.git
```

#### Claude Code
```bash
# 프로젝트 단위 (macOS / Linux)
mkdir -p .claude/skills && cp -r uli70/skills/uli70 .claude/skills/uli70
# 전역 설치 (macOS / Linux)
mkdir -p ~/.claude/skills && cp -r uli70/skills/uli70 ~/.claude/skills/uli70
```
```powershell
# 프로젝트 단위 (Windows PowerShell)
New-Item -ItemType Directory -Force -Path .claude\skills | Out-Null
Copy-Item -Recurse -Force uli70\skills\uli70 .claude\skills\uli70
```

#### Cursor
```bash
# 프로젝트 단위 (macOS / Linux)
mkdir -p .cursor/skills && cp -r uli70/skills/uli70 .cursor/skills/uli70
# 전역 설치 (macOS / Linux)
mkdir -p ~/.cursor/skills && cp -r uli70/skills/uli70 ~/.cursor/skills/uli70
```

#### OpenAI Codex
```bash
# 프로젝트 단위 (macOS / Linux)
mkdir -p .agents/skills && cp -r uli70/skills/uli70 .agents/skills/uli70
# 전역 설치 (macOS / Linux)
mkdir -p ~/.codex/skills && cp -r uli70/skills/uli70 ~/.codex/skills/uli70
```

#### Antigravity
```bash
# 프로젝트 단위 (macOS / Linux)
mkdir -p .agents/skills && cp -r uli70/skills/uli70 .agents/skills/uli70
# 전역 설치 (macOS / Linux)
mkdir -p ~/.gemini/config/skills && cp -r uli70/skills/uli70 ~/.gemini/config/skills/uli70
```
```powershell
# 전역 설치 (Windows PowerShell)
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force uli70\skills\uli70 "$env:USERPROFILE\.gemini\config\skills\uli70"
```

</details>

---

## 활용 프롬프트 예시

- **한국어 (신규 설계):** *"ULI70 기준으로 70세 대표님도 망설이지 않고 쓰실 수 있는 발주 승인 관리 화면을 React와 Tailwind로 만들어 줘. 콩글리시 없이 쉬운 한글 버튼과 되돌리기 배너를 꼭 넣어 줘."*
- **한국어 (기존 코드 감사):** *"`src/components/AdminDashboard.tsx`를 ULI70 기준으로 감사해 줘. 100점 만점 점수와 70세 사용자 시뮬레이션, 그리고 바로 쓸 수 있는 리팩토링 코드를 출력해 줘."*
- **English:** *"Run a ULI70 audit on our SaaS billing screen and rewrite it with numbered pages, visible labeled buttons, and plain English copy."*
- **日本語:** *"ULI70の基準で、高齢のオーナーでも迷わず使える請求書確認画面をHTMLとTailwind CSSで作ってください。"*
- **简体中文:** *"请用 ULI70 适老化标准帮我改造这个后台管理界面，去掉鉴权、同步、Prompt 等技术术语，并保留返回和撤销按钮。"*

---

## 기여 및 라이선스

실제 현장에서 발견한 불편한 UI 사례, [`mental-models.md`](./skills/uli70/references/mental-models.md)의 새로운 패턴 매핑, [`jargon-dictionary.md`](./skills/uli70/references/jargon-dictionary.md)의 다국어 표현 추가 PR을 언제든 환영합니다.

본 프로젝트는 [MIT License](./LICENSE)로 배포됩니다. Copyright (c) 2026 ULI70 Contributors.
