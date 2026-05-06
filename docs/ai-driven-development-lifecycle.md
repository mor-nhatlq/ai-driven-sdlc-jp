# AI駆動ソフトウェア開発ライフサイクル

> 自律型AIエージェントを活用したエンドツーエンドのソフトウェアデリバリ — 要件分析から本番デプロイまで。

**ソース:** `development-cycle.html`
**パイプライン:** `workflow.pipeline — ai-agent-orchestration`

---

## 概要

複数のAIエージェントをオーケストレーションする6ステップの自律パイプラインです。生のユーザ要件から本番デプロイまでソフトウェアを提供いたします。各ステップは専門エージェントロールが担当し、テストとレビューにはフィードバックループを設けております。

### ステージ凡例

| 色    | ステージ                  |
| -------- | ---------------------- |
| Blue     | ユーザインプット             |
| Purple   | 計画 & ドキュメント        |
| Green    | 実装         |
| Amber    | テスト & QA           |
| Red      | コードレビュー            |
| Teal     | デリバリ               |

---

## パイプラインダイアグラム

```mermaid
flowchart TD
    U[User Requirements]:::blue --> P1[STEP 1: Planning & Documentation]:::purple

    P1 --> PA[Planner Agent]:::purple
    P1 --> RA[Researcher Agents - parallel]:::purple
    PA --> SPEC[Plan + Architecture + Specs]:::purple
    RA --> SPEC

    SPEC --> S2[STEP 2: Implementation]:::green
    S2 --> DEV[Developer Agent]:::green
    DEV --> CODE[Code]:::green

    CODE --> S3[STEP 3: Testing]:::amber
    S3 --> TEST[Tester Agent]:::amber
    TEST --> UT[Unit Tests]:::amber
    TEST --> IT[Integration Tests]:::amber
    TEST --> E2E[E2E Tests]:::amber

    UT --> CHECK{Pass?}:::amber
    IT --> CHECK
    E2E --> CHECK
    CHECK -- Fail --> DEV
    CHECK -- Pass --> S4[STEP 4: Code Review]:::red

    S4 --> REV[Code Reviewer Agent]:::red
    REV --> RCHECK{Approved?}:::red
    RCHECK -- Issues Found --> DEV
    RCHECK -- Approved --> S5[STEP 5: Delivery]:::teal

    S5 --> COMMIT[Git Commit & Push]:::teal
    COMMIT --> PR[Pull Request]:::teal
    PR --> DEPLOY[Deploy to Production]:::teal
    DEPLOY --> DOCS[Docs Update]:::teal

    classDef blue fill:#0c4a6e,stroke:#38bdf8,color:#e0f2fe
    classDef purple fill:#2e1065,stroke:#a78bfa,color:#ede9fe
    classDef green fill:#064e3b,stroke:#34d399,color:#d1fae5
    classDef amber fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef red fill:#7f1d1d,stroke:#f87171,color:#fee2e2
    classDef teal fill:#134e4a,stroke:#2dd4bf,color:#ccfbf1
```

---

## パイプラインステージ

### 01 — ユーザ要件

- プロダクトオーナーから自然言語でインプット
- AIエージェントが分析、曖昧な点を明確化
- スコープ & 優先度の整合性確認

**オーナー:** ユーザ + intakeエージェント
**アウトプット:** 明確化された要件定義

---

### 02 — 計画 & ドキュメント

- Planner Agentが実装計画を作成
- Researcher Agentsが並行で技術調査を実行
- アーキテクチャ、フェーズ、仕様を自動生成

**オーナー:** `planner`、`researcher`（並行）
**アウトプット:** 計画 + アーキテクチャ + 仕様（`./plans/`内のフェーズドキュメント）

---

### 03 — コード実装

- Developer Agentが計画 & 仕様に基づきコーディング
- コーディング規約 & アーキテクチャパターン遵守
- ファイル毎にコンパイルエラー自動チェック

