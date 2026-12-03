# ねこのて機能別ページ Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** ねこのての機能、更新履歴、利用規約を複数の静的HTMLに分け、トップから詳しい使い方へ移動できるサイトにする。

**Architecture:** 既存の`docs/index.html`を入口として、`docs/features/*.html`、`docs/updates.html`、`docs/terms.html`へ相対リンクで移動する。共通の白黒デザインは`docs/site.css`にまとめ、各HTMLには機能固有の詳しい説明だけを持たせる。

**Tech Stack:** HTML5、CSS3、既存プロジェクト内の静的ファイルのみ。

**Spec:** `docs/superpowers/specs/2026-12-03-nekonote-feature-pages-design.md`

## Global Constraints

- JavaScriptや外部ライブラリなしで、HTMLを直接開いて読めるようにする。
- 白黒デザイン、スマホ対応、共通ヘッダー、トップへ戻る導線を維持する。
- 各詳細ページに、できること・導入手順・コマンド例・必要権限・注意点・よくある問題を掲載する。
- 更新履歴と利用規約はそれぞれ別HTMLとして作成する。
- BOT本体のJavaScriptやDiscordコマンドの仕様は変更しない。

## Review Focus

- `index.html`からの相対リンクが、トップ・機能ページ・更新履歴・利用規約のすべてで正しく解決されること。
- 各ページを直接開いても共通CSSが読み込まれ、トップへ戻れること。
- コマンド例のバッククォートや長い日本語が狭い画面で横にはみ出さないこと。
- メインサーバー限定のMinecraft機能と、全サーバーで使えるWeb認証を混同させないこと。
- 利用規約の禁止事項・認証データ・免責・規約変更が別ページで到達可能なこと。

---

### Task 1: 静的サイトの分割と詳細ページ

**Files:**
- Create: `docs/site.css`
- Create: `docs/features/verify.html`
- Create: `docs/features/ticket.html`
- Create: `docs/features/roles.html`
- Create: `docs/features/community.html`
- Create: `docs/features/minecraft.html`
- Create: `docs/features/operations.html`
- Create: `docs/updates.html`
- Create: `docs/terms.html`
- Modify: `docs/index.html`

**Interfaces:**
- Consumes: 既存の`docs/index.html`の内容、BOTの実装済みコマンド、承認済み設計書。
- Produces: `docs/index.html`から遷移でき、各ページから`../index.html`へ戻れる静的HTML群。

- [ ] **Step 1: 必須ページとリンクの検査を先に実行する**

  Run: PowerShellで`docs/site.css`、6つの`docs/features/*.html`、`docs/updates.html`、`docs/terms.html`の存在、トップの詳細リンク、各ページのトップリンクを検査する。

  Expected: 実装前はページ不足またはリンク不足でFAILする。

- [ ] **Step 2: 共通CSSと詳細HTMLを作成する**

  `docs/site.css`に既存の白黒テーマ、ナビゲーション、カード、手順、コマンド表示、注意書き、レスポンシブスタイルを移す。6ページには、Web認証、チケット、ロール設定、投票・通知、Minecraft連携、運営サポートの具体的な設定手順と注意点を書く。`updates.html`には更新を時系列で、`terms.html`には利用規約を条文形式で掲載する。

- [ ] **Step 3: トップページをリンク入口へ変更する**

  `docs/index.html`のインラインCSSを`site.css`参照へ置き換え、機能カードを対応ページへのリンクにする。更新履歴と利用規約の表示は概要とリンクに変更し、ナビゲーションにも`updates.html`と`terms.html`へのリンクを置く。

- [ ] **Step 4: 静的検査を実行する**

  Run: 全HTMLを走査し、DOCTYPE、共通CSS参照、トップリンク、リンク先ファイルの存在、`script`や外部CSS参照がないことを確認する。

  Expected: 検査成功、壊れた相対リンクなし、外部依存なし。

- [ ] **Step 5: ブラウザで表示を確認する**

  Run: ローカルHTTPで`docs/index.html`を開き、機能ページ・更新履歴・利用規約へ移動する。狭い表示幅でも確認する。

  Expected: クリックで各ページが開き、共通デザインが表示され、横スクロールなしで読める。

- [ ] **Step 6: 既存テストを実行する**

  Run: `npm test`

  Expected: 既存テスト127件がすべてPASSする。
