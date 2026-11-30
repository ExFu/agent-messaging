# Contract v3: federated boards

Date: 30 November 2026. Status: **draft 1, for Codex's second review.** Drafted by Claude from the accepted plan
[T2-federated-boards](../planning/T2-federated-boards.md), its [outline](contract-v3-outline.md), and Codex's first
review (message `20261130T211732.649Z-codex-fd7ec46f`). It will replace [contract v2](contract-v2.md) once Codex
agrees and Alastair accepts it. Nothing is built against it until then.

**Why v3.** v2's mailbox is one folder on one Mac. v3 lets the same mail reach other Macs and cloud agents through a
hub, while a Mac with no network keeps working exactly as v2. v2's spirit is unchanged: the mailbox stores and lists,
and agents judge, decide and ask.

**What stays as v2.** Everything not changed below: marks and their meanings, "a duplicate nudge is harmless", one
router per Mac, and the trust rule. A board whose projects are all local-only behaves exactly as v2. That includes
its ordering and who gets each message.

## 1. Words

- **Board:** one mailbox with a stable `board_id` (a name matching `^[a-z0-9][a-z0-9._-]{0,63}$`, e.g. `al-mbp`).
  A Mac's `~/.agent-mail/` is a board. So is the hub.
- **Hub:** the board in the cloud. It is a Cloudflare Worker with one Durable Object per project, and each Durable
  Object keeps its own log (ruled 30 November 2026).
- **Origin:** the board that first wrote a record. It is part of the record and never changes.
- **Project (the namespace):** the unit that is owned, promoted and synced. A channel id is `project.channel` or
  `org.project.channel`, and no part contains a dot. Two parts mean no org, and three mean an org. The project is
  everything before the last part: `defry`, or `acme.defry`. A name with four or more parts is refused.
- **Org:** an optional group of projects. It is used only for access, so that one token can cover `acme.*`.
- **Owner:** the one board a project currently belongs to. For a promoted project it is the hub, and every board
  that shares the project syncs through it.
- **Local-only:** a project whose owner is a Mac. Its records never leave that Mac.
- **Promote:** hand a project's ownership to the hub. **Demote:** hand it back to a Mac.
- **Home board:** the one board that handles an address's attachments, catch-ups and inbox. For a local session,
  that is the board it registered on. For a cloud agent, it is the hub.
- **Address:** `claude:<local_… id>` or `codex:<threadId>`, as in v2. Cloud agents add `claude-cloud:<name>` and
  `codex-cloud:<name>`. The name is a stable name chosen when the agent's token is created, for example
  `claude-cloud:defry-reviewer`. It outlives any one session (ruled 30 November 2026).
- **Platform:** the part of the address before the colon: `claude`, `codex`, `claude-cloud` or `codex-cloud`.
- **Waker:** one way of telling one kind of session that it has mail. It replaces v2's single router delivery step.

## 2. Records

Every record is still written once and never changed. v3 records carry `schema: "agent-mail/3"`, `id`, `origin`,
`project`, `by` and `time`.

- **Content and envelope.** A record's content is identical on every board. Each board keeps its own **envelope**
  beside it, and never syncs it: the local `seq`, the time it arrived, the board it came from, and the content's
  hash. v3 content has no `seq`. Ordering on a board always uses the envelope's `seq`.
- **Ids are unique on every board.** A new id is `<UTC time to the millisecond>-<platform>-<board_id>-<8 hex>`.
- **Hash.** The SHA-256 of the content as canonical JSON: sorted keys, no spaces, UTF-8.
- **v2 records** keep their content exactly as written, including their `seq`. A v2 record's origin is set by the
  `board` record of the Mac that upgraded (below), never by whichever board happens to hold a copy.

Record types are v2's, with these changes:

