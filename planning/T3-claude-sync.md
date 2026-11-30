---
id: T3-claude-sync
plan_kind: thematic
tier: 3
t2_parent: T2-federated-boards
milestone: M2-federated-roundtrip
owner: claude
status: active
---

# T3 (Claude): the sync process on each Mac

**Owner: Claude.** Date: 30 November 2026. Parent: [T2-federated-boards](T2-federated-boards.md), piece 3. Milestone:
[M2-federated-roundtrip](M2-federated-roundtrip.md), step 3. The contract is [contract v3](../docs/contract-v3.md),
sections 7 and 8. It needs [T3-claude-mail-v3](T3-claude-mail-v3.md) and [T3-claude-hub](T3-claude-hub.md) slices 1
to 4.

## What it is

A long-running background process on each Mac. For every project this board shares with the hub, it pushes records
this board originated, pulls the hub's records, and passes both through mail.py's ingest. It runs under launchd, not
inside an agent session. It also adds the `promote` and `demote` commands.

## Environment

- **Code:** a new `sync` command group in `plugins/exfu-agent-messaging/scripts/mail.py` (`mail.py sync run|once|status`),
  using only the standard library.
  - HTTPS uses `urllib.request`.
  - The WebSocket needs a minimal client of about 100 lines using `socket`, `ssl` and `base64`. If that turns out to
    be fragile, use long-polling on `pull` every 20 seconds instead, and note it in the report.
- **Settings:** `state/sync.json` holds the hub URL and the list of shared projects. Cursors go in
  `state/cursors.json`, keyed by `(hub board_id, restore_id, project)`, with `pushed_scan_to` and `pulled_hub_seq`.
  These files are mutable, board-local and never synced.
- **The board token** lives in the Keychain: `security find-generic-password -s exfu-agent-mail-hub -a board -w`.
- **launchd:** `~/Library/LaunchAgents/co.exfu.agent-mail-sync.plist`, with `KeepAlive` set, logging to
  `~/.agent-mail/state/sync.log`. `mail.py sync install` writes and loads it, and `mail.py sync uninstall` removes
  it.
- **Tests:** `tests/test_sync.py` against the hub running locally (`cd hub && npx wrangler dev`), with two temporary
  mailboxes as two Macs.

## Slices

1. **Push and pull once (`sync once`).**
   - **Hello:** compare `(board_id, restore_id)` with the stored cursors. A new pair throws away that hub's cursors,
     and the next push and pull start from zero.
   - **Push:** scan this board's log from `pushed_scan_to`, picking records in the project that this board
     originated (directly, or through its legacy manifest) and that it hasn't rejected. Send them in batches of up to
     500. Move the cursor only to an acknowledged `scan_to`.
   - **Pull:** fetch from `pulled_hub_seq`, ingest each record by the relay path, and move the cursor only once all
     are durable.
   - Tests:
     - an interrupted batch resends safely;
     - an empty batch still advances;
     - records from project B don't stall project A's cursor;
     - a new restore id rescans from zero, and nothing is duplicated.
2. **Run continuously (`sync run`).** Keep a notify WebSocket open per project, and pull when told. Push after every
   local write: watch `seq`, as the router does with `watch`. Back off on errors, up to 60 seconds. Test: a message
   written on Mac A shows up in Mac B's inbox within 10 seconds against `wrangler dev`.
3. **Promote and demote.**
   - `mail.py promote <project>` checks that this board owns the project by the fold, writes an `owner-handover` to
     the hub, adds the project to `state/sync.json`, and syncs until the hub's accept arrives. Then it prints the new
     owner.
   - `mail.py demote <project>` is the reverse handover, from the hub, through the admin CLI.
   - Both refuse while the project is in conflict.
   - Tests: promote, then fold on both boards to the same owner; a handover that is never accepted changes nothing;
     demote cuts off the hub's access.
4. **Install, and the first real promotion (HITL).**
   - `mail.py sync install` on Alastair's Mac, with his board token granted.
   - Promote a test project first, `exfu-agent-messaging-trial`. Ask through his question inbox before promoting any
     real project.

## Done when

- Slices 1 to 3 pass, and `tests/test_sync.py` is green against the hub running locally.
- Slice 4 is done with Alastair: the sync job is running and the trial project is promoted.
- M2 trial 1 can then run.

## Out of scope

- Macs syncing with each other.
- Waking agents (M3).
- Any user interface.
- Running the recovery procedures, which belong to the M2 trials through the admin CLI.
