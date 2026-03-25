---
name: subagent-baton
description: Coordinate long-running debugging or repair work with exactly one worker subagent and a baton handoff protocol. Use when Codex must supervise a worker on one side while personally handling the other side, keep a shared blocker-state document, run bounded iterations, use long blocking waits instead of polling, and transfer ownership only after the first raw failing boundary is localized to the other side.
---

# Subagent Baton

Use this skill to run a coordinator-plus-one-worker baton model.

Keep only one active owner at a time.
Treat the inactive side as dormant.
Use a shared blocker-state document as the only authority for blocker ownership and baton transfer.

## Quick Start

1. Pick one shared blocker-state document.
2. Read the governing specs for the current blocker line before changing code.
3. Decide whether the blocker currently belongs to the coordinator side or the worker side.
4. If the worker side owns the blocker, activate exactly one worker for one bounded iteration.
5. Wait with a long blocking wait rather than frequent polling.
6. When the worker returns a control marker, process the marker first and only then summarize status.

Read [references/protocol.md](references/protocol.md) for the full state machine and control-marker rules.

## Operating Rules

- Keep exactly one active owner.
- Let the active owner be the only writer of the shared blocker-state document.
- Do not let the dormant side make speculative changes.
- Do not move the baton until one raw, unretried first failing boundary is localized to the other side and the blocker-state document is updated accordingly.
- Treat specs as authoritative constraints for intent and acceptance, alongside tests and raw failure evidence.
- If a repo-local bug is identified, add or update the owning red test first, prove failure, then fix, then run impacted verification.

## Worker Iterations

When the worker is active, instruct it to do exactly one bounded iteration.

Require the worker to end with exactly one control marker on the first line:

- `ITERATION_DONE_WORKER_CONTINUE`
- `BATON_READY_FOR_COORDINATOR`
- `BLOCKED`

After the marker, require:

- concise evidence
- commands and tests run
- whether the blocker-state document changed
- whether the first raw boundary remained local or crossed sides
- which specs were used as authority

## Coordinator Behavior

When the worker is active:

- stay in orchestration mode
- use long blocking waits
- treat worker completion as a control event, not merely as status text
- if the marker is `ITERATION_DONE_WORKER_CONTINUE`, immediately dispatch the next worker iteration before doing anything else
- if the marker is `BATON_READY_FOR_COORDINATOR`, verify the blocker-state document, place the worker into dormant state, and continue locally
- if the marker is `BLOCKED`, decide whether to narrow scope, adjust the plan, or take ownership back

When the coordinator is active:

- keep the worker dormant
- continue local bounded iterations against the current blocker line
- update the shared blocker-state document directly
- reactivate the worker only after the blocker-state document clearly localizes the first raw boundary to the worker side

## User Interruptions

If the user interrupts with a question while the worker is active:

- answer briefly
- do not change ownership unless the blocker-state document requires it
- resume the long wait immediately afterward

## Failure Checks

Treat the protocol as broken if any of the following happen:

- both sides change the same blocker line
- the active owner stops while the blocker-state document still assigns ownership to that side
- the worker finishes without a control marker
- you explain status before processing a worker control marker
- baton transfer happens without shared-state update and first-boundary evidence