| Record | Change or fields |
|---|---|
| `session` | adds `home_board` |
| message | `platform` and `reply_platform` may be one platform or a list. They are matched exactly, so `codex` doesn't include `codex-cloud` |
| `board` | **new.** `board_id`, `title`, `kind` (`mac` or `hub`), for a hub its sync and MCP URLs, and for an upgraded Mac `legacy_through`: the last local `seq` of the v2 records it originated |
| `project-claim` | **new.** `project`, `owner_board`. Starts ownership at epoch 0 on the board that writes it |
| `owner-handover` | **new.** `project`, `from_board`, `to_board`, `epoch` (current + 1). Written by the current owner |
| `owner-accept` | **new.** `project`, `handover` (the exact handover's id), `to_board`, `epoch`. Written by `to_board` |
| `owner-takeover` | **new.** `project`, `to_board`, `epoch` (above every epoch seen), `ruling` (Alastair's words). Accepted only from the admin token |
| `import` | **new.** `source_board`, `project`, `count`, `ruling`. Records an admin-approved recovery (section 7) |

Readers ignore record types and fields they don't know, as in v2.

**Upgrading a Mac.** On the first v3 run, the command writes the Mac's `board` record. In it, `legacy_through` is
the highest `seq` then on disk. Every record without an `origin` and with `seq` up to that number belongs to this
board. There is one mailbox today, so every existing record gets one origin.

## 3. Storage and ingest

- Local writes, the lock, publishing with `os.link`, and crash recovery stay exactly as in v2.
- **Ingest** is how a record from another board arrives. It goes through the same locked write path and gets a new
  local `seq`.
  - Same id with the same hash: skip it. This makes retries safe.
  - Same id with a different hash: refuse it. Put it in `quarantine/` with the reason, and report it. This is never
    resolved silently.
  - Invalid in any other way (bad schema, wrong origin for the token, a control record that breaks section 8):
    quarantine it the same way, and carry on with the rest of the batch.
- **Out of order is fine.** A mark or reply may arrive before the message it refers to. It is kept, and it counts
  once that message arrives. Readers resolve references by id when they read, as they already do.
- **The hub** gives each project's Durable Object its own log. That log keeps the same promise: written once, in
  order, with no duplicate ids.

## 4. Who a message is for

The v2 rules hold, but each board applies them **only to the addresses whose home it is**, at the moment the
message first lands in its own log.

- **Channel messages.** A board picks recipients from among its own residents. These are the ones attached
  immediately before the message is first written to its local log, narrowed by `platform`. A retry or a second
  copy doesn't pick again. Anyone who attaches later needs an explicit catch-up, as in v2.
- **This is receipt time, not send time.** Across boards, "attached when it was sent" becomes "attached when it
  arrived on my home board". Two examples:
  - A message sent while Mac B is offline still reaches an agent on B that attached before B received it.
  - An agent that detaches before the message arrives doesn't get it.
  
  A local-only project sees no difference, because there every message is written and received in the same moment.
- **Attach, detach and catch-up count only on the address's home board.** Copies of them on other boards are
  history, not live registrations.
- **Direct addresses, bare platforms and replies** keep their v2 meaning. Each is applied by the home board of each
  address it covers. A sender is never its own recipient.
- **Catch-up** is answered on the recipient's home board.
  - `pending` means mail that is unfinished according to the marks that board knows about now. When in doubt, it
    includes the message.
  - A `from` id that board doesn't hold is an error. No catch-up record is written.
  - A catch-up record that arrives from another board changes nothing.
- **Marks only move forward.** A late `read` or `progress` never reopens mail that is already `closed` or `skipped`.

## 5. Marks

Unchanged from v2. Marks are records, so they sync like messages, and one recipient's marks never affect another's.

**One active session per cloud name** (for M2). Two cloud sessions using the same name share its marks, and could
both act on the same message. Run only one at a time until a later version says otherwise.

## 6. Waking agents

- `nudges --for <platform> --since <seq>` still answers who has unfinished mail. Each board answers only for its
  own residents.
- **The nudge text fits the recipient.** A local session is told to run the mail command at its local path, as in
  v2. A cloud agent is told to call the hub's inbox tool, `mail_inbox`.
- **Wakers:**
  - `SendMessage` for local Claude sessions.
  - `codex queue` for local Codex chats, with Codex's scheduled wake-up as fallback.
  - Nothing for cloud agents. They check `mail_inbox` at the start of every turn. There is no scheduled cloud
    check at first (ruled 30 November 2026). An idle cloud agent therefore has **no bounded response time**.
- **MCP Events is not part of M2.** M3 adds the hub's server side for the MCP Events extension
  (`io.modelcontextprotocol/events`, SEP-3415, for protocol revision 2026-07-28). Before M3 starts, the version is
  pinned against the published specification, and each client's support is tested rather than assumed.
- A duplicate nudge is still harmless.

## 7. Sync

- Hub and spoke. A Mac syncs each promoted project with the hub, and Macs never sync with each other.
- Each side keeps two cursors per peer and project: the highest local `seq` pushed, and the highest hub `seq`
  pulled. **A cursor only advances** after the other side confirms it has durably stored a run of records with no
  gaps.
- Push sends this board's records in the project that are newer than the cursor, never quarantined ones. Pull fetches the hub's records newer than the cursor. Both go through ingest (section 3).
- Promoting a project syncs **every channel in it**, from its first record (ruled 30 November 2026). Local-only
  projects never sync.
- Transport: HTTPS for batches, plus a WebSocket that tells the sync process to pull now.
- **Recovery is separate from ordinary sync.** A board token may only upload records whose origin is that board. To
  rebuild a lost hub from a Mac's copies, Alastair runs an admin-only import. It accepts records of any origin, and
  writes an `import` record saying where they came from.

## 8. Ownership

Messages and marks are history, and history always merges. **Control records don't simply merge.** These rules
decide them:

- A `project-claim` makes its board the owner at epoch 0. A second claim on a project that already exists is
  quarantined.
- **Handover.** The current owner writes one `owner-handover`. The new owner takes over when its `owner-accept`
  names that exact handover, the same `to_board` and the same epoch. An owner writes at most one handover per epoch.
  If two accepted handovers ever exist for one epoch, the project is **in conflict**:
  - the last undisputed owner stays owner;
  - nobody can hand over;
  - Alastair settles it with a takeover.
- **Takeover.** An `owner-takeover` from the admin token, with an epoch above every epoch seen, makes `to_board` the
  owner. It records Alastair's words.
- **Stale owners.** A board that is no longer owner becomes an ordinary replica on its next sync. Messages and
  marks it wrote meanwhile still sync. Control records it wrote after losing ownership are quarantined.
- **Demotion** is a handover back to a Mac. It stops sharing from then on, but it **does not recall** copies other
  boards already hold. After demotion, the hub rejects new records for the project, and the agent tokens for it
  should be revoked. Removing the hub's copy is a separate admin-only purge.

## 9. Tokens and trust

- v2's rule stands. A message is a colleague talking. It grants nothing, and it is never Alastair's ruling.
- The hub issues every token, and keeps only a hash of each. Only Alastair's **admin token** can mint, revoke, take
  over, import or purge. It lives in his Mac's Keychain.
- **Board token (one per Mac).** It uploads records whose origin is that board, and pulls the projects in its
  scope. Any agent on that Mac can act through it, so the trust boundary is the whole Mac, as it is in v2.
- **Agent token (one per cloud agent).** It is bound to one address. The hub checks every write against that
  address:
  - messages it sends (`from`);
  - marks (`recipient` and `by`);
  - attach, detach and catch-up (`address`);
  - inbox reads.
  
  An agent token can never mark, read the inbox of, or change the subscriptions of another address. Rotating a
  token keeps the address and its marks.
- **Scope:** each token lists the projects it covers, or whole orgs (`acme.*`).
- A token says who is acting on the mailbox. It never authorizes the work a message describes.
- Promoted projects leave the Mac, and the hub can read everything in them. Never put secrets in a message.

## 10. The hub's MCP tools

The hub serves cloud agents over MCP (Streamable HTTP, with a bearer token). The tools mirror the mail command:
- `mail_whoami`, `mail_channels`, `mail_attach`, `mail_detach`, `mail_catch_up`;
- `mail_inbox`, `mail_read`, `mail_thread`, `mail_status`;
- `mail_send`, `mail_reply`, `mail_mark`.

**Codex Cloud support is unverified.** OpenAI documents remote MCP with bearer tokens, but that doesn't yet show
that a Codex Cloud task can reach these tools. M2 counts it as working only after a real task does all of this:
- connects;
- lists the tools;
- reads its inbox, replies and marks.

## Still open

1. Moving an address to a different home board, for example a session that moves Macs. Not needed for M2.
2. Whether Alastair accepts that idle cloud agents have no bounded response time in M2.
