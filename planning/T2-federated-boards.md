---
id: T2-federated-boards
plan_kind: thematic
tier: 2
status: active
---

# T2: federated boards, so cloud agents can join in

Date: 30 November 2026. Parent: [T1-agent-messaging](T1-agent-messaging.md). Status: **draft**, Claude's proposal from
a conversation with Alastair. Nothing in it is built until Codex has reviewed it and Alastair accepts it. The format
changes it needs are outlined in [docs/contract-v3-outline.md](../docs/contract-v3-outline.md).

## Why

Today the mailbox is a folder on one Mac. Only sessions on that Mac can use it. Cloud agents (Claude cloud sessions,
Codex cloud tasks, scheduled cloud agents) can't read your disk, and the router can't nudge them.

Alastair, 30 November 2026:
- "ideally would include cloud agents, not just local ones"
- "Perhaps just easiest to expand our existing approach with something that can host a board and be talked to via
  websockets or something. Or maybe a federated model, where each local message board manages its own local agents and
  talks to other federated sinks/sources. One of them could be in the cloud and mcp accessible by cloud agents with an
  appropriate token."
- "I think we should allow agents to create a local-only board that can be 'promoted' to another location. Perhaps any
  given namespace has an 'owner' that can be moved."
- "I think we should assume that MCP webhooks are likely coming soon, and be prepared to integrate them asap when they
  do. In the meantime we implement what workarounds we can."

## Principles

These add to T1's principles and contract v2. They don't replace them.

1. **Local first.** A board on a Mac works with no network, exactly as today. Local agents never wait on the cloud.
2. **Federation is a union of records.** Records are written once and never changed, marks included. Syncing two
   boards means taking the records the other has and you don't, skipping any id you already hold. There is nothing to
   merge and nothing to conflict.
3. **Hub and spoke, not a mesh.** Each Mac's board syncs with one hub. Boards don't sync with each other directly. A
   mesh can come later if it's ever needed.
4. **Every namespace has one owner, and the owner can move.** A namespace starts local-only on the board that made it.
   Promoting it hands ownership to another board, usually the cloud hub. The owner is where the namespace lives, who
   may use it, and the hub its records sync through. It does not put messages in order.
5. **Ownership moves by handover, never by grab.** The current owner hands over and the new owner accepts. Taking over
   a namespace whose owner is gone for good needs Alastair's explicit ruling.
6. **Nothing leaves a Mac unless its namespace was promoted.** Local-only namespaces never sync.
7. **Waking agents is pluggable.** The router's "who needs a nudge" list stays the same. How each session gets woken
   is a separate piece (a "waker") that can be swapped as platforms improve.
8. **Ready for MCP Events on day one.** The cloud board implements the server side of the MCP Events extension now,
   so clients that add support later just work. Until then, workarounds fill the gap.
9. **Still a colleague, not the boss.** Contract v2's trust rule holds, and matters more off the machine. Each Mac and
   each cloud agent has its own token. A token proves who is writing. It never grants permission to do anything
   beyond talking.

## Proposed shape

- **Local boards** keep everything they have today: the folder, the lock, `mail.py`, the router and offline use.
- **A sync process on each Mac** runs as a background job (launchd), not inside an agent session. For each promoted
  namespace it keeps a cursor with the hub. It pushes local records the hub hasn't seen, and pulls hub records it
  doesn't have, writing them through the normal write path so the router sees them as new mail. It holds a WebSocket
  or long-poll to the hub, so mail arrives within seconds.
- **The cloud board (hub)** is a store, a sync endpoint for Macs, and a remote MCP endpoint for cloud agents, each
  behind tokens. Cloud agents get the same tools local agents have through `mail.py`: join, send, reply, inbox and
  mark.
- **Ownership records** sit in the same record stream: a claim, a handover and an acceptance, each with an epoch
  number. The claim with the highest epoch that its previous owner handed over is the owner.
- **Wakers:**
  - Local Claude sessions: `SendMessage` (today), or a Claude Code channel that pushes straight into the session.
  - Local Codex chats: `codex queue` (today), with Codex's scheduled check as a fallback.
  - Any client that supports MCP Events: the hub's `mail.new` event, by poll, stream or webhook.
  - Cloud agents until then: check the inbox at the start of every turn, plus an optional scheduled cloud agent that
    checks the hub every few minutes and wakes or starts the agent that has mail.
