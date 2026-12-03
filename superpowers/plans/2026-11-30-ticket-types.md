# パネル別チケット種類 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** チケットパネルごとに種類を設定し、ユーザーが作成時に種類を選べるようにする。

**Architecture:** 種類の既定値・正規化・入力解析を `ticket-types.js` に分離し、`ticket-system.js` は既存のパネル設定画面と作成フローから利用する。既存パネルは読み込み時に画像の5種類へ補完し、既存の優先度・内容入力フローは種類選択後へ移動する。

**Tech Stack:** Node.js CommonJS、discord.js v14、Node built-in test runner。

**Spec:** `docs/superpowers/specs/2026-11-30-ticket-types-design.md`

## Global Constraints

- パネルごとに最大25種類。
- 設定入力は `絵文字 | 表示名 | 説明` の1行1種類。
- 表示名は1〜100文字、説明は0〜100文字、絵文字は任意。
- 種類設定を空にした場合は、種類選択を表示せず従来フローへ戻す。
- 既存チケットの再分類は行わない。

## Review Focus

- 既存パネルに `ticketTypes` が無い場合でも起動・作成できること（Task 1）。
- 空行・区切り不足・重複名・26件目を安全に拒否すること（Task 1）。
- 他ユーザーが種類選択の操作IDを再利用しても、選択者のパネル設定以外で作成されないこと（Task 3）。
- 種類選択後に優先度選択と内容入力が有効なパネルで正しい順序になること（Task 3）。
- 種類設定を変更しても既存チケットの保存済み種類表示が壊れないこと（Task 4）。

### Task 1: 種類データの正規化と入力解析

**Files:**
- Create: `ticket-types.js`
- Test: `ticket-types.test.js`

**Interfaces:**
- Produces `DEFAULT_TICKET_TYPES`, `normalizeTicketTypes(value)`, `parseTicketTypesInput(text)`, `formatTicketTypesInput(types)`.
- 各種類の形は `{ id, emoji, label, description }`。`id` は表示名から安定生成し、重複時は拒否する。

- [ ] **Step 1: Write the failing tests**
  - 既定5種類の内容を確認する。
  - 正常な複数行入力を配列へ変換する。
  - 空行を無視し、区切り不足・表示名空・重複名・26件超をエラーにする。
  - 未設定値を既定5種類へ正規化し、既存の正常配列を保持する。

- [ ] **Step 2: Run the focused tests and verify they fail**
  - Run: `node --test ticket-types.test.js`
  - Expected: helper module/functions are not defined.

- [ ] **Step 3: Implement the helper**
  - `ticket-types.js` に上記インターフェースを実装する。
  - Discordのセレクトメニュー制約に合わせて最大25件・表示名/説明長を検証する。
  - エラーはユーザーへ表示できる日本語メッセージを持つ `Error` とする。

- [ ] **Step 4: Run the focused tests**
  - Run: `node --test ticket-types.test.js`
  - Expected: all focused tests pass.

### Task 2: パネル設定画面への種類設定追加

**Files:**
- Modify: `ticket-system.js` (`TicketSystem` constructor, settings view, interaction dispatch)
- Test: `ticket-types.test.js` または既存のチケット系テスト

**Interfaces:**
- Consumes Task 1 helper functions.
- Produces a `ticket:cfgtypes:${panel.id}` button, a `ticket:cfgtypessub:${panel.id}` modal, and saves normalized `panel.ticketTypes`.

- [ ] **Step 1: Write the failing test**
  - 種類設定入力を保存すると `panel.ticketTypes` が更新され、設定表示に種類数・表示名が出ることを確認する。

- [ ] **Step 2: Run the focused test and verify it fails**
  - Run: `node --test ticket-types.test.js`
  - Expected: settings integration is missing.

- [ ] **Step 3: Implement settings integration**
  - パネル読み込み時に `normalizeTicketTypes` を適用する。
  - 設定ビューに「🎫 チケット種類」ボタンと現在の種類一覧を追加する。
  - モーダルの説明に入力形式と例を示す。
  - 不正入力時は保存せず、エラー内容を管理者へ返す。
  - 空入力時は `ticketTypes: []` を保存し、従来フローを許可する。

- [ ] **Step 4: Run the focused and existing ticket tests**
  - Run: `node --test ticket-types.test.js`
  - Expected: all related tests pass.

### Task 3: ユーザーの種類選択フロー

**Files:**
- Modify: `ticket-system.js` (`pending` state, `handleOpenButton`, select dispatch, priority/modal handoff)
- Test: `ticket-types.test.js` または新規 `ticket-flow.test.js`

**Interfaces:**
- Adds `ticket:type:${panel.id}` select custom ID.
- `handleTypeSelect(interaction, panel)` validates the selected ID and continues to priority/reason/create with the selected type.

- [ ] **Step 1: Write the failing tests**
  - 種類設定ありのパネルで開くボタンが種類メニューを返す。
  - 種類選択後、優先度→内容入力→作成の順に進み、選択値が失われない。
  - 種類設定なしのパネルは従来フローへ進む。
  - 不正な種類IDはチケットを作成せずエラーを返す。

- [ ] **Step 2: Run the focused tests and verify they fail**
  - Run: `node --test ticket-flow.test.js`
  - Expected: the type menu/handler is missing.

- [ ] **Step 3: Implement the flow**
  - `pendingType` をユーザーIDとパネルIDで管理し、種類選択後に消費する。
  - 既存の priority/reason 分岐を種類選択後から呼び出す。
  - 既存パネルの権限・クールダウン・重複チケット制御は変更しない。

- [ ] **Step 4: Run the focused tests**
  - Run: `node --test ticket-flow.test.js`
  - Expected: all flow tests pass.

### Task 4: チケット情報への種類保存と表示

**Files:**
- Modify: `ticket-system.js` (`createTicket`, embed/topic/log output)
- Test: `ticket-flow.test.js`

**Interfaces:**
- `createTicket(interaction, panel, reason, priority, ticketType)` stores `typeId`, `typeLabel`, and `typeEmoji` when selected.

- [ ] **Step 1: Write the failing tests**
  - 作成データに種類情報が保存され、埋め込みとログ用データに表示されることを確認する。
  - 種類未選択の既存経路では従来どおり作成できることを確認する。

- [ ] **Step 2: Run the focused tests and verify they fail**
  - Run: `node --test ticket-flow.test.js`
  - Expected: created ticket has no type fields/display.

- [ ] **Step 3: Implement storage and display**
  - 種類のスナップショットをチケットに保存する。
  - チャンネルトピック、作成時Embed、作成ログに種類を追加する。
  - 種類変更後も既存チケットは保存済み表示を使う。

- [ ] **Step 4: Run all tests and syntax checks**
  - Run: `npm test`
  - Run: `Get-ChildItem -Filter '*.js' -File | ForEach-Object { node --check $_.FullName }`
  - Expected: all tests pass and every root JavaScript file passes syntax check.