**オーナー:** Developer Agent
**アウトプット:** 計画に合致したソースコード

---

### 04 — 自動テスト

- Tester Agentがユニット、統合、E2Eテストを記述
- フルテストスイートを自動実行
- **失敗ループ:** コード修正 → テスト合格まで再実行

**オーナー:** `tester`
**アウトプット:** 通過済みテストスイート（ユニット、統合、E2E）
**ループバック:** 失敗時はステップ03（Developer Agent）へ戻る

---

### 05 — コードレビュー

- Reviewer Agentが品質 & セキュリティを監査
- エッジケース、パフォーマンス問題を検出
- 問題発見 → リファクタリング → 再テスト

**オーナー:** `code-reviewer`
**アウトプット:** レビューレポート（承認または問題リスト）
**ループバック:** 問題はステップ03へ戻り、リファクタリング後にステップ04を再実行

---

### 06 — デリバリ & デプロイ

- Conventional Commitsで自動コミット
- サマリ & テストプラン付きPR作成
- デプロイ & ドキュメント更新の同期

**オーナー:** デリバリエージェント（`git-manager` + `docs-manager`）
**アウトプット:** マージ済みPR、デプロイ済みビルド、更新済み`./docs`

---

## フィードバックループ

| ソース         | トリガー        | ターゲット           |
| -------------- | -------------- | ---------------- |
| ステップ04 テスト  | 失敗           | ステップ03 Developer |
| ステップ05 レビュー | 問題発見   | ステップ03 Developer |

両ループは実装段階でサイクルに再エントリし、レビュー前に再度テストを通過する必要がございます。

---

## エージェントロスター

| エージェント           | ステージ      | 責務                           |
| --------------- | ---------- | ---------------------------------------- |
| Planner         | 02         | 計画・フェーズ・アーキテクチャ構築         |
| Researcher (xN) | 02         | 並行技術調査              |
| Developer       | 03         | 仕様に基づくコード実装                  |
| Tester          | 04         | ユニット/統合/E2Eテスト記述・実行     |
| Code Reviewer   | 05         | 品質・セキュリティ・エッジケース監査       |
| Git Manager     | 06         | コミット・プッシュ・PR作成                    |
| Docs Manager    | 06         | デリバリ後の`./docs`同期             |

---

## デザインシステム — カラー

`development-cycle.html`の`:root` CSS変数から抽出。ダークテーマ、シアン-ブルーアクセントファミリー。

### 背景レイヤー

