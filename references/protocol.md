# Protocol Reference

## Model

Use one coordinator and exactly one worker subagent.

The coordinator owns orchestration, baton transfer, supervision, and any local work that is not currently delegated.
The worker owns bounded execution iterations only when explicitly activated.

## Shared Blocker-State Document

Maintain one shared blocker-state document.

It should capture:

- current active blocker
- current active owner
- latest first raw failing boundary
- repo-local closures already proven
- cross-boundary validation order
- current acceptance conditions

The active owner is the only side allowed to modify it.

## Baton Preconditions

Move the baton only when all of the following are true:

1. the active owner has captured one raw, unretried first failing boundary
2. that boundary is localized to the other side
3. the blocker-state document has been updated to reflect the new boundary
4. execution order and acceptance conditions remain explicit

If any precondition is missing, do not move the baton.

## Control Markers

### `ITERATION_DONE_WORKER_CONTINUE`

Meaning:

- the blocker remains on the worker-owned side

Coordinator action:

- immediately dispatch the next worker iteration
- only then summarize status if needed

### `BATON_READY_FOR_COORDINATOR`

Meaning:

- the worker believes the first raw failing boundary has crossed back to the coordinator-owned side

Coordinator action:

1. verify the blocker-state document
2. place the worker into dormant state
3. continue as active owner locally

### `BLOCKED`

Meaning:

- the worker cannot proceed safely

Coordinator action:

- inspect the exact first blocking boundary
- decide whether to narrow scope, revise the plan, or take ownership back

## Spec Discipline

Before changing code in a new blocker line:

- read the governing specs for that line
- treat specs as authoritative constraints
- surface any mismatch between specs, implementation, and preserved evidence

Require every iteration result to name the specific spec files or sections used.

## Long-Wait Supervision

When the worker is active:

- prefer long blocking waits instead of frequent polling
- do not end the supervision turn while the worker remains the active owner
- treat a worker completion event as a control event that must be processed immediately

## Dormant Side

The dormant side must not:

- change code for the active blocker line
- modify the blocker-state document
- start speculative validation or side repairs
- infer baton transfer without explicit state and evidence

The dormant side may preserve context and wait for reactivation.
