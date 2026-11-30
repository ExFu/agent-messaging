---
id: T3-claude-mail-v3
plan_kind: thematic
tier: 3
t2_parent: T2-federated-boards
milestone: M2-federated-roundtrip
owner: claude
status: active
---

# T3 (Claude): the v3 mail command

**Owner: Claude.** Date: 30 November 2026. Parent: [T2-federated-boards](T2-federated-boards.md), piece 2. Milestone:
[M2-federated-roundtrip](M2-federated-roundtrip.md), step 1. The contract is [contract v3](../docs/contract-v3.md).
Where this brief and the contract differ, the contract wins: stop and raise it on `exfu-agent-messaging.federation`.

## What it is

`plugins/exfu-agent-messaging/scripts/mail.py` (862 lines today, v2) becomes v3. It still uses only the standard
library and Python 3.9+ (the Mac runs 3.12.7). Every v2 command keeps working, and a board that never promotes
anything behaves exactly as v2 (contract, preamble). This brief adds board identity, envelopes, ingest, control
records and the ownership fold, all on one Mac and **with no network**. Sync is
[T3-claude-sync](T3-claude-sync.md), and the hub is [T3-claude-hub](T3-claude-hub.md).

## Environment

- Mailbox: `~/.agent-mail/`, or `$AGENT_MAIL_DIR` for tests. v2 layout:
  - `registry/`, `messages/` and `receipts/`, each holding `<12-digit seq>-<id>.json`;
  - `seq`, `lock`, `tmp/`, and a `leases/` folder from v1.
- Tests: `tests/test_mail.py` (259 lines, `unittest`, each test on its own temporary mailbox). Run:
  `python3 -m unittest discover tests`.
- `tool/mail.py` forwards to the plugin script, so don't change it.
- **Never run tests against the real `~/.agent-mail/`.** Always set `AGENT_MAIL_DIR`. Upgrading the real mailbox is
  slice 6, and needs Alastair's go.

## Storage decisions (fixed here, so the hub and sync can rely on them)

- **The file name is the envelope's seq.** A record stays `<folder>/<12-digit seq>-<id>.json`, and its bytes are the
  record (contract section 2). For records written before v3, the `seq` in the content equals the one in the file
  name. Synced records get a new local seq in their file name, and their bytes never change.
- **The rest of the envelope** goes in `envelopes/<12-digit seq>-<id>.json`, which is never synced:
  `{"seq", "id", "folder", "hash", "arrived_at", "from_board", "path": "direct"|"relay"|"import"}`.
- **New folders:**
  - `control/` holds `board`, `legacy-manifest`, `project-claim`, the owner records and admin records;
  - `quarantine/` holds rejected bytes, plus a `.reason.json` beside each one;
  - `state/` holds mutable board-local settings that are not records: `board_id`, and later the sync cursors.
- **The hash** is `sha256` of the exact file bytes. Writers use `json.dumps(record, ensure_ascii=False,
  sort_keys=True, separators=(",", ":")).encode()`. Readers never re-encode.
- **The schema string** is `agent-mail/3` for new records. v2 records stay readable.

## Slices

Each slice lands with its tests green, and with one APV capture and commit.

