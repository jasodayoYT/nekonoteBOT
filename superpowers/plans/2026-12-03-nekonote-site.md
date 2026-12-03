# ねこのて案内サイト Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Discord BOT「ねこのて」の機能・更新履歴・使い方・利用規約を、白黒の静的1ページで案内する。

**Architecture:** `docs/index.html`にHTMLとCSSをまとめ、外部ライブラリ・ビルド工程・JavaScriptなしで完結させる。ページ内アンカー、レスポンシブCSS、カード形式の情報ブロックでPCとスマートフォンの両方に対応する。

**Tech Stack:** HTML5、CSS3、既存プロジェクト内の静的ファイルのみ。

**Spec:** `docs/superpowers/specs/2026-12-03-nekonote-site-design.md`

## Global Constraints

- 白と黒を基調にしたシンプルな見た目にする。
- `docs/index.html`だけで完結させ、外部ライブラリを追加しない。
- JavaScriptやサーバー側の変更は行わない。
- スマートフォンで横スクロールが発生しないようにする。
- 利用規約は、利用者の責任、禁止事項、免責、規約変更を明記する。
- BOTの説明には「Made By jaka」を含める。

## Review Focus

- 長い日本語や長いコマンド名が狭い画面からはみ出さないことを、`overflow-wrap`とレスポンシブ表示で確認する。
- 更新履歴が増えても時系列と見出しの構造が崩れないことを、複数の履歴項目で確認する。
- 利用規約の禁止事項・免責・変更告知がページ内リンクから到達できることを、セクションIDで確認する。
- 外部URLやDiscord招待リンクが未設定でも、壊れたリンクや空のボタンを作らないことを、固定リンクの有無で確認する。
- 白黒配色だけでも見出し・補助説明・注意書きが区別できることを、コントラストのあるボーダーと文字階層で確認する。

---

### Task 1: ねこのて案内ページ

**Files:**
- Create: `docs/index.html`
- Modify: `docs/superpowers/specs/2026-12-03-nekonote-site-design.md`

**Interfaces:**
- Consumes: 既存BOTの機能仕様、`README_JP.md`・`VERIFY_README_JP.md`・今回までの実装内容。
- Produces: ブラウザで直接開ける静的HTMLページ。主要セクションIDは `features`、`howto`、`updates`、`terms` とする。

- [x] **Step 1: `docs/index.html`を作成する**

  ヘッダーに「ねこのて」とナビゲーションを置き、ヒーローにBOTの説明と「Made By jaka」を掲載する。機能はWeb認証、チケット、ロール、投票・通知、Minecraft連携、運営支援に分ける。使い方には招待後の権限確認、`/verify panel`、`/verify role-panel`、チケットパネル、サブサーバーの制限を書く。更新履歴には2026年12月の認証ロール設定・サーバー別機能制限・コマンド重複対策、2026年11月のチケット機能と`/servercheck`を載せる。利用規約には、Discordのルールと各サーバー管理者の指示に従うこと、荒らし・不正アクセス・認証リンク共有などの禁止、サービス停止やデータ消失への免責、規約変更時はページ更新で告知することを明記する。

- [x] **Step 2: HTML構造と見た目を確認する**

  Run: PowerShellで`docs/index.html`を読み込み、`<!doctype html>`、`id="features"`、`id="howto"`、`id="updates"`、`id="terms"`、`Made By jaka`、`利用規約`を検索する。

  Expected: すべて見つかり、外部CSS・外部JavaScriptの参照がない。

- [x] **Step 3: ブラウザ表示を確認する**

  Run: ローカルファイルをブラウザで開き、幅を広い表示とスマートフォン相当の狭い表示に切り替えて確認する。

  Expected: 白黒の配色、セクション移動、カードの折り返し、利用規約の表示が崩れない。

- [x] **Step 4: 変更範囲を確認する**

  Run: `git diff --check`（Git管理外の場合はHTMLの検索確認）を実行する。

  Expected: 末尾空白などの形式エラーがなく、BOTのJavaScriptや設定ファイルに変更がない。
