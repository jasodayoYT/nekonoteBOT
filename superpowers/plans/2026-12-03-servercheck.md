# `/servercheck` Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** BOT所有者だけが、BOT参加中のDiscordサーバーを選択メニューで一覧確認し、選択したサーバーの詳細をEphemeral Embedで確認できるようにする。

**Architecture:** `server-check.js` に権限判定、一覧ページ生成、詳細Embed生成、コンポーネント処理を集約する。`deploy-commands.js` は `/servercheck` を登録し、`index.js` は既存のInteractionCreateの先頭でこの機能をルーティングする。

**Tech Stack:** Node.js, discord.js v14, Node built-in test runner

**Spec:** `docs/superpowers/specs/2026-12-03-servercheck-design.md`

## Global Constraints

- BOT所有者IDは `1134588698248359936` に固定する。
- BOT所有者以外には一覧・詳細を返さない。
- 応答はEphemeralにする。
- メンバー全員の一覧やメッセージ内容は扱わない。
- 追加依存は入れない。

## Review Focus

- 参加サーバーが0件でもDiscord APIのエラーにならず案内を返す。
- 25サーバーを超える場合に選択メニュー上限を超えず、ページ移動できる。
- 別ユーザーが選択メニューやページボタンを操作しても情報を得られない。
- 削除・取得不能になったサーバーIDを選択されても落ちずエラーを返す。
- 長いサーバー名・カテゴリ名・チャンネル名がEmbed上限を超えない。

---

### Task 1: サーバー情報の表示ロジック

**Files:**
- Create: `server-check.js`
- Test: `server-check.test.js`

**Interfaces:**
- Produces `SERVER_CHECK_OWNER_ID`, `isServerCheckOwner(userId)`, `buildServerCheckList(guilds, userId, page)`, `buildServerDetail(guild, userId)`, `handleServerCheckCommand(interaction, client)`, `handleServerCheckComponent(interaction, client)`.

- [ ] **Step 1: Write the failing tests**
  - 固定所有者IDだけが許可されること。
  - 27サーバーが2ページに分割され、1ページ最大25選択肢になること。
  - 詳細Embedに名前・ID・所有者・メンバー数・チャンネル数・ロール数が含まれること。
  - 他ユーザーのコンポーネント操作が拒否されること。

- [ ] **Step 2: Run the focused tests and verify they fail for missing implementation**

  Run: `node --test server-check.test.js`

  Expected: FAIL because `server-check.js` does not exist yet.

- [ ] **Step 3: Implement `server-check.js`**
  - 選択肢はDiscord上限の25件、ページサイズ25件とする。
  - カスタムIDに実行ユーザーIDを含め、コンポーネント処理時に所有者と一致するか検証する。
  - 一覧は選択メニュー、前ページ・次ページボタンを生成する。
  - 詳細Embedは上限を守るため、カテゴリ・チャンネル名をそれぞれ先頭15件まで表示し、残り件数を追記する。

- [ ] **Step 4: Run focused tests and verify they pass**

  Run: `node --test server-check.test.js`

  Expected: all focused tests pass.

### Task 2: `/servercheck` コマンドとInteractionルーティング

**Files:**
- Modify: `deploy-commands.js`
- Modify: `index.js`
- Test: `server-check.test.js`

**Interfaces:**
- Consumes Task 1 exports from `server-check.js`.
- Produces the registered `/servercheck` command and routes list/detail interactions.

- [ ] **Step 1: Add failing integration-level tests**
  - `handleServerCheckCommand` が所有者以外を拒否し、所有者にはEphemeral一覧を返すこと。
  - サーバー選択で詳細Embedへ更新し、一覧へ戻る操作で一覧へ戻ること。

- [ ] **Step 2: Run focused tests and verify the new assertions fail**

  Run: `node --test server-check.test.js`

  Expected: FAIL for the unimplemented interaction behavior.

- [ ] **Step 3: Add the command and router**
  - `deploy-commands.js` に説明付きの `/servercheck` を追加する。
  - `index.js` の既存InteractionCreate先頭で、`server-check.js` のコマンド・コンポーネント処理へ委譲する。
  - 他機能のルーターより先に処理するが、`servercheck:` 以外のコンポーネントは触らない。

- [ ] **Step 4: Run focused tests and syntax checks**

  Run: `node --test server-check.test.js; node --check server-check.js; node --check index.js; node --check deploy-commands.js`

  Expected: all focused tests pass and all syntax checks pass.

### Task 3: 全体検証

**Files:**
- No additional production files.

- [ ] **Step 1: Run the complete test suite**

  Run: `npm test`

  Expected: all tests pass with 0 failures.

- [ ] **Step 2: Check every root JavaScript file**

  Run: PowerShell loop using `node --check` for every root `*.js` file.

  Expected: `Syntax check: all root JavaScript files passed`.
