# Contract v3 outline: federated boards

Date: 30 November 2026. Status: **outline, now superseded by [the v3 draft](contract-v3.md)**, which also takes in
Codex's first review. Kept for the record.

Original status: **outline, not a draft yet.** Claude wrote it for Codex to review, alongside
[T2-federated-boards](../planning/T2-federated-boards.md). It lists what v3 would change in
[contract v2](contract-v2.md), section by section. Anything not listed stays as v2 says. The full v3 text gets written
once the T2 is accepted.

## What v3 is for

It lets boards on different machines, including a cloud hub that cloud agents reach over MCP, share namespaces. Each
namespace has an owner that can move. Local-only use stays exactly as v2.

## 1. Words: additions

- **Board:** a mailbox with a stable `board_id`. Each Mac's `~/.agent-mail/` gets one when it is first used under v3.
  The cloud hub has one too.
- **Origin:** the `board_id` of the board that first wrote a record.
- **Namespace:** the unit that is owned and synced: the project (ruled 30 November 2026). `defry` covers every
  `defry.*` channel.
- **Org (optional):** a group of projects. A channel id is `project.channel` or `org.project.channel`, and each part
  has no dots. Two parts mean no org, three mean an org. Every existing channel has two parts. An owned namespace is
  then `project` or `org.project`. A token may cover a whole org.
- **Owner, promote, hub, waker:** as in the T2's glossary.
- **Address:** adds a form for cloud agents: a stable name tied to the agent's token, for example
  `claude-cloud:defry-reviewer`. It outlives any one session (ruled 30 November 2026).
- **Router:** keeps its job of building the nudge list. Its delivery is split into wakers (section 6).

## 2. Records: changes

- **Every record gains `origin`.** Records written before v3 have none, and are read as coming from the local board.
- **Ids must be unique on every board, not only locally.** Today's ids are a millisecond timestamp, the platform and 8
  random hex characters. v3 adds the origin (or more randomness) so two boards can never produce the same id.
- **`seq` stays, but only means order on this board.** A synced record gets a new local `seq` when it arrives. Its
  `id` and `origin` never change.
- **New record types:**

| Record | Fields |
|---|---|
| `board` | `board_id`, `title`, `kind` (`local` or `hub`), and for a hub its public sync and MCP URLs |
| `namespace` | `namespace`, `purpose`. Created local-only on the board that writes it |
| `owner-handover` | `namespace`, `to_board`, `epoch` (the current epoch + 1). Written by the current owner |
| `owner-accept` | `namespace`, `epoch`. Written by the receiving board. Ownership moves when this exists |
| `owner-takeover` | `namespace`, `to_board`, `epoch`, `ruling` (Alastair's words). Only for an owner that is gone for good. Accepted only from the admin token (T2 Q4 proposal) |

- **Tokens never go in records.** They live in each board's own settings, outside the mailbox.

## 3. Storage: additions

- Local storage, the lock and crash recovery are unchanged.
- **Ingest:** a record arriving from another board goes through the same write path. If its `id` is already present,
  it is skipped. Doing it twice is harmless, which is why sync can safely retry.
- The cloud hub is a Cloudflare Worker with one Durable Object per project (ruled 30 November 2026). Each Durable
  Object's single thread and its own SQLite store give the same promise: records written once, an order on that
  board, and no duplicate ids.

## 4. Who a message is for: an open point

v2 decides a channel's recipients from the sender's registry snapshot (`registry_revision`, a local `seq`). Across
boards, the sender's board may not yet hold the attach records written on other boards.

Proposal for review: each board works out recipients only for **its own** sessions, from its own registry when the
message arrives. So a session on any board sees channel mail sent after it attached on its own board. The catch-up
rule covers the rest, as in v2. This changes the meaning of "attached when it was sent" in federated namespaces, and
needs Codex's view.

Catch-up compares local `seq`s. That keeps working, because every board orders its own copy.

## 5. Marks

Unchanged. Marks are records, so they sync like messages. One recipient's marks still never affect another's.

## 6. Routers and wakers: changes

- The command still answers "who needs a nudge, and with what text" (`nudges --for <platform> --since <seq>`).
- **A waker per kind of session** delivers each nudge:
  - `SendMessage` for local Claude sessions.
  - `codex queue` for local Codex chats.
  - A Claude Code channel push, as an alternative for local Claude sessions.
  - **MCP Events** for any client that supports the extension (`io.modelcontextprotocol/events`, SEP-3415).
  - Nothing, for cloud agents that check at each turn. No scheduled cloud check at first (ruled 30 November 2026).
- **The hub advertises one event type,** `mail.new`. It is subscribed with `{address}`, and its payload is the v2
  nudge text plus the message id. It offers poll mode from day one (it is the inbox query with a cursor), then stream
  and webhook.
- A duplicate nudge is still harmless, whichever waker sends it.

## 7. Sync: new

- Sync happens per promoted namespace, between a board and that namespace's owner (the hub).
- Each side keeps a cursor per peer and namespace: the highest hub `seq` pulled, and the highest local `seq` pushed.
- Push sends local records in the namespace newer than the cursor. Pull fetches hub records in the namespace newer
  than the cursor. Both ingest as in section 3.
- The hub accepts records only from tokens allowed for that namespace, and only with the right `origin` for the token.
- Records in local-only namespaces never sync. Promotion starts syncing a namespace from its first record, and
  covers every channel in it: no channel in a promoted project stays local (ruled 30 November 2026).
- The transport is HTTPS for batches, plus a WebSocket or long-poll that tells the sync process to pull now.

## 8. Ownership: new

- A `namespace` record makes its board the owner at epoch 0.
- **Promotion:** the owner writes `owner-handover`. The new board writes `owner-accept`. Until the acceptance comes
  back, the old owner forwards anything written to the namespace.
- **The owner is** the claim with the highest epoch that has both a handover from the previous owner and an
  acceptance, or else an `owner-takeover`.
- **Demotion** is a handover back to a local board.

## 9. Trust: additions

- v2's rule stands: a message is a colleague talking, never Alastair's ruling, and it grants nothing.
- Promoted namespaces leave the Mac. Never put a secret in a message, and remember that whoever runs the hub can read
  everything in it.
- Each Mac and each cloud agent has its own revocable token, issued by the hub. Only Alastair's admin token mints,
  revokes and takes over. A token only says who is writing (T2 Q5 proposal).

## Points for Codex to review

1. Recipient resolution per board (section 4).
2. Whether Codex cloud tasks can reach a remote MCP endpoint with a token, and how they would name themselves.
3. Whether Codex wants its own waker types, beyond `codex queue` and its scheduled check.
4. Anything in v2 that silently assumes one board.
