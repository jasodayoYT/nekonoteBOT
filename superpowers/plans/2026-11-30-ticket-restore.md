# 削除済みチケット復元 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `/ticket restore id:<チケットID>` と `/ticket-panel restore panel_id:<パネルID>` で削除済みチケットとパネルを復元する。

**Architecture:** `TicketSystem.restoreTicket(interaction, ticketId)` と `TicketSystem.restorePanel(interaction, panelId)` を追加し、保存済みデータから権限・チャンネル・案内メッセージまたはパネルメッセージを再構築する。削除済みパネルは退避ファイルへ移し、既存のチケット操作はチケットチャンネル内限定のままにする。

**Tech Stack:** Node.js CommonJS、discord.js v14、Node built-in test runner。

**Spec:** `docs/superpowers/specs/2026-11-30-ticket-restore-design.md`

## Global Constraints

- Discordでは削除済みチャンネル自体を復活できないため、新しいチャンネルを作成する。
- 元のチケットID・番号・パネル・作成者・種類・問い合わせ内容・優先度を維持する。
- `deleted` を `false` に戻し、`channelId` と `infoMessageId` を更新する。
- 実行者はパネルの運営ロールまたは管理者に限定する。
- パネル復元の実行者は管理者または「サーバーを管理」権限を持つメンバーに限定する。
- すでに復元済みの場合は二重チャンネルを作らない。

## Review Focus

- 存在しないID・削除済みでないIDを指定してもチャンネルを作らない（Task 1）。
- パネル削除後のチケットを安全に拒否する（Task 1）。
- 復元時の権限が作成者・担当ロール・BOTに限定され、認証済みロールの閲覧漏れを起こさない（Task 1）。
- 会話ログファイルが存在しない場合でも復元処理を失敗させない（Task 1）。
- restoreを通常チャンネルから実行できる一方、通常のadd/close等は従来どおりチケットチャンネル内限定である（Task 2）。
- パネルメッセージの削除とパネル設定削除の両方を復元できる（Task 3）。

### Task 1: 復元処理本体

**Files:**
- Modify: `ticket-system.js` (`restoreTicket`)
- Test: `ticket-restore.test.js`

**Interfaces:**
- Consumes existing `TicketSystem.tickets`, `panels`, `buildTicketPermissionOverwrites`, `EmbedBuilder`, `AttachmentBuilder`.
- Produces `async restoreTicket(interaction, ticketId)`; returns a Discord interaction response and updates the ticket record.

- [ ] **Step 1: Write the failing tests**
  - 削除済みチケットを復元すると、新チャンネルが作られ、`deleted:false`、新しい`channelId`、案内メッセージIDが保存される。
  - 種類・優先度・問い合わせ内容が復元案内とチャンネルトピックに表示される。
  - ログファイルが存在する場合は添付される。
  - 存在しないID、未削除チケット、パネル削除済みはエラー応答で、チャンネルを作らない。
  - 実行者がスタッフでない場合は拒否する。

- [ ] **Step 2: Run the focused tests and verify they fail**
  - Run: `node --test ticket-restore.test.js`
  - Expected: `restoreTicket` is missing or the ticket remains deleted.

- [ ] **Step 3: Implement `restoreTicket`**
  - IDを取得し、スタッフ権限・deleted状態・パネル存在を確認する。
  - `buildTicketPermissionOverwrites` で作成者・サポートロール・BOT・認証済みロールの権限を再構成する。
  - パネルのカテゴリに `ticket-<番号>` チャンネルを作る。
  - 保存済み種類・優先度・内容をEmbed、topic、ログへ反映する。
  - transcriptPathが存在するときだけ `AttachmentBuilder` で添付する。
  - 作成成功後にチケットを更新・保存し、復元ログを送る。途中で失敗した場合はチケットを復元済みに変更しない。

- [ ] **Step 4: Run the focused tests**
  - Run: `node --test ticket-restore.test.js`
  - Expected: all restore tests pass.

### Task 2: `/ticket restore` コマンド接続

**Files:**
- Modify: `deploy-commands.js` (`ticket` slash command)
- Modify: `ticket-system.js` (`onInteraction` command dispatch)
- Test: `ticket-restore.test.js` or existing command-definition tests

**Interfaces:**
- Adds `/ticket restore id:<チケットID>`.
- Dispatches restore before the existing `getTicketByChannel` check; all other ticket subcommands keep the current check.

- [ ] **Step 1: Write the failing test**
  - Slash command JSON includes a required `restore` subcommand and required string `id` option.
  - A restore interaction from a normal channel calls `restoreTicket`; a normal `info` interaction from a non-ticket channel is still rejected.

- [ ] **Step 2: Run the focused tests and verify they fail**
  - Run: `node --test ticket-restore.test.js`
  - Expected: command definition/dispatch does not include restore.

- [ ] **Step 3: Implement command registration and dispatch**
  - Add the subcommand with Japanese description and required `id` option.
  - In the `ticket` command handler, branch `restore` before requiring a ticket channel.
  - Keep staff validation inside `restoreTicket` so it cannot be bypassed by another caller.

- [ ] **Step 4: Run all tests and syntax checks**
  - Run: `npm test`
  - Run: `Get-ChildItem -Filter '*.js' -File | ForEach-Object { node --check $_.FullName }`
  - Expected: all tests pass and all root JavaScript files pass syntax checks.

### Task 3: `/ticket-panel restore` と削除退避

**Files:**
- Modify: `ticket-system.js` (`deleted panels`, `deletePanelConfirmed`, `restorePanel`, command dispatch)
- Modify: `deploy-commands.js` (`ticket-panel` slash command)
- Test: `ticket-restore.test.js`

**Interfaces:**
- Adds `/ticket-panel restore panel_id:<パネルID>`.
- `restorePanel(interaction, panelId)` restores an active panel message or moves a deleted panel from the archive back to active panels.

- [ ] **Step 1: Write the failing tests**
  - Active panel with a deleted/missing message is reposted and gets a new message ID.
  - Deleted panel is moved back from the archive and reposted.
  - Existing visible panel is not duplicated.
  - Non-manager and unknown panel requests are rejected.

- [ ] **Step 2: Run the focused tests and verify they fail**
  - Run: `node --test ticket-restore.test.js`
  - Expected: restore panel method/command is missing.

- [ ] **Step 3: Implement panel archive and restore**
  - Persist deleted panel records in `data/ticket-panels-deleted.json`.
  - Change panel deletion to move the record to the archive instead of discarding it.
  - Restore from active data first, then archive data, then the safe JSON backup when available.
  - Repost the panel using its saved embed/components and save the new message ID.

- [ ] **Step 4: Run all tests and syntax checks**
  - Run: `npm test`
  - Run: `Get-ChildItem -Filter '*.js' -File | ForEach-Object { node --check $_.FullName }`
  - Expected: all tests pass and all root JavaScript files pass syntax checks.
