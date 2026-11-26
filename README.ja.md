[English](./README.md) | [한국어](./README.ko.md) | **日本語** | [简体中文](./README.zh-CN.md)

# ULI70 — Usable Like I'm 70

> **「ELI5が5歳児に説明するように噛み砕くなら、ULI70は70歳でも迷わず使えるように設計します。」**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827.svg)](./skills/uli70/SKILL.md)
[![Languages](https://img.shields.io/badge/UX_Dictionary-EN_%7C_KO_%7C_JA_%7C_ZH--CN-047857.svg)](./skills/uli70/references/jargon-dictionary.md)

**ULI70**は、AIコーディングエージェントによるUIの設計・監査・リファクタリングを根本から変えるオープンソースのAgent Skillです。開発者目線の複雑なSaaS画面ではなく、70代のシニアや非エンジニアの決裁者が**ひと目で理解し、安心して信頼し、ためらわずに操作できるUI**を自動で作り上げます。

![ULI70 適用前後の比較](./assets/comparison-ja.png)

---

## なぜ ULI70 が必要なのか？

AI時代になり、誰でも半日でWebアプリや社内管理画面を作れるようになりました。しかし、そうして作られたツールを**70代の経営者、役員、個人事業主、シニア利用者**に渡すと、わずか10秒でタブを閉じられてしまうケースが後を絶ちません。

原因は文字の大きさだけではありません。一般的なアクセシビリティチェックリストが見落とす**心理的障壁**にあります。

- **操作ミスへの本能的な恐怖：** *「変なボタンを1回押したら、会社のデータが全部消えたり請求が確定したりするのでは？」*
- **初見での情報過多：** 真っ白な画面、12個ものKPIグラフ、隠れたハンバーガーメニュー（`≡`）を前に、どこから始めればよいか分からなくなります。
- **馴染みのないメンタルモデル：** 無限スクロール、マウスオーバー時だけ現れる `⋮` メニュー、入力すると消えるプレースホルダーは、紙の書類や帳簿に慣れた人ほど混乱します。
- **カタカナ専門用語の壁：** `サブミット`、`同期`、`フィルタリセット`、`Auth`、`エラー 403` といった言葉は*「これは専門家向けの道具だ」*と感じさせます。

**ULI70は、AIの圧倒的な開発スピードと「誰でも本当に使える分かりやすさ」の溝を埋めます。**

---

## 4つの心理的防衛ライン（厳格な優先順位）

1. **最初の画面での圧倒感をなくす** — *「1画面・1目的（One Screen, One Goal）」*を徹底。空白画面や過密ダッシュボードを排し、明確な導線と1つの主行動を提示します。
2. **操作ミスへの恐怖を取り除く** — すべての操作に分かりやすい反応（処理中表示＋消えない確認バナー）を返し、`[← 前の画面へ戻る]` や `[↩️ 元に戻す]` の逃げ道を必ず用意します。
3. **馴染みのあるメンタルモデルを守る** — 無限スクロールをページ番号付きの帳簿（`1 / 2 ページ`）へ、隠しメニューを常時表示のボタンへ置き換えます（[`mental-models.md`](./skills/uli70/references/mental-models.md)）。
4. **専門用語の壁を壊し、視覚的明瞭さを確保する** — UIの言語（日本語・英語・韓国語・中国語など）に合わせてIT用語を日常的な動作表現へ自動変換します（[`jargon-dictionary.md`](./skills/uli70/references/jargon-dictionary.md)）。アイコン単体を禁止し（`🔍 探す`）、本文 `18px+`、コントラスト比 `7:1+`、ボタン `48px × 48px` 以上・間隔 `12px+` を徹底します。

---

## Before / After：開発者標準UI vs. ULI70 UI

| 比較項目 | 開発者標準UI | ULI70 UI |
| :--- | :--- | :--- |
| **最初の画面** | 12個のグラフカード＋空白画面（`Cmd+K`） | 今日やるべきことの要約＋明確な主ボタン1つ |
| **ナビゲーション** | 折りたたまれた `≡` メニューやアイコンのみのバー | アイコン＋日本語ラベルを常時表示（`🏠 ホーム`, `📄 請求書`） |
| **検索と絞り込み** | 複数タグのポップオーバー＋`フィルタリセット` | 1行の検索欄（`🔍 探す`）＋`全部見る` ボタン |
| **一覧・テーブル** | 無限スクロール＋ホバーで出る `⋮` メニュー | ページ番号（`全3件中 1〜2件`）＋常時表示の `[内容を見る]` / `[承認する]` |
| **フォーム入力** | 枠なしフローティングラベル＋曖昧なトグル | 紙の申込書スタイル（上に固定された太字ラベル＋4辺枠＋はい/いいえ選択） |
| **エラーと通知** | `エラー 403`＋3秒で消える右下トースト | 消えないインライン案内バナー＋安心の一言＋`[↩️ 元に戻す]` |
| **UIの言葉遣い** | `サブミット`, `同期`, `フィルタリセット` | `この内容で保存する`, `最新の状態に更新する`, `絞り込みを解除して全部見る` |
| **視覚的配慮** | `12px` 薄い灰色文字（`#9CA3AF`）＋小さなリンク | `18px+` 高コントラスト（`7:1+`）＋`48px × 48px` の枠付きボタン |

---

## 2つの動作モード

- **モード1 — 設計と実装（Design & Build）：** **柔軟なアドバイザー（Flexible Advisor）**として振る舞います。ユーザーが最新SaaS風の仕様を求めても否定せずまず要望通りに実装したうえで、横並びに **ULI70 代替案** を提示し、シニアが離脱する心理的理由を解説します。
- **モード2 — 監査とリファクタリング（Audit & Refactor）：** 既存のHTML/React/Tailwindコードや画面仕様を受け取ると、以下の5部構成レポートを出力します。
  1. **ULI70 直感性スコアカード**（`XX / 100` ＋率直な1行評価）
  2. **70歳ユーザーの一人称ウォークスルー**（`[High]` / `[Medium]` のつまずき独白）
  3. **メンタルモデルと構造の改善案**
  4. **専門用語→日常語 変換テーブル**（UIの言語に準拠）
  5. **そのまま使えるリファクタリング済み本番コード**

---

## リポジトリ構成

```text
uli70/
├── README.md                         # 英語ドキュメント（標準）
├── README.ko.md                      # 韓国語ドキュメント
├── README.ja.md                      # 日本語ドキュメント
├── README.zh-CN.md                   # 簡体字中国語ドキュメント
├── LICENSE                           # MITライセンス (2026)
├── assets/
│   ├── comparison-en.png             # 英語 Before / After 比較画像
│   ├── comparison-ko.png             # 韓国語 Before / After 比較画像
│   ├── comparison-ja.png             # 日本語 Before / After 比較画像
│   └── comparison-zh.png             # 中国語 Before / After 比較画像
├── .github/
│   └── workflows/
│       └── validate-skill.yml        # スキル定義・リンク自動検証CI
└── skills/
    └── uli70/
        ├── SKILL.md                  # メインAgent Skill定義
        └── references/
            ├── mental-models.md      # 12種の紙・帳簿メンタルモデル対応表
            └── jargon-dictionary.md  # 日・英・韓・中 4言語UX言い換え辞書
```

---

## インストール方法

### 1行でインストール（推奨 — Claude Code / Cursor / Codex / Antigravity 対応）

```bash
npx skills add TEX-Asimov/uli70
```

<details>
<summary>ツール別の手動インストール（git clone してコピー）</summary>

```bash
git clone https://github.com/TEX-Asimov/uli70.git
```

#### Claude Code
```bash
# プロジェクト単位 (macOS / Linux)
mkdir -p .claude/skills && cp -r uli70/skills/uli70 .claude/skills/uli70
# グローバル (macOS / Linux)
mkdir -p ~/.claude/skills && cp -r uli70/skills/uli70 ~/.claude/skills/uli70
```

#### Cursor
```bash
# プロジェクト単位 (macOS / Linux)
mkdir -p .cursor/skills && cp -r uli70/skills/uli70 .cursor/skills/uli70
# グローバル (macOS / Linux)
mkdir -p ~/.cursor/skills && cp -r uli70/skills/uli70 ~/.cursor/skills/uli70
```

#### OpenAI Codex
```bash
# プロジェクト単位 (macOS / Linux)
mkdir -p .agents/skills && cp -r uli70/skills/uli70 .agents/skills/uli70
# グローバル (macOS / Linux)
mkdir -p ~/.codex/skills && cp -r uli70/skills/uli70 ~/.codex/skills/uli70
```

#### Antigravity
```bash
# プロジェクト単位 (macOS / Linux)
mkdir -p .agents/skills && cp -r uli70/skills/uli70 .agents/skills/uli70
# グローバル (macOS / Linux)
mkdir -p ~/.gemini/config/skills && cp -r uli70/skills/uli70 ~/.gemini/config/skills/uli70
```

</details>

---

## プロンプト例

- **日本語（新規作成）：** *「ULI70の基準で、高齢のオーナーでも迷わず使える請求書承認画面をHTMLとTailwind CSSで作ってください。カタカナ専門用語やアイコンだけのボタンは使わないでください。」*
- **日本語（既存コード監査）：** *「`src/components/AdminDashboard.tsx` をULI70基準で診断し、100点満点のスコアと70代ユーザーの視点、改善後のコードを出してください。」*
- **English:** *"Run a ULI70 audit on our SaaS billing screen and rewrite it with numbered pages, visible labeled buttons, and plain English copy."*
- **한국어:** *"ULI70 기준으로 이 관리자 승인 화면 코드를 점검하고 70세 대표님도 바로 쓰실 수 있게 리팩토링해 줘."*
- **简体中文：** *"请用 ULI70 适老化标准帮我改造这个后台管理界面，去掉鉴权、同步、Prompt 等技术术语，并保留返回和撤销按钮。"*

---

## コントリビューションとライセンス

現場で見つけた分かりにくいUI事例、[`mental-models.md`](./skills/uli70/references/mental-models.md) への新パターン追加、[`jargon-dictionary.md`](./skills/uli70/references/jargon-dictionary.md) の他言語対応PRを歓迎します。

[MIT License](./LICENSE) のもとで公開されています。Copyright (c) 2026 ULI70 Contributors.