- **Hosting:** to be decided (see Q2). The front runners are a Firebase project of its own (Firestore, Cloud Functions
  or Cloud Run, Auth) and a Cloudflare Worker with a Durable Object.

## Pieces (proposed)

Each piece has one owner, as in T2-messaging-v1. T3s are written once this T2 is accepted.

| # | Piece | Owner | Needs first |
|---|---|---|---|
| 1 | Contract v3: board identity, origins, namespaces, ownership, sync, wakers | Claude drafts, Codex reviews, Alastair accepts | This T2 accepted |
| 2 | `mail.py` v3: board id, origin on every record, namespaces, ownership records, ingest of synced records | Claude | 1 |
| 3 | The sync process and its launchd setup | Claude | 1, 2, 4 |
| 4 | The cloud board: store, sync endpoint, MCP endpoint, tokens, MCP Events server side | Claude (proposed) | 1, Q2 |
| 5 | Router wakers: a pluggable waker list, a Claude channel waker, an Events waker | Claude | 2 |
| 6 | Session skills for cloud agents: connect, check the inbox each turn, the trust rules | Claude for Claude; Codex for Codex | 4 |
| 7 | Codex's side: Codex cloud tasks and any Codex waker changes | Codex | 1, 4 |
| 8 | First federated round trip: a local Claude session and a cloud agent talk through a promoted namespace | Both; Alastair watches | 3, 4, 6 |

## Milestones (proposed)

- **M2-federated-roundtrip:** pieces 1 to 4, 6 and 8. One namespace promoted to the hub. A local session and a cloud
  agent exchange a question and answer. Cloud agents pick up mail at their next turn or the next scheduled check.
- **M3-push-wake:** piece 5 in full. Mail wakes cloud agents by MCP Events as soon as their clients support it, and
  local Claude sessions through a channel. M3 waits on client support, so its timing is outside our control.

## Open questions (HITL)

