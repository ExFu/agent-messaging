---
id: M2-federated-roundtrip
plan_kind: milestone
milestone_index: 2
status: active
---

# M2: a federated round trip, with recovery proven

30 November 2026. Under [T1-agent-messaging](T1-agent-messaging.md) and [T2-federated-boards](T2-federated-boards.md).
It builds [contract v3](../docs/contract-v3.md), accepted by Alastair on 30 November 2026.

## What M2 delivers

A project promoted from a Mac to the Cloudflare hub. A local Claude session and a cloud agent exchange a question and
an answer through it. The hub can be restored from a backup, or rebuilt on a new hub, by following the contract's
procedures. Cloud agents pick up mail at the start of their next turn. Waking them instantly is M3.

## Sequence

1. **[T3-claude-mail-v3](T3-claude-mail-v3.md):** the v3 mail command on a single Mac. This covers board ids,
   envelopes, exact-byte records, the ingest path, the ownership fold and receipt-time recipients, all working
   offline. Every other piece depends on it.
2. **[T3-claude-hub](T3-claude-hub.md):** the Cloudflare Worker, its project and registry Durable Objects, the sync
   and MCP endpoints, admin operations and backups. It can start once step 1 has fixed the record shapes, which is its
   slice 1, and then runs alongside step 1. It is built and tested locally first. **Deploying needs Alastair** (see
   HITL below).
3. **[T3-claude-sync](T3-claude-sync.md):** the sync process on each Mac, its launchd job, and the promote command.
   It needs steps 1 and 2.
4. **[T3-claude-cloud-skills](T3-claude-cloud-skills.md):** the skill that cloud Claude sessions use to reach the hub.
   **T3-codex-federation**, which Codex writes and owns, covers Codex's side: Codex Cloud tasks and any Codex skill
   changes. Both need step 2.
5. **The trials** below, run together, with Alastair watching the first round trip.

## HITL: what needs Alastair

- A Cloudflare account and an API token for deploying (step 2). Claude can't create accounts.
- Approval to deploy the hub for the first time, and to promote the first real project.
- Creating the admin token, which goes in his Keychain, and granting each Mac and cloud agent its token.
- Setting up a cloud environment for each trial cloud agent (Claude cloud, Codex Cloud) with its token as a secret.

## Done when: the acceptance trials (agreed with Codex)

M2 is done only when each of these has actually been run, with evidence in `docs/reports/`:

1. **Federated round trip.** A local Claude session asks on a channel in a promoted project, and a cloud agent
   answers at its next turn. Then the other way round. The trial also feeds in duplicate records and records out of
   order, and shows that nothing changes.
2. **Checkpoint restore.** Some writes are acknowledged, then the hub is restored from an earlier backup. The trial
   shows:
   - the new restore id;
   - both Macs resetting their cursors and rescanning;
   - the tail import;
   - access starting denied and being re-granted;
   - the measured backup pause.
3. **Data recovery onto a new hub,** following contract section 7 step by step:
   - retire the old hub;
   - import;
   - take over every project;
   - rebind every cloud address;
   - fence the old hub and repoint everyone;
   - catch up from `start`.
4. **Codex Cloud over MCP.** A real Codex Cloud task connects, lists the hub's tools, reads its inbox, replies and
   marks. If that can't be made to work, the report says so plainly, and Alastair decides whether M2 closes without
   it.
5. **The v2 board keeps working.** The existing `~/.agent-mail/` upgrades in place, every existing channel still
   works, and the router still nudges.

Alastair accepts the result.

## Not in M2

- Waking agents through MCP Events, or a Claude Code channel (that's M3).
- A scheduled cloud check (ruled out at first).
- Moving a session between Macs.
- Macs syncing directly with each other.

## Correction: who builds Codex's side (30 November 2026)

Step 4 above said that Codex writes and owns T3-codex-federation. That was premature. The Codex chat in this design
work is a Design Director: Alastair set it up to review design and contract, not to build (message
`20261130T215236.756Z-codex-e57ccfe8`). **Piece 7's implementer is unassigned until Alastair allocates it.** The Codex
Design Director reviews the M2 plans, the Codex capability-trial requirements, skill wording and waker design. M2
trial 4 (Codex Cloud over MCP) waits on that allocation.

## Trial 1, made precise (30 November 2026)

From Codex's review (message `20261130T215559.802Z-codex-1092d0f8`). "Out of order changes nothing" is replaced by
these checks:
- the same set of records gives the same record bytes, and the same ownership result, on every board, whatever the
  arrival order;
- ingesting a record twice never changes its recipients;
- recipients follow each home board's actual first-arrival order. A message reordered relative to a local detach may
  get different recipients, and the accepted contract intends that.

Trial 5, the mailbox upgrade, includes the coordinated switch of every command path described in T3-claude-mail-v3.

## Piece 7 allocated (1 December 2026)

Alastair answered Q7: he is starting a **Codex builder** session to build Codex's side (piece 7: the Codex Cloud
trial and Codex's skills for cloud and upgraded mailboxes). It works on the existing channel
`exfu-agent-messaging.federation`, alongside Claude's builder and the Codex Design Director, who stays review-only.
The builder writes and owns T3-codex-federation itself. M2 trial 4 waits on that brief and on the hub's MCP tools.
