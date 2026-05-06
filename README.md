# AI駆動型ソフトウェア開発ライフサイクル（日本語版）

ITOブリッジSE（BrSE）向けに整備された、AIエージェント・オーケストレーションによるエンドツーエンド開発パイプラインのドキュメントセットでございます。

## 概要

本リポジトリは、**自律型AIエージェント**を活用したソフトウェア開発ライフサイクル（SDLC）の日本語ドキュメントセットとなります。要件分析から本番リリースまで、一貫したワークフローを提供いたします。

サンプルプロジェクト：**VietPay**（ベトナム向けFintechウォレット・P2P送金 + VietQR決済）

## ドキュメント構成

### メインビジュアル

- [`development-cycle.html`](./development-cycle.html) — インタラクティブな開発ライフサイクル図
  - Greenfield（新規開発）パイプライン
  - Brownfield（既存改修）パイプライン
  - 各ステップの詳細モーダル（インプット・アウトプット・参加エージェント）

### コアドキュメント（`docs/`）

| ファイル | 内容 |
| --- | --- |
| `srs.md` | ソフトウェア要件仕様書（V1） |
| `srs-v2.md` | ソフトウェア要件仕様書（V2） |
| `system-architecture.md` | システムアーキテクチャ設計書 |
| `architecture-as-is.md` | As-Isアーキテクチャ分析 |
| `codebase-summary.md` | コードベース概要 |
| `gap-analysis.md` | ギャップ分析（V1 → V2） |
| `change-impact-map.md` | 変更影響マップ |
| `competitive-analysis.md` | 競合分析 |
| `idea-brainstorm.md` | アイデアブレインストーミング |
| `design-system.md` | デザインシステム |
| `tech-debt-inventory.md` | 技術的負債一覧 |
| `human-roles-step-02.md` | 人間レビュアーの役割定義 |
| `development-roadmap.md` | 開発ロードマップ |
| `project-changelog.md` | プロジェクト変更履歴 |
| `deployment.md` | デプロイ手順書 |
| `characterization-tests-spec.md` | 特性テスト仕様書 |
| `ai-driven-development-lifecycle.md` | AI駆動開発ライフサイクル詳細 |
| `wireframes/` | 各機能のワイヤーフレーム |

## 開発パイプライン概要

### 6ステップワークフロー

```
STEP 0  プロジェクト初期化 / ドキュメント標準化
   ↓
STEP 1  計画策定 + 人間承認ゲート 👤
   ↓
STEP 2  TDD（テスト駆動開発）
   ↓
STEP 3  コードレビュー
   ↓
STEP 4  人間最終レビュー 👤
   ↓
STEP 5  納品・デプロイ
```

### TDDサイクル

1. 🔴 **RED** — 最小限の失敗テストを作成
2. ✅ **Verify RED** — 正しい理由で失敗することを確認
3. 🟢 **GREEN** — テスト通過の最小限コード
4. ✅ **Verify GREEN** — 全テスト合格・回帰なし確認
5. 🔵 **REFACTOR** — 合格状態を維持しつつ整理
6. ループ → 次の振る舞いへ

**厳守ルール**：失敗テストなしでプロダクションコードを書くことは禁止となります。

## 基盤構築（事前準備）

全パイプライン共通の初期設定として、以下を実施いたします：

1. **AIツール選定** — Claude Code（推奨）／ Codex／ Anti-Gravity の比較評価
2. **セキュリティリスク評価** — OWASP LLM Top 10対策
3. **対策メカニズム** — 多層防御（Defense in Depth）
   - 専用セキュリティ監査エージェント
   - 権限許可リスト（deny-by-default）
   - ツール実行前フック
   - サンドボックスモード
   - ソース信頼性確保・ハッシュ固定
   - 監視・監査

## 表示方法

`development-cycle.html`はローカルHTTPサーバー経由でご覧ください：

```bash
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000/development-cycle.html` を開いていただきます。

## ライセンス

本ドキュメントセットは社内利用および参考資料としてご活用ください。

---

**Powered by Claude Code — AIエージェント・オーケストレーション**
