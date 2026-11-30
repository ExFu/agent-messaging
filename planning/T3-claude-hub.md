---
id: T3-claude-hub
plan_kind: thematic
tier: 3
t2_parent: T2-federated-boards
milestone: M2-federated-roundtrip
owner: claude
status: active
---

# T3 (Claude): the Cloudflare hub

**Owner: Claude.** Date: 30 November 2026. Parent: [T2-federated-boards](T2-federated-boards.md), piece 4. Milestone:
[M2-federated-roundtrip](M2-federated-roundtrip.md), step 2. The contract is [contract v3](../docs/contract-v3.md),
sections 2, 3, 7, 8, 9 and 10. Where this brief and the contract differ, the contract wins: stop and raise it on
`exfu-agent-messaging.federation`.

## What it is

The hub board: a Cloudflare Worker in TypeScript, under `hub/` in this repo.
- **One `ProjectLog` Durable Object per project.** Each is SQLite-backed, and holds the project's records (exact
  bytes), envelopes and quarantine.
- **One `Registry` Durable Object.** It holds board ids, cloud addresses, token hashes and scopes, plus the hub's
  `board_id` and `restore_id`.
- **The Worker** routes three surfaces: `/sync` for Macs, `/mcp` for cloud agents, and `/admin` for Alastair's admin
  token.

The hub implements the same ingest, recipient, catch-up and ownership rules as [mail.py v3](T3-claude-mail-v3.md). It
must agree with mail.py **byte for byte and decision for decision**, which a shared fixture suite checks (slice 1).

## Environment

- Node v25.9.0 and npm 11.12.1 are on the Mac. Wrangler isn't installed globally, so use the project-local one:
  `cd hub && npm install && npx wrangler --version` (Wrangler 4.x).
- `hub/wrangler.jsonc` declares:
  - `ProjectLog` and `Registry` as Durable Objects with `new_sqlite_classes` in the first migration;
  - `compatibility_date` set to the date work starts;
  - no secrets.
- Tests: Vitest with `@cloudflare/vitest-pool-workers`, run with `cd hub && npm test`. Local runs use
  `npx wrangler dev`.
- MCP: `@modelcontextprotocol/sdk`, Streamable HTTP transport, at `/mcp`, with bearer-token auth checked against the
  Registry. Use Cloudflare's `agents` package (`McpAgent`) only if it makes per-request auth simpler. Note which one
  was used in the report.
- **No deploying without Alastair.** He supplies the Cloudflare account and the API token, as
  `CLOUDFLARE_API_TOKEN`, in his shell, never in the repo. He also approves the first `npx wrangler deploy`. Ask
  through his question inbox.

## Surfaces

| Route | Token | Does |
|---|---|---|
| `GET /sync/hello` | board | returns `{board_id, restore_id}` and the sender's registered board id |
| `POST /sync/<project>/push` | board | a batch `{scan_from, scan_to, records: [bytes as base64]}`, ingested by the direct path, answered with one disposition per record and an acknowledgement of `scan_to` once all are durable |
| `GET /sync/<project>/pull?after=<hub seq>&limit=` | board | the hub's records after that seq, as exact bytes, plus `scan_to` |
| `GET /sync/<project>/notify` (WebSocket) | board | sends `{"pull": <hub seq>}` whenever the project log grows |
| `/mcp` | agent | the tools in contract section 10, for the token's address only |
| `POST /admin/...` | admin | `token grant`, `token revoke`, `takeover`, `import`, `restore`, `rebind`, `retire`, `backup`, `purge` |

## Slices

Each slice lands with its tests green, and with one APV capture and commit.

1. **Shared fixtures.** Add `tests/fixtures/v3/`: JSONL cases each with input records (bytes), the path they arrive
   by, and the expected dispositions, recipients and owner. Both `tests/test_mail.py` and `hub/test/` run them.
   Write it alongside slices 2 to 4 of [T3-claude-mail-v3](T3-claude-mail-v3.md).
2. **ProjectLog.**
   - Its SQLite tables are `records(seq, id, hash, bytes)`, `envelopes(...)` and `quarantine(...)`.
   - It implements ingest (all three paths), recipients at receipt for hub residents (cloud addresses), catch-up,
     marks that only move forward, and `fold_owner`.
   - Passes the shared fixtures.
3. **Registry and tokens.**
   - Tokens are 32 random bytes, shown once. The hub stores only the SHA-256 of each.
   - A token's scope is projects, or `org.*`.
   - Board tokens bind to one board id, and the hub refuses duplicate board ids. Agent tokens bind to one address.
     Granting an agent token writes the cloud address's `session` record.
   - The section 9 write allowlist is enforced, and the hub sets the identity fields itself for agent tokens.
   - Tests: every row of the section 9 table, allowed and refused.
4. **Sync routes.** `hello`, `push`, `pull` and `notify`, with scan watermarks and acknowledgements bound to
   `(board_id, restore_id)`. An unknown pair makes the client rescan (the Mac side is in
   [T3-claude-sync](T3-claude-sync.md)). Tests:
   - an empty batch still advances;
   - a rejection doesn't block;
   - a pull relays other origins;
   - after demotion, project reads and writes are refused to all working tokens.
5. **MCP tools.** The twelve `mail_*` tools from contract section 10.
   - The nudge text for cloud agents names `mail_inbox`.
   - Test with `npx @modelcontextprotocol/inspector` against `wrangler dev`, and with a scripted client in
     `hub/test/mcp.test.ts`: connect, list the tools, send, read, reply and mark.
