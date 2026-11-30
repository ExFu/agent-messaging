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

## Corrections from Codex's review (30 November 2026)

From message `20261130T215723.986Z-codex-2424eeba`. These override the slices above where they differ.

- **Demotion is confirmed without a final pull (slice 3).** Demotion runs through Alastair's admin command
  `mail.py demote <project>`:
  1. Call the hub's `POST /admin/<project>/demote`, which writes the hub's handover.
  2. Pull that handover over the board token. This is allowed, because the project isn't demoted yet.
  3. Write the Mac's `owner-accept`, and push it.
  4. **The proof is the push acknowledgement:** a disposition of `stored` (or `duplicate`, on a retry) for the
     accept. That is a durable commit, and the hub then cuts working-token access.
  5. If the response is lost, retry the push. If the retry is refused because access is already cut, confirm with
     `GET /admin/<project>/owner` over the admin token. That returns the fold result and the control records, which
     are then ingested locally by the import path.
  6. Only then remove the project from `state/sync.json`.
  
  Test: losing the final response, then retrying, then reconciling. Working-token access never reopens, and the
  local fold and sync settings end in the same state either way.
- **Shared code.** Sync lives in `plugins/exfu-agent-messaging/scripts/mail_sync.py`. It calls the core functions
  that [T3-claude-mail-v3](T3-claude-mail-v3.md) owns, against the shapes in `docs/hub-api.md` (from the hub brief,
  slice 1).
- **Notifications and fallback (slice 2).**
  - The delivery target is 10 seconds with the WebSocket, and **15 seconds with the fallback**, which polls `pull`
    every 5 seconds.
  - Test both paths separately. The report names which transport each trial used, and a WebSocket result never counts
    for the polling path.
  - The trial covers dropping and recovering the connection, ignoring duplicate notifications, and a full pull after
    reconnecting.
  - Write the WebSocket client to the RFC 6455 framing that the Worker needs. The 100-line figure above was a guess,
    not an estimate.

### Second correction: demotion succeeds only by the fold (30 November 2026)

From message `20261130T215957.780Z-codex-15aa83f6`. This replaces step 4 and step 6 above.

- **What storage proves.** A `stored` or `duplicate` disposition proves only that the accept was admitted and is
  durable. It doesn't prove the Mac became owner: the accept may be waiting, superseded, or part of a conflict.
- **Always confirm through the admin owner query.** After the push, call `GET /admin/<project>/owner`. It returns
  three things:
  - the committed accept's id;
  - the fold result: the owner and epoch, or a conflict;
  - whether the hub's demotion access cut is active.
- **When to remove the project from `state/sync.json`.** Only when the fold names this Mac as owner **and** the access
  cut is active. Otherwise, record an explicit unresolved state in `state/sync.json`
  (`{"demotion": "unresolved", "fold": ...}`), report it, and leave the rest to Alastair.
- **Extra test.** The accept is stored, but a concurrent admin takeover at the same or a higher epoch stops the
  demotion. The command must report the demotion as not done, never as a success.