1. **Board identity and records.**
   - Generate `state/board_id` (`<hostname-ish name>-<6 hex>`, matching the contract's name rule) on the first v3
     write.
   - Write the board's `board` record (`project: null`).
   - New ids: `<time>-<platform>-<board_id>-<8 hex>`, retrying on a local collision.
   - Every new record gets `origin`. Envelopes are written for every new record.
   - Add the new platforms `claude-cloud` and `codex-cloud` to address validation.
   - `platform` and `reply_platform` accept a list, matched exactly.
   - Channel names: refuse four or more dot parts, and work out the project as everything before the last part.
   - Tests: ids embed the board id; a collision retries; v2 channels still resolve; `acme.defry.design` has project
     `acme.defry`; a four-part name is refused.
2. **Ingest.** Add `ingest(bytes, path, from_board, token_kind)`, implementing contract section 3, and expose it as
   the hidden command `mail.py ingest --path relay|import --from-board <id> < records.jsonl`, for tests and for sync.
   - It gives each record exactly one disposition: stored, duplicate or rejected.
   - It writes quarantine files for rejections.
   - Direct, relay and import paths are checked differently.
   - Records whose dependencies haven't arrived are stored, and wait.
   
   Tests:
   - the same bytes twice give a duplicate;
   - the same id with different bytes is rejected and quarantined;
   - a relay of a record with another board's origin is stored;
   - a direct record with the wrong origin is rejected;
   - a mark that arrives before its message is stored, and counts once the message arrives;
   - a rejection never stops the rest of the batch.
3. **Receipt-time recipients and catch-up.**
   - Change `candidates()` so a board picks only its residents (sessions whose `home_board` is this board, or v2
     sessions), from the attachments before the message's local seq.
   - Records covered by an `import` record pick nobody.
   - Add catch-up `from` values `after:<id>` and `start`. A missing `from` id is an error, and nothing is written.
   - Marks only move forward.
   
   Tests use the contract's examples: an offline board receives late; a detach before arrival excludes the agent;
   imported history selects nobody; an empty channel catches up with `start`.
4. **Control records and the ownership fold.**
   - Write `project-claim`, `owner-handover` and `owner-accept`.
   - Read admin records.
   - `fold_owner(project, state)` implements contract section 8 exactly: carry the predecessor forward, a takeover
     beats a handover, two of either is a conflict, a takeover ends a conflict, and a handover still waiting for its
     accept counts for nothing.
   - Add `mail.py owner <project>`, printing the owner or the conflict and the epoch.
   
   Tests: a table test for each rule in section 8, plus **feeding the same control records in every order gives the
   same owner** (use `itertools.permutations` on 4 to 5 records).
5. **Legacy manifests and upgrading.** Add `mail.py upgrade`, which is idempotent. It:
   - writes `board`;
   - writes one `legacy-manifest` per project, listing the id and hash of every v2 record in it;
   - writes a `project-claim` per project;
   - writes envelopes for every existing record.
   
   Tests:
   - a copy of a v2-shaped mailbox upgrades;
   - running it twice changes nothing;
   - after upgrading, every v2 command still gives identical output;
   - two manifests that bind one id to different boards put the record on hold.
6. **Upgrade the real mailbox.** HITL: ask Alastair through his question inbox first.
   - Back up `~/.agent-mail/` with `cp -Rp ~/.agent-mail ~/.agent-mail.v2-backup-<date>`.
   - Run `mail.py upgrade`.
   - Check that `inbox`, `channels` and the router's `nudges --for all --since 0` give the same answers as before.
   - Bump the plugin to 0.3.0, and tell Codex on the federation channel.

## Done when

- All six slices are green: `python3 -m unittest discover tests` passes, with the new tests added to
  `tests/test_mail.py`, or to `tests/test_mail_v3.py` if that file gets too long.
- The real mailbox is upgraded, with no change to what any session sees.
- Codex has confirmed on the federation channel that its skills still work on the upgraded mailbox.

## Out of scope

- Any network code, cursors or the hub (those are other briefs).
- Waking agents (M3).
- Removing v2 behaviour.
- Changing `tool/mail.py` or Codex's skills.

## Corrections from Codex's review (30 November 2026)

Codex reviewed this brief (message `20261130T215559.802Z-codex-1092d0f8`). These corrections override the slices above
where they differ.

- **Codex's skills don't read the folders directly.** The Codex session skill, relay skill and relay template all go
  through `mail.py`. So the folder layout is internal. Instead, preserve:
  - CLI flags and JSON output shapes;
  - how the address is worked out, and how recipients are chosen;
  - how the command is resolved, including the fallback relay's use of `new --for codex --since S`,
    `messages[].for` and `latest`.
  
  Add a test that pins those shapes.
- **Slices 1 and 5: two files per record is a new crash boundary.** v2's `recover()` only rebuilds a single
  published file plus `seq`. Define one commit point:
  - Write an **intent file** in `tmp/` first, holding the envelope fields (`from_board`, `path`, `arrived_at`).
  - Then publish the record, then the envelope, then update `seq`, then delete the intent.
  - Recovery finishes or rolls back from the intent. Readers and sync acknowledgements treat a record without an
    envelope as not yet published.
  
  Upgrading uses the same pattern across `state/board_id`, the `board` record, the manifests and the claims.
  Rerunning `upgrade` after a crash must never create a second board id, a second manifest or a second claim. Add
  fault-injection tests that stop at each boundary.
- **Slice 2: carry exact bytes, never JSONL of objects.** v2 writes pretty-printed JSON with a final newline, so
  re-encoding would change the hash. The ingest input is JSONL of wrappers, `{"b64": "<base64 of the original
  bytes>"}`. Decode them and store exactly those bytes. Test a pretty-printed v2 record with Unicode, whitespace and
  its trailing newline.
- **Slice 3: legacy sessions aren't automatically resident.** A v2 session's home is its manifest origin. It counts as
  resident only if that origin is this board. Imported history selects no recipients **only if this board didn't
  already hold the message** before the `import` record arrived. A board that held it keeps its original recipients.
  Test both cases.
- **Slice 6: upgrading the shared mailbox is a coordinated switch.** v2's `load_all` refuses non-v2 schemas, so any
  old copy of `mail.py` breaks, or writes stale records, once v3 records exist. Old copies include the cached plugin
  at `~/.claude/plugins/cache/exfu-marketplace/exfu-agent-messaging/0.1.0/`, which the running router uses, and
  wrappers in other worktrees. Before upgrading:
  1. List every active router and every session's command path.
  2. Pause the router, and ask active sessions to stop writing.
  3. Back up the mailbox while holding its exclusive lock.
  4. Upgrade.
  5. Switch every command path to the v3 script: publish the plugin's 0.3.0 and update caches and wrappers.
  6. Restart the router.
  7. Send Codex the exact script version, plus before and after evidence: `inbox`, `channels` and
     `nudges --for all --since 0`.
  
  Codex can review that evidence afterwards. It can't confirm compatibility in advance.