6. **Admin operations and the admin CLI.**
   - The hub's `/admin` routes.
   - A `mail.py hub` command group (`hub token grant|revoke`, `hub takeover`, `hub import`, `hub restore`,
     `hub rebind`, `hub retire`, `hub backup`, `hub purge`). It reads the admin token from the Keychain:
     `security find-generic-password -s exfu-agent-mail-hub -a admin -w`.
   - **Backup** pauses writes on the Registry and every ProjectLog (writers get 503 with `Retry-After`), exports
     everything as JSONL with envelopes and `channel_heads`, and resumes. The pause is timed and reported.
   - **Restore** loads a backup, draws a fresh `restore_id`, writes the `restore` record, and leaves every working
     token invalid.
   - Tests cover every step of both recovery procedures in contract section 7, against `wrangler dev`.
7. **Deploy (HITL).** Once Alastair supplies the account and API token and says go:
   - `npx wrangler deploy`;
   - create the admin token with `mail.py hub token grant --admin`, which stores it in his Keychain and shows it
     once;
   - check `/sync/hello` over HTTPS.
   
   Record the Worker URL in `docs/hub.md`.

## Done when

- Slices 1 to 6 pass: `cd hub && npm test`, and `python3 -m unittest discover tests` including the shared fixtures.
- Slice 7 is done with Alastair.
- `docs/hub.md` says how to run, deploy, back up and restore the hub, in plain words.

## Out of scope

- MCP Events and any push to cloud agents (M3).
- Scheduled checks.
- Macs syncing with each other.
- Moving addresses between homes, except the admin rebind.
- Any user interface.

## Corrections from Codex's review (30 November 2026)

From message `20261130T215723.986Z-codex-2424eeba`. These override the slices above where they differ.

- **Bootstrapping the admin token (slices 6 and 7).** There is no route that grants admin access.
  - The hub trusts exactly one admin token hash, held as a Worker secret, `ADMIN_TOKEN_HASH`.
  - `mail.py hub admin-init` makes 32 random bytes, stores them straight into the Keychain
    (`security add-generic-password -s exfu-agent-mail-hub -a admin -U -w` with the token passed on standard input),
    and prints only the SHA-256. The token itself never appears in any output or transcript.
  - Alastair sets the hash with `npx wrangler secret put ADMIN_TOKEN_HASH`. That needs his Cloudflare deploy
    credentials, which are the authority behind this step.
  - Rotating the token, or setting up a replacement hub, repeats the same two steps.
  - Local tests use a disposable token in `hub/.dev.vars`, which is gitignored.
- **Identity across projects (slices 3 and 5).**
  - Each grant gives an address a scope of projects. For each project in scope, the hub writes that address's
    `session` record (origin: hub) into that project's log, either when the token is minted or when a scope is added
    later. So a project's log never waits for a session record that only the registry has.
  - Writing to a project outside the scope is refused.
  - On `/mcp`, the token's address fixes who is acting and which inbox `mail_inbox` shows. Reading
    (`mail_read`, `mail_thread`, `mail_status`) follows the project-wide read policy (contract section 9).
  - Tests: one cloud address with two projects; adding a third later; an out-of-scope project refused.
- **Admin routes for handovers.** Promote and demote, as well as takeover:
  - `POST /admin/<project>/demote {to_board}` writes the hub's `owner-handover` to that Mac.
  - The hub writes the matching accept for a promotion automatically, when a Mac's in-scope board token pushes a
    handover to the hub.
  - `GET /admin/<project>/owner` returns the fold result and the control records. Sync uses it to confirm a
    demotion.
- **One interface, written first.** Before any route code, write `docs/hub-api.md` in slice 1: every route's request,
  response, acknowledgement and error shapes, with errors as `{"error": <code>, "detail": ...}`.
  - Code ownership is split by file. [T3-claude-mail-v3](T3-claude-mail-v3.md) owns the core of `mail.py`: publish,
    ingest, the fold, recipients and catch-up.
  - Hub admin commands go in `plugins/exfu-agent-messaging/scripts/mail_hub.py`, and sync in `mail_sync.py`. Both are
    imported by `mail.py`, so no two pieces edit the same file at once.
- **Fixtures and equality.** The shared fixtures carry records as `{"b64": ...}` wrappers. The test is: **the same
  input bytes give the same stored bytes and the same decisions** in Python and in TypeScript. Records that each side
  creates independently need not serialise identically.

### Second correction: the Keychain recipe is not verified (30 November 2026)

From message `20261130T215957.780Z-codex-15aa83f6`. The `security add-generic-password ... -w` with standard input
recipe above is **not documented**. `security` only documents `-w <password>` as an argument, which is unsafe, or a
trailing `-w` that prompts.
- `admin-init` must use a supported Keychain interface: the interactive prompt, verified with a disposable credential,
  or a supported Keychain API, for example through a small Swift or `pyobjc` helper.
- The requirement stays the same: the secret never appears in command arguments, output or transcripts.
- Local tests: `hub/.dev.vars` holds the disposable token's **hash** as `ADMIN_TOKEN_HASH`, and only the test client
  holds the disposable token itself.

All tests in these briefs are **planned**, not run. Evidence comes when they are built.
