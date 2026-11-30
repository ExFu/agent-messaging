---
id: T2-federated-boards
plan_kind: thematic
tier: 2
status: draft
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