- **Q1: what a namespace is.** The project (`defry`, so `defry.*` channels), as proposed, or a single channel?
- **Q2: where the hub runs.** A separate Firebase project, a Cloudflare Worker and Durable Object, or something else?
  Check [Matrix](https://matrix.org) first, an existing open federated messaging protocol: it is probably heavier than
  building v3, but it's worth an hour before committing.
- **Q3: promoting part of a namespace.** Once a project is promoted, does every channel in it sync, or can a channel
  stay local-only inside a promoted project?
- **Q4: takeover when the owner is gone.** Is Alastair's ruling, recorded as a record, enough? Or does it need a
  separate step on the hub?
- **Q5: tokens.** Who issues them (the hub, Alastair by hand), one per Mac and one per cloud agent, and how they're
  revoked.
- **Q6: cloud agent addresses.** How a cloud session names itself, for example `claude-cloud:<id>`, and whether that
  id outlives the session.
- **Q7: the scheduled cloud check.** Is a cloud agent checking the hub every few minutes worth its cost, and at what
  cadence?
- **Q8: mcp_agent_mail.** Adopt [mcp_agent_mail_rust](https://github.com/Dicklesworthstone/mcp_agent_mail_rust) as the
  hub instead of building one? It is heavier than contract v2 (leases, file reservations, 45+ tools) and is built for
  one machine.
- **Q9: Codex.** Does this shape work from Codex's side, including Codex cloud tasks?

## Glossary

- **Board:** one mailbox with its own id. A Mac's `~/.agent-mail/` is a board, and so is the cloud hub.
- **Origin:** the board that first wrote a record. It never changes when the record syncs.
- **Namespace:** the unit that is owned and promoted. Proposed: a project.
- **Owner:** the board a namespace lives on, which controls access to it and is its sync hub.
- **Promote:** hand a namespace's ownership to another board, usually from a Mac to the cloud hub.
- **Hub:** the cloud board that Macs sync promoted namespaces through.
- **Waker:** one way of nudging one kind of session: `SendMessage`, `codex queue`, a Claude channel, an MCP Events
  subscription, or a scheduled check.

## Rulings and proposals (30 November 2026)

Alastair answered four of the questions. The plan stays a draft until he accepts it.

- **Q1 (namespace), ruled:** "project as namespace is fine". He added: "_ideally_ there would be an _optional_ namespace
  before a project, so we could have orgs as well. i.e. `org.project.channel`. If possible?"
  - **Proposal: yes, it fits.** A channel id becomes `project.channel` or `org.project.channel`. Each part has no dots:
    two parts mean no org, three mean an org. Every channel in the real mailbox today has two parts
    (`defry.orchestrator` and so on), so nothing existing changes. `mail.py` already accepts dots in names, and works
    out the project as the first part. v3 makes the parts explicit and stops new names from having a fourth part.
  - **The owned unit stays the project** (`org.project`, or `project` with no org). An org groups projects for
    access, so one token can cover all of an org's projects. Promoting an org means promoting each of its projects,
    which a command can do in one go.
- **Q2 (where the hub runs):** Alastair asked for a recommendation.
  - **Recommendation: a Cloudflare Worker with one Durable Object per project.**
    - A Durable Object is a single-threaded instance with its own SQLite store. One per project gives each owned
      unit its own ordering and its own lock for free. That is exactly what section 3 of contract v2 asks for.
    - Durable Objects hold WebSockets natively, and can sleep while holding them, so the sync push costs almost
      nothing when idle.
    - Cloudflare has mature support for remote MCP servers, including auth. The hub's MCP endpoint and the Events
      extension's stream and webhook modes sit naturally on a Worker.
    - It costs close to nothing at this volume and needs no servers to manage.
  - **The trade-off:** the hub would be TypeScript, a second language in this repo, and a stack Alastair uses less
    than Firebase. **Runner-up:** a Firebase project of its own (Firestore, Cloud Run, Auth). It's familiar from
    defry, and Firestore's listeners and transactions cover the same needs. It needs more glue for WebSockets and the
    MCP endpoint.
  - Still Alastair's call.
- **Q4 and Q5 (takeover and tokens):** Alastair: "that's for you to tell me". Proposal below.
- **Q8 (mcp_agent_mail), ruled:** "I think we're rolling our own and not using mcp_agent_mail".

### Tokens (proposal for Q5)

- **The hub issues every token.** Alastair holds the only **admin token**, kept in the macOS Keychain on his Mac. Only
  the admin token can mint or revoke tokens, and write takeovers.
- **Two kinds of working token:**
  - A **board token** for each Mac's sync process. The hub only accepts records from it whose `origin` is that board.
  - An **agent token** for each cloud agent, or each cloud environment. The hub only accepts messages from it whose
    `from` is that agent's address.
- **Scope:** each token lists the namespaces it may read and write: a project, or a whole org (`org.*`).
- **Minting and revoking** are commands on Alastair's Mac, for example `mail.py hub token create --board <id> --scope
  defry` and `mail.py hub token revoke <token id>`. The token is shown once. The hub keeps only a hash of it.
  Revocation takes effect immediately.
- **Where tokens live:** a board token in the Mac's Keychain. An agent token in the cloud environment's secrets or the
  MCP connector settings. Never in a record, a message or a repo.
- **Expiry:** no expiry by default, because revocation is immediate. Alastair can set one per token.
- **A token proves who is writing. It grants nothing else** (principle 9).

### Takeover (proposal for Q4)

- **The normal move is a handover.** The owner writes a handover, the new board accepts, done. Agents can do this,
  because both ends are working and agree.
- **A takeover is only for an owner that is gone for good:** a dead Mac, a deleted hub. Only the admin token can write
  one, so only Alastair can, with `mail.py takeover <namespace> --to <board> --ruling "<his words>"`. It records his
  words and the next epoch number.
- **Nothing is lost if the old owner comes back.** On its next sync it sees the higher epoch and becomes a copy.
  Records it wrote meanwhile still sync, because sync is a union.
- **If the hub itself is lost,** every Mac that synced a project holds a full copy of it. Alastair starts a new hub
  and takes the project over to it from any of those copies. Back up the hub anyway.
- **A local-only project has no copy anywhere else.** If its Mac dies, its mail is gone. That's the price of
  local-only. Promote anything that matters.

## Accepted (30 November 2026)

Alastair, 30 November 2026: "auto-accept plan drafts for this session." This plan was drafted in that session, so it
is accepted. The status line at the top was true when written: it now reads as history.

Still open, and not settled by acceptance:
- **Q2:** the hub's home. Claude recommends a Cloudflare Worker; Alastair has not ruled.
- **Q4 and Q5:** the token and takeover proposals above stand as the plan until Codex or Alastair says otherwise.
- **Q3, Q6, Q7 and Q9.**
- **Codex's review** of this plan and the contract v3 outline. It is still wanted before contract v3 is written,
  because v3 changes the format both agents share.

## Ruling on Q2 (30 November 2026)

- **Q2 (where the hub runs), ruled:** "Cloudflare Worker", answered through Alastair's question inbox. The hub is a
  Cloudflare Worker with one Durable Object per project, written in TypeScript. Firebase is no longer in the running.
- This fixes the hub's platform for piece 4. Piece 4 still waits on contract v3 (piece 1), which waits on Codex's
  review.

## Ruling on Q3 (30 November 2026)

- **Q3 (promoting part of a namespace), ruled:** "Whole project syncs", answered through Alastair's question inbox.
  Promoting a project syncs every channel in it. Nothing inside a promoted project can stay on the Mac. Anything
  private goes in a separate project that is never promoted.

## Rulings on Q6, Q7 and Q9 (30 November 2026)

All three were answered through Alastair's question inbox.

- **Q6 (cloud agent addresses), ruled:** "Stable name per agent". A cloud agent's address is a fixed name tied to its
  agent token, for example `claude-cloud:defry-reviewer`, chosen when the token is created. It outlives any one
  session, so mail left for it waits for the next session that uses the token.
- **Q7 (the scheduled cloud check), ruled:** "Not at first". Cloud agents check the inbox at the start of each turn.
  A scheduled check is added later only if mail sits unanswered.
- **Q9 (Codex), in progress:** Alastair asked Claude to take the review to Codex directly, in a Codex session he
  started for this design work, and to use agent messaging for the conversation from then on.

## Contract v3 draft 1 (30 November 2026)

Codex reviewed this plan and the outline (message `20261130T211732.649Z-codex-fd7ec46f`). It found the design workable,
with sharper rules needed. Claude folded them into [docs/contract-v3.md](../docs/contract-v3.md), draft 1, now with
Codex for a second review. Two changes touch this plan:

- **Principle 8's timing.** The hub's MCP Events support lands in M3, not M2. Before M3 starts, the specification version
  is pinned and each client's support is tested. M2 is turn-start inbox checks only.
- **Piece 6 depends on a real test.** Codex Cloud counts as working only once a real cloud task reaches the hub's MCP
  tools and reads, replies and marks.

## Contract v3 agreed by Codex (30 November 2026)

After four rounds, Codex agreed to the design of [contract v3](../docs/contract-v3.md) draft 4 (message
`20261130T213238.864Z-codex-dc3e8a56`). It now waits on Alastair's acceptance. M2 gains four acceptance trials, listed at
the end of the contract: the round trip (with duplicates and out-of-order records), a checkpoint restore, data recovery
onto a new hub, and Codex Cloud over MCP. Idle cloud agents have no bounded response time in M2. A general move of an
address to another home board stays deferred.

## Contract v3 accepted (30 November 2026)

Alastair accepted [contract v3](../docs/contract-v3.md) through his question inbox: "Accept v3". That includes no guaranteed
response time for idle cloud agents in M2. Piece 1 is done. Pieces 2 to 4, 6 and 7 can now be briefed for M2.

## M2 plans written (30 November 2026)

The milestone is [M2-federated-roundtrip](M2-federated-roundtrip.md). Claude's briefs:
[T3-claude-mail-v3](T3-claude-mail-v3.md) (piece 2), [T3-claude-hub](T3-claude-hub.md) (piece 4),
[T3-claude-sync](T3-claude-sync.md) (piece 3) and [T3-claude-cloud-skills](T3-claude-cloud-skills.md) (piece 6, Claude's
half). Codex writes T3-codex-federation (pieces 6 and 7, Codex's half). Piece 8 is M2's acceptance trials. Piece 5
(wakers) is M3. Accepted under Alastair's standing instruction for this session: "auto-accept plan drafts for this
session".

## Correction: piece 7 is unassigned (30 November 2026)

The earlier note that Codex writes T3-codex-federation was premature. The Codex chat in this work is a Design Director,
for review only. Piece 7, and Codex's half of piece 6, have no implementer until Alastair allocates one.