| トークン          | 値     | プレビュー                                                                 | 用途                          |
| -------------- | --------- | ----------------------------------------------------------------------- | ------------------------------ |
| `--bg-primary` | `#0A0E1A` | ![#0A0E1A](https://singlecolorimage.com/get/0A0E1A/16x16.png)           | ページ背景（最深層）      |
| `--bg-card`    | `#0F1629` | ![#0F1629](https://singlecolorimage.com/get/0F1629/16x16.png)           | カード/コンテナサーフェス       |
| `--bg-elevated`| `#151D33` | ![#151D33](https://singlecolorimage.com/get/151D33/16x16.png)           | エレベーテッド/ホバーサーフェス       |

### ボーダー

| トークン             | 値                          | 用途                  |
| ----------------- | ------------------------------ | ---------------------- |
| `--border`        | `rgba(56, 189, 248, 0.12)`     | デフォルトボーダー         |
| `--border-hover`  | `rgba(56, 189, 248, 0.30)`     | ホバー/フォーカスボーダー   |

### テキスト

| トークン              | 値     | プレビュー                                                                 | 用途                  |
| ------------------ | --------- | ----------------------------------------------------------------------- | ---------------------- |
| `--text-primary`   | `#E2E8F0` | ![#E2E8F0](https://singlecolorimage.com/get/E2E8F0/16x16.png)           | 見出し/プライマリコピー|
| `--text-secondary` | `#94A3B8` | ![#94A3B8](https://singlecolorimage.com/get/94A3B8/16x16.png)           | 本文/リストテキスト       |
| `--text-muted`     | `#64748B` | ![#64748B](https://singlecolorimage.com/get/64748B/16x16.png)           | キャプション/ヒント         |

### アクセント（ステージマッピング）

| トークン             | 値     | プレビュー                                                                 | パイプラインステージ        |
| ----------------- | --------- | ----------------------------------------------------------------------- | --------------------- |
| `--accent-blue`   | `#38BDF8` | ![#38BDF8](https://singlecolorimage.com/get/38BDF8/16x16.png)           | 01 ユーザインプット         |
| `--accent-cyan`   | `#22D3EE` | ![#22D3EE](https://singlecolorimage.com/get/22D3EE/16x16.png)           | ヘッダタグ/ブランド    |
| `--accent-purple` | `#A78BFA` | ![#A78BFA](https://singlecolorimage.com/get/A78BFA/16x16.png)           | 02 計画 & ドキュメント    |
| `--accent-green`  | `#34D399` | ![#34D399](https://singlecolorimage.com/get/34D399/16x16.png)           | 03 実装     |
| `--accent-amber`  | `#FBBF24` | ![#FBBF24](https://singlecolorimage.com/get/FBBF24/16x16.png)           | 04 テスト & QA       |
| `--accent-red`    | `#F87171` | ![#F87171](https://singlecolorimage.com/get/F87171/16x16.png)           | 05 コードレビュー        |
| `--accent-teal`   | `#2DD4BF` | ![#2DD4BF](https://singlecolorimage.com/get/2DD4BF/16x16.png)           | 06 デリバリ           |

### グロー

| トークン         | 値                          | 用途                       |
| ------------- | ------------------------------ | --------------------------- |
| `--glow-blue` | `rgba(56, 189, 248, 0.15)`     | ハイライトグロー（h1、アクセント） |
| `--glow-cyan` | `rgba(34, 211, 238, 0.10)`     | サブトルアンビエントグロー         |

### ステータス/ターミナルドット（リテラルhex）

| 色  | 値     | 用途                       |
| ------ | --------- | --------------------------- |
| Red    | `#FF5F57` | ターミナルクローズドット          |
| Yellow | `#FEBC2E` | ターミナルミニマイズドット       |
| Green  | `#28C840` | ターミナルマキシマイズドット       |

### タイポグラフィ

| トークン         | 値                                                       | 用途                |
| ------------- | ----------------------------------------------------------- | -------------------- |
| `--font-mono` | `'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace` | コード、見出し、タグ |
| `--font-sans` | `'IBM Plex Sans', system-ui, -apple-system, sans-serif`     | 本文            |

### 再利用可能なCSSスニペット

```css
:root {
  /* Background */
  --bg-primary: #0A0E1A;
  --bg-card: #0F1629;
  --bg-elevated: #151D33;

  /* Border */
  --border: rgba(56, 189, 248, 0.12);
  --border-hover: rgba(56, 189, 248, 0.30);

  /* Text */
  --text-primary: #E2E8F0;
  --text-secondary: #94A3B8;
  --text-muted: #64748B;

  /* Accents */
  --accent-blue: #38BDF8;
  --accent-cyan: #22D3EE;
  --accent-green: #34D399;
  --accent-purple: #A78BFA;
  --accent-amber: #FBBF24;
  --accent-red: #F87171;
  --accent-teal: #2DD4BF;

  /* Glow */
  --glow-blue: rgba(56, 189, 248, 0.15);
  --glow-cyan: rgba(34, 211, 238, 0.10);

  /* Type */
  --font-mono: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace;
  --font-sans: 'IBM Plex Sans', system-ui, -apple-system, sans-serif;
}
```

---

## フッター

Powered by Claude Code — AI Agent Orchestration
